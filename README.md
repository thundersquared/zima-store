# thundersquared Zima Store

Security-first ZimaOS app store for trusted-LAN deployments.

Store URLs:

- v2 (browse and install): `https://zima-store.oss.sqrd-cdn.com/store.json`
- v1 (update detection): `https://github.com/thundersquared/zima-store/archive/refs/heads/main.zip`

Configure repository secret `PAGES_DOMAIN` with value
`zima-store.oss.sqrd-cdn.com`. Publish workflow uses it for generated URLs and
Pages `CNAME` output.

Add the v2 URL as a custom store in ZimaOS. Also register the v1 URL: the
ZimaOS update check resolves installed apps only against v1 `.zip` stores, by
compose project name, so apps from the v2 store alone are never offered
updates. The ZimaOS 1.7 UI rejects `.zip` URLs ("Unsupported import method"),
so register it through the API on the device:

```sh
curl -s -X POST "http://localhost/v2/app_management/appstore?url=https://github.com/thundersquared/zima-store/archive/refs/heads/main.zip"
```

The v1 store is the repository's `main` branch archive, so it serves source
definitions as merged. Manual Docker Compose import remains possible from each
source definition.

## Included Apps

- Cloudflared: token-managed tunnel, no published port.
- MySpeed: bridge-mode speed-test monitoring on TCP 5216 with scheduled tests and persistent history.
- Jellyfin: LinuxServer bridge-mode media server on HTTP 8097, optional HTTPS
  8921, UDP discovery 7359/1900, read-only media, and configurable PUID/PGID
  ownership.
- Mosquitto: authenticated MQTT on TCP 1883 with first-run credential setup.
- Tailscale: kernel-mode client with persistent state and interactive login.
- Home Assistant: LinuxServer host-mode UI on TCP 8123 with zeroconf/mDNS/UPnP and Bluetooth discovery.
- ESPHome: bridge-mode Device Builder dashboard on TCP 6052 with required
  login and over-the-air updates to devices with fixed addresses.
- Hermes Agent: gateway plus loopback-only dashboard on TCP 9119.
- TVHeadend: bridge-mode UI and HTSP on TCP 9981 and 9982 with GPU and DVB tuner passthrough.
- Zigbee2MQTT: bridge-mode Zigbee gateway on TCP 9442 with adapter hardware opt-in.
- Proxmox Backup Server: dockurr bridge-mode HTTPS UI on TCP 8007 with persistent config and datastore.
- Scrutiny: omnibus bridge-mode S.M.A.R.T. dashboard on TCP 8080 with bundled
  collector and InfluxDB, and per-disk passthrough.
- scanservjs: bridge-mode SANE scanner web UI on TCP 8088 with OCR and USB
  scanner passthrough, writing scans to `/DATA/Media/Scans`.
- Papra: rootless bridge-mode document archive on TCP 1221 with its database in
  `/DATA/AppData/papra`, documents in `/DATA/Media/Documents`, and an ingestion
  folder on `/DATA/Media/Scans`.
- CUPS: bridge-mode print server on TCP 631 with the Pantum Linux driver,
  amd64 only.
- qBittorrent VPN: LinuxServer qBittorrent inside a Gluetun VPN client
  (any provider Gluetun supports), web UI on TCP 8090 and a VPN HTTP proxy
  on TCP 8888.
- Prowlarr: bridge-mode indexer manager on TCP 9696 that syncs indexers to
  Sonarr and Radarr.
- Sonarr: bridge-mode TV series manager on TCP 8989, importing into
  `/DATA/Media/TV`.
- Radarr: bridge-mode movie manager on TCP 7878, importing into
  `/DATA/Media/Movies`.
- Bazarr: bridge-mode subtitle manager on TCP 6767 for the Sonarr and Radarr
  libraries.
- Seerr: rootless bridge-mode request portal on TCP 5055 backed by Jellyfin,
  Sonarr, and Radarr.
- HolyArrs: bridge-mode all-in-one on TCP 6262 that replaces Sonarr,
  Radarr, Lidarr, Prowlarr, Bazarr, and Seerr, with the tracker seeder check
  off so torrent activity stays inside the VPN.
- FlareSolverr: rootless bridge-mode Cloudflare bot-check solver on TCP 8191
  for Prowlarr and HolyArrs, browsing through the qBittorrent VPN proxy.
- authentik Proxy Outpost: rootless, read-only bridge-mode outpost on TCP 9000
  and 9443 that puts authentik sign-in in front of apps or answers
  forward-auth checks.
- authentik LDAP Outpost: rootless, read-only bridge-mode outpost serving LDAP
  on TCP 389 and LDAPS on TCP 636 from authentik users and groups.
- authentik RAC Outpost: rootless, read-only bridge-mode outpost with no
  published port that opens RDP, SSH, and VNC sessions in the browser.

Every app image uses a pinned manifest-list digest and, where upstream
publishes one, an explicit version tag. Both
`amd64` and `arm64` are required, except for CUPS, which is amd64 only because
Pantum ships its driver for x86_64 only. Hardware access remains opt-in except for
the documented Home Assistant Bluetooth D-Bus path, TVHeadend GPU/DVB
devices, Scrutiny disk devices, and the scanservjs USB bus. Host networking is used only for
documented discovery or VPN exceptions. WAN exposure remains an
opt-in edit documented in the app metadata.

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

Hermes dashboard access is deliberately bound to host loopback. Use an SSH
tunnel or an authenticated Tailscale/Cloudflare path. The dashboard stores API
keys and must not be exposed to a LAN without an authentication layer.

TVHeadend starts in bridge mode without DVB devices, GPU devices, host
networking, or privileged mode. IPTV, SAT>IP, HDHomeRun, DVB adapters, and
multicast discovery require deliberate host-network/device changes.

MySpeed starts without password protection. Keep its HTTP port on a trusted LAN
while completing initial configuration and setting supported password protection;
put any externally reachable deployment behind an authenticated reverse proxy,
VPN, or tunnel. First startup downloads Ookla and LibreSpeed clients over
outbound HTTPS, so DNS, GitHub, or speed-test download failures can prevent
initialization. Scheduled tests consume WAN bandwidth; choose cron frequency
deliberately. Persistent MySpeed data includes speed history, password state,
node configuration, and integration or webhook credentials; treat volume
backups and migrations as sensitive.

MySpeed drops all Linux capabilities except `NET_ADMIN` and `NET_RAW`, which
Ookla requires for interface-bound speed tests. These permit network
administration and raw packet operations; keep MySpeed trusted-LAN-only and do
not add broader capabilities.

Home Assistant uses LinuxServer host networking for zeroconf/mDNS/UPnP and
Bluetooth discovery. Read-only `/run/dbus`, `NET_ADMIN`, and `NET_RAW` enable
Bluetooth when host BlueZ is configured; override the source path with
`HOME_ASSISTANT_DBUS_PATH` when needed. Host mode exposes port 8123 and any
configured Home Assistant listeners directly on the host, so keep it
trusted-LAN-only. Set `HOME_ASSISTANT_PUID` and `HOME_ASSISTANT_PGID` to the
IDs owning the config directory. USB, serial, and other device mappings remain
disabled by default.

ESPHome runs in bridge mode on TCP 6052; keep it trusted-LAN-only. Bridge mode
blocks mDNS, so the dashboard cannot resolve `.local` device names or discover
new devices to adopt. Set `wifi: use_address:` (or `manual_ip:`) on every
device so status checks and over-the-air updates reach it by IP; switching to
host networking restores mDNS but exposes every dashboard listener directly on
the host. `ESPHOME_USERNAME` defaults to `admin` and `ESPHOME_PASSWORD` is
empty, which the dashboard rejects as a half-set pair, so it refuses to start
until a password is set. Clearing both turns login off; do not. The container
runs as root with every capability dropped except `DAC_OVERRIDE`; the ICMP
status sweep uses unprivileged ping sockets, which Docker enables in
bridge-mode containers, so it needs no `NET_RAW`. `/DATA/AppData/esphome` holds
`secrets.yaml` with Wi-Fi passwords and device API and OTA keys, plus the
PlatformIO toolchains downloaded on first build; treat backups as sensitive.
No USB or serial device is mapped, so flash new boards from another machine
or `https://web.esphome.io` and update them over the air afterwards.

Jellyfin publishes UDP 7359 client discovery and UDP 1900 SSDP/DLNA discovery
for trusted-LAN use. Keep both ports off untrusted networks; UDP 1900 also
requires no competing host SSDP service. Port 8921 is published for HTTPS but
remains inactive until certificates and Jellyfin HTTPS settings are configured.

Scrutiny uses the omnibus image so the web dashboard, the S.M.A.R.T. collector,
and InfluxDB run in one container. The dashboard has no authentication, so keep
TCP 8080 on a trusted LAN. InfluxDB port 8086 is not published. Only `/dev/sda`
is passed through by default, with `SYS_RAWIO` for S.M.A.R.T. access and a
read-only `/run/udev`; edit the device list to match the host's disks before
installing, since a missing device prevents the container from starting. NVMe
drives need the controller device (`/dev/nvme0`) plus `SYS_ADMIN`, which grants
broad host administration rights and stays opt-in. The collector runs once at
startup and then on `COLLECTOR_CRON_SCHEDULE` (daily at midnight by default).
The InfluxDB volume stores an admin token; treat backups as sensitive.

scanservjs has no authentication, so keep TCP 8088 on a trusted LAN. It keeps
no state besides the scans in `/DATA/Media/Scans`, which it writes as root with
only `DAC_OVERRIDE` retained so it can write into a directory owned by another
user. The whole host USB bus (`/dev/bus/usb`) is passed through for USB
scanners such as the CanoScan LiDE series. That grants raw access to every USB
device on the host, so it is a documented hardware exception; narrow it to the
scanner's `/dev/bus/usb/BUS/DEVICE` node if its address is stable. Device nodes
created after the container starts are not visible until it restarts, so plug
the scanner in first. Network scanners are not configured. OCR bundles Tesseract
data for ces, chi_sim, deu, eng, fra, ita, nld, pol, por, rus, spa, and tur;
`OCR_LANG` takes Tesseract codes such as `deu+eng`, and any other language (for
example `ron`) needs its `.traineddata` file bind-mounted into
`/usr/share/tesseract-ocr/5/tessdata` first, or OCR scans fail.

Papra uses the rootless image and runs as `PUID:PGID` with every capability
dropped, so `/DATA/AppData/papra` (with a `db` subdirectory) and
`/DATA/Media/Documents` must exist and be owned by those IDs before install.
It refuses to start until `AUTH_SECRET` is set to a non-default value of at
least 32 characters, and `APP_BASE_URL` must match the address used in the
browser. Registration stays open until `AUTH_IS_REGISTRATION_ENABLED` is set
to `false`; create the first account, then close it. Outgoing email stays in
dry-run mode, so invitations and password resets are not delivered.

Papra OCRs uploads with tesseract.js in the `DOCUMENTS_OCR_LANGUAGES` languages
(comma separated, `eng` by default). The image has no Tesseract data, and
tesseract.js only caches language files in Papra's working directory `/app`,
which is read-only for the app user and holds the web client, so it cannot be
mounted over. Each language is therefore downloaded from `cdn.jsdelivr.net` on
every OCR run unless `/app/<lang>.traineddata` is bind-mounted. English is
mounted read-only from `/DATA/AppData/papra/tessdata/eng.traineddata`; add one
mount per extra language. Papra 26.7.0 exits when a language download fails
(tesseract.js raises it as an uncaught exception), so an unmounted language
without outbound HTTPS turns every OCR run into a container restart. A missing
mounted file still falls back to the download, but
Docker leaves an empty directory at the missing path, which has to be removed
before the file is downloaded there.

CUPS uses `ghcr.io/thundersquared/cups-pantum`, which bundles the Pantum
1.1.186 driver (P2500W and related models) on Ubuntu 26.04 LTS. That image
publishes only a moving `main` tag, so the store assigns a counter version. Remote
administration and printer sharing are enabled, so anyone on the LAN can print,
and the `admin` account can add, change, or delete printers. `ADMIN_PASSWORD`
must be set or the container refuses to start. CUPS asks remote clients to
switch to TLS before it accepts credentials, but it still accepts the admin
password over plain HTTP, so keep TCP 631 on a trusted LAN. Bridge mode blocks
Bonjour, so add printers by URI (for example `socket://PRINTER_IP:9100`) and
add the shared queue on clients as `ipp://ZIMAOS_IP:631/printers/QUEUE`. The
container keeps only the capabilities cupsd needs to bind port 631, switch to
the `lp` user for filters, and manage its spool and configuration files.

Papra's ingestion folder is enabled and mounted on `/DATA/Media/Scans`, the
scanservjs output. Papra only imports files inside a subfolder named after an
organization ID and deletes each file once imported, so top-level scans are
left alone. To import scans automatically, create
`/DATA/Media/Scans/<organization-id>` owned by `PUID:PGID` and point the
scanservjs scans volume at it. Papra deletes files there after import, so they
also disappear from the scanservjs file list.

The authentik outposts need an existing authentik server; the store does not
include one. Each reads its providers from that server with the token from
Applications, Outposts, View Deployment Info, keeps no state, and runs as the
image's unprivileged user with a read-only filesystem and every capability
dropped. The token lets anyone holding it act as the outpost, so treat it like
a password. Keep each outpost on the same authentik version as the server and
update them together. The proxy outpost's 9000 and 9443 match the authentik
server's own default ports; change the published ports when both run on one
host. Plain LDAP on 389 carries passwords unencrypted, so keep it on a trusted
LAN and prefer LDAPS on 636. The RAC outpost connects out to its endpoints, so
it reaches whatever the container network can reach.

## Media Automation

The media apps form one pipeline that ends in Jellyfin: requests come in,
releases are searched, qBittorrent VPN downloads them through the VPN, and
finished files are imported into the Jellyfin library. The request, search,
import, and subtitle steps come in two interchangeable forms:

- **Separate apps**: Seerr takes requests, Sonarr (TV) and Radarr (movies)
  search the indexers Prowlarr syncs to them and import downloads, and Bazarr
  fetches subtitles. Six tiles, logins, and update cycles, with the most
  control and the largest community.
- **HolyArrs**: one app on TCP 6262 does all of the above, plus music in
  place of Lidarr, with one login and built-in search sites. Leaner on memory
  and setup, but young and maintained by a smaller team.

Both use qBittorrent VPN and Jellyfin. Pick one form per library: Sonarr or
Radarr and HolyArrs managing the same folders would import, rename, and
upgrade the same files twice. Every app is a separate store entry with its own
tile, version, and update. They talk to each other through their published
ports at `host.docker.internal`, which every app except qBittorrent maps to
the ZimaOS host, so no LAN address is hard-coded. The app tips list the exact
host, port, and path for every connection.

All media apps share one layout, mounted at the same path inside every
container, so no remote path mappings are needed:

- `/DATA/Media/Downloads`: qBittorrent downloads, in one subfolder per
  category (`tv-sonarr` and `radarr`, or `holyarrs`).
- `/DATA/Media/TV`, `/DATA/Media/Movies`, and, with HolyArrs,
  `/DATA/Media/Music`: library folders; add these, not `/DATA/Media`, as
  Jellyfin libraries.

Sonarr, Radarr, and HolyArrs mount `/DATA/Media` as one bind mount so imports
are hardlinks: a finished torrent keeps seeding from Downloads while Jellyfin
reads the same data blocks from the library, without a copy. Hardlinks need
Downloads and the library folders on the same filesystem. Every app runs as
`PUID:PGID` (1000:1000 by default), and those directories plus each app's
`/DATA/AppData` directory must be owned by those IDs. Seerr starts directly as
that user with every capability dropped, so it cannot fix ownership itself.
HolyArrs starts as root with only `CHOWN`, `DAC_OVERRIDE`, `SETGID`, and
`SETUID`, gives its own `/config` to `PUID:PGID`, then switches to that user
for good and refuses to keep running as root. Sonarr, Radarr, Bazarr, and
HolyArrs can write anywhere in `/DATA/Media`, including the Documents and
Scans folders of other apps; qBittorrent sees only Downloads.

qBittorrent shares the network namespace of a Gluetun container
(`network_mode: service:gluetun`), so it has no interface besides the VPN
tunnel. Gluetun's firewall drops everything outside the tunnel, which makes it
a kill switch: when the VPN is down, torrents stop instead of falling back to
the ISP connection, and DNS goes over DNS-over-TLS through the tunnel.
qBittorrent starts only after Gluetun's health check passes. Gluetun keeps
`NET_ADMIN` and `/dev/net/tun` for the tunnel and firewall, `NET_RAW` for
its ICMP health check, and `CHOWN`, `DAC_OVERRIDE`, and `SETUID`, which its
OpenVPN mode needs to write its config and drop OpenVPN to a non-root user.
No provider is preset: `VPN_SERVICE_PROVIDER` is empty, so the VPN, and with
it qBittorrent, stays down until the user picks a provider and fills its
WireGuard or OpenVPN credentials. Credentials are stored in the app's
environment, so treat ZimaOS app settings and backups as sensitive. Gluetun
recreated on its own leaves qBittorrent without a network until the app
restarts. Without provider port forwarding, no inbound peer port is open.

Gluetun also runs an HTTP proxy on TCP 8888 that exits through the VPN, so
indexer searches can avoid ISP DNS and site blocks too. Prowlarr only uses it
for indexers tagged with its indexer proxy, and HolyArrs only for Sources whose
Proxy field points at it. The proxy has no password until `HTTPPROXY_USER` and
`HTTPPROXY_PASSWORD` are set; until then anyone on the LAN can use the VPN
through it. Metadata and artwork lookups of every app, and Jellyfin, connect
directly.

FlareSolverr is optional for both forms. Some indexers sit behind a Cloudflare
or DDoS-Guard bot check; Prowlarr and the HolyArrs FlareSolverr plugin hand
those pages to FlareSolverr, which opens them in a headless Chromium and
returns the cookies. Its browser uses the qBittorrent VPN proxy through
`PROXY_URL`, so sites see the same VPN address as the searches that follow,
and with the tunnel down its requests time out instead of leaving directly.
Prowlarr passes only its own global proxy setting to FlareSolverr, which is
usually empty, so FlareSolverr falls back to `PROXY_URL`. FlareSolverr has no
authentication: anyone who reaches TCP 8191 can make it open pages through the
VPN. At the default `info` level it also writes each request, including the
proxy username and password, to its container log. It keeps no state, runs as
its image's unprivileged user with every capability dropped, and holds browser
profiles in a 256 MB RAM-backed `/tmp`.

HolyArrs has two more direct connections. Its seeder check asks the public
trackers named in each torrent for seeder counts over UDP, sending the
torrent's info hash from the host's own address, which would reveal torrent
activity outside the VPN, so the store sets `HOLYARRS_TRACKER_CHECK=off`.
Title details come from the HolyArrs metadata server, `api.holyarrs.com`,
unless Settings, Metadata switches to your own TMDB key or off. The store also
sets `HOLYARRS_UPDATE_CHECK=off`, because updates come through the store.

Sonarr, Radarr, and Prowlarr require their own login on first open, and Bazarr
offers one; their API keys control downloads, so keep every port in this group
on a trusted LAN. qBittorrent prints a temporary password on each start until a
permanent one is set. Seerr signs users in with their Jellyfin accounts.
HolyArrs has no default account: whoever opens port 6262 first becomes the
owner, so finish its setup right after installing. It encrypts the passwords
and keys it stores with `/DATA/AppData/holyarrs/config/holyarrs.key`, which its
own backups leave out; keep a copy of that file elsewhere.

The qBittorrent VPN version follows the qBittorrent image. A Gluetun-only
update changes the app content but not its version, so ZimaOS may not offer it
until the next qBittorrent release, the same limitation as a digest-only
rebuild described under Updates. LinuxServer publishes stale qBittorrent
(`14.3.9`, `20.04.1`) and Sonarr (`5.14`) tags that sort above current
releases, so `renovate.json5` excludes them.

### Setting Up the Stack

Every setup starts with the same three steps: folders, Jellyfin, and
qBittorrent VPN. Then follow one of two options: Option A pieces together the
separate apps, and Option B uses HolyArrs alone. Wherever an app asks for
another app's address, use host `host.docker.internal`, the port below, and no
SSL. Each app's ZimaOS tile opens its web interface.

| App | Port | Used by | Provides |
| --- | --- | --- | --- |
| Jellyfin | 8097 | Both | Libraries, accounts, and an API key |
| qBittorrent VPN | 8090, proxy 8888 | Both | Downloads and VPN proxy |
| Sonarr | 8989 | Option A | TV; API key for Prowlarr, Bazarr, and Seerr |
| Radarr | 7878 | Option A | Movies; API key for Prowlarr, Bazarr, and Seerr |
| Prowlarr | 9696 | Option A | Indexers for Sonarr and Radarr |
| Bazarr | 6767 | Option A | Subtitles |
| Seerr | 5055 | Option A | Requests |
| HolyArrs | 6262 | Option B | The five apps above, plus music |
| FlareSolverr | 8191 | Both, optional | Bot checks for Prowlarr or HolyArrs |

#### Common Steps

1. **Prepare folders.** On the ZimaOS host, as root, create the media and
   config folders and give them to the default `PUID:PGID` (use your own IDs
   if you changed them). This covers both options; folders of apps you do not
   install stay empty:

   ```sh
   mkdir -p /DATA/Media/Downloads /DATA/Media/TV /DATA/Media/Movies \
     /DATA/Media/Music /DATA/AppData/gluetun
   for app in qbittorrent sonarr radarr prowlarr bazarr seerr holyarrs; do
     mkdir -p "/DATA/AppData/$app/config"
   done
   chown -R 1000:1000 /DATA/Media/Downloads /DATA/Media/TV /DATA/Media/Movies \
     /DATA/Media/Music /DATA/AppData/qbittorrent /DATA/AppData/sonarr \
     /DATA/AppData/radarr /DATA/AppData/prowlarr /DATA/AppData/bazarr \
     /DATA/AppData/seerr /DATA/AppData/holyarrs
   ```

   Keep Downloads and the library folders on the same disk, or imports become
   copies.

2. **Jellyfin.** Install it, finish its setup wizard, and add the libraries:
   Movies from `/DATA/Media/Movies`, Shows from `/DATA/Media/TV`, and, with
   Option B, Music from `/DATA/Media/Music`. Under Dashboard, API Keys, create
   a key for the apps that refresh Jellyfin after each import.

3. **qBittorrent VPN.** Before installing, set `VPN_SERVICE_PROVIDER` to your
   provider's Gluetun name and fill its WireGuard (`WIREGUARD_*`) or OpenVPN
   (`OPENVPN_*`) credentials as its
   [Gluetun wiki page](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers)
   describes. Set `HTTPPROXY_USER` and `HTTPPROXY_PASSWORD`. After installing:
   - The gluetun container log should end with `Public IP address is ...`
     showing a VPN address, not your own. If it keeps restarting the VPN, the
     provider or credentials are wrong, and qBittorrent stays stopped.
   - Read the temporary `admin` password from the qbittorrent container log
     and log in on port 8090.
   - Under Tools, Options, Web UI, set a permanent username and password.
   - Under Tools, Options, Downloads, set Default Torrent Management Mode to
     Automatic and Default Save Path to `/DATA/Media/Downloads`, so each
     category downloads into its own subfolder.
   - If your provider forwards a port, set it in `FIREWALL_VPN_INPUT_PORTS`
     and under Tools, Options, Connection, Listening Port.

#### Option A: Separate Apps

1. **Sonarr.** On first open, choose Forms authentication and create a login.
   Then, under Settings:
   - Media Management: add root folder `/DATA/Media/TV`. With Show Advanced
     on, keep Use Hardlinks instead of Copy enabled.
   - Download Clients: add qBittorrent with port 8090, the qBittorrent login,
     and category `tv-sonarr`.
   - Connect: add Emby / Jellyfin with port 8097, the Jellyfin API key, and
     Update Library on, so Jellyfin shows new episodes right after import.
   - General: copy the API key for the next steps.

2. **Radarr.** Repeat step 1 with root folder `/DATA/Media/Movies` and
   category `radarr`, then copy its API key.

3. **Prowlarr.** On first open, create a login. Then:
   - Settings, Indexers, Indexer Proxies: add Http with port 8888, the
     `HTTPPROXY_USER` and `HTTPPROXY_PASSWORD` from common step 3, and tag
     `vpn`. Test it before saving.
   - Settings, Apps: add Sonarr and Radarr. Prowlarr Server is
     `http://host.docker.internal:9696`; the servers are
     `http://host.docker.internal:8989` and
     `http://host.docker.internal:7878`, each with its API key.
   - Optional, for indexers behind a bot check: install FlareSolverr with
     `PROXY_USERNAME` and `PROXY_PASSWORD` set to the same proxy login. Add
     Settings, Indexers, Indexer Proxies, FlareSolverr with host
     `http://host.docker.internal:8191/` and tag `flaresolverr`.
   - Indexers, Add Indexer: add your indexers, each with tag `vpn` so searches
     go through the VPN, plus tag `flaresolverr` on those behind a bot check.
     Prowlarr uses both proxies together on such an indexer. Prowlarr syncs
     the indexers to Sonarr and Radarr, which then list them under Settings,
     Indexers.

4. **Bazarr.** Under Settings, General, turn on Forms authentication. Under
   Settings, Sonarr and Settings, Radarr, enable each with port 8989 or 7878
   and its API key. Under Settings, Languages, create a language profile and
   make it the default for series and movies, then add subtitle sources
   under Settings, Providers. Bazarr writes subtitles next to each video,
   where Jellyfin finds them.

5. **Seerr.** In the setup wizard, choose Jellyfin, enter port 8097, and sign
   in with your Jellyfin admin account, then sync and enable the Movies and
   Shows libraries. Afterwards, set the Jellyfin external URL under Settings,
   Jellyfin to the address you open Jellyfin on, for example
   `http://192.168.1.10:8097`, so Play links work. Under Services, add
   Radarr (port 7878, root folder `/DATA/Media/Movies`) and Sonarr (port 8989,
   root folder `/DATA/Media/TV`) with their API keys, pick a quality profile,
   and mark each as the default server. Import Jellyfin users under Users to
   let them request.

6. **Test it.** Request a movie in Seerr. It should show in Radarr under
   Activity, then in qBittorrent under the `radarr` category. When it
   finishes, Radarr imports it into `/DATA/Media/Movies`, Jellyfin adds it,
   and Seerr marks it Available.

#### Option B: HolyArrs

1. **Owner account.** Open port 6262 right after installing HolyArrs and
   create the owner; until then, anyone on the LAN who opens it first takes
   the app over. Copy `/DATA/AppData/holyarrs/config/holyarrs.key` somewhere
   safe; without it, a restored backup cannot read the stored passwords.

2. **Setup wizard.**
   - Coming from other apps: pick Start fresh, or Bring my apps to copy titles
     and settings from existing Sonarr, Radarr, Lidarr, or Overseerr installs.
     HolyArrs only reads them; stop those apps afterwards so the two do not
     manage the same files.
   - Where's your media: turn on what you collect and type
     `/DATA/Media/Movies`, `/DATA/Media/TV`, and `/DATA/Media/Music`.
   - Which app downloads: choose qBittorrent with address
     `http://host.docker.internal:8090` and the qBittorrent login (or a
     qBittorrent API key), then Test. Its category defaults to `holyarrs`.
   - Where should we search: skip for now, so every Source is added with the
     VPN proxy in the next step.

3. **Sources through the VPN.** Under Settings, Sources, add a built-in site,
   or a Prowlarr or Jackett feed if you run one. Under its advanced options,
   set Proxy to `http://USER:PASSWORD@host.docker.internal:8888` with the
   `HTTPPROXY_USER` and `HTTPPROXY_PASSWORD` from common step 3, and turn on
   Proxy may be on the local network. A Source without a proxy searches from
   your own connection.

4. **FlareSolverr (optional).** A Source behind a bot check shows Blocked.
   Install FlareSolverr with `PROXY_USERNAME` and `PROXY_PASSWORD` set to the
   same proxy login. In HolyArrs, open System, Plugins, install the
   FlareSolverr plugin, and approve it. In the plugin, add
   `host.docker.internal:8191` under Also allow your own server; under its
   Settings, set FlareSolverr address to `http://host.docker.internal:8191`.
   Then retype the key of each Source that has one, and press Try now on the
   blocked Source. HolyArrs keeps the cookie and calls the site directly
   until the next check.

5. **Jellyfin.** Under Settings, Media servers, add Jellyfin with address
   `http://host.docker.internal:8097` and the Jellyfin API key, then Test.
   Keep An import, A rename, and A delete on, so Jellyfin refreshes the
   affected folder right away. For an Open in Jellyfin button, set Address
   for browsers to the address you open Jellyfin on, for example
   `http://192.168.1.10:8097`. Turn on ID files for Jellyfin under Settings,
   Naming so Jellyfin matches each title by its IDs.

6. **Subtitles and family.** Under Settings, Subtitles, add your languages and
   at least one subtitle site. To let others request, open `/welcome`, say yes
   to family, and invite them; an invite can also create their Jellyfin
   account.

7. **Test it.** Request a movie in HolyArrs. It should appear in qBittorrent
   under the `holyarrs` category. When it finishes, HolyArrs imports it into
   `/DATA/Media/Movies`, Jellyfin adds it, and the request shows as available.

#### If Something Stops

- Sonarr, Radarr, or HolyArrs cannot reach qBittorrent: check that the gluetun
  container is healthy. If gluetun was recreated alone, restart the whole
  qBittorrent VPN app.
- Imports or downloads fail with "Permission denied": run
  `docker exec -u abc thundersquared-qbittorrent-qbittorrent-1 id` (or the
  same for Sonarr, Radarr, or Prowlarr). `uid=911` means the app got an empty
  `PUID`; set `PUID` and `PGID` to `1000` and restart it. Otherwise the folders
  from common step 1 are not owned by `PUID:PGID`.
- Imports are copies, and disk use doubles: Downloads and the library are on
  different disks, or hardlinks are off in Sonarr or Radarr.
- Searches fail only through the proxy: check the proxy login in Prowlarr or
  the HolyArrs Source, or remove the proxy from that indexer or Source to test
  it directly. In HolyArrs, an error that the proxy is on the local network
  means Proxy may be on the local network is off.
- Seerr keeps restarting right after install: its config folder is not owned
  by `PUID:PGID`, and Seerr cannot fix that itself.
- HolyArrs logs that it could not switch to `PUID:PGID`: its four
  capabilities were removed. Reinstall it from the store, or add back
  `CHOWN`, `DAC_OVERRIDE`, `SETGID`, and `SETUID`.
- An indexer or Source still fails its bot check with FlareSolverr: check the
  FlareSolverr log. A proxy error means the proxy login is wrong or
  qBittorrent VPN is down; a captcha means FlareSolverr cannot solve that
  site.

## Build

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
