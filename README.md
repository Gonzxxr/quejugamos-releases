# QuéJugamos: instaladores

Acá se publican los instaladores de **QuéJugamos**, una app de escritorio para descubrir qué jugar, solo o con amigos.
La app instalada busca versiones nuevas en este repositorio y se actualiza sola.

Este repositorio solo tiene los instaladores; el código es privado.

## Instalar

Bajá el instalador de la [última versión](../../releases/latest):

- **Windows:** `QueJugamos-Setup-<versión>.exe`. Como no está firmado, Windows muestra *"Windows protegió tu PC"*:
  tocá **Más información → Ejecutar de todas formas**.
- **Linux:** `QueJugamos-<versión>.AppImage`. Dale permiso de ejecución (`chmod +x`) y abrilo. Si dice
  *"AppImages require FUSE to run"*, instalá FUSE 2: `sudo apt install libfuse2t64` (Ubuntu 24.04),
  `sudo apt install libfuse2` (Ubuntu 22.04/Debian), `sudo pacman -S fuse2` (Arch) o `sudo dnf install fuse-libs` (Fedora).
