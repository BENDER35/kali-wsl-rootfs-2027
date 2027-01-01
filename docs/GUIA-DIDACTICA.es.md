# Guía didáctica: construir un Kali Linux WSL rootfs

Esta guía explica paso a paso cómo funciona este repositorio y cómo generar una imagen/rootfs de Kali para WSL.

## 1. ¿Qué genera este proyecto?

Genera un archivo `*.wsl` (en realidad un tarball comprimido con el contenido del sistema). Ese archivo se puede:

- importar en WSL (`wsl --import ...`), o
- en versiones modernas de WSL, instalar con doble clic.

También se generan:
- `*.sha512sum` (checksum)
- `*.log` (registro completo del build)

## 2. Scripts principales

- `build.sh`: construye el rootfs directamente en el host (Debian/Kali). **Requiere root** para el build real.
- `build-in-container.sh`: ejecuta `build.sh` dentro de Docker/Podman (recomendado si no quieres ensuciar el host).

## 3. Preparar el entorno

### Opción A: host Debian/Kali

```bash
sudo apt-get update
sudo apt-get install --no-install-recommends git ca-certificates debootstrap
```

Si vas a construir para otra arquitectura (ej. ARM64 desde AMD64):

```bash
sudo apt-get install --no-install-recommends qemu-user-static
```

Si el host no es Kali, instala `kali-archive-keyring` (paquete de los repos de Kali).

### Opción B: contenedor

Instala Docker o Podman y usa `./build-in-container.sh`.

## 4. Flujo de trabajo recomendado (seguro)

1. **Inspecciona la configuración sin construir** (no requiere root):

```bash
./build.sh --dry-run --arch amd64 --branch kali-rolling --desktop none --toolset none
```

2. **Ejecuta el build real** (requiere root):

```bash
sudo ./build.sh --arch amd64 --branch kali-rolling --desktop none --toolset none
```

3. **Verifica artefactos**:

```bash
ls -lh output/
sha512sum -c output/*.sha512sum
```

## 5. Ejemplos prácticos

### Build mínimo (rápido)

```bash
sudo ./build.sh --branch kali-rolling --arch amd64 --desktop none --toolset none
```

### Build con XFCE y toolset por defecto

```bash
sudo ./build.sh -b kali-rolling -a amd64 -D xfce -T default
```

### Build ARM64 (cross-build)

```bash
sudo ./build.sh --arch arm64 --branch kali-rolling
```

### Usar un mirror local/corporativo

```bash
sudo ./build.sh --mirror http://mi-mirror.local/kali
```

### Desactivar autodetección de proxy APT

```bash
sudo ./build.sh --no-proxy
```

### Guardar salida en una carpeta específica

```bash
sudo ./build.sh -o "$HOME/Kali-WSL/output"
```

## 6. ¿Qué hace `build.sh` internamente?

1. **Valida opciones** (arquitectura, rama, desktop, toolset, hostname, etc.).
2. **Comprueba prerrequisitos** (root, binarios necesarios, keyring de Kali, soporte de debootstrap).
3. **Detecta proxy APT local** (apt-cacher-ng/squid-deb-proxy) si aplica.
4. **Crea un directorio temporal** (scratchpad) que será el chroot.
5. **Etapa 1 (debootstrap)**: instala el sistema base mínimo.
6. **Etapa 2 (configuración)**: hostname, hosts, perfil, archivos WSL (`wsl.conf`, `wsl-distribution.conf`, OOBE).
7. **Etapa 3 (paquetes)**: instala `kali-linux-wsl`, toolset y desktop opcionales.
8. **Etapa 4 (limpieza)**: limpia cachés/logs, configura `sources.list`, desmonta y empaqueta.
9. **Empaqueta** en `*.wsl` y genera `*.sha512sum`.

## 7. Personalización

- Añadir paquetes: `-P "htop git curl"` (o repetir `-P`).
- Cambiar hostname: `-H mi-kali`.
- Cambiar versión/nombre de salida: `-x mi-version`.
- Conservar temporales para depurar: `-k`.
- Ajustar DNS/red en el chroot editando `extra-files/` (avanzado).

## 8. Uso del paquete `.deb`

El `.deb` instala el builder en `/usr/share/kali-wsl-rootfs-builder` y un lanzador `kali-wsl-rootfs-build`.

Comportamiento importante:
- por defecto deposita la salida en `${HOME}/Kali-WSL/output` (carpeta del usuario), para que las imágenes WSL queden fáciles de localizar.
- puedes sobreescribir con `-o`.

Ejemplo:

```bash
kali-wsl-rootfs-build --dry-run -a amd64
sudo kali-wsl-rootfs-build -a amd64 -D xfce -T default
```

## 9. Solución de problemas

- **"This script requires root privileges"**: usa `sudo` (o `--dry-run` para solo validar).
- **Falta `kali-archive-keyring`**: instala el paquete del keyring de Kali.
- **`debootstrap has no script for ...`**: actualiza `debootstrap`.
- **Falla cross-build**: instala `qemu-user-static`/`qemu-user-binfmt` y verifica binfmt.
- **Proxy local no deseado**: usa `--no-proxy`.
- **Error en `apt` dentro del chroot**: revisa el `.log` generado en `output/`.

## 10. Buenas prácticas

- Prueba primero con `--dry-run`.
- Usa `--keep` solo para depuración (consume espacio).
- Versiona tus cambios en `extra-files/` y scripts.
- Verifica checksums antes de importar/distribuir la imagen.
