<a id="how-to-open-mobile-adb"></a>

# How to Enable Mobile ADB: USB and TCP/IP Setup

Prepare your phone for the legacy app's traditional ADB connection, using a PC to enable the TCP/IP listener.

## Easier Setup with the Desktop Tool (Android 5.0+)

[Open Wireless Debugging (ADB USB to Wi-Fi)](https://github.com/jarhot1992/adb-usb-to-wifi) lets you turn on wireless ADB from Windows, macOS, or Linux without typing commands. You'll need a USB data cable and a phone with USB debugging turned on.

Follow the [setup guide](https://nextaix.com/adb-help/tutorials/open-wireless-debugging), then [connect in the app](connectADB4x_13.md#connect-after-using-the-desktop-tool) on port `5555` with pairing turned off. The connection guide also explains which Android versions you can use. Android 11+ wireless pairing uses separate ports shown in Settings.

To set up ADB manually, follow the steps below.

<a id="1-different-models-of-phones-may-be-slightly-different"></a>
<a id="2-this-tutorial-requires-a-pc"></a>

## Before You Begin

- **A PC is required**, with ADB available in its terminal or PowerShell.
- Menu names and the location of Developer options can differ between phone models.
- The original connection guide documents Android 4.x–Android 13; its index also lists Android 14. These screenshots illustrate the original workflow rather than every manufacturer's menus.

## Steps

1. Open the phone's **Settings** app.
2. Tap **About phone**.

   <img src="./../image/openMobileAdb/01.png" width="270" height="480" alt="About phone in Android Settings">

3. Tap **Build number** repeatedly until developer mode is enabled.

   <img src="./../image/openMobileAdb/02.png" width="270" height="480" alt="Build number in device information">

   <img src="./../image/openMobileAdb/03.png" width="270" height="480" alt="Developer mode enabled">

4. Open **System**.

   <img src="./../image/openMobileAdb/04.png" width="270" height="480" alt="System settings">

5. Open **Developer options**.

   <img src="./../image/openMobileAdb/05.png" width="270" height="480" alt="Developer options entry">

   <img src="./../image/openMobileAdb/06.png" width="270" height="480" alt="Developer options screen">

6. Enable **USB debugging**.

   <img src="./../image/openMobileAdb/07.png" width="270" height="480" alt="USB debugging switch">

7. Tap **OK** to confirm.

   <img src="./../image/openMobileAdb/08.png" width="270" height="480" alt="Confirm USB debugging">

8. If your phone offers it, enable **Allow ADB debugging in charge only mode**. This step is optional.
9. Connect the phone to the PC with a USB cable.
10. When the phone asks to authorize USB debugging, tap **Allow**.

    <img src="./../image/openMobileAdb/09.png" width="270" height="480" alt="Allow USB debugging from the connected PC">

11. Open **Notifications**.
12. Tap **Charging this device via USB**.

    <img src="./../image/openMobileAdb/10.png" width="270" height="480" alt="USB charging notification">

13. Select **File transfer / Android Auto**.

    <img src="./../image/openMobileAdb/11.png" width="270" height="480" alt="File transfer or Android Auto USB mode">

14. Open the PC's terminal or PowerShell and run the original commands below. The device identifier and output are examples.

    ```text
    $ adb devices
    List of devices attached
    HT********	device

    $ adb tcpip 5555
    restarting in TCP mode port: 5555
    ```

## Connect from the App

The command `adb tcpip 5555` enables the device's TCP/IP listener on port `5555`. For remote connections, follow [Connect ADB](connectADB4x_13.md) and use the device's network address. For local connections, see the [FAQ](https://nextaix.com/adb-help#faq).

For Android 11+ wireless pairing, use [the separate wireless debugging setup](openMobileADB11_13.md). Its pairing and connection ports come from the device screen, not this `5555` example. See [official ADB documentation](https://developer.android.com/tools/adb).

[All connection tutorials](tutorials.md#how-to-open-and-connect-adb) · [FAQ](https://nextaix.com/adb-help#faq) · [Back to Remote-ADB](../README.md)
