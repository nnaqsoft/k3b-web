# K3b Web

![Build](https://img.shields.io/github/actions/workflow/status/spoisseroux/k3b-web/build.yml?logoColor=white&label=Build&logo=github)
![GitHub Release](https://img.shields.io/github/v/tag/spoisseroux/k3b-web?logoColor=white&color=teal&label=Release&logo=rocket)
![GitHub last commit](https://img.shields.io/github/last-commit/spoisseroux/k3b-web?logoColor=white&color=yellow&label=Last%20commit&logo=git)
![Docker Image Size](https://img.shields.io/docker/image-size/spoisseroux/k3b-web/latest?logoColor=white&color=orange&label=Image%20size&logo=docker)
![Docker Pulls](https://img.shields.io/docker/pulls/spoisseroux/k3b-web?logoColor=white&color=blue&label=Docker%20pulls&logo=docker)
![GitHub License](https://img.shields.io/github/license/spoisseroux/k3b-web?logoColor=white&color=red&label=License)

**Burn and rip CDs, DVDs and Blu-rays with K3b, right from your browser.**

K3b Web is a containerized, browser-accessible version of [K3b](https://apps.kde.org/k3b/),
the full KDE optical-disc burning suite. No client install: put it on a headless box (a NAS,
a home server, an LXC with the drive passed through), open a port, and drive your burner
from any browser on your network over [noVNC](https://novnc.com/).

<!-- Full URLs pinned to a commit so the images also render on the Docker Hub mirror -->
![K3b Web](https://raw.githubusercontent.com/spoisseroux/k3b-web/78274565b3f9d28a2957ef3851abfdba5a4a746c/images/docs/K3b.png)

## ⚠️ Disclaimer

This project is not affiliated with, endorsed by, or officially supported by the
[K3b](https://apps.kde.org/k3b/) or [KDE](https://kde.org/) projects.
K3b Web is an independent wrapper that packages the unmodified upstream Debian binaries
behind a browser-based desktop, in the style of [jlesage](https://github.com/jlesage)'s GUI
images. All trademarks and copyrights remain the property of their respective owners.

## ⚡ Features

- **Run in browser** - no install, works from any device on your network
- **Audio CDs done properly** - CD-Text, ISRC, pre-emphasis and exact or zero (gapless)
  inter-track gaps, written disc-at-once via `cdrdao`
- **Data discs** - CD, DVD (single and dual-layer) and Blu-ray, plus ISO images, disc
  copies, multisession and bootable discs
- **CD ripping** - CDDB track-name lookup with built-in FLAC, MP3 (LAME), Ogg Vorbis, Opus,
  WavPack and WAVE encoders
- **Rewritable media** - blank and format CD-RW / DVD-RW, and verify writes
- **Drive detection that just works** - udev, D-Bus and udisks2 run inside the container,
  and device group permissions are detected automatically
- **Every script renders** - Noto fonts (Latin, Cyrillic, Greek, Arabic, Hebrew, Indic, CJK,
  emoji) and a UTF-8 locale are baked in
- **Dark mode available** - dark web UI and dark Qt theme with one variable
- **Multi-arch** - `linux/amd64` and `linux/arm64`

Drop audio files into a new **Audio CD** project and K3b fills in the CD-Text title and
artist from their tags:

![Audio CD project](https://raw.githubusercontent.com/spoisseroux/k3b-web/78274565b3f9d28a2957ef3851abfdba5a4a746c/images/docs/AudioCD.png)

Every track's CD-Text, ISRC and message fields can be edited under **Properties**:

![CD-Text track properties](https://raw.githubusercontent.com/spoisseroux/k3b-web/78274565b3f9d28a2957ef3851abfdba5a4a746c/images/docs/CDText.png)

**Rip Audio CD** and an audio project's **Convert Tracks** share the same encoder list:

![Encoder Filetype list](https://raw.githubusercontent.com/spoisseroux/k3b-web/94fc03372dd62a9171c41e67358955e45b429d8d/images/docs/Encoders.png)

> 📌 **Note:** K3b copies and burns DVDs, but it does **not** transcode a video DVD into a
> file (that is a HandBrake or MakeMKV job). Reading encrypted commercial DVDs also needs
> `libdvdcss`, which is not in Debian and is not bundled here.

## ✨ Getting Started

Before you start, find your burner's two device nodes on the **host** (see
[Finding your devices](#-finding-your-devices)). The examples below use `/dev/sr0` and
`/dev/sg0`, but your SCSI-generic number is almost certainly different.

- ### Docker Run

```bash
docker run -d \
  --name k3b \
  -p 5800:5800 \
  --privileged \
  --device /dev/sr0:/dev/sr0 \
  --device /dev/sg0:/dev/sg0 \
  -v "$PWD/config:/config:rw" \
  -v "$PWD/media:/storage:rw" \
  spoisseroux/k3b-web:latest
```

> Then open `http://<host>:5800` in your browser.

- ### Docker Compose

A fully commented example is in [`docker-compose.example.yml`](docker-compose.example.yml).

```yaml
services:
  k3b:
    image: spoisseroux/k3b-web:latest
    container_name: k3b
    restart: unless-stopped
    privileged: true
    ports:
      - 5800:5800
    devices:
      - /dev/sr0:/dev/sr0
      - /dev/sg0:/dev/sg0
    volumes:
      - <config_dir>:/config:rw
      - <media_dir>:/storage:rw
```

> 📌 **Note:** Replace `<config_dir>` and `<media_dir>` with the appropriate host paths, and
> the two device lines with your own nodes.
>
> The web UI starts even with no device mapped, so you can look around first. K3b will
> report "No optical drive found" until a real drive is passed through.

## 💿 Finding your devices

Burning needs two host devices:

| Node                       | Example                    | Why                                                                                  |
| -------------------------- | -------------------------- | ------------------------------------------------------------------------------------ |
| Optical **block** device   | `/dev/sr0`                 | The drive itself.                                                                    |
| Matching **SCSI-generic**  | `/dev/sg0`, `/dev/sg4`, …  | Raw SCSI passthrough used for DAO, CD-Text and precise gaps. The number varies per host. |

On the host (not inside the container):

```bash
ls -l /dev/sr* /dev/cdrom    # block device(s)
cdrecord -scanbus            # clearest sg mapping (or: wodim --devices, ls -l /dev/sg*)
```

Map the `sgN` that belongs to *your* burner. Mapping the wrong one means the backend talks
to the wrong device.

## 🔐 Why `--privileged`?

K3b does not scan `/dev` itself. It finds drives through KDE Solid, which asks **udisks2**
over the system D-Bus, and udisks2 only recognises a drive once **udev** has tagged it. A
bare container has none of that, so the image starts `udev`, a system D-Bus and `udisksd`
at boot ([`50-optical-stack.sh`](rootfs/etc/cont-init.d/50-optical-stack.sh)). udevd needs
to write to `/sys`, hence the elevated privileges.

- **Simplest:** `--privileged` (the norm when passing an optical drive through).
- **Scoped down:** `--cap-add SYS_ADMIN` plus the mapped devices; some drives also need
  `--cap-add SYS_RAWIO` for raw SCSI writes.
- **Lower privilege:** bind-mount the host's udev database read-only with
  `-v /run/udev:/run/udev:ro`; the container still brings up D-Bus and udisksd and reads
  the host's udev data.

Without any of these the web UI still serves, but K3b will not detect the drive.

<details>
<summary><b>Device group permissions</b> (handled automatically)</summary>

The app runs as an unprivileged user. On the host the device node belongs to some group
(often `cdrom`, but the GID varies). At startup the hook
[`SUP_GROUP_IDS_INTERNAL`](rootfs/etc/cont-env.d/SUP_GROUP_IDS_INTERNAL) detects the GIDs
owning any mapped optical devices and adds them to the app user.

Only optical devices count: `/dev/srN`, and `/dev/sgN` nodes the kernel reports as CD/DVD
(SCSI type 5). Under `--privileged` the container also sees the host's disks, and their
groups (usually `disk`) are deliberately never added, so the browser desktop gets no raw
access to them. A device owned by group 0 is skipped too.

If autodetection ever fails, set it yourself:

```bash
ls -ln /dev/sr0              # 4th column is the owning GID, e.g. 24
docker run ... -e SUP_GROUP_IDS=24 ...
```

</details>

<details>
<summary><b>Setuid burn engines</b></summary>

`wodim` and `cdrdao` ship **setuid root** (mode `4711`). Both lock their burn buffer in RAM
so the write does not underrun; without it a burn fails with
`Cannot raise RLIMIT_MEMLOCK`. This is exactly what `k3bsetup` configures on a desktop
install (K3b's *Settings > Programs > Permissions*). `growisofs` is left unprivileged. If
you prefer not to use setuid, a high `memlock` ulimit is the alternative.

</details>

## ⚙️ Configuration

### Environment variables

Provided by the [`jlesage/baseimage-gui`](https://github.com/jlesage/docker-baseimage-gui)
base image (see its docs for the full list). The most useful here:

| Variable               | Description                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------- |
| `USER_ID` / `GROUP_ID` | UID/GID the app runs as (default `1000`). Match the owner of your source files.     |
| `DARK_MODE=1`          | Dark web UI and dark Qt theme for K3b.                                              |
| `WEB_FILE_MANAGER=1`   | Browser-based file manager, handy for inspecting `/storage`.                        |
| `SUP_GROUP_IDS`        | Manual fallback for optical-device group access.                                    |
| `TZ`, `LANG`           | Timezone and locale. The charset defaults to UTF-8.                                 |
| `SECURE_CONNECTION=1`  | Serve the UI over HTTPS.                                                            |
| `VNC_PASSWORD`         | Require a password to connect.                                                      |
| `WEB_AUTHENTICATION=1` | Add a web login. Recommended before exposing the port beyond localhost.             |

### Volumes

| Path       | Description                                                          |
| ---------- | -------------------------------------------------------------------- |
| `/config`  | Persistent app config and state.                                     |
| `/storage` | Your source files, and where rips and images are written.            |

## 🌙 Dark mode

Set `DARK_MODE=1` to switch both the noVNC web shell **and** the K3b Qt interface to a dark
theme:

```yaml
    environment:
      - DARK_MODE=1
```

The value is read at container start, so recreate the container to change it
(`docker compose up -d --force-recreate`). Your settings in `/config` are kept.

| Default (light)                                 | `DARK_MODE=1`                             |
| ----------------------------------------------- | ----------------------------------------- |
| ![Light mode](https://raw.githubusercontent.com/spoisseroux/k3b-web/78274565b3f9d28a2957ef3851abfdba5a4a746c/images/docs/LightMode.png) | ![Dark mode](https://raw.githubusercontent.com/spoisseroux/k3b-web/78274565b3f9d28a2957ef3851abfdba5a4a746c/images/docs/K3b.png) |

## 🛡️ Security

noVNC gives anyone who can reach the port a full desktop session in the container. **Do not
expose port 5800 directly to the internet.** Keep it on your LAN or behind a VPN / reverse
proxy, and enable `WEB_AUTHENTICATION=1`, `SECURE_CONNECTION=1` and `VNC_PASSWORD` if it
must be reachable more widely.

> 📌 **Note:** An optical drive allows only one process at a time. Mapping the same drive
> into several containers works, but a second burn or rip will fail with "device busy".

## ✅ Verifying a burn

After burning an audio CD, read the TOC back to confirm CD-Text and gaps landed:

```bash
cdrdao read-toc --device /dev/sr0 disc.toc
cat disc.toc    # look for CD_TEXT blocks and per-track START/PREGAP entries
```

No `PREGAP`/`START` offset between tracks means gapless playback.

> 📌 **Note:** Per the Red Book spec, CD-Text supports ASCII, ISO-8859-1 and MS-JIS. Most
> car and hi-fi players show ASCII/Latin-1 cleanly but handle Japanese inconsistently.

## 🏷️ Versioning & Tags

This project follows [Semantic Versioning](https://semver.org/). Pushing a `vX.Y.Z` git tag
builds and publishes the image to Docker Hub.

| Format                  | Example  | Description                                                  |
| ----------------------- | -------- | ------------------------------------------------------------ |
| `latest`                | -        | Always the newest release, may include breaking changes.     |
| `<major>`               | `1`      | Latest stable for a major version. No breaking changes.      |
| `<major>.<minor>`       | `1.2`    | Latest patch for a minor version. No new features.           |
| `<major>.<minor>.<patch>` | `1.2.0` | Fixed version, only changes if you update it.               |

## 🛠️ Contributing

Contributions are welcome!

1. **Clone the repository**:

   ```bash
   git clone https://github.com/spoisseroux/k3b-web.git
   cd k3b-web
   ```

2. **Build locally**:

   ```bash
   docker build -t k3b-web:local .
   ```

   Multi-arch (requires buildx):

   ```bash
   docker buildx build --platform linux/amd64,linux/arm64 -t k3b-web:local .
   ```

   The base image is pinned to a specific `-vX.Y.Z` in the Dockerfile; bump it deliberately.

3. **Follow [Conventional Commits](https://www.conventionalcommits.org/)** for commit messages
   (`feat:`, `fix:`, `docs:`, `chore:`, `ci:`, `refactor:`).

4. **Open a Pull Request** against `main`. CI ([`build.yml`](.github/workflows/build.yml))
   builds both architectures on every PR.

## 📦 Tech Stack

- [**jlesage/baseimage-gui**](https://github.com/jlesage/docker-baseimage-gui)
  Containerized browser GUI foundation (noVNC)

- [**K3b**](https://apps.kde.org/k3b/)
  KDE's CD / DVD / Blu-ray burning suite

- [**cdrdao**](https://cdrdao.sourceforge.net/)
  Disc-at-once audio mastering backend (CD-Text, gaps)

- [**wodim**](https://packages.debian.org/bookworm/wodim) and
  [**dvd+rw-tools**](https://packages.debian.org/bookworm/dvd+rw-tools)
  CD and DVD / Blu-ray burning engines

- [**udisks2**](https://github.com/storaged-project/udisks)
  Drive enumeration for KDE Solid

## 📄 License

This project wraps [K3b](https://invent.kde.org/multimedia/k3b), `cdrdao`, `wodim` and
`dvd+rw-tools`, which are licensed under the GPL and installed unmodified from the Debian
archive (so source is available from Debian's published sources).
K3b Web itself (Dockerfile, scripts, compose, docs, CI) is released under the
[MIT License](./LICENSE).

Full per-component attribution is in [`NOTICE`](./NOTICE).

## 🙌 Credits

K3b Web builds on the work of several open-source projects. Huge thanks to:

- [K3b](https://apps.kde.org/k3b/) - the burning suite itself
- [jlesage/docker-baseimage-gui](https://github.com/jlesage/docker-baseimage-gui) - the browser GUI base image
- [cdrdao](https://cdrdao.sourceforge.net/) - audio mastering backend
