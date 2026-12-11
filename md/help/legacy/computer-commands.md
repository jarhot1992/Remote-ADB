# Legacy supplement: computer command-line examples

[All languages](../README.md) · [Current computer setup](../en/open-wireless-debugging.md)

These examples supplement the current guides for people using desktop ADB directly. Start with an authorized device; use its actual address and current port. Android wireless pairing uses separate pairing and connection ports.

### Computer Setup

1. **Download ADB Tools**
   - **Windows**: Download [SDK Platform Tools](https://developer.android.com/studio/releases/platform-tools).
   - **macOS**: Install with Homebrew: `brew install android-platform-tools`.
   - **Linux**:

     ```bash
     sudo apt install android-tools-adb android-tools-fastboot  # Ubuntu/Debian
     sudo yum install android-tools                            # CentOS/RHEL
     ```

2. **Verify ADB Installation**

   ```bash
   adb --version
   ```

   The output should include a version number, such as `Android Debug Bridge version 1.0.41`.

## Manual TCP/IP setup

After [enabling USB debugging and authorizing the computer](../en/usb-debugging.md), confirm the device appears in `adb devices`. Run the following commands, replacing the address with your device’s Wi-Fi address:

```sh
adb tcpip 5555
adb shell ip route
```

Unplug the USB cable, then connect:

```sh
adb connect 192.168.1.100:5555
adb devices
```

To return a traditional TCP/IP session to USB mode:

```sh
adb usb
```

### Multi-Device Management

```bash
# View all connected devices with details
adb devices -l

# Execute command on specific device
adb -s <device_id> shell <command>

# Example:
adb -s 192.168.1.100:5555 shell ls /sdcard/
```

### Multiple Device Connections

```bash
# Connect multiple devices
adb connect 192.168.1.100:5555
adb connect 192.168.1.101:5555

# View all devices
adb devices

# Execute same command on all devices
for device in $(adb devices | tail -n +2 | cut -sf1); do
    adb -s $device shell echo "Hello from $device"
done
```

### Automation Scripts

These examples use the traditional TCP/IP workflow. Begin with an authorized USB connection and replace the sample IP address with your device's address.

**Windows batch script:**

```batch
@echo off
echo Starting ADB wireless debugging...
adb tcpip 5555
timeout /t 3
adb connect 192.168.1.100:5555
adb devices
pause
```

**Linux/macOS shell script:**

```bash
#!/bin/bash
echo "Starting ADB wireless debugging..."
adb tcpip 5555
sleep 3
adb connect 192.168.1.100:5555
adb devices
```

<a id="-network-debugging"></a>

### Network Debugging

```bash
# View network information
adb shell ip addr show wlan0

# Check ADB service status
adb shell getprop service.adb.tcp.port

# View ADB processes
adb shell ps | grep adbd
```

Use wireless debugging on trusted networks, turn it off when finished, and review previously authorized devices.
