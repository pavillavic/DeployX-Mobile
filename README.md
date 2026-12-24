# KopeLab

**Android 11+ · Freeware · Closed source · Alpha 0.4.0**

**DeployX Mobile is now KopeLab.** Use scrcpy to mirror and control another Android device from your phone. Install apps, monitor performance, remove duplicate files and access ADB tools directly on Android.

[**Download Alpha 0.4.0 for Android**](https://github.com/pavillavic/DeployX-Mobile/releases/download/v0.4.0-dev/KopeLab-0.4.0-dev.apk) · [Release notes](https://github.com/pavillavic/DeployX-Mobile/releases/tag/v0.4.0-dev) · [SHA-256](https://github.com/pavillavic/DeployX-Mobile/releases/download/v0.4.0-dev/SHA256SUMS.txt)

[Quick start](#quick-start) · [Wireless ADB](#wireless-adb) · [Installation and testing](#installation-and-testing) · [DeployX 2.0 for Windows](https://github.com/pavillavic/DeployX)

[**User manual**](MANUAL.md) · [Screen mirroring and remote control](MANUAL.md#screen-mirroring-and-remote-control) · [ADB and Platform Tools](MANUAL.md#adb-and-platform-tools) · [All 24 screenshots](GALLERY.md)

**Screen mirroring and remote control**

Open **Control → Screen mirroring → Device 1** to set up another Android over Wi-Fi. For a cable, use **Control → Connect by USB OTG**. Mirroring starts in view-only mode. Turn on **Allow touch and keyboard** before connecting to use gestures, type text and navigate the other device from KopeLab.

[Pair another Android](MANUAL.md#pair-another-android-over-wi-fi) · [Viewer controls](MANUAL.md#view-and-control-the-other-screen) · [Video and audio](MANUAL.md#video-quality-audio-and-recording) · [Virtual display and Multiview](MANUAL.md#virtual-display-and-multiview)

<a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/home.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/home.png" width="290" alt="KopeLab home in dark mode with battery, RAM and storage readings"></a>

*Galaxy S21+ · Sample device data · English interface*

## Screenshots

*KopeLab 0.4.0 Alpha · English interface · Sample device data*

| **Home**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/home.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/home.png" width="240" alt="KopeLab home in dark mode with battery, RAM and storage readings"></a> | **Installer**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/install.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/install.png" width="240" alt="Install queue and Android, Local ADB and Termux choices"></a> |
| :---: | :---: |
| **Control**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/screen.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/screen.png" width="240" alt="Control menu with screen sharing, USB and Samsung DeX shortcuts"></a> | **Monitor**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/monitor.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/v0.4.0-dev/images/0.4.0/monitor.png" width="240" alt="Memory use over the last minute and component readings"></a> |
| **Screen mirroring**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/pairing.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/pairing.png" width="240" alt="Pair another Android over Wi-Fi or select USB OTG"></a> | **Remote control**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/remote-control.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/remote-control.png" width="240" alt="Video profiles and switches for touch and keyboard, audio, recording and virtual display"></a> |

[Full gallery](GALLERY.md)

## Feature directory

[Open the user manual](MANUAL.md) for step-by-step instructions, connection requirements and examples.

| Open in KopeLab | Available actions |
| --- | --- |
| [Screen mirroring and remote control](MANUAL.md#screen-mirroring-and-remote-control) | Set up scrcpy 5.1 over Wi-Fi or USB OTG. Pair, verify, reconnect, change ports, pair again, forget a device or disconnect. |
| [Touch and keyboard](MANUAL.md#view-and-control-the-other-screen) | Switch from view only to interactive control. Tap, long-press, swipe, drag, use multiple fingers, send text, press Enter or Backspace, adjust volume and use Back, Home or Recent apps. |
| [Video and audio](MANUAL.md#video-quality-audio-and-recording) | Select 720 px at 30 fps, 1080 px at 30 fps or 1920 px at 60 fps. Follow rotation, play remote audio and record silent MP4 clips. |
| [Virtual display and Multiview](MANUAL.md#virtual-display-and-multiview) | Configure a separate 1280 × 720 desktop or two Wi-Fi devices. Set options per device, connect both, use stacked or side-by-side views and disconnect individual sessions. |
| [USB OTG](MANUAL.md#connect-by-usb-otg) | Refresh the USB list, select a device, request access, configure video, input, audio and recording, and start or end a USB debugging session. |
| [Devices and local ADB](MANUAL.md#adb-and-platform-tools) | Inspect the local device and profile, open Developer options, detect or enter ports, pair with a code, connect, reconnect automatically, disconnect or revoke access in Android. |
| [Advanced ADB](MANUAL.md#advanced-adb) | Read system settings, user and profile IDs, wireless debugging and battery saver status. Inspect and filter System Logcat. Preview resolution and density, keep or undo changes, restore defaults, forward local TCP ports, run shell commands and review a restart request. |
| [Samsung DeX and displays](MANUAL.md#samsung-dex-and-secondary-displays) | Check DeX status, open Samsung settings, inspect secondary screens by name, ID and size, launch KopeLab or another app on an eligible display and close the desktop launcher. |
| [Installer](MANUAL.md#installer) | Queue up to 20 APK, APKM, APKS or XAPK files. Check package details, splits and expansion data. Install through Android, Local ADB or Termux. Review, retry, reread, cancel or remove queue items. |
| [Duplicates](MANUAL.md#duplicates) | Scan a folder recursively, verify identical files, review paths and space, choose copies to keep, select extras, move eligible media to trash or confirm permanent deletion. |
| [Apps and stores](MANUAL.md#apps-and-stores) | Search and filter apps, inspect permissions, open apps or their settings, request uninstall, export APK or APKS and browse six store catalogs. |
| [Monitor](MANUAL.md#monitor) | Graph CPU, GPU, RAM, battery, storage, network, processes and temperatures. Inspect individual cores and sensors, search and sort processes, adjust timing, pause, resume, compact cards and export CSV data. |
| [Files](MANUAL.md#files) | Copy a file or a batch, swap folders, navigate subfolders, show hidden files, refresh, select or clear files, skip existing names and stop a transfer. |
| [Screenshot and Diagnostics](MANUAL.md#screenshot-and-diagnostics) | Capture the local display, preview, discard or save a PNG. Review device and system details and save a text report. |
| [Activity and logs](MANUAL.md#activity-and-logs) | Review and clear session activity. Pause, refresh, search and export KopeLab logs. Read, filter and clear a system log snapshot through ADB. |
| [First launch and Home](MANUAL.md#first-launch-and-home) | Choose Basic use, Local ADB or Another Android, skip setup, check live device readings, navigate back or jump Home and open help inside a tool. |
| [Settings, permissions and help](MANUAL.md#settings-permissions-and-help) | Follow the system theme or choose Light or Dark, select a language, review access, open module guides, check version and licenses, revisit setup or replay launch. |
| [ADB operation reference](MANUAL.md#adb-operation-reference) | Look up the Android services and commands behind pairing, display settings, shell, port forwarding, app installation, logs, performance readings, capture and scrcpy sessions. |

## Quick start

1. Download **KopeLab-0.4.0-dev.apk** and open it on Android 11 or later. If you have DeployX Mobile 0.3.4 Alpha, choose **Update**. This alpha uses the same development signing key.
2. Choose **Basic use** on first launch or tap **Skip for now**. Open **Installer → Choose file**. Press and hold the first file to select up to 20 items.
3. Choose **Android** for the system installer. Review the package and confirm the installation. If Android asks for permission, tap **Review permission**, allow installs from KopeLab and return to your queue. After pairing, you can also choose **Local ADB**.

**What’s new**

KopeLab has a new icon, an animated launch and a redesigned home screen. Tap the battery, RAM or storage readings to open Monitor. Control, Installer and Duplicates are the three main shortcuts. Screenshot and Diagnostics are now at the top of Advanced.

Open Settings to select System, Light or Dark, change the language or revisit First launch. Inside a tool, tap the information icon for help or the KopeLab logo to return home.

## Wireless ADB

For tools on this phone, pair through **Devices**. To pair a different phone, use [Control](MANUAL.md#pair-another-android-over-wi-fi). Local pairing is optional. It enables installation through ADB on the primary profile, device-wide CPU readings and one-time PNG screenshots.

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
