# thundersquared Zima Store

Security-first ZimaOS app store for trusted-LAN deployments. Longer guides,
including the media automation setup, live in the
[wiki](https://github.com/thundersquared/zima-store/wiki).

## Install

Add both store URLs to ZimaOS:

- v2 (browse and install): `https://zima-store.oss.sqrd-cdn.com/store.json`
- v1 (update detection): `https://github.com/thundersquared/zima-store/archive/refs/heads/main.zip`

Add the v2 URL as a custom store in the ZimaOS UI. The v1 URL is needed too:
the ZimaOS update check resolves installed apps only against v1 `.zip` stores,
by compose project name, so apps from the v2 store alone are never offered
updates. The ZimaOS 1.7 UI rejects `.zip` URLs ("Unsupported import method"),
so register it through the API on the device:

```sh
curl -s -X POST "http://localhost/v2/app_management/appstore?url=https://github.com/thundersquared/zima-store/archive/refs/heads/main.zip"
```

The v1 store is the repository's `main` branch archive, so it serves source
definitions as merged. Manual Docker Compose import remains possible from each
source definition under `Apps/`.

## Included Apps

| App | Ports | Notes |
| --- | --- | --- |
| Cloudflared | none | Token-managed tunnel |
| MySpeed | 5216 | Speed-test monitoring with history; [wiki](https://github.com/thundersquared/zima-store/wiki/MySpeed) |
| Jellyfin | 8097, 8921, UDP 7359/1900 | Media server with read-only media |
| Mosquitto | 1883 | Authenticated MQTT with first-run credentials |
| Tailscale | none | Kernel-mode client with interactive login |
| Home Assistant | 8123 (host mode) | Discovery and Bluetooth; [wiki](https://github.com/thundersquared/zima-store/wiki/Home-Assistant) |
| ESPHome | 6052 | Device Builder with OTA updates; [wiki](https://github.com/thundersquared/zima-store/wiki/ESPHome) |
| Hermes Agent | 9119 (loopback) | Gateway plus dashboard |
| TVHeadend | 9981, 9982 | TV backend with GPU and DVB passthrough |
| Zigbee2MQTT | 9442 | Zigbee gateway, adapter opt-in |
| Proxmox Backup Server | 8007 | Backup server with persistent datastore |
| Scrutiny | 8080 | S.M.A.R.T. dashboard; [wiki](https://github.com/thundersquared/zima-store/wiki/Scrutiny) |
| scanservjs | 8088 | Scanner web UI with OCR; [wiki](https://github.com/thundersquared/zima-store/wiki/Scanservjs) |
| Papra | 1221 | Rootless document archive; [wiki](https://github.com/thundersquared/zima-store/wiki/Papra) |
| CUPS | 631 | Print server with Pantum driver, amd64 only; [wiki](https://github.com/thundersquared/zima-store/wiki/CUPS) |
| qBittorrent VPN | 8090, proxy 8888 | qBittorrent inside a Gluetun VPN client |
| Prowlarr | 9696 | Indexer manager for Sonarr and Radarr |
| Sonarr | 8989 | TV series manager |
| Radarr | 7878 | Movie manager |
| Bazarr | 6767 | Subtitle manager |
| Seerr | 5055 | Rootless request portal |
| HolyArrs | 6262 | All-in-one replacement for the six apps above plus Lidarr |
| FlareSolverr | 8191 | Rootless Cloudflare bot-check solver |
| authentik Proxy Outpost | 9000, 9443 | authentik sign-in in front of apps; [wiki](https://github.com/thundersquared/zima-store/wiki/authentik-Outposts) |
| authentik LDAP Outpost | 389, 636 | LDAP from authentik users and groups |
| authentik RAC Outpost | none | RDP, SSH, and VNC in the browser |

Every app image uses a pinned manifest-list digest and, where upstream
publishes one, an explicit version tag. Both `amd64` and `arm64` are required,
except for CUPS, which is amd64 only because Pantum ships its driver for
x86_64 only.

Apps that run as a configurable user read `${PUID:-1000}` and `${PGID:-1000}`.
ZimaOS fills `PUID` and `PGID` on some installs and leaves them empty on
others. An empty value made LinuxServer images fall back to their built-in
user 911, which cannot write folders owned by 1000, and turned `user:` into
root. The default keeps every app on 1000:1000 unless ZimaOS or the app
settings provide another ID. Apps installed before this default keep their
stored definition until they are updated or reinstalled; until then, set
`PUID` and `PGID` to `1000` in their settings.

## Security Boundary

Definitions assume a trusted LAN. Do not expose app ports directly to the
Internet. Put externally reachable services behind an authenticated reverse
proxy, VPN, or tunnel. Never commit tunnel tokens, API keys, MQTT passwords,
Tailscale state, or Hermes data.

Hardware access remains opt-in except for the documented Home Assistant
Bluetooth D-Bus path, TVHeadend GPU/DVB devices, Scrutiny disk devices, and
the scanservjs USB bus. Host networking is used only for documented discovery
or VPN exceptions. WAN exposure remains an opt-in edit documented in the app
metadata. Each app's install tips list what to set before installing; the
wiki pages linked above explain the larger exceptions.

Hermes dashboard access is deliberately bound to host loopback. Use an SSH
tunnel or an authenticated Tailscale/Cloudflare path. The dashboard stores API
keys and must not be exposed to a LAN without an authentication layer.

TVHeadend starts in bridge mode without DVB devices, GPU devices, host
networking, or privileged mode. IPTV, SAT>IP, HDHomeRun, DVB adapters, and
multicast discovery require deliberate host-network/device changes.

Jellyfin publishes UDP 7359 client discovery and UDP 1900 SSDP/DLNA discovery
for trusted-LAN use. Keep both ports off untrusted networks; UDP 1900 also
requires no competing host SSDP service. Port 8921 is published for HTTPS but
remains inactive until certificates and Jellyfin HTTPS settings are configured.

Several apps have no authentication of their own or start without one: MySpeed,
Scrutiny, scanservjs, FlareSolverr, and HolyArrs until its owner is created.
Keep their ports on a trusted LAN.

## Media Automation

qBittorrent VPN, Prowlarr, Sonarr, Radarr, Bazarr, Seerr, HolyArrs, and
FlareSolverr form one pipeline that ends in Jellyfin. Torrents always go
through the VPN, and indexer searches do once their proxy is set. Pick
separate apps or HolyArrs per library, not both. The wiki covers it in three
pages:

- [Media Automation][media]: how the pieces fit, the shared `/DATA/Media`
  layout, the VPN kill switch, and what each app can reach
- [Media Setup][media-setup]: step-by-step setup for both options
- [Media Troubleshooting][media-troubleshooting]: common failures

[media]: https://github.com/thundersquared/zima-store/wiki/Media-Automation
[media-setup]: https://github.com/thundersquared/zima-store/wiki/Media-Setup
[media-troubleshooting]: https://github.com/thundersquared/zima-store/wiki/Media-Troubleshooting

## Build

Configure repository secret `PAGES_DOMAIN` with value
`zima-store.oss.sqrd-cdn.com`. The publish workflow uses it for generated URLs
and the Pages `CNAME` output.

GitHub Actions runs the official pinned ZimaOS v2 builder. The generated
`dist/` directory is ignored locally and published as the Pages artifact.
Manual Compose import uses the files under `Apps/` directly.

## Updates

Renovate maintains Docker tags and digests plus GitHub Action pins. Routine
updates wait one day. Security updates can bypass that delay. Minor, patch,
and digest updates of the actions listed in `renovate.json5` automerge once
their checks pass. Major action updates, app images, and anything not listed
still need a manual merge.

Renovate does not touch `x-casaos.version`. The ZimaOS client decides whether
an app has an update from the store manifest, and the store build drops any
`x-casaos.version` that is not valid semver from `index.json`, which leaves the
app with no detectable update path. `scripts/reconcile_versions.py` owns that
field instead, and it only ever runs against `main`. Publish runs it before
building; if `main` is not reconciled, publish fails without deploying and
dispatches the Reconcile versions workflow, which commits the reconciled values
straight to `main`; that push starts a fresh publish run. Pull requests never get
reconciled or written to by CI. The deploy gate matters because the v1 store
serves `main` as-is:

- `version` mirrors the main image tag, cleaned by the optional `version_prefix`
  and `version_suffix` keys in the same `x-casaos` block, so
  `ghcr.io/tailscale/tailscale:v1.102.5` publishes as `1.102.5` and
  `eclipse-mosquitto:2.1.2-alpine` publishes as `2.1.2`. Both keys are consumed
  by the reconcile script, not by the store build. A prefix or suffix that no
  longer matches the tag is ignored and reported by `check`
- LinuxServer `tvheadend` publishes no version tag, so it carries a counter
  version that the same rule increments on every digest change
- `release_notes` and `update_at` are regenerated from the image reference that
  actually shipped, which removes the stale release notes that image-only
  updates used to leave behind. Release notes always quote the unmodified tag,
  and `update_at` uses the `YYYY-MM-DD` form the store metadata contract
  recommends. Both are only rewritten when the app itself changed, so
  `update_at` stays an honest "last app update" date

No hand edits are needed. A hand-edited version is normalized back to the image
tag on `main` after merge, so treat `version` as derived state: change the image
reference instead. Run `uv run scripts/reconcile_versions.py reconcile` locally
if you want the metadata to match an edit before it ships. Apps are edited as
round-trip YAML documents, so comments, quoting, and prose formatting are
preserved. The script pins its own dependency, so `uv run` is the only entry
point needed. `check` runs in CI, and `check-index` asserts the built
`index.json` exposes a semver version for every app.

The `main` ruleset requires pull requests and does not let GitHub Actions
bypass it, so Reconcile versions pushes with a deploy key instead:

1. `ssh-keygen -t ed25519 -N '' -C zima-store-reconcile -f reconcile_key`
2. Settings → Deploy keys: add `reconcile_key.pub` with write access.
3. Settings → Secrets and variables → Actions: add the private key as
   `RECONCILE_DEPLOY_KEY`, then delete both local files.
4. Settings → Rules → Main branch protection: add Deploy keys to the bypass
   list.

One limitation comes from the client, not the store: an upstream rebuild that
reuses an existing tag and only changes the digest updates the `content_hash`
but not `version`, so ZimaOS may not offer it as an update. A new upstream tag
is always visible.

## License

Repository code and store definitions are Apache-2.0. Upstream applications,
images, trademarks, and icons retain their respective licenses.
