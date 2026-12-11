<a id="faq"></a>

# FAQs

[README](../../../README.md) · [Help center](README.md) · [Guides](tutorials.md) · [Languages](../README.md)

## FAQ categories

- [Connecting and pairing](#faq-group-connection-and-pairing)
- [Connection problems](#faq-group-connection-troubleshooting)
- [App and tool problems](#faq-group-app-and-tool-troubleshooting)
- [Commands and permissions](#faq-group-commands-and-permissions)
- [Data recovery](#faq-group-data-recovery)
- [Using the tools](#faq-group-features-and-learning)
- [Privacy and security](#faq-group-privacy-and-security)

[Fix ADB connection and permission problems](device-debugging-restrictions.md)

Find your device by brand or model, or troubleshoot the error you see. Get help with missing debugging switches, failed pairing, dropped connections, and permission errors.

<a id="faq-group-connection-and-pairing"></a>

## Connecting and pairing

<a id="faq-connection-methods"></a>

### Which device do you want to connect?

In adb toolbox, open **Devices → Add new device**. Choose **Local connection** to connect the phone running adb toolbox. Choose **Remote connection** for a different device. If you choose to set up wireless debugging from a computer, have a computer and a USB data cable ready.

#### Connect your own phone · Local connection

In adb toolbox, tap **Add new device**, then choose **Local connection**.

[Connect your own phone](local-connection.md#section-1)

##### Shizuku · Recommended

On a phone with **Wireless debugging** (Android 11 or later), open the pairing dialog and enter its code in the adb toolbox notification on that same phone.

[Watch how to pair on your phone](https://youtube.com/shorts/5k7PbHxuu_8)

##### Universal method

Enter the address and port shown on your phone. If you pair manually, keep Settings and adb toolbox open in split screen.

[Watch the local connection walkthrough](https://youtube.com/shorts/ePioznkFEVg)

##### Terminal method

Enter an ADB command in the adb toolbox terminal to connect to this phone.

[Watch how to connect locally from the terminal](https://youtube.com/shorts/PPmwlESYqkw)

#### Connect another device · Remote connection

Put your phone and the other phone, tablet, or TV on the same Wi-Fi network. For an Android car display that supports network debugging, follow the hotspot steps in the car display guide.

[Connect another phone or tablet](remote-connection.md#section-1)

[Connect an Android TV or streaming box](android-tv.md#section-1)

[Connect an Android car display](automotive.md#section-1)

##### Universal method · Recommended

Enter the other device’s address and connection port. If it requires pairing, also enter its pairing port and code.

[Watch the remote connection walkthrough](https://youtube.com/shorts/zF-EuqXL35c)

##### Terminal method

Enter an ADB command in the adb toolbox terminal to connect to the other device.

[Watch how to connect remotely from the terminal](https://youtube.com/shorts/07cEMJ6YHII)

#### Turn on wireless debugging from a computer

Computer setup works on Android 5.0 and later, including Android 11 and later. Your phone needs to support ADB and let you turn on USB debugging. Turn on **USB debugging**, plug the phone into the computer with a USB data cable, and tap **Allow** on the phone if prompted. Once the computer says wireless debugging is on, unplug the cable and choose **Universal method** in adb toolbox. To connect an Android 5 or 6 phone, run adb toolbox on a separate phone with Android 7.0 or later.

[See how to turn on wireless debugging from a computer](open-wireless-debugging.md#download)

For Android’s built-in **Wireless debugging**, get the IP address and **Connection port** from the main screen. Open **Pair device with pairing code** to find the **Pairing port** and six-digit code.

**Can’t find Wireless debugging?** Look in **Developer options** first. If a phone doesn’t have that switch, try turning on wireless debugging from a computer. For a TV, check the Android TV guide to see whether it supports network debugging.

**Paired but can’t connect?** If you’re using Android’s built-in Wireless debugging, make sure it’s still on and check the current connection port on the main screen. When connecting two devices, put them on the same Wi-Fi network. If you’re on a guest network that blocks connections between devices, try your main Wi-Fi network.

<a id="faq-connection-setup"></a>

### What do I need to connect a device?

Look for **Wireless debugging** on the device you want to connect. For another phone, tablet, or TV, put both devices on the same Wi-Fi network. If you’re connecting a car display through your phone’s hotspot, follow the car display guide.

**Pair without a computer.** Use a phone running Android 11 or later that has **Wireless debugging**. Connect it to Wi-Fi before turning on debugging.

For your own phone, see [how to turn on Wireless debugging](local-connection.md#section-1).

For another phone or tablet, see [how to set up debugging on that device](remote-connection.md#section-1).

**Set up from a computer.** You’ll need a computer and a USB cable that can transfer data. This method works on supported Android devices running Android 5.0 or later.

Follow the [USB debugging steps](open-wireless-debugging.md#prepare-phone) to connect the phone to your computer and authorize debugging. Turn on wireless debugging in the computer app, then [enter the address and port in adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**TV or car display.** Check that the device supports ADB, then follow its guide. A **USB debugging** switch alone doesn’t guarantee that the device accepts network connections.

[Connect an Android TV](android-tv.md#section-1)

[Connect an Android car display](automotive.md)

<a id="faq-local-connection"></a>

### How do I connect my own phone?

If your phone supports ADB, you can use a computer to enable port 5555 without a pairing code. This works on Android 5.0 and later, including Android 11 and later. If your phone has a **Wireless debugging** switch, you can also pair right on the phone.

#### On a phone with Wireless debugging

1. Open **Devices** in adb toolbox and tap **Add new device**.
2. Choose **Local connection → Shizuku**, then tap **Continue**.

Use the [guide to connecting your own phone](local-connection.md) to turn on debugging, allow access, and enter the pairing code.

**Set up from a computer.** Follow the [computer setup guide](open-wireless-debugging.md#download) first. On Android 7.0 or later, follow the [local connection steps](open-wireless-debugging.md#connect-own-phone) after setup. For a phone running Android 5 or 6, [connect remotely](open-wireless-debugging.md#connect-another-phone) from another phone.

If the phone is paired but won’t connect, check whether **Devices** shows **Pairing mode** or **TCP/IP wireless mode** under its name. Then follow the [reconnection steps for your own phone](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Can I connect my own phone without a computer?

Yes, if it runs Android 11 or later and has **Wireless debugging**.

1. Connect your phone to Wi-Fi.
2. Follow the [pairing steps for your own phone](local-connection.md).

On Android 10 or earlier, or when the **Wireless debugging** switch is missing, you’ll usually need a computer for setup. Follow the [computer setup steps](open-wireless-debugging.md#prepare-phone). Once the computer confirms debugging is on, unplug the cable and connect from adb toolbox.

If fixed port 5555 is still active, [enter the address and port in adb toolbox](open-wireless-debugging.md#connect-own-phone) to reconnect. After the phone restarts, you’ll usually need to enable the fixed port again.

<a id="faq-wireless-pairing-code"></a>

### Where do I find the wireless pairing code, and where do I enter it?

On the device you want to connect, go to **Developer options → Wireless debugging → Pair device with pairing code** to see the six-digit code. To pair your own phone with **Shizuku**, open the **Wireless pairing** notification and tap **Enter pairing code**. For another phone or tablet, leave its code on screen and enter it in adb toolbox on your phone.

If the computer already confirmed that wireless debugging is on, turn off **Pairing code** in adb toolbox. Use the address and port from the [connection steps](open-wireless-debugging.md#connect-in-adb-toolbox).

[Enter the code from the notification shade](local-connection.md#section-2)

For another phone or tablet, [enter the pairing details manually](remote-connection.md#section-2).

To pair manually on your own phone, put Settings and adb toolbox in split screen. If your phone doesn’t support split screen, use the notification to pair.

If you’re using two phones, leave the pairing dialog open on the other phone while you fill in the form in adb toolbox on yours.

#### Pair your own phone in split screen

1. In adb toolbox, choose **Local connection → Universal method**, then tap **Continue**.
2. Turn on **Pairing code** and turn off **Enable TCP/IP 5555 (recommended)**. Use the connection port from the main **Wireless debugging** screen.
3. Put Settings and adb toolbox in split screen so both stay visible.
4. On your phone’s main **Wireless debugging** screen, note the IP address and connection port.
5. Open the pairing dialog, note the pairing port and code, and leave the dialog open.
6. In adb toolbox, enter the IP address, connection port, pairing port, and code. Keep the pairing dialog open in Settings.
7. Tap **Pair** and wait for **Device paired. You can now connect.** Then tap **Connect**.

Reopening the pairing dialog can change the code and pairing port. Use the numbers in the open dialog.

<a id="faq-wireless-pairing-port"></a>

### Which port do I enter when pairing?

In adb toolbox, fill in **Connection port** with the number after the colon on the main **Wireless debugging** screen. For **Pairing port**, use the number after the colon in the **Pair device with pairing code** dialog.

The connection port may change if you turn Wireless debugging off and on. When reconnecting, use the port shown on the main screen now.

**Using fixed port 5555?** If the port is already enabled, enter `5555` under **Connection port** and turn off **Pairing code**. See the [address example](open-wireless-debugging.md#connect-in-adb-toolbox).

For another phone or tablet, see the [pairing form example](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Connection problems

<a id="faq-connection-troubleshooting"></a>

### Why won’t my device connect after pairing or show up over USB?

If the device is paired but won’t connect, open the main **Wireless debugging** screen on that device. Enter its current IP address and connection port in adb toolbox and tap **Connect**. You only need to pair again if the old pairing no longer works.

**Computer doesn’t detect your phone over USB?** Unlock the phone, turn on **USB debugging**, and tap **Allow** if prompted. Reconnect it with a USB data cable. If it’s still missing from the list, see [USB cable, driver, and permissions checks](open-wireless-debugging.md#computer-usb-problems).

#### The device won’t connect

1. If you use Android’s built-in Wireless debugging, make sure the switch is still on. If you use fixed port 5555, you’ll usually need to enable it again after restarting the phone.
2. For another phone, tablet, or TV, connect both devices to the same Wi-Fi network. Switch networks if your guest Wi-Fi blocks connections between devices.
3. For Android’s built-in Wireless debugging, check the IP address and connection port on the device’s main **Wireless debugging** screen. For fixed port 5555, check them against the [fixed-port connection steps](open-wireless-debugging.md#connect-in-adb-toolbox).

**Want to set up from a computer?** On supported phones running Android 5.0 or later, including Android 11 and later, [turn on wireless debugging from a computer](open-wireless-debugging.md#prepare-phone).

**Did the computer confirm that debugging is on?** You can skip pairing. Check the connection type, IP address, and port against the [steps in adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Did the switch turn off or USB debugging stop in charge-only mode?** Check the [USB debugging settings for your model](device-debugging-restrictions.md#usb-debugging).

If you need to pair again, follow the steps for your device.

Your own phone: [pair through the notification](local-connection.md#section-2).

Another phone or tablet: [pair manually](remote-connection.md#section-2).

If your own phone is still paired, follow the [reconnection steps](local-connection.md#connection-check).

#### The device connects, but a tool shows an error

1. In **Devices**, tap the gear next to the device and choose **Disconnect**.
2. Reconnect, then open the gear menu again and choose **Select this device**.
3. Reopen the tool that showed the error.

If the error comes back, check for an update where you downloaded the app, then reopen it. If you installed it from Google Play, check the [adb toolbox listing](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

Uninstalling may erase data stored in the app. Before reinstalling, save files and settings you need and make sure the original download is still available.

<a id="faq-unauthorized-device"></a>

### Why does ADB say “unauthorized”?

If ADB shows `unauthorized` or mentions `$ADB_VENDOR_KEYS`, the phone you’re connecting usually hasn’t authorized ADB. For USB or fixed-port debugging, unlock the phone and tap **Allow** when prompted. If you paired with a code, remove the old pairing on that phone and pair again.

1. Unlock the phone you want to connect. If it’s plugged in by USB, launch **Open Wireless Debugging** on the computer. If you’re using a fixed port, tap **Connect** in adb toolbox.
2. Tap **Allow** when the phone asks to allow debugging. For a fixed-port connection, check that the device now shows **Connected** in adb toolbox.

If you still see “Unauthorized” after wireless pairing, open **Wireless debugging** on the phone you want to connect, forget the adb toolbox pairing, and pair again.

Your own phone: [pair through the notification](local-connection.md#section-2).

Another phone or tablet: [pair manually](remote-connection.md#section-2).

If the device still shows as unauthorized, you can reset the ADB key in adb toolbox. You may need to reauthorize other devices the next time you connect to them.

#### Reset the ADB key

1. In adb toolbox settings, tap **Reset ADB key**.
2. Pair again or allow the connection on the phone when prompted.

<a id="faq-pairing-client-error"></a>

### What if adb toolbox can’t start the pairing client?

On the phone you want to connect, open **Wireless debugging → Pair device with pairing code**. Leave the dialog open.

1. For another phone, put both phones on the same Wi-Fi network.
2. On the phone you want to connect, turn **Wireless debugging** off and on, then tap **Pair device with pairing code**.
3. Keep the dialog open and try again using the pairing port and code it shows now.

#### No pairing notification on your own phone

1. Allow notifications from adb toolbox in Android Settings.
2. Go back to the connection guide in the app and tap **Connect**.

You can also choose **Universal method** and [enter the pairing details manually](#faq-wireless-pairing-code).

If pairing still fails, check for an update where you downloaded the app, then reopen it and try again. If you installed it from Google Play, check the [adb toolbox listing](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). [Android wireless pairing guide](https://developer.android.com/tools/adb#wireless)

Your own phone: [pair through the notification](local-connection.md#section-2).

Another phone or tablet: [pair the other device manually](remote-connection.md#section-2).

If the code fails as soon as you enter it, or the app keeps looking for the pairing service, follow the [wireless pairing troubleshooting steps](device-debugging-restrictions.md#wireless-pairing).

If you have a computer, you can also [set up wireless debugging over USB](open-wireless-debugging.md#prepare-phone) on a supported phone running Android 5.0 or later. Once it’s on, connect from adb toolbox without pairing again.

<a id="faq-adb-server"></a>

### What if the ADB service won’t start or stops responding?

1. In adb toolbox, open **Devices** and tap **Restart** on the **ADB service** card.
2. Wait until the service shows **Running**, then connect the device.
3. Tap the gear next to the device and choose **Select this device**.
4. Change the **ADB service port** in settings only if the error says the port is already in use.

The **ADB service port** is for the service running on the phone where you opened adb toolbox.

When connecting to a phone or TV, enter the connection port shown on that device.

<a id="faq-unstable-connection"></a>

### What can I do if my ADB connection keeps dropping?

#### Android’s built-in Wireless debugging

1. Check that the phone is still on Wi-Fi and **Wireless debugging** is still on.
2. After changing networks or turning Wireless debugging back on, check the IP address and connection port on its main screen. Enter the updated details in adb toolbox.

**If you already enabled fixed port 5555.** For your own phone, keep using `127.0.0.1:5555`. For another phone, check that phone’s new IP address after switching networks and keep port `5555`.

#### The connection drops when the screen locks or the app goes into the background

1. In adb toolbox settings, tap **Ignore battery optimization** to allow the app to run in the background.
2. If your phone has a separate setting for background apps, allow adb toolbox to run there too, then reconnect.

If you’re connecting to your own phone and TCP/IP 5555 is active, you can turn off Wi-Fi. See [use a fixed port on your own phone](local-connection.md#tcpip-on-pairing).

After restarting the phone, you’ll usually need to enable the fixed port again. If you used a computer, follow the [steps to turn debugging back on](open-wireless-debugging.md#after-restart). If you paired from a notification, follow the [steps to reconnect your own phone](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### What if the connection stalls or a command hangs?

#### The app stays on “Connecting”

1. If you paired with a code, check that **Wireless debugging** is on and confirm the IP address and connection port on its main screen. For a fixed port, make sure it’s still active. You’ll usually need to enable it again after a restart.
2. For another phone, make sure both phones are on the same Wi-Fi network and reconnect.

#### The device is connected, but a command returns nothing

1. Open **Terminal** and choose a session that isn’t running another command.
2. Enter `pwd` to see the current folder.

If `pwd` prints a folder path, the connection is working. Your original command may still be running.

If `pwd` returns nothing, follow the [steps to reconnect and retry a command](#faq-command-not-working).

Commands that scan many files or produce a lot of output can take time. Commands such as live logs keep running until you stop them.

<a id="faq-multiple-devices"></a>

### How do I choose between several devices or emulators?

In **Devices**, use **Select this device** on the phone, TV, or emulator that should receive your commands. Look for **Device selected** before returning to the tool.

1. Open **Devices** in adb toolbox. If the device is missing, tap **Refresh device list**.
2. Find the device, tap the gear on the right, and choose **Select this device**.
3. Once you see **Device selected**, return to the terminal and enter your command.

If you’re using ADB from a computer terminal, use the device’s serial number to specify which device should receive the command.

[Device selection examples](#r7-adb-设备选择命令) · [Android ADB documentation](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### ADB commands for selecting a device

If you only need to enable TCP/IP 5555, open [Open Wireless Debugging](open-wireless-debugging.md), select the phone, and click **Enable wireless debugging**. The app comes with ADB. The examples below show how to select a device manually.

Run these commands on your computer. If you don’t have ADB, get the package for your computer from the [official Platform-Tools download page](https://developer.android.com/tools/releases/platform-tools) and extract it.

Open a terminal in the extracted `platform-tools` folder.

In Windows PowerShell, replace `adb` at the start of each command with `.\adb`. On macOS or Linux, use `./adb`. Leave the rest of the command as shown.

1. Enter the following command to see your device list.

   ```sh
   adb devices
   ```

   This example lists a phone, a TV, and an emulator. Use the serial number shown on your own computer.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Find the device and copy the identifier from the first column. The second column reads `device` when it’s connected. In this example:

   `R58N123ABCD` is a phone connected by USB.

   `192.168.1.50:5555` is a TV connected over Wi-Fi.

   `emulator-5554` is an Android emulator running on your computer.

   Use the identifier and port from your own device list.

3. Before running either example, replace the identifier after `-s` with the one you copied.

   Check the phone’s Android version

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Check the TV’s Android version

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Read the version number returned by the command.

   Example output

   ```text
   14
   ```

   Here, `14` means the selected device is running Android 14. Your device may show a different version.

The `-s` option selects a device for one command at a time. Include `-s DEVICE_ID` in each subsequent command.

If the list shows `unauthorized`, see [how to authorize the device](#faq-unauthorized-device).

If the list shows `offline`, see [connection troubleshooting](#faq-connection-troubleshooting) and reconnect.

<a id="faq-group-app-and-tool-troubleshooting"></a>

## App and tool problems

<a id="faq-app-not-working"></a>

### Why won’t adb toolbox open or work?

#### The app won’t open or keeps crashing

1. Check for an update where you downloaded the app. If you installed it from Google Play, open the [adb toolbox listing](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Reopen the app.

If an update doesn’t help, try reinstalling. Uninstalling may erase app data. First save any files and settings you need, and check that you can still download the app from the same place.

#### The app opens, but a tool doesn’t work

1. Open **Devices** and check that the device you want shows **Connected**.
2. If it isn’t connected, use the [connection checklist](#faq-connection-setup) to check debugging settings, the IP address, and the port.
3. Tap the gear next to the device and choose **Select this device**.
4. If only one tool shows an error, see [what to do when a tool shows an error](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### Why won’t the tools open if the device shows “Connected”?

In **Devices**, open the gear menu next to the connected phone or TV and choose **Select this device**. Open the tool once you see **Device selected**. If it still won’t load, reconnect and try again.

1. In **Devices**, tap the gear next to the device and choose **Disconnect**.
2. Reconnect the device, then choose **Select this device** from its gear menu.
3. Reopen the tool.

If terminal commands work and only one tool won’t open, see [what to do when a tool shows an error](#faq-tool-errors).

Some tools need access to device information or system features. A working connection doesn’t grant permission for every action.

If you see an ADB permission error, look up the error in the [debugging permissions guide](device-debugging-restrictions.md#adb-permissions).

<a id="faq-tool-errors"></a>

### What should I do if a tool shows an error?

1. In **Devices**, find the device you want and check that it shows **Connected**.
2. Tap the gear on the right and choose **Select this device**.
3. Reopen the tool and repeat the action. Copy the full error or take a screenshot.
4. If it happens again, note the phone model, Android version, app version, and what you tapped just before the error. Include the full error in your report.
5. Before sharing a screenshot, cover up pairing codes and other private information.
6. Send the report from **Feedback** in the app or email `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### Why does the app keep opening Android’s App info screen?

Check for an update where you downloaded the app, then reopen it. If you installed it from Google Play, use the [adb toolbox listing](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### App info opens when you open a file or save a screenshot

1. On your phone, go to **Settings → Apps**, find adb toolbox, and check its file permissions.
2. On Android 11 or later, search Settings for **All files access** and allow it for adb toolbox. On older Android versions, allow storage access.
3. Return to adb toolbox and try opening the file or saving the screenshot again.

If **App info** opens every time you start the app and you aren’t told which permission is needed, use the in-app feedback option to describe what happened before the screen opened.

<a id="faq-libfs-error"></a>

### What if `lib/arm/libfs.so` can’t be accessed or found?

Read the full error that mentions `lib/arm/libfs.so`. Note whether it appeared when the app opened or after you ran a command.

1. Check for an update where you downloaded the app. If you installed it from Google Play, open the [adb toolbox listing](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). After updating, reopen the app and try again.
2. If this came from a command you entered, check whether it refers to a path from an older version of the app and whether the file still exists there.
3. If it keeps happening, send the full error, app version, and the steps that led to it through in-app feedback.

<a id="faq-storage-permission"></a>

### Why does adb toolbox need access to files on my phone?

adb toolbox needs access to your phone’s storage to browse local files, save files from another device, or save screenshots.

On Android 11 and later, Android asks for **All files access**. On older versions, allow storage access when prompted.

This permission applies to storage on the phone running adb toolbox. On another phone, file access depends on that phone’s system permissions. Other apps’ private folders stay protected. [Android shared storage permissions](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Why is adb toolbox on my phone?

1. Open **Settings → Apps**, find adb toolbox, and open **App info**.
2. Look for the installation source or **App details**. If there’s a link to an app store, open it and check the app name and developer.

The app may have been installed when you transferred data from another phone or restored a backup. The app name alone can’t tell you who installed it. If you don’t need it, you can uninstall it in Android Settings.

<a id="faq-group-commands-and-permissions"></a>

## Commands and permissions

<a id="faq-command-not-working"></a>

### The device is connected. Why won’t ADB commands run?

#### Check the connection first

1. Open **Devices** in adb toolbox and check that the device you want shows **Connected**.
2. Tap the gear next to the device and choose **Select this device**.
3. Open **Terminal**. Under **Device list**, tap the device’s name, or switch to its tab if it’s already open. If you don’t see the list, tap the home icon. Run `pwd`.

If `pwd` prints a folder path, the terminal is responding. Check the spelling, path, and permissions in your original command.

#### If the command returns nothing

1. Go back to **Devices**, tap the gear next to the device, and choose **Disconnect**.
2. Open the gear menu again, choose **Select this device**, and wait for **Device selected**.
3. Go back to that device’s terminal and enter `pwd` again.

For an ADB permission error, see [debugging permissions for your device](device-debugging-restrictions.md#adb-permissions). If the error says the file doesn’t exist, check that it’s on the connected device and that the path is right.

<a id="faq-command-errors"></a>

### Why did a command fail or return the wrong result?

1. Check the selected device in **Devices**. Your own phone and another device may have different files, Android versions, and permissions.
2. If the command can’t find a file, check that it’s on the device you connected to and verify its name and full path.
3. If you see a permission error, check whether the command needs to read another app’s private files or change a protected setting.

Use the full path to the file on that device, such as `"/sdcard/Download/My File.txt"`. Replace it with your actual path. If the path contains spaces, put quotes around the whole path.

Some commands work only on particular Android versions or models. Check what a command does before running it if it can delete files or change system settings.

<a id="faq-permission-denied"></a>

### What should I do if a command says `Permission denied`?

`Permission denied` means Android blocked the action on the device you’re connected to. Check what the command was trying to do: read another app’s files, run a script, or change a system setting.

#### Reading another app’s private files

1. Android protects these files. Open the original app on the device that holds them and look for an **Export** or **Share** option.
2. If the option is available, save the files to a regular folder such as **Downloads**, then return to adb toolbox.

**Running a script.** Android doesn’t allow direct execution from shared storage (`/sdcard`). See [how to run a script from the ADB temporary directory](#faq-sdcard-execute-permission).

**Changing system settings.** Some actions are available only to Android itself or to apps with specific permissions.

If the error is related to an additional ADB setting on your phone, check the [debugging settings for your model](device-debugging-restrictions.md#adb-permissions). Other apps’ private files and protected system functions remain restricted.

<a id="faq-stdin-error"></a>

### Why does `sh: <stdin>` say a file is missing or can’t be opened?

1. Check the spelling of the command and file name.
2. Make sure the file is on the device you connected to.
3. If the file name alone doesn’t work, use the full path, for example `/sdcard/Download/filename`. Replace it with the file’s actual location.
4. If the file exists but you still can’t access it, check whether the command is allowed to read it.

`<stdin>` means the shell read the command from the terminal. The rest of the error tells you whether the file is missing or can’t be read.

<a id="faq-sdcard-execute-permission"></a>

### Why can’t I make a script in `/sdcard` executable?

`/sdcard` is the phone’s shared storage. Android blocks direct execution of scripts and programs from this location. `chmod +x` can’t change that restriction.

#### Run a shell script you trust

1. In adb toolbox, open the terminal for the device that holds the script. This example uses `example.sh` in that device’s **Downloads** folder.
2. Enter `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` to copy the script to the ADB temporary directory. Use the actual path to your script. If a file with the same name already exists there, use a different destination name before trying again.
3. After copying, enter `sh "/data/local/tmp/example.sh"`. If you changed the destination name, use that name here too.

If copying fails with a permission error, check that you can read the script and that the device lets ADB write to the temporary directory. If the script starts and then reports a permission error, check which command Android blocked.

<a id="faq-slow-commands"></a>

### Why are my commands slow?

1. In **Terminal**, enter `pwd` in a session that isn’t running anything else. It prints the current folder.
2. If `pwd` is slow too, disconnect and reconnect. If you’re connecting another phone or a TV, also check that both devices have a stable Wi-Fi connection.
3. If only one command is slow, check whether it’s scanning lots of files or printing a large amount of output.

Commands such as live logs keep running until you stop them.

<a id="faq-group-data-recovery"></a>

## Data recovery

<a id="faq-deleted-files"></a>

### Can I recover deleted files?

adb toolbox can’t recover deleted files. **Pull** can only copy files the device can still read.

Start by checking the trash and any backups. If you don’t know where to find your backups, ask the phone manufacturer.

#### Photos and videos

1. Open **Recently deleted** or **Trash** in your gallery app. In Google Photos, go to **Collections → Trash**.
2. Select the photos or videos you want and tap **Restore**. [Restore photos in Google Photos](https://support.google.com/photos/answer/9343482)

#### Documents and downloads

1. Open the app you used to delete the file and look for its trash. In Files by Google, open the menu in the upper-left corner and tap **Trash**.
2. Select the file and tap **Restore**. Files deleted from a terminal usually don’t go to the app’s trash. [Restore files in Files by Google](https://support.google.com/files/answer/10607740)

If the trash is empty, look for a copy in a cloud backup, on a computer, or on a memory card.

A factory reset erases the data currently on the phone and won’t bring back deleted files.

<a id="faq-sms-and-chat-recovery"></a>

### Can I recover texts or chat messages?

adb toolbox can’t recover deleted texts or chat messages. Check for backups made by Android or by the app that stored the messages.

#### Text messages

1. Ask the phone manufacturer where to find text message backups for your model and how to restore them.
2. If you used Google backup, search Android Settings for **Backup** and check whether it includes SMS and MMS.
3. Check what the backup contains and how to restore it before you start. [Back up and restore Android data](https://support.google.com/android/answer/2819582)

If restoring a backup requires a reset, keep in mind that resetting erases local data. Check your backup before deciding whether to reset.

#### Chat messages

1. In the original messaging app, look for **Backup**, **Transfer**, or its official recovery instructions.
2. Check which account was used for the backup and when it was made.
3. Find out whether restoring will replace your current messages. Save any recent messages you need first.

<a id="faq-group-features-and-learning"></a>

## Using the tools

<a id="faq-capabilities"></a>

### What can I do with adb toolbox?

Connect and select a phone, tablet, or TV to run commands, view logs, manage apps, and transfer files. You can also take screenshots, control a TV, enter text, or check CPU, memory, and battery status.

Available tools depend on the device model, its Android version, and the permissions Android grants.

<a id="faq-photos-and-videos"></a>

### Can I view pictures and videos on another device?

You can play videos right in your browser without downloading them first.

1. In **Devices**, connect to the device that has the pictures or videos and choose **Select this device**.
2. Open **Device files** and go to the folder with the pictures or videos. The list shows thumbnails for images and videos.
3. Tap a picture’s file name to preview it. For a video, tap its file name, then tap Play in the browser.

If a video won’t play, check whether your browser supports its format. To save a picture or video to your phone, use **Pull from device**.

#### Save a picture or video to your phone

1. Go to **Settings → Local files → Default pull folder**. Open the destination folder and tap **Set as default pull directory**.
2. Go back to **Device files**, find the file, tap the three dots beside it, and choose **Pull from device**.
3. When the app confirms the file was saved, open the folder you chose in your phone’s file manager.

<a id="faq-scheduled-screenshots"></a>

### Can I take a screenshot on a timer or at regular intervals?

Yes. Select the device, open **Screenshot**, and choose **Delayed screenshot** for one image or **Loop screenshot** for repeated captures. The images go to your screenshot save folder.

#### Delayed screenshot

1. Choose a **Screenshot save folder** in Settings.
2. Select the device you want to capture and open **Screenshot**. From its menu, tap **Delayed screenshot**. If Android asks for file access, tap **Allow**.
3. Enter a delay from 1 to 60 seconds and tap the check mark in the upper-right corner to start the timer. When it finishes, look in the folder you chose.
4. When capturing your own phone, you can switch to the app you want to capture. Leave the screenshot tool open.

#### Loop screenshot

1. In the **Screenshot** menu, tap **Loop screenshot**. Enter an interval from 1 to 60 seconds and tap the check mark in the upper-right corner. Each image is saved in the screenshot folder.
2. Keep the device connected. When you’re done, tap the stop icon at the bottom right of the screenshot tool.

If the tool asks you to pick a folder first, choose one, then tap **Delayed screenshot** or **Loop screenshot** again. Keep the device connected and selected while the timer runs. The timer keeps going when you switch pages. Tap the stop icon or close the screenshot tool to end it.

<a id="faq-shell-profiles"></a>

### How do I use command history and shell profiles?

#### Rerun a command

1. In the **Terminal** toolbar, tap the clock icon to see command history.
2. Tap a command to put it in the input field. It won’t run until you send it.
3. Check the selected device and the paths and arguments in the command before you run it.

#### Use a saved profile

1. In **Settings → Environment variables**, save variables, command aliases, or `PATH`. The `PATH` variable tells the shell which folders to search for commands.
2. Return to the terminal, expand the toolbar, and tap the terminal-shaped profile icon to open **Apply environment variables**.
3. Choose the local or remote profile. Wait for adb toolbox to confirm it applied the profile, then enter your command.

After switching devices, check that the paths in your command exist on the newly selected device.

<a id="faq-apk-backup-and-installation"></a>

### How do I save or install an APK?

To copy an app’s installation files, open its details and tap **Pull this app**. To install a standalone APK, open it in your phone’s file manager.

Tapping an APK in adb toolbox shows a message and opens the file actions menu. [Google Play’s policy on app installation permissions](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Save an app installer

1. In **Devices**, select the device that has the app. Open **Apps**, then open that app’s details.
2. Tap **Pull this app**. If your phone asks for file access, allow it. If you haven’t set a save folder, choose one when prompted.
3. When the app confirms the file was saved, open the path shown in your phone’s file manager.

An installer contains the files needed to install the app. Chats, accounts, and settings need a separate backup through the original app or Android. [Back up and restore Android data](https://support.google.com/android/answer/2819582)

Some apps use several APK files. Saving only one may leave you with an incomplete installer. Install the app from its original store or ask its publisher for a complete installer for your device. [About Android app bundles](https://developer.android.com/guide/app-bundle/)

#### Install a standalone APK

1. Check that you trust the source. On the device where you want to install the app, open the APK in Android’s file manager.
2. Follow the prompts in the Android installer. If the app is on Google Play, you can also install it from there.

<a id="faq-battery-simulation"></a>

### What can I do with battery simulation?

Battery simulation temporarily changes the battery level or charging status that Android reports. For example, set a low level to see whether Android shows a low-battery warning. It doesn’t change the actual charge or start or stop charging.

1. Select the device, open **Battery**, and tap **Start battery simulation**.
2. Set a simulated battery level or charging status, then check how Android responds.
3. When you’re done, tap **Restore real battery status**. The Battery page will show the current level and charging status again.

<a id="faq-learn-adb"></a>

### Where can I learn about ADB?

Start with the [official Android ADB guide](https://developer.android.com/tools/adb).

It covers Wi-Fi connections, listing and selecting devices, and running shell commands.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Privacy and security

<a id="faq-suspicious-device"></a>

### What should I do if I suspect malware or unwanted monitoring on my phone?

1. Contact the phone manufacturer. Tell them the model and what you noticed so they can help you check the device.
2. If your phone has Google Play, tap your profile picture in the store, go to **Play Protect → Settings**, and turn on app scanning. [Android security help](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Check for security updates in Android Settings.
4. If you notice an unfamiliar sign-in, use another trusted device to review security activity and signed-in devices for the affected account. For a Google Account, check its security settings.

If you can’t sign in, use the account provider’s official recovery steps. [Secure a Google Account](https://support.google.com/accounts/answer/6294825)

If you need to reset the phone, save important data first. Check that you can open the backup and sign in to the account already on the phone.

A factory reset erases local data. [Before a factory reset](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### Can adb toolbox unlock my phone if I forgot my PIN, pattern, or password?

adb toolbox can’t recover or bypass a screen-lock PIN, pattern, or password. Android checks it even when you use the app’s **Unlock screen** action.

Ask the phone manufacturer for the official steps for your model. [Android screen lock help](https://support.google.com/android/answer/7663172)

If the manufacturer recommends a reset, go through the checks below first. A reset erases local data, and the phone may ask you to verify the account already on it.

#### Before you reset

1. Check for a backup. Restoring some backups requires the original screen lock.
2. On another device, make sure you can sign in to the account already on the phone.
3. If you changed your Google Account password recently, Google recommends waiting 24 hours before resetting the phone.
4. Once you’ve checked your backup and account, decide whether to follow the manufacturer’s reset instructions. [Before a factory reset](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### What data does adb toolbox collect?

The app records usage information, such as page visits. It also collects reports about crashes and freezes to help us diagnose problems.

These services may process details such as your IP address, device model, Android version, and app version. They may use the IP address to estimate your general location.

If you send feedback, the report includes what you enter and any files you attach.

See the [privacy policy](https://nextaix.com/droidkit/privacy) for details on what advertising and other third-party services process, how they use the data, and how to contact us.

<a id="faq-tracking-components"></a>

### Why did a scanner flag tracking components?

Scanners sometimes classify advertising, analytics, and diagnostics components as trackers.

**Advertising** components load and display ads.

**Analytics** show how people use pages and features.

**Diagnostics** help investigate crashes, freezes, and unresponsive screens.

For more on the data these services process, see the [adb toolbox privacy policy](https://nextaix.com/droidkit/privacy) and [Firebase’s crash and ANR documentation](https://firebase.google.com/docs/crashlytics/troubleshooting).

<a id="faq-malware-check"></a>

### Is adb toolbox malware?

adb toolbox is a debugging tool for Android devices you’re authorized to manage. If you’re unsure about the copy installed on your phone, check where it came from.

1. Open **Settings → Apps**, find adb toolbox, and open **App info**. Look for the installation source or **App details**.
2. Compare the developer and app information with the [official adb toolbox store listing](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

<a id="faq-phone-monitoring"></a>

### Can adb toolbox monitor someone else’s phone?

The app has no hidden monitoring feature. Get the owner’s permission before connecting, then enable debugging and allow the connection on that phone.

<a id="faq-unauthorized-access"></a>

### Can adb toolbox break into someone else’s device?

adb toolbox can’t bypass someone else’s lock screen or account verification. The phone must allow debugging before you can connect. If you forgot your own passcode, ask the phone manufacturer for help.
