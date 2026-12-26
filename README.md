# SilentViewer

<p align="center">
  <img src="assets/logo.png" alt="" width="96" height="96">
</p>

<p align="center">
  <strong>Your 3D models, clear from every angle.</strong><br>
  Desktop viewer for STL, OBJ, PLY, GLB, glTF, FBX, 3MF, AMF and Collada.
</p>

<p align="center">
  <a href="https://github.com/FMMDESIGN/SILENTVIEWER-RELEASES/releases/latest"><strong>⬇ Download the latest version</strong></a>
</p>

<p align="center">
  Windows 10/11 · Zorin OS/Ubuntu/Debian · Fedora/RHEL/openSUSE · Portable AppImage<br>
  Available in English, Italiano and 日本語
</p>

<p align="center">
  <img src="assets/studio.png" alt="SilentViewer with a 3D model open" width="100%">
</p>

## What it does

SilentViewer opens a 3D model locally and shows it with the right geometry for close
inspection: instant measurements, smooth navigation and render styles designed to make
shapes, edges and surfaces easier to read. Nothing is uploaded and no connection is
required.

- **Nine 3D formats**: STL, OBJ, PLY, GLB, glTF, FBX, 3MF, AMF and Collada.
- **Ten render styles**: Studio, Clay, Filament, Pixel art, Normals, X-ray, Wireframe,
  Blueprint, Aurora and Flat.
- **Instant measurements**: X/Y/Z bounds, triangle count, volume, surface area and file
  size.
- **Smooth navigation**: orbit, pan, zoom, auto-rotate, adaptive grid, X/Y/Z axes and
  reframe.
- **Heavy meshes**: indexed geometry above 200,000 triangles reduces GPU memory and
  vertex work without changing the rendered result.
- **Prepared styles**: edge and wireframe data are built in the background after loading,
  not on the first style switch.
- **One simple gesture**: drag the file into the window or open it from the file manager.
- **PNG export** of the current view with the active style.
- **Everything local**: no telemetry and no uploads. The only network connection is the
  update check.

## One model, ten looks

| Clay | Filament | Wireframe |
| --- | --- | --- |
| ![Clay](assets/clay.png) | ![Filament](assets/filament.png) | ![Wireframe](assets/wire.png) |

| Blueprint | Aurora | X-ray |
| --- | --- | --- |
| ![Blueprint](assets/blueprint.png) | ![Aurora](assets/aurora.png) | ![X-ray](assets/xray.png) |

## Supported formats

SilentViewer reads geometry; materials and textures are not loaded. The app’s render
styles replace the original file appearance.

| Format | Extensions | Units and orientation |
| --- | --- | --- |
| STL | `.stl` | Millimeters, Z-up |
| OBJ | `.obj` | Millimeters, Y-up rotated to Z-up |
| PLY | `.ply` | Millimeters, Z-up |
| GLB, glTF | `.glb`, `.gltf` | Scale ×1000, Y-up rotated to Z-up |
| FBX | `.fbx` | `UnitScaleFactor` ×10, Y-up rotated to Z-up |
| 3MF | `.3mf` | Declared unit: µm, mm, cm, in, ft, m. Z-up |
| AMF | `.amf` | Millimeters, Z-up |
| Collada | `.dae` | Scale ×1000, Y-up rotated to Z-up |

Known limits:

- A `.gltf` with external buffers must be converted to `.glb` or to glTF with embedded
  data; Draco and Meshopt are not supported.
- STEP, IGES, VRML and 3DS are not supported.
- Volume is indicative on open meshes.

## Download and install

Choose the package for your system from the
[latest release](https://github.com/FMMDESIGN/SILENTVIEWER-RELEASES/releases/latest),
download the file, then run the matching command.

| System | Package | Installation |
| --- | --- | --- |
| Windows 10/11 x64 | Installer `.exe` | Run the file and confirm the UAC prompt |
| Zorin OS, Ubuntu, Debian, Mint | `.deb` x86_64 | `sudo apt install ./SilentViewer-*-linux-amd64.deb` |
| Fedora, RHEL | `.rpm` x86_64 | `sudo dnf install --nogpgcheck ./SilentViewer-*-linux-x86_64.rpm` |
| openSUSE | `.rpm` x86_64 | `sudo zypper install --allow-unsigned-rpm ./SilentViewer-*-linux-x86_64.rpm` |
| Linux (portable) | AppImage x86_64 | `chmod +x SilentViewer-*-linux-x86_64.AppImage` and run it |

Run the commands from the folder where you downloaded the package. The file names include
the version; the `*` in the table stands for the version part you need to keep. On
Zorin OS/Ubuntu/Debian you can also use `sudo dpkg -i` and then
`sudo apt-get install -f` to resolve dependencies.

> [!IMPORTANT]
> The packages are not digitally signed. Windows SmartScreen may show a warning and the
> publisher will be unknown. Download only from this page.

> [!NOTE]
> `apt install` does not download the file: first download the `.deb` from the releases
> page, then run the command in the folder where the file is stored.

> [!TIP]
> Zorin OS is based on Ubuntu: use the `.deb` package with the command shown above.

If FUSE 2 is not available, start the AppImage with
`./SilentViewer-*-linux-x86_64.AppImage --appimage-extract-and-run`.

### Requirements

- **Windows**: Windows 10/11, 64-bit.
- **Linux**: x86_64 with a GTK 3 desktop. The `.deb` and `.rpm` packages install their
  required dependencies through the system package manager.
- **AppImage**: Linux x86_64; FUSE 2 or the `--appimage-extract-and-run` option.
- **macOS**: not supported at this time.

## Updates

On Windows, in the AppImage and in `.deb`/`.rpm` installations, the app checks GitHub
Releases about five seconds after startup, asks whether to download the new version,
and asks for confirmation before restarting and installing. If you choose “Later”, the
update is applied the next time the app closes. The `.deb` and `.rpm` packages require
administrator authorization to install the update.

The check only contacts `github.com` and sends no model data or usage information. When
the app is offline, the check fails silently.

## Network, privacy and license

- The model is read and analysed on your computer and is never uploaded.
- There is no telemetry, login or remote history.
- Preferences stay local in the app profile.
- The only network request is the update check against GitHub Releases.

SilentViewer is distributed under the [MIT License](LICENSE).

## Looking for a desktop CAD?

SilentViewer shares its roots with [SilentCAD](https://silentcad.com/) — Simple Desktop
3D Modeling. If you want to design or edit a model before printing it, get SilentCAD
from its official download page.

<p align="center">
  <a href="https://silentcad.com/#download"><strong>Download SilentCAD →</strong></a>
</p>

---

<p align="center">
  <a href="https://silentcad.com/">SilentCAD</a> ·
  <a href="https://enthcreations.com/">ENTH Creations</a>
</p>
