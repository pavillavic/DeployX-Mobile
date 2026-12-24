# KopeLab user manual

**Android 11+ · Alpha 0.4.0** · [Download the APK](https://github.com/pavillavic/DeployX-Mobile/releases/download/v0.4.0-dev/KopeLab-0.4.0-dev.apk) · [All 24 screenshots](GALLERY.md) · [Home](README.md)

[First launch and Home](#first-launch-and-home) · [Screen mirroring and remote control](#screen-mirroring-and-remote-control) · [ADB and Platform Tools](#adb-and-platform-tools) · [Samsung DeX and secondary displays](#samsung-dex-and-secondary-displays) · [Installer](#installer) · [Duplicates](#duplicates) · [Apps and stores](#apps-and-stores) · [Monitor](#monitor) · [Files](#files) · [Screenshot and Diagnostics](#screenshot-and-diagnostics) · [Activity and logs](#activity-and-logs) · [Settings, permissions and help](#settings-permissions-and-help) · [ADB operation reference](#adb-operation-reference)

### Choose a connection

| I want to… | Start here | What you need |
| --- | --- | --- |
| See or control another Android over Wi-Fi | [Control → Screen mirroring](#pair-another-android-over-wi-fi) | Both devices on the same private network and wireless debugging on the other Android |
| See or control another Android over a cable | [Control → Connect by USB OTG](#connect-by-usb-otg) | USB host support on the viewer, a data cable and USB debugging on the other phone |
| Work with two remote devices | [Control → Two devices](#virtual-display-and-multiview) | Two separately paired Wi-Fi devices |
| Use ADB on the phone in my hand | [Devices → Wireless debugging](#pair-this-phone-with-local-adb) | Wi-Fi and a one-time pairing with KopeLab on this phone |
| Install from storage | [Installer → Android](#select-and-check-packages) | Access to the selected package and Android’s installation permission |
| Use a Termux pairing to install an app | [Installer → Termux](#choose-the-installation-method) | Termux, its Android tools package and command access for KopeLab |
| Use a connected monitor or TV | [Samsung DeX and secondary displays](#samsung-dex-and-secondary-displays) | An active display that Android allows apps to use |

## First launch and Home

- **Welcome.** The animated KopeLab name moves into the header. Tap during startup to skip the animation. On the welcome screen, use the sun or moon to switch the theme and the globe to choose a language.
- **Get started** opens three choices. **Basic use → Go to home** opens the local tools. **Local ADB → Connect ADB** opens this phone’s wireless debugging setup. **Another Android → Control** opens the remote device tools. **Skip for now** dismisses setup. Reopen it from **Settings → First launch**.
- **Device row.** Read the phone name, profile and Local or ADB status. Tap the row to open Devices. Select **Another Android** there for Control or **Connect by USB OTG** for the cable setup.
- **Readings.** The battery, RAM and storage cards show recent trends. Tap this area to open Monitor. A dash means a value is unavailable.
- **Main shortcuts.** Control opens screen sharing, Installer opens the installation queue and Duplicates opens folder scanning. The next rows open Apps, Monitor, Devices and Advanced. The bottom shortcuts open Files, Stores and Activity.
- **Navigation.** Scroll vertically to reach more actions. Use the back arrow or Android’s Back action to return one step. Tap the KopeLab name inside a tool to return Home. Selections slide between tabs. Lists and expanding controls animate as their contents change.
- **Header shortcuts.** On Home, tap the information icon for Info or the gear for Settings. Inside a tool, these icons open a help or settings panel. Tap **Close** to return to your task.

## Screen mirroring and remote control

**Home → Control → Screen mirroring** opens the Android-to-Android viewer powered by **scrcpy 5.1**. The phone running KopeLab is the viewer. The other Android device is the one whose screen you want to see or control. Use a device you own or have permission to operate.

### Pair another Android over Wi-Fi

1. Put both devices on the same private Wi-Fi network. Unlock the other Android 11+ device and open **Developer options → Wireless debugging** on it.
2. Open **Control → Screen mirroring → Device 1** in KopeLab. On the other device, select **Pair device with pairing code** and keep the dialog open.
3. Enter the other device’s private IPv4 address, its pairing port and its six-digit code in their separate fields. Include the dots in the address. Enter only digits in the two other fields. Tap **Pair device**. You can cancel a pending attempt.
4. Return to the main **Wireless debugging** page on the other device. Enter the **Connection port** displayed next to its IP address. The pairing dialog uses a different port.
5. Choose the video profile and any input, audio or recording options. Tap **Connect**. For a new pairing, compare the number in KopeLab with the KopeLab notification on the other device. Tap **The numbers match** within 60 seconds, only if they agree. Disconnect if you cannot confirm the number.

**Saved devices.** Each device tab has its own destination and credentials. Use **Reconnect** to return to a saved device. Update the connection port if Android assigns a new one. Choose **Pair again** if the address or identity changes. **Use paired device** returns to the saved connection from the pairing form. **Forget here** clears that tab’s saved destination. To revoke access on the other device, forget the corresponding pairing in Android’s wireless debugging settings.

*English interface · Sample pairing and connection details*

| **Screen mirroring**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/pairing.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/pairing.png" width="240" alt="Pair another Android over Wi-Fi or select USB OTG"></a> | **Remote control**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/remote-control.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/remote-control.png" width="240" alt="Video profiles and switches for touch and keyboard, audio, recording and virtual display"></a> |
| :---: | :---: |

**If pairing is unavailable**, check that the address belongs to a different device on the private network. KopeLab accepts private IPv4 addresses and ports from 1024 to 65535. For example, if the dialog shows `192.168.2.20:41234`, enter `192.168.2.20` in the address field and `41234` in the pairing port field. Use the current code from that same dialog. After pairing, switch to the port on the main wireless debugging page.

### View and control the other screen

| Control | How to use it |
| --- | --- |
| View only | Leave **Allow touch and keyboard** off for ordinary screen mirroring. The viewer fits the video to the available space and follows changes in screen size and rotation. |
| Touch | Turn on **Allow touch and keyboard** before connecting. Tap the displayed screen to send a tap. Hold a finger in place for a long press. |
| Gestures | Drag to move an item, swipe to scroll or change pages, and use more than one finger for gestures such as pinch and zoom in supported apps. |
| Navigation | Use **Back**, **Home** and **Recent apps** in the viewer’s control strip. These buttons target the remote Android. |
| Volume | Use **Volume −** and **Volume +** for the other device. Scroll the control strip sideways to find additional buttons. |
| Text | Focus a field on the other screen, tap **Keyboard**, type a single line and choose **Send** or **Cancel**. Each entry allows up to 300 UTF-8 bytes. Character support depends on the remote keyboard mapping. |
| Editing | Use **Enter** to send the Enter key and **Backspace** to delete the preceding character. |
| Session status | The viewer indicates when it is connecting, waiting for confirmation, starting, displaying video or recording. Audio and recording errors appear separately. |
| End a session | Tap **Disconnect** in the viewer. Closing the viewer ends its sessions. Leaving KopeLab in the background stops screen sharing. |

### Video quality, audio and recording

In the paired device panel, scroll sideways through **Video quality** to see all three H.264 profiles. Sizes are limits on the longer side of the image. Actual frame rate depends on the devices and connection.

| Profile | Longest side | Frame rate limit | Video bitrate |
| --- | ---: | ---: | ---: |
| Low | 720 px | 30 fps | 2 Mbps |
| Standard, selected by default | 1080 px | 30 fps | 5 Mbps |
| High | 1920 px | 60 fps | 10 Mbps |

- **Play remote audio here** routes the other device’s output to the viewer using 48 kHz, 16-bit stereo PCM. Playback on the other device may go silent. Android and individual apps can restrict audio capture.
- **Record video without sound** saves video-only MP4 clips on the viewing phone in `Movies/KopeLab`. The viewer shows a recording indicator. A rotation or encoder restart starts a new clip. Disconnect to finish saving the current clip.
- **Session privacy.** The viewer requests Android’s secure-window protection. Automatic clipboard synchronization is off. The bundled server runs temporarily on the other device. Open the **scrcpy 5.1** credit in the connection screen to read its license.

### Virtual display and Multiview

- **Control → Virtual display (experimental)** opens the connection form with a separate remote display selected. You can also switch on **Virtual display** in a device’s options. It requests a 1280 × 720 desktop at 240 dpi with input enabled. The remote system needs a launcher that can run on a secondary display.
- **Control → Two devices** opens the two-device setup. Configure **Device 1** and **Device 2** with different addresses. Choose quality, touch, audio, recording and display options separately for each device.
- **Multiview · Connect both** appears when both devices are ready. Confirm each session separately. Portrait stacks the two views and landscape places them side by side. Each pane has its own controls and **Disconnect** button. Use **Reconnect** in a stopped pane to retry that device while the other session stays open. Close the viewer to end both sessions.

### Connect by USB OTG

1. Open **Control → Connect by USB OTG**, the USB shortcut in **Devices**, or the USB panel in **Screen mirroring**. Use a viewer with USB host support and a data cable. Unlock the other phone and enable USB debugging on it.
2. Tap **Refresh USB list**, select the Android device and tap **Request USB access**. Grant Android’s permission for that device. USB uses a separate ADB authorization from the Wi-Fi tabs.
3. Choose video quality, touch and keyboard access, audio playback, silent recording or virtual display. Tap **Start USB connection**. Accept the debugging prompt on the other device after checking the request.
4. Use **Disconnect** before unplugging. If the cable comes loose, reconnect it, refresh the list and select the device again. **Hide USB options** collapses the panel.

## ADB and Platform Tools

KopeLab includes an ADB client for Android. **Devices** connects to this phone, **Control** connects to another Android, and **Installer → Termux** uses Termux’s own Android tools. The sections below list the ADB operations exposed by KopeLab 0.4.0. The terminal accepts Android shell commands on the connected phone.

### Pair this phone with local ADB

1. Open **Devices** from Home or tap the phone name. Check the device, model, Android version, current or work profile and connection status. **Advanced → Connections** opens the same page.
2. Tap **Developer options**. Connect to Wi-Fi and turn on **Wireless debugging**. Open Settings and KopeLab side by side so the pairing dialog stays open.
3. Select **Pair device with pairing code** in Android. In KopeLab, tap **Detect port** or enter the digits after the colon in that dialog. Enter the six-digit code, including any leading zero, and tap **Pair**. The code is temporary.
4. If you have already paired, choose **Already paired**. Detect or type the **Connection port** from the main wireless debugging page and tap **Connect**. Use **Pair again** to return to first-time setup.
5. Check for **ADB connected**. KopeLab checks that the connection leads back to this phone. Tap **Open Monitor** to inspect device-wide readings.

| Action | What it does |
| --- | --- |
| Connect automatically | Searches for the local ADB service when you open or return to KopeLab and retries after a dropped connection. |
| Detect port | Looks for the pairing or connection service that matches the current step. If discovery fails, enter the port from the corresponding Android screen. |
| Recover a connection | Check Wi-Fi, the open dialog and the port. A fresh pairing dialog changes the code and may change the port. Messages distinguish a closed port, timeout, rejected connection and identity errors. |
| Disconnect | Ends local ADB and pauses automatic reconnection. Turn **Connect automatically** back on to resume it. |
| Revoke authorization | In Android’s **Wireless debugging → Paired devices**, forget the KopeLab entry. A pairing created before the rename may still say DeployX Mobile. |

### Advanced ADB

Open **Advanced → ADB tools**. Connect local ADB in **Devices** to access system readings, System Logcat and Local ADB controls.

| Tool | Steps and result |
| --- | --- |
| Screen and system | Tap **Read settings**. Read the default resolution and density, any custom values, the active user ID, user and profile IDs, wireless debugging status and battery saver status. Tap again to refresh. |
| System Logcat | Choose **Read system log** for up to 100 recent entries from Android’s system buffer. Search the snapshot, toggle **Warnings and errors only**, then use **Refresh** or **Clear and close**. Closing clears the local copy. |
| Resolution and density | In **Local ADB controls**, tap **Read settings**. Enter width in pixels and density in dpi. KopeLab calculates the height to preserve the original aspect ratio and displays the proposed dimensions. |
| Preview and keep | Choose **Preview for 20 s**, review the change and confirm. The whole phone display changes. Select **Keep changes** to accept it or **Undo** to go back. If the timer expires, KopeLab requests the previous settings. |
| Restore Android defaults | Choose this action to remove custom resolution and density overrides. Review the defaults and confirm the preview. |
| Local TCP forwarding | In **Local ADB controls**, enter two different ports from 1024 to 65535. Tap **Connect** to forward from the listening port on 127.0.0.1 to the destination port on the same phone. Review the active mapping. **Disconnect** stops it. Leaving the screen also closes it. |
| ADB terminal | Enter one line of up to 2,048 UTF-8 bytes, such as `wm size`. Tap **Review**, check the command and choose **Run** or **Cancel**. Read up to 128 KiB of output for up to 15 seconds. Scroll through the output or select text to copy it. Closing clears the output. A command can continue running on Android. |
| Restart phone | Save your work and stop active forwarding. Choose **Restart phone** and review the confirmation. Confirm to request a reboot of this phone or cancel to stay connected. |
| Secondary displays | Inspect available displays, open display settings or choose an app to launch on a selected display. See the Samsung DeX section below. |

### Where the other ADB operations live

| Operation | Where to find it |
| --- | --- |
| Single APK and split-package installation | **Installer → Local ADB** creates an Android package session, transfers the selected parts, commits the session and checks the installed version for user 0. Failed, uncommitted sessions are abandoned. |
| Expansion files | **Installer** checks compatible XAPK manifests and OBB destinations. Local ADB handles the separate data-copy step and reports its result. |
| Termux connection and installation | **Installer → Termux** uses its separately paired ADB client, checks the connection and active user, transfers and checks the package, then returns the installation result. |
| PNG capture | **Advanced → Screenshot** requests one screen capture of this phone, then opens a preview. |
| CPU, memory, graphics, thermal sensors and processes | **Monitor** adds system readings and a searchable process list when local ADB and the device provide them. |
| Remote pairing, server transfer and streaming | **Control** manages Wi-Fi pairing or USB authorization, transfers the bundled scrcpy server and opens the video, audio and input channels selected for each session. |

## Samsung DeX and secondary displays

- On Samsung devices, open **Control → Samsung DeX** or **Advanced → Samsung DeX**. Check whether One UI reports DeX as off, active, running on this device or running on an external display. An unavailable status means Android did not return a mode.
- **Open DeX settings** follows the available Samsung shortcut. If it opens **Connected devices**, select **Samsung DeX** there. If Android opens general settings, search for DeX. Start or stop DeX from Samsung’s Quick settings panel.
- **Secondary displays** lists the name, display ID and resolution of each available public presentation display. The list updates as displays connect and disconnect. **Display settings** opens Android’s display preferences.
- **Open an app here** opens a picker for the selected display. Search by app name or package, select an enabled app or cancel. Android decides whether it can open or move the app there.
- **Open KopeLab on this display** opens the KopeLab desktop launcher on the chosen display. Use **Open an app here** in the launcher or **Close** to dismiss it. Disconnecting that display closes its launcher.

*English interface · Sample device data*

| **Samsung DeX**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/dex.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/dex.png" width="240" alt="Samsung DeX settings and secondary display controls"></a> | **Advanced ADB**<br><a href="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/adb-tools.png"><img src="https://raw.githubusercontent.com/pavillavic/DeployX-Mobile/main/images/0.4.0/adb-tools.png" width="240" alt="Local ADB connection instructions and secondary displays"></a> |
| :---: | :---: |

## Installer

Open **Home → Installer**, **Apps → Installer** or the **Installer** button at the bottom of **Stores**. The destination shown above the method selector is this phone and its current profile.

### Select and check packages

1. Tap **Choose file** to open Android’s file picker. Select one file or press and hold the first file to select several. Use **Add files** to extend the queue up to 20 items. KopeLab flags files already in the queue.
2. Follow the preparation progress for each row. Open **Review** to inspect the filename, package ID, version, size, APK count and any expansion-file requirement.
3. Choose a method in the device panel. Use **Review installation** to review all ready items together. To install just one item, use its own **Review** button.
4. Check the destination, method and selected versions. Choose **Install** to start or **Cancel** to return. Keep KopeLab open. Items run in order. An installation may update an existing app.
5. Follow the progress through preparation, installation, Android confirmation and the final result. If an item fails, the queue stops. Review the reported cause before continuing.

| Format | What to select |
| --- | --- |
| APK | One standalone Android package. Android checks the signed app before installation. |
| APKM | A compatible archive with a single base APK and its matching splits. |
| APKS | A compatible APK set, including sets exported by KopeLab. Choose a single device variant. Complex split indexes such as `toc.pb` are unsupported. |
| XAPK | A compatible package with matching APK parts. For expansion files, the XAPK must include a matching manifest. Select **Local ADB** when the review lists OBB files. |

**Package checks.** KopeLab checks the container, entry names, base APK, duplicate parts, package IDs, versions and signing information. It selects recognized CPU architecture, screen density and language splits for this device. Keep one version of an app per installation batch. Each package set can contain up to 128 APKs and two OBB files within a 2 GiB limit. Free space can reduce the effective limit. Encrypted archives and ambiguous variants cannot be installed.

### Choose the installation method

| Method | Steps |
| --- | --- |
| Android | Tap **Review permission** if prompted. Allow KopeLab to install unknown apps in Android settings. Return to the retained queue and confirm each system installation prompt. |
| Local ADB | Use the primary Android profile, user 0. Tap **Go to Devices** to pair this phone or reconnect. Return to Installer, review the ready packages and confirm. KopeLab checks the installed version. |
| Termux | Use the primary profile and a Termux installation with Android tools and command-result support. Follow the setup below. Termux uses its own ADB pairing. |

**Termux setup**

1. Select **Termux**. Use **Open Termux** if available. In Termux, install the Android tools package with `pkg install android-tools` if needed.
2. Enable **Wireless debugging**. To pair Termux for the first time, open Android’s pairing dialog alongside Termux. Run `adb pair 127.0.0.1:PAIRING_PORT` with the port shown in that dialog and enter the pairing code when asked.
3. Termux must accept external commands. Enable `allow-external-apps=true` in `~/.termux/termux.properties` and apply it with `termux-reload-settings`. Grant command access only to apps you trust.
4. In KopeLab, choose **Authorize KopeLab in Termux**. **App settings** lets you review or revoke that Android permission.
5. Leave **Connection port** blank for automatic detection or enter the port from the main wireless debugging page. Review and confirm the install. Keep KopeLab open while Termux reports the result.

### Manage the queue and recover from errors

- **Read again** repeats preparation. Reselect a file if Android’s file permission has expired. **Retry** reopens the review for a failed installation. Retries require separate confirmation.
- **Remove** takes one row out of the queue. **Cancel operation** interrupts the current work. Previously accepted installations stay installed.
- **Conflict or incompatible package.** Check for a newer installed version, a signing mismatch, an incompatible CPU architecture or missing APK parts. Choose one complete package for this device.
- **Disconnected or interrupted.** Check the app’s installed version before retrying. Restore the selected ADB connection, return to the queue and review the affected item.
- **Expansion data.** KopeLab validates the OBB names and manifest against the app, then handles compatible expansion data after installation. Existing destination files are preserved. Check the separate OBB result even when the APK reports success.

## Duplicates

1. Open **Home → Duplicates → Choose folder**. Grant Android access to the folder. Use **Change folder** to switch locations.
2. Tap **Scan folder** and confirm the selected path. The scan includes subfolders and checks up to 10,000 entries. **Stop** interrupts the scan. If the limit is reached, choose a smaller folder.
3. Follow the counts for entries checked, comparisons and verification. KopeLab groups files by size, compares their contents and verifies matches. Read any partial-results message for inaccessible files or incomplete folders.
4. Review the file count, group count, individual paths and size per file. Select the copies to remove or use **Select all except the first in each group**. **Clear selection** starts over. Leave at least one verified copy in every group. Files whose identity cannot be verified may be read-only.
5. Check the selected count and estimated space. Tap **Review selection** to compare the paths to keep and remove. Choose **Cancel** to revise the selection.

| Removal option | Result |
| --- | --- |
| Move to trash | Requests Android’s trash dialog for eligible media, up to 2,000 selected items per request. Confirm or cancel in Android. Space becomes available when the trash is emptied. |
| Delete permanently | Review the second confirmation. This bypasses the trash. KopeLab checks each copy again before removal and skips changed or inaccessible files. |
| Stop and review | Use **Stop** during a cancellable operation. Review deleted and skipped counts and bytes removed. Scan again after stopping or completing a trash request to refresh the folder. |

## Apps and stores

**Home → Apps** lists apps visible to Android’s launcher in the current profile. Tap a result to open its details.

| Action | Steps |
| --- | --- |
| Find an app | Search by name or package ID. Choose **All**, **User**, **System** or **Disabled**. Check the matching result count and disabled labels. |
| Inspect an app | Read the package ID, packaging information and requested permissions. These are the permissions the app declares. |
| Launch or manage | Tap **Open** to launch an eligible app, **App settings** to open its Android settings page, or **Close** to dismiss the details. |
| Export APK | For a single package, choose **Export APK** and pick a destination with Android’s file picker. The export contains the installer only. |
| Export APKS | For a split installation, choose **Export APKS** to save the base and installed splits for this device. Private app data stays on the phone. Follow the progress or cancel and check the destination for an incomplete file. |
| Uninstall | For an eligible user app, choose **Uninstall**. Review and confirm or cancel Android’s removal prompt. |
| Shortcuts | Use **Stores** to browse catalogs or **Installer** to select a package from storage. |

**Home → Stores** lists the following six catalogs. Each entry displays its domain and opens in the browser. Check the source and package before downloading. Return to **Installer** to choose a downloaded file.

| Catalog | Destination |
| --- | --- |
| APKPure | apkpure.com |
| APKMirror | www.apkmirror.com |
| F-Droid | f-droid.org |
| IzzyOnDroid | apt.izzysoft.de |
| Uptodown | www.uptodown.com/android |
| APKCombo | apkcombo.com |

## Monitor

Tap the battery, RAM or storage readings on Home, open **Monitor** directly, or use **Open Monitor** in Devices. Select a component to change the main chart. Tap **View details** for the selected component’s readings and explanation. **Close** returns to the chart.

### Charts and sampling

- **Time window.** Select **1 min**, **5 min**, **15 min** or **60 min**. Monitor retains up to one hour of samples while the page stays open.
- **Options → Reading interval.** Choose 1, 2 or 5 seconds. The initial interval is 2 seconds. Some sensors update more slowly. Rate calculations need consecutive readings.
- **Pause** freezes sampling. Choose **Resume** in Options or **Resume readings** on the page. **Done** closes Options.
- **Compact** reduces the height of the component cards. **Expand** brings back the larger cards and mini charts.
- **Connect ADB** opens Devices for phone-wide data. If the connection drops, use **Reconnect**. Check the scope under each value. Availability depends on Android, the device and its drivers.

### Component details

| Component | Readings and actions |
| --- | --- |
| CPU | View KopeLab’s CPU use and available core count. With device-wide readings, inspect total use, individual core graphs, current frequencies, available minimum and maximum frequencies, and the CPU temperature sensor. |
| GPU | Inspect graphics model, activity, frequency, frequency history and temperature where reported. |
| Memory (RAM) | Check used, available and total RAM, file cache history, physical RAM occupied by ZRAM and the original uncompressed size of the data in ZRAM. |
| Battery | Read charge percentage, charging state, temperature, voltage, net current and estimated net power. Positive current indicates charging. |
| Storage | Compare used, available and total space on Android’s data volume. This volume can be smaller than the phone’s advertised capacity. |
| Network | Check the active connection, including Wi-Fi, cellular, Ethernet or VPN. Review download and upload speeds and total bytes received and sent across interfaces since restart. |
| Processes | View KopeLab’s proportional memory use and CPU. With local ADB, open the process list, search by name or PID and sort by CPU or RAM. Each row shows the name, PID, CPU and resident memory. Shared pages can appear in more than one process. |
| Temperatures | Review battery, processor, GPU and surface readings, plus Android’s thermal throttling level. The chart tracks battery temperature. Open details for CPU, GPU and surface history. Component temperatures use the hottest available sensor for each component. |

### Export readings

- **Export latest reading · CSV** saves a single sample. **Export history · CSV** saves the retained samples. The sample count appears on the history button.
- Pick a writable destination in Android. The CSV excludes device identifiers and process names. Export the history before leaving Monitor. Older column labels such as `CPU_DeployX_pct` and `RAM_DeployX_PSS_B` refer to KopeLab.

## Files

Android’s file picker grants access to the file or folders you select. Keep this page open until the transfer finishes.

### Copy one file

1. Go to **Files → File**. Under **Source**, tap **Choose file**. Check the displayed name and size.
2. Under **Destination**, choose **Save a copy**. Select the location and confirm the filename in Android.
3. Follow the progress or tap **Stop**. If interrupted, check the destination for an incomplete copy.

### Copy a batch between folders

1. Open **Files → Folders**. Use **Choose folder** for the source and destination. Pick two different folders. **Swap folders** reverses the copy direction.
2. Tap a subfolder to open it. Use **Parent folder** to move up within the permitted tree. Toggle **Show hidden files** and use **Refresh** to reload the list.
3. Check filenames and available sizes. Tap individual files or **Select all files**. **Clear selection** deselects the current group. Select files in each subfolder separately.
4. Tap **Copy new files**. Review the source, destination and filenames. Confirm with **Copy new files** or choose **Cancel**.
5. Track completed files and bytes. **Stop** cancels the remaining work. The summary separates files copied, names already present and unfinished transfers. Existing names are skipped.

## Screenshot and Diagnostics

### Capture this phone

1. Go to **Advanced → Screenshot**. If local ADB is disconnected, choose **Go to Devices** to connect. On a Galaxy, the page also explains the Side and Volume Down shortcut.
2. Hide private notifications. Tap **Capture now** for one PNG of this phone’s visible screen, including KopeLab. Use **Cancel** while capture is in progress. Android can blank protected windows.
3. Check the preview. Use **Save PNG…** to choose a destination or **Discard** to remove the preview. Leaving the page discards the preview. If it expires, capture again.

### Save a device report

Open **Advanced → Diagnostics**. Review the model, Android version, API level, security patch, supported CPU architectures, available cores, system RAM and free space on the data volume. Tap **Save report** and choose a location. The text file contains the fields shown on this page.

## Activity and logs

| View | Actions |
| --- | --- |
| **Home → Activity** or **Advanced → Activity** | Review the latest 80 recorded actions in the current session with timestamps. Tap **Clear activity** to empty the list. |
| **Advanced → KopeLab logcat** | Read up to 150 recent lines from KopeLab’s own process. The view refreshes every three seconds. Use **Pause**, **Resume** or **Refresh**. A failed read can leave the previous snapshot visible. |
| **Search logs** | Enter text to filter the app log without matching case. Compare the matching count with the total. Clear the search to see the full snapshot. |
| **Export TXT** | Freeze the filtered lines and review the count. Tap **Choose destination** to save plain text or **Cancel** to dismiss the export. Use **Resume** when ready to continue reading. |
| **Advanced → ADB tools → System Logcat** | With local ADB connected, read the Android system buffer, search it, filter warnings and errors, refresh or clear and close the snapshot. |

**Review before sharing.** The two log readers shorten long messages and mask some sensitive values, including recognized credentials and paths. Check the remaining text for personal information before saving or sharing it.

## Settings, permissions and help

| Where | What you can do |
| --- | --- |
| **Settings → Appearance** | Choose **System** to follow Android, **Light** for the light palette or **Dark** for the Onyx palette. The selected preference is saved. |
| **Settings → Language** | Choose **Use device language**, English, Spanish, French, German, Brazilian Portuguese, Simplified Chinese, Japanese or Russian. English is the fallback. |
| **Settings → Permissions** | Open **App settings** to inspect Android permissions and storage. **Installer** opens permission to install unknown apps. **Local ADB** opens Devices, **USB** opens the USB panel and **Termux** opens Installer for command access. |
| **Settings → About** | Read the release stage, version, Android requirement and author credit. Open the DM Sans or scrcpy license, scroll through it and tap **Close**. |
| **Settings → Help** or **Home → Info** | Open First launch, Module guides, Permissions, Connect ADB or About. Each module guide links directly to its tool. |
| **Settings → First launch** | Repeat the welcome and connection choices. **Skip for now** returns to the previous page when the guide was opened from there. |
| **Settings → Replay launch** | Return Home and replay the launch animation. |
| **Inside a tool → Info** | Read instructions for the current task. The screen-sharing panels include session privacy information. Installer explains Android’s confirmation prompt. |
| **Inside a tool → Settings** | Change appearance or language and open KopeLab’s Android app settings. Close the panel to return to the tool. |

## ADB operation reference

These are the Android services and command families behind the actions in this manual. KopeLab handles the connection and parameters for the buttons. For **ADB terminal**, type the device-side command directly, for example `wm density`. Review it before running it.

| Operation | Android interface | Used by |
| --- | --- | --- |
| Find a pairing service | `_adb-tls-pairing._tcp` | Devices → Detect port while pairing |
| Find a connection service | `_adb-tls-connect._tcp` | Devices → Detect port after pairing and automatic reconnection |
| Authorize and identify this phone | Pairing code, TLS and a temporary local identity check | Devices → Pair and Connect |
| Inspect the active user and profiles | `am get-current-user`, `pm list users` | Advanced ADB and installation checks |
| Read system switches | `settings get global adb_wifi_enabled`, `settings get global low_power` | Wireless debugging and battery saver status |
| Read display geometry | `wm size`, `wm density` | Screen and system, Local ADB controls |
| Preview and restore display settings | Android window manager size and density overrides, defaults and timed rollback | Resolution and density |
| Read system events | `logcat` with the system buffer, a 100-line limit and timestamps | System Logcat |
| Read app events | Android’s local `logcat` with the current process ID and a 150-line limit | KopeLab logcat, available without an ADB connection |
| Run one shell command | ADB execution stream | Local ADB controls → ADB terminal |
| Forward TCP traffic | Local loopback listener and an ADB TCP channel | Local TCP forwarding |
| Request a normal restart | ADB reboot service | Local ADB controls → Restart phone |
| Take one screenshot | `screencap -p` | Advanced → Screenshot |
| Create an installation | `pm install-create` | Local ADB and Termux installation sessions |
| Stream APK parts | `pm install-write` | Base APK and split APKs |
| Finish or abandon a session | `pm install-commit`, `pm install-abandon` | Installation result and cleanup |
| Check installation | `pm list packages` with version codes for user 0 | Installed-version verification |
| Handle XAPK expansion data | Destination checks, directory creation, exclusive file creation, transfer and size checks | Local ADB expansion-file step |
| Use Termux’s ADB client | `adb connect`, `get-state`, `shell -T` and a SHA-256 check of each part | Termux installation method |
| Read CPU counters and clocks | `/proc/stat` and CPU frequency entries | Total CPU, per-core activity and frequencies |
| Read memory data | `/proc/meminfo` and ZRAM statistics | File cache and compressed memory |
| Inspect graphics hardware | GPU driver model, clock and activity entries | GPU details |
| Read heat sensors | Android thermal service | CPU, GPU and surface temperatures |
| List and measure processes | `ps` and per-process counters | Process name, PID, CPU and resident RAM |
| Verify the other phone | Android notification service | First Wi-Fi connection to a remote Android |
| Transfer the scrcpy server | ADB file synchronization | Wi-Fi and USB screen sessions |
| Start the server | Android’s `app_process` launcher | scrcpy 5.1 for the selected session |
| Carry the selected streams | Per-session ADB socket channels | H.264 video, output audio and input events |
| End a connection | Disconnect the selected session and close its streams | Local ADB, remote viewer or USB session |

[Back to the manual index](#kopelab-user-manual) · [Screenshot gallery](GALLERY.md)
