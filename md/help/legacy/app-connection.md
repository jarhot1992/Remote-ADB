# Legacy supplement: app connection screens

[All languages](../README.md) · [Current remote connection guide](../en/remote-connection.md)

These screenshots show the original app interface. They do not establish support for current Shizuku or Universal methods in the legacy app. For local connections in that legacy interface, use an already enabled TCP/IP listener at `127.0.0.1:5555` with Pairing mode off.

## Traditional connection screen

1. Open the legacy ADB app and complete the connection:
   1. Enter the target device's **IP address** and **port**. For this TCP/IP example, use port `5555`.
   2. Disable **Pairing mode**.
   3. Tap **Connect**.

   <img src="../assets/legacy/connectADB4x_13/1.jpeg" width="270" height="300" alt="Legacy connection settings with pairing disabled">

   <img src="../assets/legacy/connectADB4x_13/2.jpeg" width="270" height="480" alt="Legacy device connection result">

## Wireless pairing screens

Prepare the other phone using the [current wireless setup guide](../en/remote-connection.md). Then follow these original app screens.

1. On the phone running the legacy app:
   1. Open the ADB app.
   2. Enter the **IP address and pairing port** from the pairing-code dialog.
   3. Enable **Pairing mode**.
   4. Tap **Pair**.
   5. Enter the **Wi-Fi pairing code** shown on the target phone.

   <img src="../assets/legacy/connectADB11_13/3.jpg" width="270" height="475" alt="Legacy pairing address and pairing mode">

   <img src="../assets/legacy/connectADB11_13/4.jpg" width="270" height="475" alt="Enter the Wi-Fi pairing code in the legacy app">

2. After pairing, complete the connection:
   1. Enter the **IP address and connection port** shown on the target phone's main Wireless debugging screen.
   2. Disable **Pairing mode**.
   3. Tap **Connect**.

   <img src="../assets/legacy/connectADB11_13/5.png" width="270" height="475" alt="Main Wireless debugging screen with connection address">

   <img src="../assets/legacy/connectADB11_13/6.jpg" width="270" height="475" alt="Legacy connection address with pairing disabled">

   <img src="../assets/legacy/connectADB11_13/7.jpg" width="270" height="475" alt="Legacy wireless connection result">

The pairing port is used only to pair. Connect using the current connection port on the main Wireless debugging screen. Neither port is necessarily `5555`.
