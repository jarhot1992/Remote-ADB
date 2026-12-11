<a id="tutorial-local-connection"></a>

# Connect your own phone

Connect to your own phone without a computer using Wireless debugging on Android 11 or later. Learn where to enter the pairing code and how to reconnect.

[README](../../../README.md) · [Help center](README.md) · [FAQs](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Guide contents

- [Before you start](#preparation-title)
- [Turn on Wireless debugging](#section-1)
- [Enter the pairing code](#section-2)
- [Optional: Use a fixed port when pairing](#tcpip-on-pairing)
- [Optional: Set a fixed port on a connected device](#tcpip-connected-device)
- [Reconnect after a restart](#tcpip-reconnect)
- [Confirm the connection](#connection-check)

If your phone runs Android 11 or later and has **Wireless debugging**, you can pair and connect without a computer. Once the phone shows **Connected** in adb toolbox, select it so you can run a command or open a tool.

If that switch is missing or you’d rather use a computer, see [Turn on wireless debugging from a computer](open-wireless-debugging.md). To keep the same port between connections, follow the steps below for setting a fixed port.

<a id="preparation-title"></a>

## Before you start

- Your phone needs Android 11 or later and **Wireless debugging**.
- Connect your phone to Wi-Fi.
- Allow notifications from adb toolbox so you can enter the pairing code from the notification shade.

Settings can look different depending on your Android version. Use the IP address, ports, and pairing code shown on the device you’re connecting to.

<a id="section-1"></a>

## Turn on Wireless debugging

1. In your phone’s Settings, open **About phone**.

   ![Find About phone in Settings.](../assets/tutorials/t1.webp)

   Find About phone in Settings.

2. Tap **Build number** repeatedly until Android says Developer options are on.

   ![Tap the highlighted Build number several times.](../assets/tutorials/t2.webp)

   Tap the highlighted Build number several times.

3. Go back to **Settings → System → Developer options**. If you don’t see it under **System**, search Settings for **Developer options**.

   ![Open Developer options.](../assets/tutorials/t3.webp)

   Open Developer options.

4. If your phone asks you to enable **USB debugging** or **Allow ADB debugging in charge only mode**, do that first. Then turn on Wireless debugging in the next step.

   ![Find the USB debugging switch under the debugging settings.](../assets/tutorials/t4.webp)

   Find the USB debugging switch under the debugging settings.

5. Open **Wireless debugging** and turn it on.

   ![Turn on Wireless debugging.](../assets/tutorials/t5.webp)

   Turn on Wireless debugging.


<a id="section-2"></a>

## Enter the pairing code

1. In adb toolbox, open **Devices** and tap **Add new device**.

2. Choose **Local connection** and **Shizuku**, then tap **Continue**.

3. Tap **Connect** on the setup screen. **Enable TCP/IP 5555 (recommended)** is on by default. Once you’ve paired and connected, the app will try to use fixed port 5555.

4. If the app asks for local network access, tap **Allow access** and approve the Android prompt. Setup resumes when you return to adb toolbox. You don’t need to tap **Connect** again.

5. If adb toolbox shows **Allow notifications**, tap **OK**. In the Android prompt, tap **Allow**, then tap **Connect** again on the setup screen.

6. When adb toolbox shows **Pair the device with a pairing code**, tap **OK** to open **Wireless debugging** in Settings.

7. Tap **Pair device with pairing code** and leave the dialog open.

   ![The six-digit number in the dialog is the pairing code.](../assets/tutorials/t6.webp)

   The six-digit number in the dialog is the pairing code.

8. Swipe down from the top of the screen and open the **Wireless pairing** notification from adb toolbox. Tap **Enter pairing code**, type the six-digit code, and tap the send icon.

   If you don’t see the notification, [check that notifications are allowed](device-debugging-restrictions.md#pairing-notification-missing). If the code fails right away, [get a new pairing code](device-debugging-restrictions.md#pairing-code-fails).

   ![Type the code in the notification, then tap the send icon.](../assets/tutorials/t7.webp)

   Type the code in the notification, then tap the send icon.

9. When you see **Pairing successful**, go back to **Devices** in adb toolbox and wait for this phone to show **Connected**.

   Paired but still offline? Under **Devices**, check whether the phone shows **Pairing mode** or **TCP/IP wireless mode**, then follow the [steps for that mode](#connection-check).

10. Tap the gear next to the phone and choose **Select this device**. Once you see **Device selected**, [run a command](#connection-check) to check the connection.


<a id="tcpip-on-pairing"></a>

## Optional: Use a fixed port when pairing

1. In **Devices**, tap **Add new device** and choose **Local connection → Shizuku → Continue**.

2. Leave **Enable TCP/IP 5555 (recommended)** on. It’s enabled by default.

3. Tap **Connect** and follow the [notification pairing steps](#section-2). After connecting, the app will try to switch to the fixed port.


- Once the switch to port 5555 succeeds, use that port the next time you connect. You’ll usually need to enable it again after restarting the phone.

<a id="tcpip-connected-device"></a>

## Optional: Set a fixed port on a connected device

1. In **Devices**, tap the gear next to the device and choose **Select this device**.

2. Open the gear menu again and tap **Enable or reset TCP/IP debugging port**.

3. Enter `5555` as the port and confirm.

4. Wait for adb toolbox to reconnect automatically.

5. When the device shows **Connected**, open the gear menu and tap **Select this device** again.


<a id="tcpip-reconnect"></a>

## Reconnect after a restart

1. If you used fixed port 5555, you’ll usually need to enable it again after restarting the phone. If your phone supports Wireless debugging, follow the [notification pairing steps](#section-2). You can also connect the phone to a computer with a USB data cable and follow the [computer setup steps](open-wireless-debugging.md#run-tool).

2. If the switch to a fixed port fails, turn off **Enable TCP/IP 5555 (recommended)** in the pairing setup and follow the [notification pairing steps](#section-2). Keep Wi-Fi and Wireless debugging on, and use the current connection port from the main Wireless debugging screen.

   ![Under IP address & Port, the number after the colon is the connection port.](../assets/tutorials/t21.webp)

   Under IP address & Port, the number after the colon is the connection port.


<a id="connection-check"></a>

## Confirm the connection

1. Open **Terminal**. Under **Device list**, tap the device’s name, or switch to its tab if it’s already open. Run `pwd`. If it prints a folder path, even just `/`, the device is responding.
2. If the command returns nothing, see [what to do when ADB commands won’t run](FAQ.md#faq-command-not-working).

### If you can’t connect

#### Devices shows “Pairing mode”

1. Keep Wi-Fi and Wireless debugging on. Note the IP address and connection port on the main Wireless debugging screen.
2. In adb toolbox, choose **Add new device → Local connection → Universal method → Continue**.
3. Keep **Pairing code** on and turn off **Enable TCP/IP 5555 (recommended)**. The existing pairing is still in use, so you don’t need to enter the code.
4. Enter the IP address and connection port, then tap **Connect**. You can skip **Pair**.
5. If you see `unauthorized`, check the [ADB authorization steps](FAQ.md#faq-unauthorized-device), then [enter a new pairing code](#section-2).

#### Devices shows “TCP/IP wireless mode” on port 5555

1. In **Devices**, tap **Add new device** and choose **Local connection → Universal method → Continue**.
2. Turn off **Pairing code**.
3. Use `127.0.0.1` as the IP address and `5555` as the connection port.
4. Tap **Connect**.

#### The switch to TCP/IP 5555 fails

1. Go back to the Shizuku setup screen and turn off **Enable TCP/IP 5555 (recommended)**.
2. Keep Wi-Fi and Wireless debugging on, then follow [Enter the pairing code](#section-2) to reconnect.

#### The app won’t reconnect after you set a fixed port

1. Tap **Add new device**. Choose **Local connection** for your own phone or **Remote connection** for another device.
2. Choose **Universal method**, tap **Continue**, and turn off **Pairing code**.
3. For your own phone, enter `127.0.0.1`. For another device, enter the IP address shown in that device’s Wi-Fi settings.
4. Enter `5555` as the connection port, then tap **Connect**.
