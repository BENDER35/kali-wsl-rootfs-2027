# Kali-WSL-rootfs (Español)

_Generador del rootfs (tarball) de Kali Linux para Windows Subsystem for Linux (WSL), usando `debootstrap`._

> **English version:** [README.md](./README.md)

Este repositorio contiene los scripts usados para generar el rootfs oficial de Kali Linux para WSL (`*.wsl` / `*.tar.gz`), como los publicados en [kali.org/get-kali/](https://www.kali.org/get-kali/).

La salida principal es un archivo `*.wsl` (tarball comprimido con metadatos). En Windows con WSL moderno (v2.4.4+) puedes instalarlo haciendo doble clic, o importarlo manualmente.

## Requisitos

- Un host basado en Debian/Kali (recomendado) con acceso de superusuario (`sudo`/root).
- `debootstrap` y `kali-archive-keyring`.
- Para *cross-build* (por ejemplo ARM64 desde AMD64): `qemu-user-static` o `qemu-user-binfmt` (según la distro).

Instalación rápida (Kali/Debian con llavero de Kali disponible):

```bash
sudo apt-get update
sudo apt-get install --no-install-recommends debootstrap ca-certificates
# Para cross-build ARM64 desde AMD64:
sudo apt-get install --no-install-recommends qemu-user-static
```

Si no usas Kali como sistema base, instala primero `kali-archive-keyring` (ver README en inglés o la guía didáctica).

## Uso rápido

```bash
# Ver ayuda
./build.sh --help

# Simulación (no construye, no requiere root)
./build.sh --dry-run --arch arm64 --desktop xfce

# Build por defecto (requiere root)
sudo ./build.sh

# Build personalizado
sudo ./build.sh --branch kali-rolling --arch arm64 --desktop xfce --toolset default

# Build dentro de contenedor (Docker/Podman)
./build-in-container.sh --branch kali-rolling --arch amd64
```

## Opciones principales (`build.sh`)

- `-a, --arch ARCH`: arquitectura (`amd64`, `arm64`).
- `-b, --branch BRANCH`: rama de Kali (`kali-rolling`, `kali-dev`, `kali-last-snapshot`).
- `-D, --desktop DESKTOP`: escritorio (`none`, `xfce`, `gnome`, `kde`, `i3`, `lxde`, `mate`, `e17`).
- `-T, --toolset TOOLSET`: metapaquete (`none`, `default`, `headless`, `large`, `everything`).
- `-m, --mirror URL`: mirror de paquetes.
- `-o, --output DIR`: directorio de salida.
- `-x, --version VERSION`: nombre/versión del artefacto.
- `-k, --keep`: conserva artefactos temporales.
- `-n, --dry-run`: valida y muestra la configuración resuelta sin construir.
- `--no-proxy`: desactiva autodetección de proxy APT local.
- `--`: fin de opciones.

Variables de entorno útiles: `http_proxy`, `DEBUG`, `DRY_RUN`, `NO_PROXY`, `BUILD_MIRROR`, `OUT_DIR`, `SCRATCHPAD_DIR`.

## Salida

El artefacto se genera en `output/` (por defecto):

- `kali-linux-<version>-wsl-rootfs-<arch>.wsl`
- `*.wsl.sha512sum`
- `*.wsl.log`

## Construcción en contenedor

`build-in-container.sh` detecta Docker/Podman, construye la imagen si hace falta y ejecuta `build.sh` dentro del contenedor.

Variables útiles:
- `CONTAINER=docker|podman`
- `IMAGE=...` (imagen a usar)
- `NO_NETWORK_HOST=true` (no usar `--network host`)

Los proxies (`http_proxy`, `https_proxy`, `no_proxy`, etc.) se pasan al contenedor.

## Paquete `.deb` (herramienta)

El paquete `.deb` de este proyecto instala los scripts del builder en el sistema y proporciona un wrapper. Por diseño, cuando se ejecuta el wrapper instalado, la salida por defecto se deposita en la carpeta del usuario:

- `${HOME}/Kali-WSL/output` (por defecto)

Puedes cambiarlo con `-o/--output`.

## Notas de seguridad y operación

- El build real requiere `root` (montajes/chroot/debootstrap).
- El script limpia montajes del chroot al salir.
- Con `--keep` se conservan temporales para depuración.
- Revisa `extra-files/` para personalizar la configuración incluida en el rootfs.

## Documentación

- Guía didáctica (ES): [docs/GUIA-DIDACTICA.es.md](./docs/GUIA-DIDACTICA.es.md)
- Didactic guide (EN): [docs/DIDACTIC-GUIDE.en.md](./docs/DIDACTIC-GUIDE.en.md)
