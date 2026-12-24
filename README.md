# KopeLab

**Android 11+ · Freeware · Closed source · Alpha 0.4.0**

**DeployX Mobile is now KopeLab.** Install apps from your phone’s storage, monitor performance and find duplicate files directly on Android. A PC and Termux are optional.

[**Download Alpha 0.4.0 for Android**](https://github.com/pavillavic/DeployX-Mobile/releases/download/v0.4.0-dev/KopeLab-0.4.0-dev.apk) · [Release notes](https://github.com/pavillavic/DeployX-Mobile/releases/tag/v0.4.0-dev) · [SHA-256](https://github.com/pavillavic/DeployX-Mobile/releases/download/v0.4.0-dev/SHA256SUMS.txt)

[Quick start](#quick-start) · [Wireless ADB](#wireless-adb) · [Installation and testing](#installation-and-testing) · [DeployX 2.0 for Windows](https://github.com/pavillavic/DeployX)

[**Screenshots in English**](GALLERY.md)

<a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/home.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/home.png" width="290" alt="KopeLab home in dark mode with battery, RAM and storage readings"></a>

*Galaxy S21+ · Sample device data · English interface*

## Screenshots

*KopeLab 0.4.0 Alpha · English interface · Sample device data*

| **Home**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/home.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/home.png" width="240" alt="KopeLab home in dark mode with battery, RAM and storage readings"></a> | **Installer**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/install.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/install.png" width="240" alt="Install queue and Android, Local ADB and Termux choices"></a> |
| :---: | :---: |
| **Control**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/screen.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/screen.png" width="240" alt="Control menu with screen sharing, USB and Samsung DeX shortcuts"></a> | **Monitor**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/monitor.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/monitor.png" width="240" alt="Memory use over the last minute and component readings"></a> |

[Full gallery](GALLERY.md)

## Quick start

1. Download **KopeLab-0.4.0-dev.apk** and open it on Android 11 or later. If you have DeployX Mobile 0.3.4 Alpha, choose **Update**. This alpha uses the same development signing key.
2. Choose **Basic use** on first launch or tap **Skip for now**. Open **Installer → Choose file**. Press and hold the first file to select up to 20 items.
3. Choose **Android** for the system installer. Review the package and confirm the installation. If Android asks for permission, tap **Review permission**, allow installs from KopeLab and return to your queue. After pairing, you can also choose **Local ADB**.

**What’s new**

KopeLab has a new icon, an animated launch and a redesigned home screen. Tap the battery, RAM or storage readings to open Monitor. Control, Installer and Duplicates are the three main shortcuts. Screenshot and Diagnostics are now at the top of Advanced.

Open Settings to select System, Light or Dark, change the language or revisit First launch. Inside a tool, tap the information icon for help or the KopeLab logo to return home.

## Wireless ADB

Pairing is optional. It enables installation through ADB on the primary profile, device-wide CPU readings and one-time PNG screenshots.

1. Connect to a trusted Wi-Fi network. Open **Devices** and Android Settings side by side. Go to **Developer options → Wireless debugging**.
2. Select **Pair device with pairing code** and keep the dialog open. In KopeLab, tap **Detect port** or enter the digits after the colon. Enter the six-digit code from the same dialog and tap **Pair**.
3. Wait for **ADB connected**. For manual reconnection, use the port on the main Wireless debugging screen. It can differ from the pairing port. Turn off wireless debugging when you finish.

## Installation and testing

KopeLab 0.4.0 Alpha was installed on a Galaxy S21+ running Android 15. Automated Android tests covered first launch, navigation, theme changes and motion. The interface follows your device language by default. Settings offers English, Spanish, French, German, Brazilian Portuguese, Simplified Chinese, Japanese and Russian.

- Installer accepts APK files and compatible XAPK, APKM and APKS packages. Split packages require a base APK and matching parts. Encrypted archives and complex APKS indexes such as `toc.pb` are unsupported.
- Monitor shows which readings are available on your phone. You can export a CSV sample or save the history.
- Duplicates compares files in a folder and its subfolders. Review the copy you want to keep before confirming removal.

## Privacy and distribution

KopeLab uses Android’s file picker. Pairing codes are temporary. Store links open in your browser. Review screenshots and exported reports before sharing them. Keep pairing codes, device identifiers and private logs out of public issues.

© 2026 Pablo Villavicencio · [Freeware terms](FREEWARE.txt) · [Third-party notices](https://github.com/pavillavic/DeployX-Mobile/releases/download/v0.4.0-dev/THIRD-PARTY-NOTICES.txt)

KopeLab is free to use. Its source code is private. GitHub’s automatic archives contain documentation and screenshots. Download the APK from **Assets** to install the app.
