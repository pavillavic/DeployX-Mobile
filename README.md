# DeployX Mobile

**Android 11+ · Freeware · Closed source · Alpha 0.3.4**

Install apps from your phone’s storage, monitor performance and find duplicate files directly on Android. You can use DeployX Mobile without a PC or Termux.

[**Download Alpha 0.3.4 for Android**](https://github.com/pavillavic/DeployX-Mobile/releases/download/v0.3.4-dev/DeployX-Mobile-0.3.4-dev.apk) · [Release notes](https://github.com/pavillavic/DeployX-Mobile/releases/tag/v0.3.4-dev) · [SHA-256](https://github.com/pavillavic/DeployX-Mobile/releases/download/v0.3.4-dev/SHA256SUMS.txt)

[Quick start](#quick-start) · [Wireless ADB](#wireless-adb) · [Installation and testing](#installation-and-testing) · [DeployX 2.0 for Windows](https://github.com/pavillavic/DeployX)

[**12 screenshots with English captions**](GALLERY.md)

<a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/home.png"><img src="images/home.png" width="290" alt="A Galaxy S21+ showing battery, memory, storage and tools in dark mode"></a>

*Galaxy S21+ · Sample device data · Spanish interface*

## Screenshots

| **App installation**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/install.png"><img src="images/install.png" width="240" alt="An empty queue with Android selected and local ADB available"></a> | **Performance monitor**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/monitor.png"><img src="images/monitor.png" width="240" alt="A one-minute chart with 4.6 GB of RAM in use"></a> |
| :---: | :---: |
| **Wireless ADB**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/devices.png"><img src="images/devices.png" width="240" alt="Wireless debugging options and a blank pairing form"></a> | **App stores**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/stores.png"><img src="images/stores.png" width="240" alt="External store shortcuts and a link back to the installer"></a> |
| **Exact duplicates**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/duplicates.png"><img src="images/duplicates.png" width="240" alt="A read-only folder scan before a folder has been selected"></a> | **Light theme**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/light.png"><img src="images/light.png" width="240" alt="The home screen with a light background and green highlights"></a> |

[See how to capture a PNG](GALLERY.md#png-capture) · [**View all 12 screenshots**](GALLERY.md)

## Quick start

1. Download **DeployX-Mobile-0.3.4-dev.apk** and open it on a phone running Android 11 or later. Review the installation prompt. This alpha uses a development signing key.
2. Open **Instalar App** (Install App) and tap **Elegir archivo** (Choose file). Press and hold the first file to select up to 20 items.
3. Choose **Android** for the system installer. Review the package and confirm each installation. Android may ask you to allow installs from DeployX. Use **ADB local** after pairing if you prefer to install through wireless debugging.

**What’s new**  
The home screen shows battery, RAM and storage for the current phone. Track a component over time, save a CSV sample, scan a folder for exact duplicates or export the app’s own log. The installer accepts APK files and compatible XAPK, APKM and APKS packages.

## Wireless ADB

Pairing is optional. It enables installation through ADB on the primary profile, device-wide CPU readings and one-time PNG screenshots.

1. Connect to a trusted Wi-Fi network. Open **Equipos** (Devices) and Android Settings side by side. Go to **Developer options → Wireless debugging**.
2. Select **Pair device with pairing code**. Keep that dialog open. In DeployX, use **Detectar puerto** or enter the port after the colon. Enter the six-digit code from the same dialog and tap **Vincular**.
3. Wait for **ADB conectado**. For manual reconnection, use the port on the main Wireless debugging screen. It can differ from the pairing port. Turn off wireless debugging after testing.

## Installation and testing

Testing included a Samsung Galaxy S21+ running Android 15. Wireless ADB is experimental. The app is in Spanish, and some hardware readings depend on the phone.

- Split packages need a base APK and compatible parts. Encrypted archives and complex APKS indexes such as `toc.pb` are unsupported.
- Copying OBB data from compatible XAPK packages requires local ADB and still needs testing.
- Screen mirroring with scrcpy and control of another phone are still in development.

## Privacy and distribution

DeployX uses Android’s file picker. The pairing code is temporary. Store links open in your browser. Review screenshots and exported reports before sharing them. Keep pairing codes, device identifiers and private logs out of public issues.

© 2026 Pablo Villavicencio · [Freeware terms](FREEWARE.txt) · [Third-party notices](https://github.com/pavillavic/DeployX-Mobile/releases/download/v0.3.4-dev/THIRD-PARTY-NOTICES.txt)

DeployX Mobile is free to use. Its source code is private. GitHub’s automatic archives contain documentation and screenshots. Download the APK from **Assets** to install the app.
