<a id="tutorial-remote-connection"></a>

# Connect another phone or tablet

Connect to another Android phone or tablet over Wi-Fi. Find its pairing code and ports for the first connection, or reconnect if it’s still paired.

[README](../../../README.md) · [Help center](README.md) · [FAQs](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Guide contents

- [Before you start](#preparation-title)
- [Turn on Wireless debugging on Android 11 or later](#section-1)
- [Enter the pairing details and connect](#section-2)
  - [Reconnect a device that’s already paired](#already-paired)
- [Turn on wireless debugging from a computer (Android 5.0 or later)](#section-3)
- [Confirm the connection](#connection-check)

First, turn on debugging on the Android phone or tablet you want to connect. On your own phone, connect to it over Wi-Fi in adb toolbox. Once the other device shows **Connected**, open its gear menu and choose **Select this device**.

If the other device has **Wireless debugging**, [connect with a pairing code](#section-1). If the switch is missing or you want to use a computer, see [Turn on wireless debugging from a computer](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Before you start

- Connect both devices to the same Wi-Fi network. Guest networks may block connections between devices.
- On the other device, open **Settings → About phone** or **About tablet** to check the Android version. Check whether it has **Wireless debugging**.

Settings can look different depending on your Android version. Use the IP address, ports, and pairing code shown on the device you’re connecting to.

<a id="section-1"></a>

## Turn on Wireless debugging on Android 11 or later

1. On the other phone or tablet, open Settings, then **About phone** or **About tablet**.

   ![On the phone you want to connect, open About phone.](../assets/tutorials/t1.webp)

   On the phone you want to connect, open About phone.

2. Tap **Build number** repeatedly until Android enables Developer options.

   ![Tap Build number several times.](../assets/tutorials/t2.webp)

   Tap Build number several times.

3. Go back to Settings and open **Developer options**. If you don’t see it, search Settings for it.

   ![Open Developer options.](../assets/tutorials/t3.webp)

   Open Developer options.

4. Open **Wireless debugging**. Turn on **USB debugging** as well if the phone asks you to.

   ![USB debugging and Wireless debugging are both in Developer options.](../assets/tutorials/t4.webp)

   USB debugging and Wireless debugging are both in Developer options.

5. Turn on Wireless debugging. Note the IP address and connection port on its main screen.

   ![Use the IP address and connection port shown under IP address & Port.](../assets/tutorials/t5.webp)

   Use the IP address and connection port shown under IP address & Port.


<a id="section-2"></a>

## Enter the pairing details and connect


### Pair a new device or pair it again

1. On the other phone or tablet, tap **Pair device with pairing code**. Note the pairing port and code, and leave the dialog open.

2. On your own phone, open adb toolbox, go to **Devices**, and tap **Add new device**.

3. Choose **Remote connection** and **Universal method**, then tap **Continue**.

4. Turn on **Pairing code** and turn off **Enable TCP/IP 5555 (recommended)**. Use the connection port you just noted.

5. In adb toolbox on your phone, enter the other device’s IP address and **Connection port** from its **Wireless debugging** screen. Then enter the **Pairing port** and six-digit code from the pairing dialog. Keep the dialog open on the other device while you fill in the form on your phone.

   ![Use the connection port from the main Wireless debugging screen and the pairing port from the pairing dialog.](../assets/tutorials/t9.webp)

   Use the connection port from the main Wireless debugging screen and the pairing port from the pairing dialog.

6. On your own phone, tap **Pair** and wait for **Device paired. You can now connect.** Then tap **Connect** on the same screen.

   If pairing fails, [reopen the pairing dialog to get a new code](device-debugging-restrictions.md#pairing-code-fails).

7. Return to **Devices** and check that the other device shows **Connected**. If it won’t connect after pairing, see [how to reconnect a paired device](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### Reconnect a device that’s already paired

1. On the other device’s main **Wireless debugging** screen, check its current IP address and connection port.

2. In adb toolbox, choose **Add new device → Remote connection → Universal method → Continue**.

3. Keep **Pairing code** on and turn off **Enable TCP/IP 5555 (recommended)**. Enter the IP address and connection port. You don’t need to enter a new pairing code.

4. Tap **Connect**. If you see `unauthorized`, follow the [ADB authorization steps](FAQ.md#faq-unauthorized-device) before pairing again.


- If either device changed Wi-Fi networks or the other device restarted, reconnect with [the current address and port](device-debugging-restrictions.md#adb-reconnect-after-network).
- If the device shows as unauthorized, see [how to authorize it](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Turn on wireless debugging from a computer (Android 5.0 or later)

1. With a USB data cable, [set up wireless debugging from a computer](open-wireless-debugging.md), then connect in adb toolbox. This also works on ADB-capable phones running Android 11 or later. The computer app includes ADB, and you can complete the setup without running commands.


[Guides](open-wireless-debugging.md)


<a id="connection-check"></a>

## Confirm the connection

1. In **Devices**, find the phone or tablet you just connected.
2. Tap the gear next to its name, then tap **Select this device**. Wait for **Device selected** before opening a tool.
3. Open **Terminal**. Under **Device list**, tap the device’s name, or switch to its tab if it’s already open. Run `pwd`. If it prints a folder path, even just `/`, the device is responding.
4. If the command returns nothing, see [what to do when ADB commands won’t run](FAQ.md#faq-command-not-working).
5. To watch a video from the other device, [find it in Device files and play it in your browser](FAQ.md#faq-photos-and-videos) without downloading it first.

### If you can’t connect

#### The device won’t connect after turning Wireless debugging back on

1. Check the connection port on the main **Wireless debugging** screen again. It may have changed.
2. Enter the current connection port in adb toolbox and tap **Connect**. If your pairing is still valid, you don’t need to pair again.

#### The wireless connection set up by the computer stops working after a phone restart

1. Reconnect the phone to the computer with a USB data cable.
2. On the computer, reopen [Open Wireless Debugging](open-wireless-debugging.md#run-tool). Allow debugging on the phone, then select the phone in the computer app and click **Enable wireless debugging**.
