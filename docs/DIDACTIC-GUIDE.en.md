# Didactic guide: building a Kali Linux WSL rootfs

This guide explains how this repository works and how to generate a Kali WSL image/rootfs step by step.

## 1. What does this project produce?

It produces a `*.wsl` file (actually a compressed tarball containing the filesystem). You can:

- import it into WSL (`wsl --import ...`), or
- on modern WSL versions, install it by double-clicking.

It also produces:
- `*.sha512sum` (checksum)
- `*.log` (full build log)

## 2. Main scripts

- `build.sh`: builds the rootfs directly on the host (Debian/Kali). **Requires root** for a real build.
- `build-in-container.sh`: runs `build.sh` inside Docker/Podman (recommended to keep the host clean).

## 3. Prepare the environment

### Option A: Debian/Kali host

```bash
sudo apt-get update
sudo apt-get install --no-install-recommends git ca-certificates debootstrap
```

For cross-building (e.g. ARM64 from AMD64):

```bash
sudo apt-get install --no-install-recommends qemu-user-static
```

If the host is not Kali, install `kali-archive-keyring` first.

### Option B: container

Install Docker or Podman and use `./build-in-container.sh`.

## 4. Recommended workflow (safe)

1. **Inspect the resolved config without building** (no root required):

```bash
./build.sh --dry-run --arch amd64 --branch kali-rolling --desktop none --toolset none
```

2. **Run the real build** (requires root):

```bash
sudo ./build.sh --arch amd64 --branch kali-rolling --desktop none --toolset none
```

3. **Verify artifacts**:

```bash
ls -lh output/
sha512sum -c output/*.sha512sum
```

## 5. Practical examples

### Minimal build (fast)

```bash
sudo ./build.sh --branch kali-rolling --arch amd64 --desktop none --toolset none
```

### XFCE build with default toolset

```bash
sudo ./build.sh -b kali-rolling -a amd64 -D xfce -T default
```

### ARM64 cross-build

```bash
sudo ./build.sh --arch arm64 --branch kali-rolling
```

### Use a local/corporate mirror

```bash
sudo ./build.sh --mirror http://my-mirror.local/kali
```

### Disable local APT proxy autodetection

```bash
sudo ./build.sh --no-proxy
```

### Save output to a specific folder

```bash
sudo ./build.sh -o "$HOME/Kali-WSL/output"
```

## 6. What `build.sh` does internally

1. **Validates options** (arch, branch, desktop, toolset, hostname, etc.).
2. **Checks prerequisites** (root, required binaries, Kali keyring, debootstrap script support).
3. **Detects local APT proxy** (apt-cacher-ng/squid-deb-proxy) when applicable.
4. **Creates a temporary scratchpad** used as the chroot.
5. **Stage 1 (debootstrap)**: installs the minimal base system.
6. **Stage 2 (configuration)**: hostname, hosts, profile, WSL files (`wsl.conf`, `wsl-distribution.conf`, OOBE).
7. **Stage 3 (packages)**: installs `kali-linux-wsl`, optional toolset and desktop.
8. **Stage 4 (cleanup)**: cleans caches/logs, configures `sources.list`, unmounts and packages.
9. **Packages** the `*.wsl` and generates `*.sha512sum`.

## 7. Customization

- Add packages: `-P "htop git curl"` (or repeat `-P`).
- Change hostname: `-H my-kali`.
- Change output name/version: `-x my-version`.
- Keep temporary files for debugging: `-k`.
- Customize `extra-files/` for files baked into the rootfs.

## 8. `.deb` package usage

The `.deb` installs the builder under `/usr/share/kali-wsl-rootfs-builder` and a `kali-wsl-rootfs-build` launcher.

Important behavior:
- by default it places output in `${HOME}/Kali-WSL/output` (user folder), so WSL images are easy to find.
- you can override with `-o`.

Example:

```bash
kali-wsl-rootfs-build --dry-run -a amd64
sudo kali-wsl-rootfs-build -a amd64 -D xfce -T default
```

## 9. Troubleshooting

- **"This script requires root privileges"**: use `sudo` (or `--dry-run` to only validate).
- **Missing `kali-archive-keyring`**: install the Kali keyring package.
- **`debootstrap has no script for ...`**: update `debootstrap`.
- **Cross-build fails**: install `qemu-user-static`/`qemu-user-binfmt` and verify binfmt.
- **Unwanted local proxy**: use `--no-proxy`.
- **APT errors inside chroot**: inspect the generated `.log` in `output/`.

## 10. Good practices

- Try `--dry-run` first.
- Use `--keep` only for debugging (uses disk space).
- Version-control your `extra-files/` and script changes.
- Verify checksums before importing/distributing the image.
