<a id="tutorial-open-wireless-debugging"></a>

# Turn on wireless debugging from a computer

Use Open Wireless Debugging and a USB cable to enable ADB port 5555 on supported Android 5.0+ phones, then connect in adb toolbox.

[README](../../../README.md) · [Help center](README.md) · [FAQs](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Guide contents

- [Before you start](#preparation-title)
- [Download and extract the app](#download)
- [Turn on USB debugging on the phone](#prepare-phone)
- [Run Open Wireless Debugging](#run-tool)
- [Connect the phone in adb toolbox](#connect-in-adb-toolbox)
  - [Connect your own phone](#connect-own-phone)
  - [Connect another phone](#connect-another-phone)
- [Confirm the connection](#connection-check)
- [Common problems](#common-problems)
  - [The app won’t open, or your phone isn’t listed](#computer-usb-problems)
  - [Wireless debugging won’t turn on](#enable-problems)
  - [Debugging is on, but the connection fails or drops](#connection-problems)
  - [Chromebook and Waydroid](#device-debugging-restrictions)

Connect your phone to a computer by USB, then use Open Wireless Debugging to enable ADB port `5555`. You can then unplug the cable and connect in adb toolbox. Your phone must run Android 5.0 or later and support USB debugging.

1. [Choose a version for your computer](#download), then download and extract Open Wireless Debugging.

   [Download v1.0.6 from GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [View the GitHub project](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Connect the phone by USB, then [enable USB debugging and authorize your computer](#prepare-phone).

3. Under **USB devices**, wait for **Ready**, select your phone, and click **Enable wireless debugging**. Unplug when the app confirms it’s on.

4. In adb toolbox, connect to [your own phone](#connect-own-phone) or [another phone](#connect-another-phone) on port `5555`.


adb toolbox requires Android 7.0 or later. For an Android 5 or 6 phone, run adb toolbox on a second phone and follow the [remote connection steps](#connect-another-phone).

<a id="preparation-title"></a>

## Before you start

- Have a computer and a USB cable that can transfer data.
- Keep the phone unlocked so you can see and approve the USB debugging prompt.

<a id="download"></a>

## Download and extract the app

1. Choose x64 for Windows, Apple silicon or Intel for Mac, and x64 or ARM64 for Linux. Extract everything in the ZIP or .tar.xz file into one folder.


[Download v1.0.6 from GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [View the GitHub project](https://github.com/jarhot1992/adb-usb-to-wifi)

Website downloads v1.0.6

- [Download for Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — For x64 PCs running Windows 10 or 11. On Windows 11 ARM64, try running this build in x64 compatibility mode. · 17.0 MiB

  After extracting, open `Open Wireless Debugging.exe`

- [Download for macOS (Apple silicon)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — For Apple silicon Macs running macOS 12 or later. · 13.6 MiB

  After extracting, open `Open Wireless Debugging.app`

- [Download for macOS (Intel)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — For Intel Macs running macOS 12 or later. · 14.8 MiB

  After extracting, open `Open Wireless Debugging.app`

- [Download for Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Requires a Linux desktop, GTK 3, and permission to access USB devices. · 10.5 MiB

  After extracting, open `open-wireless-debugging`

- [Download for Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Requires a Linux desktop, GTK 3, and permission to access USB devices. · 9.2 MiB

  After extracting, open `open-wireless-debugging`

<a id="prepare-phone"></a>

## Turn on USB debugging on the phone

1. Open **Settings → About phone** and find **Build number**. On Samsung Galaxy, go to **About phone → Software information → Build number**. If the menu looks different, search Settings for **Build number**.

   ![Build number is near the bottom of About phone.](../assets/tutorials/t2.webp)

   Build number is near the bottom of About phone.

2. Tap **Build number** seven times. Enter your screen lock PIN or password if prompted. When Android confirms you’re a developer, return to Settings.

3. Go back to **Settings** and open **Developer options**, usually under **System**. If you don’t see it there, search Settings for **Developer options**.

   ![Open Developer options in System settings.](../assets/tutorials/t3.webp)

   Open Developer options in System settings.

4. Scroll to **Debugging** and turn on **USB debugging**. Tap **OK** if Android asks you to confirm.

   ![USB debugging is switched on in Developer options.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   USB debugging is switched on in Developer options.

5. Unlock your phone and connect it to the computer with a USB data cable. Launch **Open Wireless Debugging** from the extracted folder.

6. Check your phone for **Allow USB debugging?** and the computer’s RSA fingerprint. If you recognize the computer you just connected, tap **Allow**.

   If you’ve allowed this computer before, the phone may connect without showing the prompt again. If the app can’t find your phone or still asks for authorization, see [Computer or USB problems](#computer-usb-problems).


- If you’re still waiting for a connection, [check USB authorization and device status](usb-debugging.md#connection-check).
- If USB debugging is missing or grayed out, check the [instructions for your phone’s brand or operating system](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Run Open Wireless Debugging

1. Launch the app from the extracted folder. On Windows, open `Open Wireless Debugging.exe`. On macOS, open `Open Wireless Debugging.app`. On Linux, run `open-wireless-debugging`. If the phone needs authorization, [allow USB debugging](#prepare-phone).

   ![The app shows “Plug in your Android device” until it detects a USB connection.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   The app shows “Plug in your Android device” until it detects a USB connection.

2. Find the phone under **USB devices**. Wait for **Ready**, check the box for that phone, and click **Enable wireless debugging**. If several phones are plugged in, check only the one you want to set up.

   If the phone never shows **Ready**, see [Computer or USB problems](#computer-usb-problems).

   ![Check the box next to your phone, then click Enable wireless debugging in the bottom-right corner.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Check the box next to your phone, then click Enable wireless debugging in the bottom-right corner.

3. While you see **Enabling…**, leave the cable plugged in and wait for confirmation.

   ![Enabling… means wireless debugging is being turned on.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   Enabling… means wireless debugging is being turned on.

4. When the green **Wireless debugging is on** message appears next to your phone, unplug the cable. Some versions show **Wireless debugging enabled**.

   Next, use adb toolbox to [connect your own phone](#connect-own-phone) or [connect another phone](#connect-another-phone).

   ![The phone’s IP address and port appear below the green message.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   The phone’s IP address and port appear below the green message.


<a id="connect-in-adb-toolbox"></a>

## Connect the phone in adb toolbox


<a id="connect-own-phone"></a>

### Connect your own phone

1. Open adb toolbox on the phone you just set up. In **Devices**, tap **Add new device** and choose **Local connection**.

2. Choose **Universal method**, then tap **Continue**. If you see the **Getting started** prompt, tap **OK**, then scroll back to the top. Turn off **Pairing code**.

3. Enter `127.0.0.1` as the address and `5555` as the connection port, then tap **Connect**. Wi-Fi isn’t needed for this connection to your own phone.


<a id="connect-another-phone"></a>

### Connect another phone

1. Connect both phones to the same Wi-Fi network.

2. Note the other phone’s IP address in the computer app. If it isn’t shown there, check the Wi-Fi settings on that phone.

3. Open adb toolbox on your own phone. In **Devices**, tap **Add new device** and choose **Remote connection**.

4. Choose **Universal method**, then tap **Continue**. If you see the **Getting started** prompt, tap **OK**, then scroll back to the top. Turn off **Pairing code**.

5. In **IP address or domain**, enter the IP address you noted. Enter `5555` in **Connection port**, then tap **Connect**. The screenshot uses `192.0.2.10:5555` as an example. Use the actual IP address of the phone you’re connecting to.

   ![Enter the other phone’s IP address and use 5555 for the connection port.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Enter the other phone’s IP address and use 5555 for the connection port.


<a id="connection-check"></a>

## Confirm the connection

1. Return to **Devices** and check that the phone shows **Connected**.

2. Tap the gear next to the phone and choose **Select this device**. When **Device selected** appears, open Terminal.

3. Open **Terminal**. Under **Device list**, tap the device’s name, or switch to its tab if it’s already open. Run `pwd`. If it prints a folder path, even just `/`, the device is responding.

   If the command returns nothing, see [what to do when ADB commands won’t run](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Common problems


<a id="computer-usb-problems"></a>

### The app won’t open, or your phone isn’t listed

#### Your Mac can’t verify the app’s developer

1. Try opening the app once. Then go to **System Settings → Privacy & Security**, click **Open Anyway**, and confirm. If your Mac is managed by work or school, contact your administrator.

- [Apple’s guide to opening apps on your Mac](https://support.apple.com/102445)

#### The phone is missing from the list or still needs USB debugging permission

1. Unlock the phone and check that **USB debugging** is on. If you see **Allow USB debugging?**, tap **Allow**.
2. If the phone still doesn’t appear, unplug and reconnect the cable. Try a different data cable or USB port if needed.


#### Windows still can’t see the phone, or Linux reports a USB permissions error

1. On Windows, install the [USB driver from the phone manufacturer](https://developer.android.com/studio/run/oem-usb). Windows on ARM needs a driver that supports ARM64.
2. For a USB permissions error on Linux, follow [Android’s USB debugging setup instructions](https://developer.android.com/studio/run/device#setting-up) to give your computer account access to the USB device.
3. After installing the driver or fixing permissions, reconnect the USB cable and reopen the app.


#### The list keeps refreshing, or the phone disappears

1. Close any other tools on the computer that are using ADB, then reopen Open Wireless Debugging. If it keeps disconnecting, update the debugging tools on your computer.


<a id="samsung-older-adb-detection"></a>

#### An older version of ADB can’t find a Samsung phone

1. If your computer’s debugging tool comes with ADB, update the tool first. If you installed Google Platform-Tools separately, update to version 36.0.2 or later.

- [Google Platform-Tools release notes](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Wireless debugging won’t turn on

#### The enable button is unavailable

1. If you see **Enabling…**, wait for it to finish. If you still can’t click the button, check that you selected a phone marked **Ready**.


#### Setup fails after you click Enable wireless debugging

1. Read the error next to the device. If the error says **Unauthorized**, check the phone for the debugging prompt and tap **Allow**. If the connection dropped, reconnect the USB cable.
2. Click **Retry** next to the device. If several phones failed, click **Retry failed devices** to try them again together.
3. If your phone runs Android 11 or later and has **Wireless debugging** in Settings, you can also [pair on the phone itself](local-connection.md).


<a id="connection-problems"></a>

### Debugging is on, but the connection fails or drops

#### The computer reports success, but adb toolbox won’t connect

1. For your own phone, check the address and port in the [local connection steps](#connect-own-phone). Make sure **Pairing code** is off.
2. For another phone, compare its IP address and port with the [remote connection steps](#connect-another-phone). Put both phones on the same Wi-Fi network. Guest networks may block connections between devices.


<a id="after-restart"></a>

#### The phone restarted or changed Wi-Fi networks

1. After a restart, you’ll usually need to reconnect the phone over USB and [turn wireless debugging back on](#run-tool) in the computer app.
2. If you only changed Wi-Fi networks, put both phones on the same network and reconnect using the other phone’s new IP address and the same port. As long as the fixed port is still active, you can reconnect without using the computer.


<a id="device-debugging-restrictions"></a>

### Chromebook and Waydroid

<a id="chromebook-144-develop-android-apps-missing"></a>

#### “Develop Android apps” is missing after a Chromebook update

1. Check for updates in **Settings → About ChromeOS**. Then look for **Develop Android apps** in the Linux development environment settings.


<a id="managed-chromebook-adb"></a>

#### ADB is unavailable on a managed Chromebook

1. If your Chromebook is managed by a school or company, ask your administrator whether ADB debugging can be enabled.

- [ChromeOS ADB debugging restrictions](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Another computer can’t find the Chromebook over USB

1. Check the supported models list to see whether your Chromebook supports USB debugging and which port to use. For a network connection, follow the ChromeOS network debugging steps.

- [Chromium’s list of USB debugging models and ports](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [ChromeOS network debugging guide](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### The computer can connect to Waydroid, but the phone can’t

1. With Waydroid’s default network, the phone can’t reach the IP address shown by Waydroid. On the Linux computer running Waydroid, follow the [official connection steps](https://docs.waydro.id/faq/using-adb-with-waydroid).

- [Official Waydroid ADB connection guide](https://docs.waydro.id/faq/using-adb-with-waydroid)

- If debugging is missing or pairing fails, look up [ADB connection and permission problems](device-debugging-restrictions.md) for your model.
- If Android refuses a command after you connect, see [what to check when you get Permission denied](FAQ.md#faq-permission-denied).
