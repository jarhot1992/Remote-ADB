<a id="tutorial-remote-connection"></a>

# 连接另一部手机或平板

用 adb toolbox 通过 Wi-Fi 连接另一部 Android 手机或平板。首次连接时，在另一台设备上查看配对码和端口。原来的配对仍有效时，可以直接重连。

[README](../../../README.md) · [帮助中心](README.md) · [常见问题](FAQ.md) · [教程](tutorials.md) · [Languages](../README.md)

## 章节目录

- [开始前](#preparation-title)
- [Android 11 及以上：开启无线调试](#section-1)
- [填写配对信息并连接](#section-2)
  - [已经配对，只需重新连接](#already-paired)
- [通过电脑开启无线调试（Android 5.0 及以上）](#section-3)
- [确认连接成功](#connection-check)

先在要连接的另一部安卓手机或平板上开启调试，再用自己手机上的 adb toolbox 通过 Wi-Fi 连接。看到另一台设备显示「已连接」后，点它旁边的齿轮，再点「选择此设备」。

另一台设备有「无线调试」开关时，可以[用配对码连接](#section-1)。找不到开关，或希望用电脑设置时，查看[用电脑开启无线调试](open-wireless-debugging.md)。

<a id="preparation-title"></a>

## 开始前

- 让两台设备连上同一个 Wi-Fi。访客 Wi-Fi 可能不允许设备互相连接。
- 在另一部手机或平板的「设置 → 关于手机／关于平板」中查看系统版本，并确认是否提供「无线调试」。

设置界面可能因系统版本而异。填写 IP 地址、端口和配对码时，请以要连接的设备上显示的信息为准。

<a id="section-1"></a>

## Android 11 及以上：开启无线调试

1. 在另一部手机或平板上打开设置，进入「关于手机」或「关于平板」。

   ![在要连接的手机上打开「关于手机」。](../assets/tutorials/t1.webp)

   在要连接的手机上打开「关于手机」。

2. 连续点击「版本号」或「内部版本号」，直到开发者选项开启。

   ![连续点击版本号。](../assets/tutorials/t2.webp)

   连续点击版本号。

3. 返回设置，打开「开发者选项」。找不到时，可以在设置里搜索这个名称。

   ![进入 Developer options（开发者选项）。](../assets/tutorials/t3.webp)

   进入 Developer options（开发者选项）。

4. 进入「无线调试」。如果手机要求同时开启 USB 调试，再打开 USB 调试开关。

   ![USB 调试和无线调试都在开发者选项中。](../assets/tutorials/t4.webp)

   USB 调试和无线调试都在开发者选项中。

5. 开启无线调试，记下主页面上的 IP 地址和连接端口。

   ![IP address & Port 显示 IP 地址和连接端口，用它们填写连接信息。](../assets/tutorials/t5.webp)

   IP address & Port 显示 IP 地址和连接端口，用它们填写连接信息。


<a id="section-2"></a>

## 填写配对信息并连接


### 第一次配对，或原来的配对已失效

1. 在另一部手机或平板上点击「使用配对码配对设备」，记下配对端口和配对码，保持弹窗打开。

2. 在自己的手机上打开 adb toolbox，进入「设备」页，点击「添加新设备」。

3. 选择「远程连接」和「通用方式」，点击「继续」。

4. 开启「配对码」开关，关闭「启用 TCP/IP 5555（推荐）」。这次使用刚才记下的连接端口。

5. 在自己的手机上填 IP 地址、连接端口、配对端口和六位配对码。前两项看另一台设备的「无线调试」主页，后两项看配对窗口。填完前让窗口保持打开。

   ![连接端口来自无线调试主页面，配对端口来自配对码弹窗。](../assets/tutorials/t9.webp)

   连接端口来自无线调试主页面，配对端口来自配对码弹窗。

6. 在自己的手机上点「配对」。看到「设备已配对，现在可以连接。」后，在同一页面点「连接」。

   如果配对失败，先[重新打开配对窗口获取新配对码](device-debugging-restrictions.md#pairing-code-fails)。

7. 回到「设备」页，确认另一台设备显示「已连接」。如果只显示已配对，按[已配对却连不上](device-debugging-restrictions.md#adb-paired-no-connection)检查。


<a id="already-paired"></a>

### 已经配对，只需重新连接

1. 在另一部手机或平板的「无线调试」主页面，查看当前的 IP 和连接端口。

2. 在 adb toolbox 中选择「添加新设备 → 远程连接 → 通用方式 → 继续」。

3. 保持「配对码」开关开启，关闭「启用 TCP/IP 5555（推荐）」。填写 IP 和连接端口，不用再次填写配对码。

4. 点击「连接」。如果提示未授权，先查看[ADB 未授权的处理步骤](FAQ.md#faq-unauthorized-device)，再重新配对。


- 两台设备换过 Wi-Fi 或要连接的设备重启后，用[现在显示的地址和端口](device-debugging-restrictions.md#adb-reconnect-after-network)重连。
- 如果提示未授权，按[设备未授权的处理方法](FAQ.md#faq-unauthorized-device)检查。

<a id="section-3"></a>

## 通过电脑开启无线调试（Android 5.0 及以上）

1. 电脑方法也可用于 Android 11 及以上、支持 ADB 的手机。准备 USB 数据线，按[打开无线调试](open-wireless-debugging.md)下载电脑应用、授权并开启，再回到 adb toolbox 连接。无需另行安装 ADB，也不用输入命令。


[教程](open-wireless-debugging.md)


<a id="connection-check"></a>

## 确认连接成功

1. 在 adb toolbox 的「设备」页，找到刚连接的手机或平板。
2. 点设备名称右侧的齿轮，再点「选择此设备」。等到提示「已选择设备」，再打开工具。
3. 打开「终端」，在「设备列表」点带有这台设备名称的终端卡片。如果这台设备的终端已经打开，切到它的标签。输入 `pwd` 并发送。看到文件夹路径（包括单独的 `/`）就说明这台设备的终端有响应。
4. 命令没有结果时，按[已连接却无法运行命令](FAQ.md#faq-command-not-working)检查。
5. 想看另一台设备上的视频，可以在[设备文件中找到视频，再用浏览器在线播放](FAQ.md#faq-photos-and-videos)，无需先下载。

### 连接失败时

#### 重新开启无线调试后连不上

1. 重新查看无线调试主页面上的连接端口，端口可能已经改变。
2. 把现在的连接端口填入 adb toolbox，再点击「连接」。配对授权还有效时，不用重新配对。

#### 手机重启后，电脑开启的无线连接失效

1. 用 USB 数据线把手机重新连接到电脑。
2. 在电脑上重新打开[Open Wireless Debugging](open-wireless-debugging.md#run-tool)。在手机上允许调试，再在电脑上选中这部手机，点击「Enable wireless debugging」。
