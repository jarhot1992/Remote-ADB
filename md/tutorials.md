# Tutorials and FAQ

<a id="tutorials"></a>

<a id="-if-the-application-is-not-working-please-make-sure-to-refer-to-the-following-tutorial-if-you-are-a-beginner-or-using-this-application-for-the-first-time-please-make-sure-to-refer-to-the-following-tutorial-if-you-have-any-questions-please-refer-to-the-following-faq-or-contact-us-via-email-colorboxguestservicegmailcom"></a>

Start with the connection guides below. If you need more help, check the [FAQ](https://nextaix.com/adb-help#faq) or email [colorboxguestservice@gmail.com](mailto:colorboxguestservice@gmail.com).

[Back to Remote-ADB](../README.md) · [Current DroidKit documentation](https://github.com/jarhot1992/DroidKit-ADB-Terminal-Toolkit)

<a id="how-to-open-and-connect-adb"></a>

<a id="how-to-open-and-connect-adb-"></a>

## How to Enable and Connect ADB

### Enable Wireless Debugging from a Computer (Android 5.0+)

[Open Wireless Debugging (ADB USB to Wi-Fi)](https://github.com/jarhot1992/adb-usb-to-wifi) turns on wireless ADB from a Windows, macOS, or Linux computer. Connect your phone over USB for setup, then use port `5555` with pairing turned off.

Follow the [setup guide](https://nextaix.com/adb-help/tutorials/open-wireless-debugging), then [connect in the legacy app](connectADB4x_13.md#connect-after-using-the-desktop-tool). The connection guide explains how to allow USB debugging, which Android versions are supported, and how to connect to your own phone or another phone.

### Illustrated Legacy Guides

The illustrated guides below preserve the legacy app's original setup. The original index listed **Android 4.x–Android 14** for traditional connections and **Android 11–Android 14** for pairing. Individual guide titles and screenshots were documented through Android 13; device menus and compatibility can vary by firmware.

| What you want to do | Legacy guide |
| --- | --- |
| Connect over traditional TCP/IP | [Connect ADB: Android 4.x–Android 13 screenshots](connectADB4x_13.md) |
| Pair through wireless debugging | [Pair and connect: Android 11–Android 13 screenshots](connectADB11_13.md) |
| Enable mobile ADB for USB/TCP/IP setup | [Enable mobile ADB: traditional setup](openMobileADB4x_13.md) |
| Enable mobile wireless debugging | [Enable mobile ADB: Android 11+ setup](openMobileADB11_13.md) |
| Set up a television or TV box | [Enable Android TV / TV box ADB](openTVADB.md) |

- [Official ADB setup and connection documentation](https://developer.android.com/tools/adb)
- [Original Google setup reference](https://developer.android.com/studio/command-line/adb)

**Port guide:** The desktop tool and `adb tcpip 5555` both open port `5555` for connections without pairing. For Android 11+ wireless pairing, use the port in the pairing-code dialog to pair, then the port on the main Wireless debugging screen to connect. Neither is necessarily `5555`. The app's **Port of adb server** setting is separate. For questions about the server port, see the [FAQ](https://nextaix.com/adb-help#faq).

## Connection Videos

These are the same five videos listed in **DroidKit's current documentation**. They show how to connect in DroidKit and can be used alongside the illustrated guides for the legacy app. Screens and method names can differ. The videos do not confirm support for Universal or Shizuku in the legacy app.

| Device | DroidKit connection method | Video tutorial |
| --- | --- | --- |
| Local | Shizuku (Android 11+) | [Connect locally with Shizuku](https://youtube.com/shorts/5k7PbHxuu_8) |
| Local | Terminal (original method, Android 4.x+) | [Connect locally with Terminal](https://youtube.com/shorts/PPmwlESYqkw) |
| Remote | Terminal (original method, Android 4.x+) | [Connect remotely with Terminal](https://youtube.com/shorts/07cEMJ6YHII) |
| Local | Universal (newer method, Android 4.x+) | [Connect locally with Universal](https://youtube.com/shorts/ePioznkFEVg) |
| Remote | Universal (newer method, Android 4.x+) | [Connect remotely with Universal](https://youtube.com/shorts/zF-EuqXL35c) |

- [Additional general connection video](https://www.youtube.com/watch?v=_JjpbufTMew)
- [Current DroidKit text connection guide](https://github.com/jarhot1992/DroidKit-ADB-Terminal-Toolkit/blob/main/md/ConnectADBText.md)

## FAQ

See the [FAQ](https://nextaix.com/adb-help#faq) for answers to common questions.
