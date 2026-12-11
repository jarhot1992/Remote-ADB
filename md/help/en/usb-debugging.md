<a id="tutorial-usb-debugging"></a>

# Enable USB debugging on Android

Find Build number, enable USB debugging, and authorize your computer on Android. Includes full screenshots and fixes for unauthorized or missing devices.

[README](../../../README.md) · [Help center](README.md) · [FAQs](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Guide contents

- [Before you start](#preparation-title)
- [Enable Developer options](#enable-developer-options)
- [Turn on USB debugging](#turn-on-usb-debugging)
- [Connect and authorize the computer](#authorize-computer)
- [Verify the USB connection](#connection-check)
- [Fix USB debugging problems](#troubleshoot-usb-debugging)

To run ADB commands from a computer, turn on USB debugging on your Android phone and allow that computer to connect.

<a id="preparation-title"></a>

## Before you start

- A USB cable that supports data transfer.
- An Android phone and a computer you trust.

<a id="enable-developer-options"></a>

## Enable Developer options

1. Open **Settings → About phone** and find **Build number**. On Samsung Galaxy, go to **About phone → Software information → Build number**. If the menu looks different, search Settings for **Build number**.

   ![Build number is near the bottom of About phone.](../assets/tutorials/t2.webp)

   Build number is near the bottom of About phone.

2. Tap **Build number** seven times. Enter your screen lock PIN or password if prompted. When Android confirms you’re a developer, return to Settings.


- [Android’s guide to Developer options](https://developer.android.com/studio/debug/dev-options) lists the Build number location on more devices.

<a id="turn-on-usb-debugging"></a>

## Turn on USB debugging

1. Go back to **Settings** and open **Developer options**, usually under **System**. If you don’t see it there, search Settings for **Developer options**.

   ![Open Developer options in System settings.](../assets/tutorials/t3.webp)

   Open Developer options in System settings.

2. Scroll to **Debugging** and turn on **USB debugging**. Tap **OK** if Android asks you to confirm.

   ![USB debugging is switched on in Developer options.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   USB debugging is switched on in Developer options.


<a id="authorize-computer"></a>

## Connect and authorize the computer

1. Unlock the phone and connect it to the computer with a USB data cable. On the computer, launch **Open Wireless Debugging** or run `adb devices` if you already have ADB installed.

2. When **Allow USB debugging?** appears on the phone, check that it’s for the computer you just connected, then tap **Allow**. The prompt includes the computer’s RSA fingerprint.


<a id="connection-check"></a>

## Verify the USB connection

1. In Open Wireless Debugging, find your phone under **USB devices**. A **Ready** status confirms the USB connection. You can then [enable ADB port 5555 from your computer](open-wireless-debugging.md#run-tool).

2. If you have Android Platform Tools installed, run `adb devices`. If the command isn’t found, open a terminal in the Platform Tools folder. Run `.\adb.exe devices` in Windows PowerShell or `./adb devices` on macOS or Linux. Look for your phone’s serial number followed by `device`. The [ADB command reference](https://developer.android.com/tools/adb) explains the device list.


<a id="troubleshoot-usb-debugging"></a>

## Fix USB debugging problems


- **The switch is missing or grayed out.** Make sure Developer options is enabled, then [check the settings for your device’s brand or system](device-debugging-restrictions.md#device-brands).
- **No authorization prompt appears.** Unlock the phone, open the desktop app, and reconnect the cable. A **Ready** or `device` status means the computer is already authorized.
- **ADB shows `unauthorized`.** Check the phone and tap **Allow**. If ADB still shows `unauthorized`, tap **Revoke USB debugging authorizations** in Developer options, then reconnect. This revokes USB debugging access for every computer. Allow the connection again when prompted.
- **The computer doesn’t detect the phone.** Try another USB data cable or connect directly to a different USB port. If it still doesn’t appear, [check USB drivers and permissions](open-wireless-debugging.md#computer-usb-problems).
