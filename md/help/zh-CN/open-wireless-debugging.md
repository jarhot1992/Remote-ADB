<a id="tutorial-open-wireless-debugging"></a>

# 用电脑开启无线调试（Android 5.0 及以上）

用 Open Wireless Debugging 和 USB 数据线，为支持 ADB 的 Android 5.0 及以上手机开启固定端口 5555，再通过 adb toolbox 连接。

[README](../../../README.md) · [帮助中心](README.md) · [常见问题](FAQ.md) · [教程](tutorials.md) · [Languages](../README.md)

## 章节目录

- [开始前](#preparation-title)
- [下载并解压应用](#download)
- [在手机上开启 USB 调试](#prepare-phone)
- [在电脑上开启无线调试](#run-tool)
- [用 adb toolbox 连接手机](#connect-in-adb-toolbox)
  - [连接自己的手机](#connect-own-phone)
  - [连接另一部手机](#connect-another-phone)
- [确认连接成功](#connection-check)
- [常见问题](#common-problems)
  - [电脑打不开应用或识别不到手机](#computer-usb-problems)
  - [无线调试开启失败](#enable-problems)
  - [开启成功后连不上或掉线](#connection-problems)
  - [特殊设备](#device-debugging-restrictions)

先用 USB 数据线把手机接到电脑，再用 Open Wireless Debugging 开启 ADB 端口 `5555`。拔线后，就能在 adb toolbox 里连接手机。手机需要运行 Android 5.0 或更新版本，并且支持 ADB、能开启 USB 调试。

1. [选择电脑版本](#download)，下载并解压 Open Wireless Debugging。

   [从 GitHub 下载 v1.0.6](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [查看 GitHub 项目](https://github.com/jarhot1992/adb-usb-to-wifi)

2. 用 USB 数据线连接手机，[开启 USB 调试并授权电脑](#prepare-phone)。

3. 在「USB devices」里看到「Ready」后，勾选手机，点「Enable wireless debugging」。等应用显示开启成功，再拔线。

4. 在 adb toolbox 里选择[连接自己的手机](#connect-own-phone)或[连接另一部手机](#connect-another-phone)，端口填 `5555`。


adb toolbox 需要 Android 7.0 或更新版本。要连接 Android 5 或 6 的手机，请在另一部手机上安装 adb toolbox，按[远程连接步骤](#connect-another-phone)连接。

<a id="preparation-title"></a>

## 开始前

- 准备一台电脑和一条能传文件的 USB 数据线。
- 保持手机解锁，留意 USB 调试授权提示。

<a id="download"></a>

## 下载并解压应用

1. Windows 选 x64。Mac 按芯片选 Apple 芯片版或 Intel 版，Linux 按处理器选 x64 或 ARM64。下载后，把 ZIP 或 .tar.xz 包里的文件都解压到同一个文件夹。


[从 GitHub 下载 v1.0.6](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [查看 GitHub 项目](https://github.com/jarhot1992/adb-usb-to-wifi)

官网下载 v1.0.6

- [下载 Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — 适用于 Windows 10 和 11 的 x64 电脑。Windows 11 ARM64 可尝试使用 x64 兼容模式。 · 17.0 MiB

  解压后打开 `Open Wireless Debugging.exe`

- [下载 macOS Apple 芯片](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — 适用于运行 macOS 12 及以上版本的 Apple 芯片 Mac。 · 13.6 MiB

  解压后打开 `Open Wireless Debugging.app`

- [下载 macOS Intel](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — 适用于运行 macOS 12 及以上版本的 Intel 芯片 Mac。 · 14.8 MiB

  解压后打开 `Open Wireless Debugging.app`

- [下载 Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — 需要 Linux 图形桌面、GTK 3，以及访问 USB 设备的权限。 · 10.5 MiB

  解压后打开 `open-wireless-debugging`

- [下载 Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — 需要 Linux 图形桌面、GTK 3，以及访问 USB 设备的权限。 · 9.2 MiB

  解压后打开 `open-wireless-debugging`

<a id="prepare-phone"></a>

## 在手机上开启 USB 调试

1. 打开「设置 → 关于手机」，找到「版本号」（Build number），有些手机叫「内部版本号」。三星 Galaxy 通常在「关于手机 → 软件信息 → 版本号」。找不到时，在设置里搜索「版本号」。

   ![「版本号」（Build number）在关于手机页面底部。](../assets/tutorials/t2.webp)

   「版本号」（Build number）在关于手机页面底部。

2. 连续点击「版本号」七次，按提示输入锁屏 PIN 码或密码。看到「您已处于开发者模式」或类似提示，就可以返回设置。

3. 返回「设置」，打开「开发者选项」（Developer options）。它通常在「系统」里，也可以直接在设置里搜索。

   ![在「系统」里打开「开发者选项」（Developer options）。](../assets/tutorials/t3.webp)

   在「系统」里打开「开发者选项」（Developer options）。

4. 向下找到「调试」，打开「USB 调试」（USB debugging）。弹出确认提示时，点「确定」。

   ![开发者选项里的「USB 调试」（USB debugging）开关已打开。](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   开发者选项里的「USB 调试」（USB debugging）开关已打开。

5. 解锁手机，用支持数据传输的 USB 线连接电脑。在电脑上打开刚解压的 Open Wireless Debugging。

6. 手机弹出「允许 USB 调试吗？」并显示电脑的 RSA 密钥指纹时，确认是刚连接的电脑，再点「允许」。

   以前允许过这台电脑的话，手机可能不会再询问。如果列表里没有手机或仍提示需要授权，查看[电脑识别不到手机的排查步骤](#computer-usb-problems)。


- 还没连上时，可以[检查 USB 授权和连接状态](usb-debugging.md#connection-check)。
- 找不到 USB 调试开关，或开关是灰色的，可以[按品牌查找调试设置](device-debugging-restrictions.md#device-brands)。

<a id="run-tool"></a>

## 在电脑上开启无线调试

1. 在解压后的文件夹里启动应用。Windows 打开 `Open Wireless Debugging.exe`，macOS 打开 `Open Wireless Debugging.app`，Linux 运行 `open-wireless-debugging`。手机上的授权步骤见[开启 USB 调试并授权电脑](#prepare-phone)。

   ![应用等待 USB 连接时会显示「Plug in your Android device」。](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   应用等待 USB 连接时会显示「Plug in your Android device」。

2. 在「USB devices」（USB 设备）里找到手机。等手机显示「Ready」（已就绪），勾选这部手机，再点「Enable wireless debugging」（开启无线调试）。接了多部手机时，只勾选要开启无线调试的手机。

   手机一直没显示「Ready」时，查看[电脑识别不到手机的排查步骤](#computer-usb-problems)。

   ![勾选手机后，点右下角的「Enable wireless debugging」。](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   勾选手机后，点右下角的「Enable wireless debugging」。

3. 显示「Enabling…」时，先别拔数据线，等电脑显示开启成功。

   ![「Enabling…」表示正在开启无线调试。](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   「Enabling…」表示正在开启无线调试。

4. 手机旁出现绿色的「Wireless debugging is on」后，就可以拔掉数据线。有的版本会显示「Wireless debugging enabled」。

   接下来，用 adb toolbox [连接自己的手机](#connect-own-phone)或[连接另一部手机](#connect-another-phone)。

   ![手机的 IP 地址和端口显示在绿色提示下方。](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   手机的 IP 地址和端口显示在绿色提示下方。


<a id="connect-in-adb-toolbox"></a>

## 用 adb toolbox 连接手机


<a id="connect-own-phone"></a>

### 连接自己的手机

1. 在刚开启无线调试的这部手机上打开 adb toolbox。在「设备」页点「添加新设备」，选「本地连接」。

2. 选「通用方式」，点「继续」。如果弹出「新手指南」，点「好的」，再滚到页面顶部。关闭「配对码」（Pairing code）开关。

3. IP 填 `127.0.0.1`，连接端口填 `5555`，然后点「连接」。连接自己的手机不用开 Wi-Fi。


<a id="connect-another-phone"></a>

### 连接另一部手机

1. 先让两部手机连上同一个 Wi-Fi。

2. 在电脑应用里记下另一部手机的 IP。如果没显示，就到那部手机的 Wi-Fi 设置里查看 IP。

3. 在自己的手机上打开 adb toolbox，在「设备」页点「添加新设备」，选「远程连接」。

4. 选「通用方式」，点「继续」。如果弹出「新手指南」，点「好的」，再滚到页面顶部。关闭「配对码」（Pairing code）开关。

5. 在「IP 地址或域名」（IP address or domain）填刚记下的 IP，在「连接端口」（Connection port）填 `5555`，再点「连接」（Connect）。图中的 `192.0.2.10:5555` 是示例，请填写要连接的那部手机的实际 IP。

   ![填写另一部手机的 IP 地址，连接端口填 5555。](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   填写另一部手机的 IP 地址，连接端口填 5555。


<a id="connection-check"></a>

## 确认连接成功

1. 回到 adb toolbox 的「设备」页，确认手机显示「已连接」。

2. 点手机名称右侧的齿轮，再点「选择此设备」。看到「已选择设备」后，打开终端。

3. 打开「终端」，在「设备列表」点带有这台设备名称的终端卡片。如果这台设备的终端已经打开，切到它的标签。输入 `pwd` 并发送。看到文件夹路径（包括单独的 `/`）就说明这台设备的终端有响应。

   命令没有结果时，按[已连接却无法运行命令](FAQ.md#faq-command-not-working)检查。


<a id="common-problems"></a>

## 常见问题


<a id="computer-usb-problems"></a>

### 电脑打不开应用或识别不到手机

#### Mac 提示无法验证开发者

1. 先尝试打开应用，再到「系统设置 → 隐私与安全性」点「仍要打开」并确认。单位管理的 Mac 可以联系管理员。

- [Apple 关于打开应用的说明](https://support.apple.com/zh-cn/102445)

#### 列表里没有手机，或提示需要允许 USB 调试

1. 先解锁手机，确认 USB 调试已经打开。如果弹出「允许 USB 调试」，点「允许」。
2. 列表里还是没有手机时，重新插拔数据线。也可以换一条能传文件的线，或换个 USB 接口。


#### Windows 仍无法识别手机，或 Linux 提示没有 USB 权限

1. 在 Windows 上安装[手机厂商提供的 USB 驱动](https://developer.android.com/studio/run/oem-usb)。ARM 版 Windows 需要支持 ARM64 的驱动。
2. Linux 提示没有 USB 权限时，按 [Android 的 USB 调试设置步骤](https://developer.android.com/studio/run/device#setting-up)给当前电脑账户开通 USB 访问权限。
3. 装好驱动或配置好权限后，重新插拔数据线，再打开应用。


#### 设备列表一直刷新，或手机突然从列表里消失

1. 如果电脑还开着其他手机调试工具，先关掉它们，再重新打开 Open Wireless Debugging。手机仍反复断开时，检查电脑上的调试工具有没有更新。


<a id="samsung-older-adb-detection"></a>

#### 旧版电脑端 ADB 识别不到三星手机

1. 如果电脑上的调试工具自带 ADB，先更新工具再试。如果你单独安装过 Google 的 Platform-Tools，请更新到 36.0.2 或更新版本。

- [Google Platform-Tools 版本说明](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### 无线调试开启失败

#### 开启按钮点不了

1. 看到「Enabling…」就先等它完成。如果按钮还点不了，确认已勾选一部显示「Ready」的手机。


#### 点击开启后失败了

1. 先看设备旁的报错。提示未授权时，在手机上点「允许」。提示连接断开时，重新插拔数据线。
2. 再点设备旁的「Retry」（重试）。如果有多部手机失败，点「Retry failed devices」（重试失败设备）一起重试。
3. Android 11 或更新版本的手机，设置里有「无线调试」开关的话，也可以[直接在手机上配对](local-connection.md)。


<a id="connection-problems"></a>

### 开启成功后连不上或掉线

#### 电脑显示成功，但 adb toolbox 连不上

1. 连自己的手机时，按[本地连接步骤](#connect-own-phone)核对地址和端口，确认「配对码」已关闭。
2. 连另一部手机时，按[远程连接步骤](#connect-another-phone)核对那部手机的 IP 和端口。两部手机要连同一个 Wi-Fi。访客 Wi-Fi 有时会拦住设备之间的连接。


<a id="after-restart"></a>

#### 手机重启或换了 Wi-Fi

1. 手机重启后，通常要用 USB 数据线接回电脑，用原来的应用[重新开启无线调试](#run-tool)。
2. 如果只是换了 Wi-Fi，先让两部手机接入同一个网络，再用另一部手机的新 IP 和原端口重连。固定端口还开着时，无需用电脑再开启一次。


<a id="device-debugging-restrictions"></a>

### 特殊设备

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Chromebook 更新后找不到「开发 Android 应用」

1. 在「设置 → 关于 ChromeOS」检查系统更新，再到 Linux 开发环境设置里找「开发 Android 应用」。


<a id="managed-chromebook-adb"></a>

#### 学校或公司管理的 Chromebook 打不开 ADB

1. 如果这台 Chromebook 由学校或公司管理，请联系管理员，询问是否可以开启 ADB 调试。

- [ChromeOS 的 ADB 调试限制](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### 另一台电脑通过 USB 找不到 Chromebook

1. 先在支持清单里查你的 Chromebook 型号，看看能否用 USB 调试，以及数据线该插在哪个接口。需要改用网络连接时，按 ChromeOS 的网络调试步骤操作。

- [Chromium 的 USB 调试机型与接口清单](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [ChromeOS 的网络调试步骤](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### 电脑能连上 Waydroid，手机却连不上

1. 使用 Waydroid 的默认网络时，手机无法直接访问它显示的 IP。在运行 Waydroid 的 Linux 电脑上，按 [Waydroid 官方步骤](https://docs.waydro.id/faq/using-adb-with-waydroid)连接。

- [Waydroid 官方 ADB 连接步骤](https://docs.waydro.id/faq/using-adb-with-waydroid)

- 如果找不到调试开关，或用配对码连不上，可以按机型查看[不同设备的调试限制](device-debugging-restrictions.md)。
- 已经连接成功但执行命令提示权限不足时，查看[遇到 Permission denied 怎么办](FAQ.md#faq-permission-denied)。
