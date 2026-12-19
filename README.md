# Yandex Station root (macOS)

Get administrator access to a Yandex Station Mini 2 through ADB, keep that access after a reboot, and
turn off automatic firmware updates — done entirely from a **Mac, without a router that can set
per-device DNS**. The Mac becomes a temporary Wi-Fi access point and intercepts the Station's Yandex
traffic itself.

This is a macOS-focused fork of [hu553in/yandex-station-root](https://github.com/hu553in/yandex-station-root),
which targets Linux and routers with per-device DNS. The root method and code are the same; the setup
here is rewritten for the macOS path and records the problems hit along the way. The root setup builds
on [iwakura's eQuasar](https://git.gay/iwakura/eQuasar); device research by the
[Yandex Station Extended community (HackAlice)](https://hackalice.me/).

The DNS interception around macOS `mDNSResponder` follows
[tapt1c/macos-internet-sharing-dns](https://github.com/tapt1c/macos-internet-sharing-dns) — the repo
that made the macOS DNS redirect possible.

- **Tested setup.** Station Mini 2 (`YNDX-00020`) on firmware `0.369.1.46.4778262943.20261013.299`,
  from a Mac on macOS 27.3.
- **Known incompatibility.** Builds `0.376`+ (including `0.380`) reject the certificate chain
  (`unknown ca`). Keep the Station off the real internet until OTA is disabled.

Sections: [Network on macOS](#1-network-the-mac-as-an-access-point) ·
[Prepare the Mac](#2-prepare-the-mac) · [Device settings](#3-save-the-device-settings) ·
[Get root](#4-enable-and-check-adb) · [Keep access](#5-keep-access-after-a-reboot) ·
[Back to home Wi-Fi](#6-move-the-station-to-home-wi-fi) · [Recovery](#factory-reset-and-recovery) ·
[Gotchas I hit](#gotchas-i-hit) · [Troubleshooting](#troubleshooting)

## Why the macOS path is different

The root method is a man-in-the-middle of the Station's config sync: redirect its DNS for Yandex
names to the Mac, present a TLS certificate signed by a publicly compromised CA, and patch the config
response to enable network ADB. Two macOS facts make this harder than on Linux:

1. `mDNSResponder` owns UDP/TCP port **53**, so the DNS helper cannot bind `:53` directly. It runs on
   a high port and `pf` redirects `:53` to it.
2. macOS Internet Sharing hands clients an **IPv6 DNS server (RDNSS)**. Left alone, the Station
   resolves Yandex over IPv6, bypasses the IPv4 redirect, reaches the real Yandex, and updates itself
   to an incompatible build. IPv6 on the hotspot must be blocked.

## 1. Network: the Mac as an access point

No router DNS tricks are needed. The Mac shares an uplink to its own Wi-Fi hotspot and the Station
joins that hotspot, so only the Station is on the intercepted network.

1. Give the Mac an uplink that is **not** its Wi-Fi: iPhone over USB (Personal Hotspot) or Ethernet.
   Wi-Fi is needed to host the access point.
2. **System Settings -> General -> Sharing -> Internet Sharing.** Share from the USB/iPhone (or
   Ethernet) connection, **to Wi-Fi**. Set a Wi-Fi network name and WPA2 password in Wi-Fi Options.
3. Turn Internet Sharing on. macOS creates `bridge100` at **`192.168.2.1/24`**; this is the Mac's
   address on the hotspot (`PROXY_IP`). Confirm with `ifconfig bridge100`.
4. Later, in **Дом с Алисой**, join the Station to this hotspot (done during [step 4](#4-enable-and-check-adb)).

Keep the uplink online the whole time — the Station still needs real internet (through the Mac) to
download firmware and reach Yandex endpoints the proxy forwards.

## 2. Prepare the Mac

Open **Terminal**. Install [Homebrew](https://brew.sh/) if `brew --version` fails, then:

```sh
brew install uv
brew install --cask android-platform-tools
```

Get the project and run the offline checks:

```sh
git clone https://github.com/DosyaKitarov/yandex-station-root-macos.git
cd yandex-station-root-macos
make check-source test
```

**Checkpoint:** it prints `Source syntax and firmware manifest verified` and ends with `OK`. uv
installs locked dependencies into `.venv`; nothing is installed globally. Run every later `make`
command from this folder.

This fork does not ship the CA that the proxy uses to sign its leaf certificate. Fetch it once from
upstream into `certs/` (Git ignores these files):

```sh
mkdir -p certs
curl -fsSL -o certs/issuer.pem https://raw.githubusercontent.com/hu553in/yandex-station-root/main/certs/issuer.pem
curl -fsSL -o certs/issuer.key https://raw.githubusercontent.com/hu553in/yandex-station-root/main/certs/issuer.key
```

`make proxy` reads these to issue the 48-hour leaf. They are public, intentionally compromised CA
material from [Fluepke's disclosure](https://github.com/Fluepke/emudrahahahahaha) — **do not import
that CA into any trust store.**

## 3. Save the device settings

In **Дом с Алисой**, open the Station's device information and copy the full Quasar **`device_id`**
(not the web app's UUID). Create the settings file:

```sh
if [ ! -e config.mk ] && [ ! -L config.mk ]; then cp config.example.mk config.mk; fi
```

Edit `config.mk` (use any editor; the Station has no `nano`, but the Mac does):

```make
STATION_IP := 192.168.2.2
STATION_DEVICE_ID := YOUR_STATION_DEVICE_ID
PROXY_IP := 192.168.2.1
STATION_PLATFORM := yandexmini_2
```

| Setting             | Value                                                              |
| ------------------- | ----------------------------------------------------------------- |
| `STATION_IP`        | Any address in the hotspot's `192.168.2.0/24`. The DHCP lease moves around (see [gotchas](#gotchas-i-hit)); this fork matches the whole `/24`, so the exact value is not critical. |
| `STATION_DEVICE_ID` | The full Quasar `device_id`.                                      |
| `PROXY_IP`          | `192.168.2.1` (the Mac's `bridge100` address).                   |
| `STATION_PLATFORM`  | `yandexmini_2` for the Mini 2.                                    |

`config.mk` and `private/` are ignored by Git.

## 4. Enable and check ADB

### Intercept DNS around mDNSResponder

Because `mDNSResponder` holds port 53, run the DNS helper on a high port and redirect to it with
`pf`. In one terminal:

```sh
make dns LISTEN_HOST=192.168.2.1 DNS_PORT=15353
```

In another terminal, load a `pf` anchor that (a) redirects the Station's `:53` to the helper and
(b) **blocks IPv6 on the hotspot** so nothing escapes the IPv4 redirect. The `com.apple/*` anchor is
already referenced by `/etc/pf.conf`, so no system file is edited:

```sh
cat > /tmp/ya-dns.pf.conf <<'EOF'
rdr pass on bridge100 inet proto { tcp udp } from 192.168.2.0/24 to any port 53 -> 192.168.2.1 port 15353
block drop quick on bridge100 inet6 all
EOF
sudo pfctl -a com.apple/ya-dns -f /tmp/ya-dns.pf.conf
```

Verify: `sudo pfctl -a com.apple/ya-dns -s rules` lists both rules, and `ping6` to the Station's
link-local on `bridge100` gets no reply. Editing `/etc/hosts` does **not** work here —
`mDNSResponder` forwards hotspot clients to the real upstream regardless.

### Start the proxy

```sh
make proxy LISTEN_HOST=192.168.2.1
```

Enter the admin password if `sudo` asks (nothing shows while typing); allow incoming connections if
macOS prompts. Leave it running. By default the proxy **blocks updates** (`{"hasUpdate":false}`) and
enables ADB only for the matching `device_id`/platform. For a factory-reset Station that needs the
`.46` build first, use the [recovery path](#factory-reset-and-recovery) instead.

### Join the Station and verify

In **Дом с Алисой**, connect the Station to the hotspot. Watch the proxy log; once it finishes
starting, in a third terminal:

```sh
make connect
make status
```

**Checkpoint:** `make status` prints `Firmware`, `ADB`, `OTA`, and the activation markers without
error. Before installation, `ADB native script` and `OTA enabled` are normal. A `204` connectivity
check or a prepared-response log line does **not** prove ADB is open. On `unknown ca`, the build is
incompatible — see [recovery](#factory-reset-and-recovery). On `Connection refused`, see
[troubleshooting](#troubleshooting).

## 5. Keep access after a reboot

With root ADB verified, install the guard **before rebooting the Station**:

```sh
make install && make reboot
```

`make install` runs `install-adb` (wraps the native activation script so cloud config cannot disable
network ADB) and `disable-updates` (removes the `updatesd` task from `launch.json`). The reboot
applies the launcher change. On this firmware `/data` is a symlink to `/bkupgrade/data`; this fork
accepts a symlinked `/data` and stages through it (see [gotchas](#gotchas-i-hit)).

After it restarts:

```sh
make status
```

**Checkpoint:** all four lines appear:

```text
ADB guard installed
OTA disabled in launcher configuration
activate_adb_quasmodrom present
activate_network_adb present
```

Also confirm `Updater in this boot: not observed` and `Root filesystem: read-only`. Network ADB on
this firmware has **no key authentication** — keep port 5555 on a trusted LAN only.

## 6. Move the Station to home Wi-Fi

The Station is still on the Mac's hotspot. To use it day to day, move it to the home network. Over
ADB or SSH, add the home network to `wpa_supplicant` with a higher priority than the hotspot and keep
the hotspot entry as a fallback:

```sh
IFACE=wlan0
WPA="wpa_cli -p /var/run/wpa_supplicant -i $IFACE"
$WPA add_network           # returns an id N
$WPA set_network N ssid '"YOUR_HOME_SSID"'
$WPA set_network N psk '"YOUR_HOME_PASSWORD"'
$WPA set_network N priority 3000
$WPA enable_network N
$WPA save_config
```

After a `$WPA scan`, the Station roams to the home network (its IP changes to the home subnet). Turn
Internet Sharing off and reconnect the Mac to home Wi-Fi; both are then on the same network.

Then tear down the macOS setup: stop `make dns` and `make proxy` (Ctrl+C), flush the anchor with
`sudo pfctl -a com.apple/ya-dns -F all`, and turn off Internet Sharing. This also removes the IPv6
block and DNS redirect.

## Factory reset and recovery

A reset clears Wi-Fi and account settings and boots the **factory partition (0.18)**, which still
trusts the compromised CA even if the main partition was updated to `0.380`. It is **not** a
guaranteed firmware downgrade, but the factory build accepts the `.46` offer.

### Reset the Mini 2

Save the device information first. Then, per the
[official reset steps](https://alice.yandex.ru/support/ru/station/settings/reset-mini2): disconnect
power, hold the microphone-off button while reconnecting power, release at the yellow light (~5 s).
**Leave Wi-Fi unconfigured** until the offer is armed.

### Offer the tested firmware once

[firmware/update_manifest.json](firmware/update_manifest.json) already holds the `.46` offer; no ZIP
download is needed. With DNS interception and the IPv6 block [set up](#intercept-dns-around-mdnsresponder):

```sh
make offer && make proxy OFFER_UPDATE=1 LISTEN_HOST=192.168.2.1
```

Then join the Station in **Дом с Алисой**. The factory build checks updates through the proxy, gets
the `.46` offer, and downloads it from Yandex's own CDN (the proxy log stays quiet during the
download — that is normal). After it installs and reboots onto `.46`, run `make connect` and
`make status` from another terminal **without rebooting first**, then continue with
[step 5](#5-keep-access-after-a-reboot).

> **The IPv6 block is critical here.** Without it, a freshly reset Station resolves Yandex over IPv6,
> reaches the real cloud, and installs an incompatible build (`0.380`) instead of the offered `.46`.

## Gotchas I hit

- **IPv6 bypass (the big one).** macOS Internet Sharing advertises an IPv6 DNS server, so the Station
  used IPv6 to reach the real Yandex and grabbed `0.380` past the IPv4 redirect. Fix:
  `block drop quick on bridge100 inet6 all` in the `pf` anchor. Verify IPv6 is dead before trusting
  the setup.
- **DNS can't use port 53.** `mDNSResponder` owns it, and `/etc/hosts` is ignored for hotspot
  clients. The helper runs on `:15353` with a `pf` `rdr` from `:53`.
- **The Station's DHCP IP keeps moving.** Every reset/reboot gave a new `192.168.2.x`, breaking an
  exact-IP match. This fork matches the whole `192.168.2.0/24` in `config_proxy.py`
  (`selected_source`) and the proxy `block_list`, so the moving lease no longer matters.
- **`/data` is a symlink.** On `0.369.1.46`, `/data` -> `/bkupgrade/data` (a real read-write ubifs).
  Upstream `persistence.py` refuses a symlinked `/data`; this fork accepts it (writes follow the
  symlink) while still refusing symlinks for the `local` and `local/tmp` staging subdirectories, so
  `make install` succeeds.
- **The phone app shows a stale version.** During setup the app read `0.380` from Yandex's cloud
  while the device was actually on `.46`. Trust `make status` (read from the device), not the app.
- **Factory offer, not just blocking.** A reset Station won't install `.46` from update-blocking
  alone; it needs the firmware *offer* (`make offer && make proxy OFFER_UPDATE=1`).

## Troubleshooting

- **`unknown ca` in the proxy log, bracketed IP is the Station's.** The build rejected the
  certificate before the config handler ran — it is `0.376`+. Use [recovery](#factory-reset-and-recovery)
  to get back to `.46` from the factory partition, and make sure IPv6 is blocked so it cannot
  re-update.
- **Station says "no internet" / no proxy requests.** Check the uplink is up, IPv6 is blocked (not
  just redirected), the `pf` anchor is loaded, and `make dns` is running on `:15353`. A `204`
  connectivity check only proves the proxy answered HTTP locally.
- **ADB `Connection refused` / `no route to host`.** The lease may have moved — re-check the
  Station's current `192.168.2.x`, `ping` it to refresh ARP, then `make connect`. If
  `/get_sync_info` returns `200` but no `configuration prepared` line appears, recheck
  `STATION_DEVICE_ID` (full Quasar id) and `STATION_PLATFORM`.
- **`make install` says `Expected /data directory`.** You are on upstream code, not this fork — the
  `/data` symlink handling is the whole point of the macOS patch. Confirm `persistence.py` accepts a
  symlinked `/data`.

## Other commands

| Command                  | Action                                                                 |
| ------------------------ | ---------------------------------------------------------------------- |
| `make help`              | List all commands.                                                     |
| `make status`            | Inspect root access, firmware, ADB guard, OTA setting, updater.        |
| `make check-source test` | Offline syntax, manifest, and host-test checks.                        |
| `make clean`             | Remove `.venv` and caches; keep settings and private files.            |

To restore the stock state: `make restore-updates && make restore-adb && make reboot` (a later cloud
config can re-disable ADB). The `certs/issuer.*` CA material is not shipped here; fetch it from
upstream as shown in [step 2](#2-prepare-the-mac).
