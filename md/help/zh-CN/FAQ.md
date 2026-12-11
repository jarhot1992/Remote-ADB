<a id="faq"></a>

# 常见问题

[README](../../../README.md) · [帮助中心](README.md) · [教程](tutorials.md) · [Languages](../README.md)

## 常见问题分类

- [连接与配对](#faq-group-connection-and-pairing)
- [连接故障](#faq-group-connection-troubleshooting)
- [应用和工具问题](#faq-group-app-and-tool-troubleshooting)
- [命令和权限问题](#faq-group-commands-and-permissions)
- [数据恢复](#faq-group-data-recovery)
- [功能使用与学习](#faq-group-features-and-learning)
- [隐私与安全](#faq-group-privacy-and-security)

[不同设备的调试限制](device-debugging-restrictions.md)

按 Android 机型或提示查找调试故障的处理步骤，包括找不到 USB 或无线调试、配对后连不上、断线和权限不足。

<a id="faq-group-connection-and-pairing"></a>

## 连接与配对

<a id="faq-connection-methods"></a>

### 连接哪台设备？

在 adb toolbox 里打开「设备 → 添加新设备」。要连接运行 adb toolbox 的这部手机，选「本地连接」。要连接另一台设备，选「远程连接」。如果选择用电脑开启无线调试，准备电脑和一条能传文件的 USB 数据线。

#### 连接自己的手机 · 本地连接

打开 adb toolbox，在「添加新设备」里选「本地连接」。

[连接自己的手机](local-connection.md#section-1)

##### Shizuku · 推荐

适合支持无线调试的 Android 11 及以上手机。打开配对弹窗后，下拉通知栏输入配对码，无需电脑。

[看本机无线配对视频](https://youtube.com/shorts/5k7PbHxuu_8)

##### 通用方式

填写这部手机的地址和端口。手动配对时，请用分屏让配对码窗口保持打开。

[看本机通用连接视频](https://youtube.com/shorts/ePioznkFEVg)

##### 终端方式

在工具箱的终端中输入 ADB 命令连接本机。

[看本机终端连接视频](https://youtube.com/shorts/PPmwlESYqkw)

#### 连接另一台设备 · 远程连接

连接另一部手机、平板或 Android TV 时，先让两台设备连上同一个 Wi-Fi。连接支持网络调试的车机时，按车机教程连接手机热点。

[连接另一部手机或平板](remote-connection.md#section-1)

[连接 Android TV 或电视盒子](android-tv.md#section-1)

[连接安卓车机](automotive.md#section-1)

##### 通用方式 · 推荐

先填另一台设备的地址和连接端口。需要配对时，再填配对端口和配对码。

[看远程通用连接视频](https://youtube.com/shorts/zF-EuqXL35c)

##### 终端方式

在工具箱的终端中输入 ADB 命令连接另一台设备。

[看远程终端连接视频](https://youtube.com/shorts/07cEMJ6YHII)

#### 用电脑开启无线调试

手机支持 ADB、能开启 USB 调试，Android 5.0 及以上就可以用电脑开启无线调试，Android 11 及更新版本也一样。先开启「USB 调试」，再用能传文件的 USB 数据线接上电脑。手机弹出授权提示时，点「允许」。等电脑显示开启成功，再拔线，用 adb toolbox 的「通用方式」连接。要连接的手机如果是 Android 5 或 6，请在另一部 Android 7.0 或更新的手机上使用 adb toolbox。

[查看用电脑开启无线调试的步骤](open-wireless-debugging.md#download)

**配对端口和连接端口**：配对端口和配对码在「使用配对码配对设备」的弹窗里。使用系统无线调试连接时，IP 和连接端口在「无线调试」主页面，配对和连接要分别填写，不要把配对端口填到连接端口中。

**找不到无线调试**：先在「开发者选项」里找这个开关。手机没有这个开关时，可以用电脑开启。连接电视时，按 Android TV 教程确认电视是否支持网络调试。

**配对成功但连不上**：使用系统无线调试时，确认开关仍开启，并重新查看主页面的连接端口。连接其他设备时，让两台设备连上同一个 Wi-Fi；访客网络不允许互相连接时，换普通 Wi-Fi 再试。

<a id="faq-connection-setup"></a>

### 连接设备前要做哪些准备？

先在要连接的设备上找「无线调试」开关。连接另一部手机、平板或电视时，让两台设备连上同一个 Wi-Fi。车机用手机热点连接时，请按车机教程操作。

**不用电脑配对**：手机需要是 Android 11 及以上，并提供「无线调试」。先连接 Wi-Fi，再开启无线调试。

连接自己的手机，查看[开启无线调试的步骤](local-connection.md#section-1)。

连接另一部手机或平板，查看[另一部手机的调试设置](remote-connection.md#section-1)。

**通过电脑开启**：准备电脑和支持传输文件的 USB 数据线。Android 5.0 及以上、支持 ADB 的手机可以尝试这个方法。

先按[在手机上开启 USB 调试的步骤](open-wireless-debugging.md#prepare-phone)连接并授权，再用电脑应用开启。成功后，按[在 adb toolbox 里连接的步骤](open-wireless-debugging.md#connect-in-adb-toolbox)填写地址和端口。

**电视或车机**：先确认设备提供 ADB 调试，再按设备类型操作。只有 USB 调试开关，不代表已经可以无线连接。

[连接 Android TV](android-tv.md#section-1)

[连接安卓车载设备](automotive.md)

<a id="faq-local-connection"></a>

### 怎么连接自己的手机？

支持 ADB 的 Android 5.0 及以上手机可以用电脑开启固定端口 5555，连接时不用输配对码。Android 11 及更新版本也能用这个方法。手机设置里有「无线调试」开关的话，还可以直接在手机上配对。

#### 不用电脑：手机支持无线调试时

1. 打开 adb toolbox 的「设备」页，点击「添加新设备」。
2. 选择「本地连接 → Shizuku」，点击「继续」。

开启调试、授权和输入配对码的完整操作见[连接自己的手机](local-connection.md)。

**用电脑开启**：先按[电脑开启步骤](open-wireless-debugging.md#download)操作。成功后，Android 7.0 或更新的手机可以按[本机连接步骤](open-wireless-debugging.md#connect-own-phone)连接。Android 5 或 6 的手机需要从另一部手机[远程连接](open-wireless-debugging.md#connect-another-phone)。

已经配对但连不上时，在「设备」页查看手机名称下方的「配对模式」或「TCP/IP 无线模式」，再按[本机重新连接的方法](local-connection.md#connection-check)处理。

<a id="faq-local-connection-without-computer"></a>

### 没有电脑，怎么连接自己的手机？

Android 11 及以上、支持「无线调试」的手机可以不用电脑连接。

1. 先让手机连上 Wi-Fi。
2. 按[连接自己的手机](local-connection.md)完成配对。

如果手机是 Android 10 或更早的版本，或者设置里没有「无线调试」开关，首次开启通常需要电脑。按[用电脑开启无线调试的步骤](open-wireless-debugging.md#prepare-phone)操作。看到开启成功的提示后，就可以拔掉数据线，用手机连接。

如果固定端口 5555 还开着，可以[在 adb toolbox 里填地址和端口](open-wireless-debugging.md#connect-own-phone)直接连接。手机重启后，通常要重新开启固定端口。

<a id="faq-wireless-pairing-code"></a>

### 无线配对码在哪里？怎么输入？

在要连接的设备上打开「开发者选项 → 无线调试 → 使用配对码配对设备」，就能看到六位配对码。用「Shizuku」连本机时，下拉通知栏，展开「无线配对」通知，再点「输入配对码」。连另一部手机或平板时，让配对窗口保持打开，在自己手机的 adb toolbox 里填写。

电脑显示无线调试已开启后，在 adb toolbox 里关闭「配对码」。地址和端口按[连接步骤](open-wireless-debugging.md#connect-in-adb-toolbox)填写。

[在通知栏输入配对码](local-connection.md#section-2)

连接另一部手机或平板：[手动填写配对信息](remote-connection.md#section-2)。

手动连接自己的手机时，需要让设置和 adb toolbox 分屏显示。不支持分屏时，请使用通知配对。

连另一部手机时，让那部手机一直显示配对码。在自己的手机上填写配对信息，无需分屏。

#### 分屏连接自己的手机

1. 在 adb toolbox 中选择「本地连接 → 通用方式」，点击「继续」。
2. 开启「配对码」开关，关闭「启用 TCP/IP 5555（推荐）」。这次使用无线调试页面显示的连接端口。
3. 将手机设置和 adb toolbox 分屏显示，让两个应用同时留在屏幕上。
4. 在手机的无线调试主页面记下 IP 和连接端口。
5. 打开配对码弹窗，记下配对端口和配对码，并保持弹窗打开。
6. 在分屏中的 adb toolbox 填写 IP、连接端口、配对端口和配对码，保持设置里的配对码弹窗打开。
7. 点「配对」。看到「设备已配对，现在可以连接。」后，再点「连接」。

重新打开配对码弹窗后，配对码和端口可能变化，请填写手机现在显示的值。

<a id="faq-wireless-pairing-port"></a>

### 无线配对时该填哪个端口？

连接端口看「无线调试」主页面，配对端口看「使用配对码配对设备」弹窗。端口是各自地址里冒号右边的数字。

关掉再打开「无线调试」后，连接端口可能会变。重新连接时，填主页面上现在显示的端口。

**已经成功开启固定端口 5555 时**：连接端口填 `5555`，关闭「配对码」，不用填写配对端口和配对码。可参照[地址填写示例](open-wireless-debugging.md#connect-in-adb-toolbox)。

连接另一部手机或平板时，可查看[配对信息填写示例](remote-connection.md#section-2)。

<a id="faq-group-connection-troubleshooting"></a>

## 连接故障

<a id="faq-connection-troubleshooting"></a>

### 无线调试配对成功但连不上，或电脑识别不到手机怎么办？

如果配对成功却连不上，在要连接的设备上打开「无线调试」主页面，查看当前的 IP 地址和连接端口。把这两项填进 adb toolbox，再点「连接」。原来的配对仍有效时，不用重新配对。

**电脑识别不到手机时**：先解锁手机，打开「USB 调试」，弹出授权提示时点「允许」。再用能传文件的 USB 数据线重新接上电脑。列表里还是找不到手机时，按[数据线、驱动和权限的排查步骤](open-wireless-debugging.md#computer-usb-problems)检查。

#### 一直连不上

1. 用系统无线调试连接时，先看「无线调试」开关是否还开着。如果原来用的是固定端口 5555，手机重启后通常要重新开启。
2. 连接另一部手机、平板或电视时，让双方连上同一个 Wi-Fi。访客 Wi-Fi 不允许设备互相连接时，换一个网络。
3. 用系统无线调试时，在要连接的设备上打开「无线调试」主页面，核对 IP 地址和连接端口。用固定端口 5555 时，按[固定端口的连接步骤](open-wireless-debugging.md#connect-in-adb-toolbox)核对地址和端口。

**改用电脑开启时**：支持 ADB 的 Android 5.0 及以上手机，包括 Android 11 及更新版本，都可以按[用电脑开启无线调试](open-wireless-debugging.md#prepare-phone)操作。

**电脑已经显示开启成功时**：不用再配对，按[在 adb toolbox 里连接的步骤](open-wireless-debugging.md#connect-in-adb-toolbox)检查连接类型、IP 和端口。

**调试开关自己关闭，或仅充电时 USB 调试中断**：按机型查看[USB 调试中断时的设备设置](device-debugging-restrictions.md#usb-debugging)。

需要重新配对时，按你要连接的设备选择下面的步骤。

自己的手机：[通知配对步骤](local-connection.md#section-2)。

另一部手机或平板：[手动配对步骤](remote-connection.md#section-2)。

已经配对的本机仍连不上：[本机重新连接的方法](local-connection.md#connection-check)。

#### 已连接，但工具报错

1. 在 adb toolbox 的「设备」页点击设备右侧的齿轮图标，选择「断开连接」。
2. 重新连接设备，再从右侧齿轮菜单中选择「选择此设备」。
3. 重新打开刚才报错的工具。

还在报错的话，回到下载应用的地方检查更新，再重新打开应用。如果当初是从 Google Play 安装的，就到[adb toolbox 的 Google Play 页面](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)看看有没有更新。

卸载可能清除应用内的数据。如果要重装，先保存文件和配置，再确认原来的下载渠道还能下载。

<a id="faq-unauthorized-device"></a>

### ADB 显示未授权（`unauthorized`）怎么办？

看到 `unauthorized` 或 `$ADB_VENDOR_KEYS`，通常表示要连接的手机还没授权调试。通过 USB 或固定端口连接时，解锁那部手机并确认授权。用配对码连接时，在那部手机上删除旧配对，再重新配对。

1. 先解锁要连接的手机。用 USB 连接时，在电脑上打开 Open Wireless Debugging。用固定端口连接时，在 adb toolbox 里点「连接」。
2. 手机弹出调试授权提示时，点「允许」。用固定端口连接的设备授权后，在 adb toolbox 的「设备」页查看是否显示「已连接」。

无线配对后仍提示未授权时，打开要连接的手机上的「无线调试」，删除 adb toolbox 的配对记录，再重新配对。

自己的手机：[通知配对步骤](local-connection.md#section-2)。

另一部手机或平板：[手动配对步骤](remote-connection.md#section-2)。

仍提示未授权时，可以重置 adb toolbox 的 ADB 密钥。此前授权给这个应用的其他设备，之后也可能需要重新配对或允许连接。

#### 重置密钥

1. 在 adb toolbox 设置中点击「重置 ADB 密钥」。
2. 重新配对，或在手机上允许连接。

<a id="faq-pairing-client-error"></a>

### 提示无法启动配对客户端怎么办？

看到这个提示时，先在要连接的手机上打开「无线调试」，调出配对码，然后让配对码窗口保持打开。

1. 连接另一部手机时，先让两部手机连上同一个 Wi-Fi。
2. 在要连接的手机上关闭再打开「无线调试」，点击「使用配对码配对设备」。
3. 保持弹窗打开，用现在显示的配对端口和配对码重试。

#### 连接自己的手机，没有配对通知时

1. 在系统设置中允许 adb toolbox 发送通知。
2. 回到引导页点击「连接」。

也可以选择「通用方式」，[自己填写配对信息](#faq-wireless-pairing-code)。

如果还是配对失败，回到下载应用的地方检查更新，然后重新打开应用再试。如果是从 Google Play 安装的，请在[adb toolbox 的 Google Play 页面](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)检查更新。[Android 无线配对指南](https://developer.android.com/tools/adb?hl=zh-cn#wireless)

自己的手机：[本机通知配对](local-connection.md#section-2)。

另一部手机或平板：[另一部手机或平板的手动配对](remote-connection.md#section-2)。

配对码输入后马上失败，或一直显示正在搜索配对服务时，查看[无线配对失败时的排查步骤](device-debugging-restrictions.md#wireless-pairing)。

有电脑可用时，Android 5.0 及以上手机也可以改用[用电脑开启无线调试](open-wireless-debugging.md#prepare-phone)。它通过 USB 开启，成功后再回到 adb toolbox 连接，不用反复尝试无线配对。

<a id="faq-adb-server"></a>

### ADB 服务启动不了，或没有响应怎么办？

1. 打开 adb toolbox 的「设备」页，在「ADB 服务」卡片上点击「重启」。
2. 等服务显示「已启动」，再连接设备。
3. 点击设备右侧的齿轮图标，选择「选择此设备」。
4. 只有报错明确提示端口被占用时，再到设置中修改「ADB 服务端口」。

「ADB 服务端口」是工具箱自身使用的端口。

连接手机或电视时，请填那台设备显示的连接端口。

<a id="faq-unstable-connection"></a>

### ADB 连接不稳定怎么办？

#### 使用普通无线调试时

1. 先看手机有没有断开 Wi-Fi，再检查「无线调试」开关是否开着。
2. 切换 Wi-Fi 或重新打开无线调试后，重新查看主页面上的 IP 和连接端口，再填写到 adb toolbox。

**已经开启固定端口 5555 时**：连接自己的手机仍用 `127.0.0.1:5555`；连接另一部手机时，换网后重新查看那部手机的 IP，端口仍填 `5555`。

#### 只在锁屏或切到后台后断开

1. 在 adb toolbox 设置中点击「忽略电池优化」，允许应用在后台运行。
2. 如果系统还有单独的后台管理设置，允许 adb toolbox 在后台运行，再重新连接。

连接自己的手机时，成功开启 TCP/IP 5555 后可以关闭 Wi-Fi。[在本机连接时启用固定端口](local-connection.md#tcpip-on-pairing)。

手机重启后通常需要重新开启固定端口。用电脑开启的，按[重启后重新开启的方法](open-wireless-debugging.md#after-restart)操作；用通知配对开启的，按[重启后如何恢复连接](local-connection.md#tcpip-reconnect)操作。

<a id="faq-slow-connection"></a>

### 一直连不上，或命令迟迟没结果怎么办？

#### 一直显示「连接中」

1. 用配对码连过的设备，先检查「无线调试」是否开着，并核对主页的 IP 地址和连接端口。如果用的是固定端口，先确认它还开着。手机重启后通常要重新开启固定端口。
2. 连接另一部手机时，确认两部手机连上同一个 Wi-Fi，再重新连接。

#### 已连接，但命令没有结果

1. 打开「终端」，找到没有运行其他命令的窗口。
2. 输入 `pwd`，查看当前文件夹的位置。

**能显示文件夹的位置**：说明连接正常，原来的命令可能还在处理文件或数据。

**没有显示结果**：按[已连接但无法执行命令](#faq-command-not-working)的步骤重新连接，再试一次。

扫描大量文件或显示很多内容的命令可能需要等一会儿。实时日志等命令会一直运行，需要手动停止。

<a id="faq-multiple-devices"></a>

### 检测到多个设备或模拟器时，怎么选择？

打开「设备」页，在要操作的手机、电视或模拟器旁点「选择此设备」。看到「已选择设备」后，再返回工具或终端继续操作。

1. 打开 adb toolbox 的「设备」页。列表中没有要连接的设备时，点击「刷新设备列表」。
2. 找到要操作的设备，点击右侧的齿轮图标，选择「选择此设备」。
3. 看到「已选择设备」后，再回到终端输入命令。

如果你直接输入 ADB 命令，例如在电脑终端里，用设备序列号指定要操作哪一台。

[设备选择命令示例](#r7-adb-设备选择命令) · [Android ADB 文档](https://developer.android.com/tools/adb?hl=zh-cn)

<a id="r7-adb-设备选择命令"></a>

#### ADB 设备选择命令

只想开启 TCP/IP 5555 时，可以使用[Open Wireless Debugging](open-wireless-debugging.md)，打开应用，选择手机后点击「Enable wireless debugging」，不必另行安装 ADB。下面是手动选择设备的示例。

以下命令在电脑上执行。还没有 ADB 时，先从[Platform-Tools 官方下载页](https://developer.android.com/tools/releases/platform-tools)按电脑系统选择下载包，下载后解压。

进入解压后的 `platform-tools` 文件夹，在这个文件夹中打开终端。

Windows PowerShell 把命令开头的 `adb` 换成 `.\adb`；macOS/Linux 换成 `./adb`，后面的参数保持不变。

1. 输入下面的命令，查看设备列表。

   ```sh
   adb devices
   ```

   下面的列表里有一部手机、一台电视和一个模拟器。操作时请用你电脑上显示的编号。

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. 找到要操作的设备，复制第一列的编号。第二列的 `device` 表示已连接。上面的示例中：

   `R58N123ABCD`：用 USB 线连接的手机。

   `192.168.1.50:5555`：通过 Wi-Fi 连接的电视。

   `emulator-5554`：电脑上的 Android 模拟器。

   请使用你的设备列表里显示的编号和端口。

3. 下面用手机和电视分别举例。把 `-s` 后的示例编号换成你刚复制的设备编号，再执行命令。

   查看手机的 Android 版本

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   查看电视的 Android 版本

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. 查看命令返回的版本号。

   示例输出（不需要输入）：

   ```text
   14
   ```

   输出 `14` 表示所选设备运行 Android 14。你的设备可能显示其他版本号。

`-s` 只指定这一次命令要操作的设备，后续命令仍需带上 `-s 设备编号`。

列表显示 `unauthorized` 时，表示尚未授权，先查看[设备未授权的处理方法](#faq-unauthorized-device)。

列表显示 `offline` 时，表示连接不正常，先按[连接故障排查](#faq-connection-troubleshooting)重新连接。

<a id="faq-group-app-and-tool-troubleshooting"></a>

## 应用和工具问题

<a id="faq-app-not-working"></a>

### adb toolbox 打不开或用不了怎么办？

#### 应用打不开或闪退

1. 回到下载应用的地方检查更新。如果是从 Google Play 安装的，请打开[adb toolbox 的 Google Play 页面](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)。
2. 重新打开应用。

更新后还是打不开，可以试试重装。卸载可能清除应用内的数据，请先保存需要的文件和设置，并确认还能从原来的地方下载应用。

#### 能打开应用，但工具用不了

1. 打开「设备」页，确认要操作的设备显示「已连接」。
2. 设备没有连接时，先按[连接前的准备](#faq-connection-setup)检查调试设置、IP 和端口。
3. 点击设备右侧的齿轮图标，选择「选择此设备」。
4. 如果只有一个工具报错，按[单个工具报错的排查步骤](#faq-tool-errors)处理。

<a id="faq-toolbox-initialization"></a>

### 设备显示「已连接」，但工具箱打不开怎么办？

在「设备」页打开已连接的手机或电视旁边的齿轮菜单，点「选择此设备」。看到「已选择设备」后再打开工具。仍然无法打开时，重新连接后再试。

1. 在 adb toolbox 的「设备」页点击设备右侧的齿轮图标，选择「断开连接」。
2. 重新连接设备，从右侧齿轮菜单中选择「选择此设备」。
3. 重新打开工具。

如果终端能正常执行命令，只有某个工具打不开，按[单个工具报错的处理方法](#faq-tool-errors)排查。

有些工具需要读取设备信息或访问系统功能，能连接设备不代表所有操作都有权限。

提示 ADB 权限受限时，查看[设备的调试权限说明](device-debugging-restrictions.md#adb-permissions)，找到报错对应的处理步骤。系统仍会限制部分操作。

<a id="faq-tool-errors"></a>

### 使用工具时报错怎么办？

1. 在 adb toolbox 的「设备」页找到要操作的设备，确认显示「已连接」。
2. 点击右侧的齿轮图标，选择「选择此设备」。
3. 重新打开出错的工具，再操作一次，记下或截下完整报错。
4. 如果还报错，请记下手机型号、Android 版本和应用版本，并说明报错前点了哪些按钮。反馈时附上完整报错。
5. 发送截图前，先遮住配对码等私人信息。
6. 通过应用内的「建议与反馈」提交问题，或发邮件到 `support@nextaix.com`。

<a id="faq-app-info-redirect"></a>

### 应用一直跳到 Android 的「应用信息」页面怎么办？

回到下载应用的地方检查更新，再重新打开应用。如果是从 Google Play 安装的，请在[adb toolbox 的 Google Play 页面](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)检查更新。

#### 打开文件或保存截图时跳转

1. 在手机的「设置 → 应用」中找到 adb toolbox，查看文件访问权限。
2. Android 11 及以上可在设置中搜索「所有文件访问权限」，找到 adb toolbox 并允许；旧版 Android 允许存储权限。
3. 回到 adb toolbox，重新打开文件或保存截图。

如果每次启动都跳到「应用信息」，却没有说明需要允许什么权限，请通过应用内反馈说明出现问题前做了哪些操作。

<a id="faq-libfs-error"></a>

### `lib/arm/libfs.so` 无法访问或找不到怎么办？

先看 `lib/arm/libfs.so` 后面的完整提示。应用组件加载失败和命令里的文件找不到，处理方法不同。

1. 回到下载应用的地方检查更新。如果是从 Google Play 安装的，请打开[adb toolbox 的 Google Play 页面](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)。更新后重新打开应用，再试一次。
2. 如果是自己输入的命令，检查里面是否写了旧版应用的文件路径，以及文件现在是否还在那个位置。
3. 还是出现同样的错误时，通过应用反馈发送完整报错、应用版本和出错前的操作。

<a id="faq-storage-permission"></a>

### 为什么需要访问手机里的文件？

查看手机里的文件、把另一台设备的文件保存到手机，或保存截图时，都需要允许 adb toolbox 访问手机存储。

在 Android 11 及以上版本中，系统会要求「所有文件访问权限」。旧版 Android 会要求存储权限。

这项权限只适用于本机存储。连接另一部手机时，能读到哪些文件取决于那部手机的系统权限。其他应用的私有文件夹仍受保护。[Android 共享存储权限](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### 为什么我的手机上有这个应用？

1. 打开手机的「设置 → 应用」，找到 adb toolbox，进入「应用信息」。
2. 查看安装来源或「应用详情」。如果有商店入口，打开并核对应用名称与开发者。

应用也可能随手机迁移或备份恢复而安装。仅凭应用名称无法确定是谁安装的。确认不再需要时，可以在系统设置中卸载。

<a id="faq-group-commands-and-permissions"></a>

## 命令和权限问题

<a id="faq-command-not-working"></a>

### ADB 已连接，但无法执行命令怎么办？

#### 先检查连接

1. 打开 adb toolbox 的「设备」页，确认要操作的设备显示「已连接」。
2. 点击设备右侧的齿轮图标，选择「选择此设备」。
3. 打开「终端」，在「设备列表」点显示设备名称的终端卡片。已经打开这台设备的终端时，直接用原来的标签。如果找不到列表，点房子图标回到列表。输入 `pwd` 并发送。

**能显示文件夹的位置**：说明连接正常，再检查原命令的拼写、文件路径和权限。

#### 没有显示结果时

1. 回到「设备」页，点击设备右侧的齿轮图标，选择「断开连接」。
2. 再次打开齿轮菜单，点「选择此设备」，等到提示「已选择设备」。
3. 回到这台设备的终端，再输入一次 `pwd`。

如果命令提示 ADB 权限受限，请查看[设备的调试权限说明](device-debugging-restrictions.md#adb-permissions)。如果提示文件不存在，先确认文件是否在当前连接的设备上，再核对路径。

<a id="faq-command-errors"></a>

### 命令执行失败，或结果不对怎么办？

1. 先在「设备」页确认选中的是哪一台设备。自己的手机和另一台设备，文件位置、系统版本和权限可能不同。
2. 提示「找不到文件」时，确认文件在这次连接的设备上，再检查文件名和完整路径是否写对。
3. 提示没有权限时，检查命令是否要读取其他应用的私有文件，或修改受系统保护的设置。

请使用文件在这台设备上的完整路径，例如 `"/sdcard/Download/My File.txt"`。把示例换成实际路径。如果文件名里有空格，把整个路径放在引号里。

有些命令只适用于特定 Android 版本或机型。会删除文件或修改系统设置的命令，先弄清用途再执行。

<a id="faq-permission-denied"></a>

### 执行命令时提示 `Permission denied` 怎么办？

`Permission denied` 表示命令被所连接设备的 Android 系统拦下了。先看这条命令要做什么，再按下面对应的情况处理。

#### 读取其他应用的私有文件时

1. 这类文件受系统保护。先在文件所在的设备上打开原应用，查看是否有「导出」或「分享」功能。
2. 如果有，把需要的文件保存到「下载」等普通文件夹，再回到 adb toolbox 操作。

**执行脚本时**：Android 的共享存储 `/sdcard` 禁止直接执行文件。请按[如何在 ADB 临时目录运行脚本](#faq-sdcard-execute-permission)操作。

**修改系统设置时**：有些操作只允许系统或获得特定权限的应用执行。

如果报错与手机额外的 ADB 设置有关，可按机型检查[设备的额外调试设置](device-debugging-restrictions.md#adb-permissions)。即使改了这些设置，其他应用的私有文件和受保护的系统功能仍有访问限制。

<a id="faq-stdin-error"></a>

### `sh: <stdin>` 提示无法访问或找不到怎么办？

1. 检查命令拼写，以及文件名是否写对。
2. 确认文件在这次连接的设备上。
3. 只写文件名找不到时，改用完整路径，例如 `/sdcard/Download/文件名`。请换成实际文件的位置。
4. 文件明明存在却仍然无法访问时，检查命令是否有权读取这个文件。

`<stdin>` 是 Shell 的标准输入，在这里指终端输入。继续看后面的报错，确认是找不到文件，还是没有读取权限。

<a id="faq-sdcard-execute-permission"></a>

### 为什么无法给 `/sdcard` 里的脚本加上执行权限？

`/sdcard` 是手机的共享存储区。Android 禁止从这里直接执行脚本或程序，`chmod +x` 改不了这个限制。

#### 运行你信任的 Shell 脚本

1. 在 adb toolbox 打开存有脚本的那台设备的终端。下面用该设备「下载」目录里的 `example.sh` 举例。
2. 输入 `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"`，把脚本复制到 ADB 的临时目录。请换成脚本的实际路径。如果提示临时目录里有同名文件，请换个目标文件名再复制。
3. 复制成功后，输入 `sh "/data/local/tmp/example.sh"`。如果上一步换了目标文件名，这里也要一起改。

如果复制时提示没有权限，请先确认能否读取脚本，以及设备是否允许 ADB 写入临时目录。脚本运行后才报权限错误时，请检查是哪条命令被系统拦下。

<a id="faq-slow-commands"></a>

### 命令执行太慢怎么办？

1. 打开「终端」，在没有运行其他命令的窗口里输入 `pwd`，查看当前文件夹的位置。
2. 如果 `pwd` 也很慢，先断开后重新连接。连接另一部手机或电视时，还要确认两台设备的 Wi-Fi 稳定。
3. 如果只有某条命令很慢，检查它是否正在扫描大量文件，或显示很多内容。

实时日志等命令会一直运行，通常需要手动停止。

<a id="faq-group-data-recovery"></a>

## 数据恢复

<a id="faq-deleted-files"></a>

### 能恢复已删除的文件吗？

adb toolbox 无法找回已经删除的文件。「拉取」只能复制设备上还能读取的文件。

误删后，先查回收站和以前的备份；不知道备份在哪里时，可以向手机厂商询问。

#### 照片和视频

1. 打开手机相册的「最近删除」或回收站。使用 Google 相册时，进入「合集 → 回收站」。
2. 选中要找回的照片或视频，点击「恢复」。 [Google 相册恢复指南](https://support.google.com/photos/answer/9343482?hl=zh-Hans)

#### 文档和下载的文件

1. 打开删除文件时用的应用，查找回收站。Google 文件极客可从左上角菜单进入「回收站」。
2. 选中文件，点击「还原」。通过终端删除的文件通常不会进入这些应用的回收站。 [文件极客恢复指南](https://support.google.com/files/answer/10607740?hl=zh-Hans)

回收站里找不到时，再查看云端备份、电脑或存储卡上有没有副本。

恢复出厂设置会清除现有本地数据，不能用来找回误删的文件。

<a id="faq-sms-and-chat-recovery"></a>

### 能恢复短信或聊天记录吗？

adb toolbox 不能恢复已删除的短信或聊天记录。这些记录由系统或聊天应用保存，找回时需要检查它们原来的备份。

#### 短信

1. 先向手机厂商确认，这个机型的短信备份在哪里、怎样恢复。
2. 使用过 Google 备份时，在系统设置中搜索「备份」，查看是否包含短信和彩信。
3. 恢复前，先确认备份内容和恢复方法。[Android 备份与恢复](https://support.google.com/android/answer/2819582?hl=zh-Hans)

若恢复短信需要重置手机，重置会清除本地数据。不要为了试着恢复而直接重置。

#### 聊天记录

1. 在原聊天应用中查找「备份」「迁移」或官方恢复指南。
2. 确认备份使用的账号和备份时间。
3. 确认恢复是否会覆盖现有记录，并先保存近期的重要消息。

<a id="faq-group-features-and-learning"></a>

## 功能使用与学习

<a id="faq-capabilities"></a>

### adb toolbox 能做什么？

连接并选中手机、平板或电视后，可以输入命令、查看日志、管理应用和传输文件。常用工具还有截图、电视遥控、文字输入，以及 CPU、内存和电池状态查看。

能使用哪些功能，还要看设备的 Android 版本、机型，以及系统允许的权限。

<a id="faq-photos-and-videos"></a>

### 能查看另一台设备的图片和视频吗？

视频可以在浏览器中直接播放，无需提前下载。

1. 在「设备」页连接并选中存有图片或视频的那台设备。
2. 打开「设备文件」，进入图片或视频所在的文件夹。列表会显示图片和视频的缩略图。
3. 点文件名打开预览。看视频时，在浏览器里点播放。

播放失败时，先确认浏览器是否支持该视频格式。想把图片或视频保存到手机，可以按下面的步骤使用「从设备拉取」。

#### 把图片或视频保存到手机

1. 打开「设置 → 本地文件 → 默认拉取目录」。进入要保存到的文件夹，再点「设为默认拉取目录」。
2. 回到「设备文件」，找到要保存的文件，点文件右侧的三个点，再点「从设备拉取」。
3. 看到「保存成功」后，用手机的文件管理器打开刚选的文件夹。

<a id="faq-scheduled-screenshots"></a>

### 能延时或重复截屏吗？

可以。先选中设备，再打开「截图」。只截一次，选「延时截图」；想隔一段时间截一张，选「循环截图」。图片会保存到设置的截图文件夹。

#### 延时截图

1. 在 adb toolbox 的「设置」里选好「截图保存目录」。
2. 选中要截图的设备，打开「截图」，在操作菜单点「延时截图」。如果系统询问是否允许访问文件，请点「允许」。
3. 输入 1 至 60 秒，点右上角的勾号开始倒计时。倒计时结束后，到刚选的文件夹找截图。
4. 连接自己的手机时，可以切到需要截图的应用，但不要关闭截图工具。

#### 循环截图

1. 在「截图」的操作菜单点「循环截图」，填入 1 至 60 秒的间隔，再点右上角的勾号。每张图片都会存到「截图保存目录」。
2. 保持设备连接。结束时，点击截图工具右下角的停止图标。

如果截图工具先让你选目录，选好后再点一次「延时截图」或「循环截图」。截图前保持设备连接，计时期间先别切换选中的设备。切到其他页面时，计时还会继续。点停止图标或关闭截图工具可以结束计时。

<a id="faq-shell-profiles"></a>

### 如何使用历史命令和 Shell 配置？

#### 再次执行以前的命令

1. 在「终端」工具栏点击时钟形状的历史图标，显示以前执行过的命令。
2. 点击一条历史命令，把它填入输入框。此时不会立即执行。
3. 确认当前选择的设备，以及命令中的路径和参数，再执行。

#### 使用保存的配置

1. 在 adb toolbox 的「设置 → 环境变量」中保存常用变量、命令别名或 `PATH`。`PATH` 用来指定从哪些文件夹查找命令。
2. 回到终端，展开工具栏，点击终端形状的配置图标，打开「应用环境变量」。
3. 选择要使用的本地或远程配置，看到「应用环境变量成功」后，再输入命令。

切换设备后，先看看命令中的文件路径在那台设备上是否存在。

<a id="faq-apk-backup-and-installation"></a>

### 在哪里保存或安装 APK？

要保存已安装应用的安装包，可以在应用详情页点「拉取此应用」。拿到的是一个可以单独安装的 APK 时，可以用系统文件管理器打开。

在 adb toolbox 的文件工具里点 APK，会先看到提示，然后打开文件操作菜单。[Google Play 安装权限说明](https://support.google.com/googleplay/android-developer/answer/12085295)

#### 保存安装包

1. 在「设备」页选中装有该应用的设备，再打开「应用」，进入该应用的详情页。
2. 点击「拉取此应用」。如果手机提示需要访问文件，先授权。如果还没设置保存目录，按提示选一个文件夹。
3. 看到「保存成功」后，用手机的文件管理器打开提示中显示的路径。

安装包只包含安装应用所需的文件，不包含聊天记录、账号和设置。这些数据要通过原应用或 Android 的备份功能另行保存。 [Android 备份与恢复](https://support.google.com/android/answer/2819582?hl=zh-Hans)

部分应用由多个 APK 文件组成，单独保存其中一个文件不一定能重新安装。遇到这种情况，请从原来的应用商店安装，或向发布者索取适用于你的设备的完整安装包。[Android 应用安装包说明](https://developer.android.com/guide/app-bundle/)

#### 安装可以单独使用的 APK

1. 先确认安装包来源可信，再在要安装应用的设备上，用系统文件管理器打开 APK。
2. 使用系统安装器完成安装。如果应用已经上架 Google Play，也可以直接从商店安装。

<a id="faq-battery-simulation"></a>

### 电池模拟可以用来做什么？

电池模拟会暂时改变系统显示的电量或充电状态。比如把电量调低后，可以查看系统会不会弹出低电量提醒。模拟不会改变实际电量，也不会开始或停止充电。

1. 先选中要操作的设备，打开「电池」，点击「开始电池模拟」。
2. 把电量调到你想查看的数值，或切换充电状态，再看手机上的提示。
3. 结束模拟时，点「恢复真实电池状态」。电池页会重新显示实际电量和充电状态。

<a id="faq-learn-adb"></a>

### 在哪里学习 ADB？

可以从 [Android 官方 ADB 指南](https://developer.android.com/tools/adb)开始。

指南介绍了如何通过 Wi-Fi 连接、查看设备列表、指定设备和运行 Shell 命令。

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## 隐私与安全

<a id="faq-suspicious-device"></a>

### 怀疑手机被入侵、安装了恶意软件或被监控怎么办？

1. 先联系手机厂商，说明机型和出现的异常，请厂商协助检查。
2. 如果手机有 Google Play，点击商店里的头像，进入「Play 保护机制 → 设置」，开启应用扫描。[Android 安全排查](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid&hl=zh-Hans)
3. 到系统设置中检查安全更新。
4. 发现陌生登录时，用另一台可信设备检查受影响账号的安全事件和已登录设备。使用 Google 账号时，可在账号的安全设置中查看。

无法登录时，使用账号提供方的官方恢复流程。[Google 账号安全指南](https://support.google.com/accounts/answer/6294825?hl=zh-Hans)

确实需要恢复出厂设置时，先保存重要资料，确认备份能打开、原账号能登录，再操作。

重置会清除手机上的本地数据。[恢复出厂设置前的准备](https://support.google.com/android/answer/6088915?hl=zh-Hans)

<a id="faq-forgotten-lock-screen-password"></a>

### 忘了锁屏密码，能用 adb toolbox 解锁吗？

adb toolbox 不能找回或跳过锁屏 PIN、图案或密码。锁屏密码由 Android 系统验证，应用里的「解锁屏幕」也需要通过验证。

请先联系手机厂商，根据机型查看官方处理办法。[Android 解锁指南](https://support.google.com/android/answer/7663172?hl=zh-Hans)

如果厂商建议重置，先完成下面的检查。重置会清除本地数据，之后还可能要求验证原账号。

#### 重置前的检查

1. 查看以前有没有备份。部分备份还需要原来的锁屏密码才能恢复。
2. 在另一台设备上，确认能登录手机原来的账号。
3. 如果最近改过 Google 账号密码，Google 建议等 24 小时再重置手机。
4. 确认备份和账号情况后，再决定是否按厂商流程重置。[恢复出厂设置前的准备](https://support.google.com/android/answer/6088915?hl=zh-Hans)

<a id="faq-privacy-and-security"></a>

### adb toolbox 会收集哪些数据？

应用会记录页面访问等使用信息，也会收集崩溃或无响应的报告，帮助我们排查故障。

相关服务还可能处理 IP 地址、设备型号、系统和应用版本等信息，或从 IP 推算大致地区。

主动发送反馈时，填写的内容和附加文件也会一并提交。

广告和其他第三方服务会处理哪些数据、用来做什么，以及怎样联系我们，请参阅[隐私政策](https://nextaix.com/droidkit/privacy)。

<a id="faq-tracking-components"></a>

### 为什么检测工具会标出「追踪组件」？

检测工具可能会把广告、使用统计和故障诊断组件标为「追踪组件」。

**广告组件**：负责加载和展示广告。

**使用统计**：了解页面和功能的使用情况。

**故障诊断**：用于排查闪退、卡住和无响应。

想了解会处理哪些数据，请查看[adb toolbox 隐私政策](https://nextaix.com/droidkit/privacy) · [Firebase 崩溃与 ANR 说明](https://firebase.google.com/docs/crashlytics/troubleshooting)

<a id="faq-malware-check"></a>

### adb toolbox 是恶意软件吗？

adb toolbox 是用于管理已授权 Android 设备的调试工具。如果对手机上的版本有疑问，可以先核对它的安装来源。

1. 打开手机的「设置 → 应用」，找到 adb toolbox，进入「应用信息」，查看安装来源或「应用详情」。
2. 与官方商店页面上的开发者和应用信息核对。 [adb toolbox 官方商店页](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)

<a id="faq-phone-monitoring"></a>

### adb toolbox 能监控别人的手机吗？

工具箱没有隐藏监控功能。连接别人的手机前，必须先得到机主同意，再在要连接的手机上开启调试、允许连接。

<a id="faq-unauthorized-access"></a>

### adb toolbox 能入侵他人的设备吗？

adb toolbox 不能绕过别人的锁屏密码或账号验证。连接手机前，需要先在手机上允许调试。如果是自己的手机忘了密码，请向手机厂商查询处理办法。
