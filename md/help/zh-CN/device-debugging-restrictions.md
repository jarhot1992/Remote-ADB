<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# 不同设备的调试限制

按 Android 机型或提示查找调试故障的处理步骤，包括找不到 USB 或无线调试、配对后连不上、断线和权限不足。

[README](../../../README.md) · [帮助中心](README.md) · [常见问题](FAQ.md) · [教程](tutorials.md) · [Languages](../README.md)

## 章节目录

- [按机型查找](#device-brands)
  - [选择品牌](#choose-debugging-brand)
    - [Amazon](#debugging-brand-amazon)
    - [ASUS](#debugging-brand-asus)
    - [Bigme](#debugging-brand-bigme)
    - [BOOX](#debugging-brand-boox)
    - [Fairphone](#debugging-brand-fairphone)
    - [FCNT](#debugging-brand-fcnt)
    - [Google](#debugging-brand-google)
    - [Hisense](#debugging-brand-hisense)
    - [HONOR](#debugging-brand-honor)
    - [Huawei](#debugging-brand-huawei)
    - [Infinix](#debugging-brand-infinix)
    - [iQOO](#debugging-brand-iqoo)
    - [Kyocera](#debugging-brand-kyocera)
    - [Lenovo](#debugging-brand-lenovo)
    - [Meizu](#debugging-brand-meizu)
    - [Moaan](#debugging-brand-moaan)
    - [Motorola](#debugging-brand-motorola)
    - [OnePlus](#debugging-brand-oneplus)
    - [OPPO](#debugging-brand-oppo)
    - [POCO](#debugging-brand-poco)
    - [realme](#debugging-brand-realme)
    - [REDMAGIC](#debugging-brand-redmagic)
    - [Redmi](#debugging-brand-redmi)
    - [Samsung](#debugging-brand-samsung)
    - [Sharp](#debugging-brand-sharp)
    - [Sonim](#debugging-brand-sonim)
    - [Sony](#debugging-brand-sony)
    - [TCL](#debugging-brand-tcl)
    - [Unihertz](#debugging-brand-unihertz)
    - [vivo](#debugging-brand-vivo)
    - [Xiaomi](#debugging-brand-xiaomi)
  - [选择系统](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [无线配对失败](#wireless-pairing)
  - [找不到「无线调试」](#wireless-setting-missing)
  - [一直在搜索配对服务](#pairing-service-search)
  - [手机有配对码，通知却没出现](#pairing-notification-missing)
  - [配对码失效，或输入后马上失败](#pairing-code-fails)
- [掉线后恢复连接](#reconnect-adb)
  - [锁屏或切到后台就掉线](#adb-background-disconnect)
  - [换了 Wi-Fi 或手机重启](#adb-reconnect-after-network)
  - [显示已配对，却连不上](#adb-paired-no-connection)
- [ADB 权限受限](#adb-permissions)
  - [调试开关灰色或打不开](#debugging-switch-blocked)
  - [已连接，操作仍提示权限不足](#adb-operation-denied)
  - [某些文件读不到，或截图是黑的](#adb-files-and-screenshots)
  - [安装或更新 APK 失败](#adb-apk-installation)
    - [签名不匹配](#apk-signature-mismatch)
    - [系统版本不兼容](#apk-android-version)
    - [安装包不完整](#apk-missing-split)
    - [不能覆盖安装旧版](#apk-version-downgrade)
    - [安装验证失败](#apk-verification-failed)
    - [取消了安装确认](#apk-install-confirmation-cancelled)
- [USB 调试中断](#usb-debugging)
  - [没有「允许 USB 调试」提示](#usb-authorization-missing)
  - [锁屏后只能充电](#usb-locked-charge-only)
  - [切换 USB 用途后掉线](#usb-mode-disconnect)

找不到 USB 调试或无线调试开关时，查看手机或平板的[品牌说明](#device-brands)。连不上时，查看[无线配对的排查步骤](#wireless-pairing)。连上后如果[经常断线](#reconnect-adb)或[提示权限不足](#adb-permissions)，可以直接查看对应的处理步骤。

<a id="device-brands"></a>

## 按机型查找


<a id="choose-debugging-brand"></a>

### 选择品牌

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### Fire 平板开了 USB 调试，电脑还是找不到

Fire OS 7，USB 用途选了「相机」（PTP）或其他模式。

1. 下拉通知栏，点开 USB 通知，选择「文件传输」。没有通知时，到「设置 → 设备选项 → 开发者选项 → USB 电脑连接」里改。
2. 出现「允许 USB 调试」时，确认是自己的电脑，再点允许。

- [Amazon Fire 平板 ADB 连接说明](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### 侧边接了配件，电脑就识别不到手机

两个 USB-C 口一起用时，侧边口通常优先，底部口的功能可能受限。

1. 先断开侧边 USB-C 配件，只保留底部接电脑的数据线。
2. 看看电脑的设备列表里有没有这部手机。

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [华硕双 USB-C 接口说明](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### 点版本号没反应，打不开「开发者选项」

Android 14，系统版本 2.4.8。

1. 打开 Bigme 应用商店，找到「系统 → 设置」，更新「设置」应用。
2. 更新后回到「关于手机」，再点版本号，看看「开发者选项」有没有出现。

- Bigme HiBreak Pro

- [HiBreak Pro 系统规格](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### 一切出 adb toolbox，配对搜索就停了

Android 14，固件 3.0.6，且设置里有「后台应用刷新（Background App Refresh）」。

1. 在「设置 → 后台应用刷新」里允许 adb toolbox 后台运行。打开 adb toolbox 重新配对。

- Bigme HiBreak Pro Color

- [HiBreak Pro Color 系统规格](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### 阅读器一休眠，Wi-Fi 就断了

Android 12。

1. 打开「设置 → 电源」，延长休眠后断网的等待时间。调试时也可以让屏幕保持唤醒。
2. 唤醒阅读器，确认 Wi-Fi 连上且「无线调试」开着，再用 adb toolbox 连接。

- Note Air3 C

- [BOOX 电源与休眠设置](https://help.boox.com/653d4/bf180/f6bee)
- [BOOX 官方系统规格](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### 从设置切回来，adb toolbox 重新启动了

Android 15，系统版本早于 FP5.VT2P.C.089。

1. 打开「设置 → 系统 → 系统更新」，安装 FP5.VT2P.C.089 或更新版本。
2. 手机重启后，在 adb toolbox 重新配对。

- Fairphone 5

- [Fairphone 5 版本记录](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### 无线调试用的 6 GHz Wi-Fi 连不上

Fairphone 5 使用原厂 Android 15，系统版本早于 FP5.VT31.C.114。这个问题在 FP5.VT31.C.114 中已修复。

1. 让两台设备先连同一个可信的 2.4 GHz 或 5 GHz Wi-Fi，然后重新配对。
2. 需要用 6 GHz 时，在「设置 → 系统 → 系统更新」安装 FP5.VT31.C.114 或更新版本。

- [Fairphone 5 的 6 GHz Wi-Fi 修复](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### 已开启 USB 调试，手机仍只充电

/e/OS 4.2，「Trust」中的「限制 USB」设为始终拒绝 USB 连接。

1. 在「设置 → 安全和隐私 → 更多安全和隐私设置 → Trust」检查「限制 USB（Restrict USB）」。
2. 如果是自己的手机，可以暂时改成仅在解锁时允许 USB 连接。解锁后，看看电脑能不能识别手机。调试完成后，再恢复原来的设置。

- Fairphone 5

- [Fairphone 5 的 /e/OS 版本支持](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### 选了「文件传输」却没有 USB 调试授权提示

Android 15。

1. 打开「开发者选项 → 默认 USB 配置」，选「不进行数据传输」。
2. 保持手机解锁，看到「允许 USB 调试」时，确认是自己的电脑再授权。

- Fairphone 6（The Fairphone Gen. 6）

- [Fairphone 6 的 Android 支持版本](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### 清理内存后，配对通知消失了

au 版，Android 16。

1. 重新打开 adb toolbox，再开始配对。
2. 输入配对码前，先别点「メモリクリーナー」（内存清理）。

- arrows We2

- [arrows We2 用户手册](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### 屏幕停在 Fastboot mode，ADB 找不到手机

1. 用音量键选中「Start」，按电源键确认。
2. 进入 Android 并解锁后，重新检查调试开关，再连接。

- [Android Fastboot 模式说明](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### 开启超级省电后，收不到配对通知

支持超级省电模式的 Pixel 3 或更新机型。

1. 打开「设置 → 电池 → 省电模式 → 超级省电模式」。
2. 在允许继续运行的应用中选中 adb toolbox，再开始配对。

- [Pixel 超级省电设置](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### 点了配对通知，键盘马上消失

手机运行 Android 14，并且装了 Edge Gestures。

1. 先暂停 Edge Gestures，再展开 adb toolbox 的配对通知，点输入框填写六位配对码。

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### 连着 Wi-Fi 7，输入配对码后失败

Android 15，Wi-Fi 7 同时使用 5 GHz 和 6 GHz 两个频段。

1. 让手机连上同一路由器的可信 2.4 GHz 网络。用另一台设备配对时，也让它连上这个网络。
2. 在手机上打开新的配对码窗口，用新的六位配对码配对。

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### 手机显示已配对，实际连不上

Android 17 QPR1 Beta 1（CP31.260403.005.A1）。

1. 在「设置 → 关于手机」核对版本号。
2. 如果是这个版本，先安装可用的系统更新，然后重新配对。

- [Android 17 QPR1 Beta 4 发布说明](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### 点了 Wi-Fi 快捷按钮后，调试掉线

Android 17（CP3A.261005.005）。Wi-Fi 开关即使还开着，手机也可能已经从原来的网络断开。

1. 长按 Wi-Fi 快捷按钮，打开网络列表。
2. 重新连上之前用来调试的可信 Wi-Fi。看到「已连接」后，再回到「无线调试」查看地址。

- Google Pixel 10a

- [Pixel 的 Wi-Fi 连接设置](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### 进入维修模式后，找不到原来的应用或文件

Pixel 支持维修模式，已安装 Android 14 的 2023 年 12 月更新或更新版本。

1. 维修结束后，由机主到「设置 → 系统 → 维修模式」退出，并按提示验证身份。
2. 等手机重启，再打开 adb toolbox 查看原来的应用或文件。

- [Pixel 维修模式说明](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### 32 位 APK 装不上

这两款 Pixel 从出厂搭载的 Android 13 起只支持 64 位应用。装 32 位 APK 时，可能会看到 INSTALL_FAILED_NO_MATCHING_ABIS。

1. 找应用发布者获取 64 位版本，再安装。

- Google Pixel 7
- Google Pixel 7 Pro

- [Android 64 位应用兼容性说明](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### 提示 USB 端口有液体或异物，电脑找不到手机

1. 断开 USB 线。如果端口潮湿，先关机，在室温下晾干。
2. 等系统提示可以使用 USB 端口后，再连接电脑。

- [Pixel USB 端口警告排查](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### 锁屏后无法建立新的 USB 连接

Android 16 或更新版本，已打开高级保护里的「USB 保护」。

1. 解锁手机，再连接自己的电脑。

- [Pixel 机型和上市时间](https://support.google.com/pixelphone/answer/15738422)
- [USB 保护支持的 Android 版本](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [USB 保护](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### 「关于手机」里找不到可点按的版本号

海信原厂 Android 11 系统。

1. 打开「设置 → 关于手机」，连续点「内核版本」，直到出现开发者模式提示。
2. 回到设置，打开「开发者选项」找调试开关。

- Hisense A9（HLTE556N）


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### 开启「孩子使用」后，找不到开发人员选项

Magic UI 4–6 或 MagicOS 7–11，且「健康使用手机」或「健康使用平板」已开启未成年人模式。

1. 在设置里打开「健康使用手机」或「健康使用平板」，看看是否开启了未成年人模式。
2. 请让家长确认是否允许调试。需要保留这项保护时，换一台允许调试的设备。

- [荣耀未成年人模式的 ADB 限制与系统范围](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [HONOR Digital Balance 的设备限制](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### 开发人员选项里没有「无线调试」

荣耀 50 使用 Magic UI 5.0，或荣耀 X30 使用 Magic UI 6.1（Android 12）。

1. 在「设置 → 关于手机」核对系统版本。荣耀 50 可以到「系统和更新 → 软件更新」检查是否提供 MagicOS 7.0 或更新版本。
2. 更新后还是找不到开关，可以[用电脑开启无线调试](open-wireless-debugging.md)。

- HONOR 50 5G（荣耀 50）
- HONOR X30（荣耀 X30）


<a id="honor-70-wireless-auth-retry"></a>

##### 已经配对，第一次连接却提示未授权

Android 14，使用自动搜到的地址连接时。

1. 确认「已配对的设备」里还有这条记录。回到「无线调试」页面，记下当前的 IP 地址和连接端口。
2. 在 adb toolbox 手动填入地址和端口。如果第一次提示未授权，就用同一组信息再连一次。
3. 如果还是连不上，可以[用电脑开启无线调试](open-wireless-debugging.md)，改用固定端口连接。

- HONOR 70（荣耀 70，FNE-AN00）


<a id="honor-stay-connected-while-asleep"></a>

##### 息屏后掉线，Wi-Fi 也断了

Magic UI 4 至 6 或 MagicOS 7 至 11，系统里有「休眠时始终保持网络连接」。

1. 在设置中搜索并打开「休眠时始终保持网络连接」，回到 adb toolbox 重新连接。

- [荣耀 Wi-Fi 断开的设置与系统范围](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [HONOR 休眠网络连接说明](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### 息屏或切到后台后，应用被系统关闭

MagicOS 中有「应用启动管理」，且 adb toolbox 仍由系统自动管理。

1. 在设置里搜索「应用启动管理」，找到 adb toolbox，关闭它的「自动管理」。
2. 打开「允许后台活动」。重新打开 adb toolbox，再锁屏试一次。

- [荣耀应用后台运行说明](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### 重启后无线调试显示已开启，却连不上

MagicOS 11（Android 17）。

1. 解锁手机，连上原来用于调试的可信 Wi-Fi。
2. 打开「开发者选项 → 无线调试」，把开关关掉再打开。回到 adb toolbox，用页面上当前的地址和端口重新连接。

- HONOR Magic8 Pro（BKQ-N49）

- [荣耀 Magic8 Pro 型号与更新说明](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### 进入维修模式后，找不到原来的数据

在支持维修模式的 Magic UI 或 MagicOS 上，机主的个人数据会在维修期间隐藏。

1. 维修结束后，由机主打开「我的荣耀 → 服务 → 更多 → 设备维修 → 维修模式」。
2. 如果要保留维修期间新建的文件，先备份。关闭维修模式，输入锁屏密码，再回到 adb toolbox 连接。

- [荣耀维修模式的退出路径和系统范围](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [荣耀维修模式如何保护个人数据](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB 已连上，手机没弹出调试授权

MagicOS 7.0，USB 用途选了「仅充电」。

1. 确认「USB 调试」已开启。在「开发人员选项 → 选择 USB 配置」里如果有「音频来源」，可以临时选它。
2. 弹出调试授权时，确认是自己的电脑再点「允许」，然后看设备列表。调试结束后可以改回原来的 USB 用途。

- HONOR 80 GT（荣耀 80 GT，AGT-AN00）


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### 退出开发者选项或闲置一会儿，USB 调试就关了

1. 回到「开发者选项」，开启「仅充电模式下允许 ADB 调试」。
2. 再开启「USB 调试」，检查电脑是否能识别手机。

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### 开发者选项里没有「无线调试」

EMUI 10–13、EMUI 15.0 和 HarmonyOS 2–4 的部分版本，以及 Mate X3 的 EMUI 14.2。

1. 打开「设置 → 关于手机」，记下完整版本号，再对照下面的华为说明。
2. 如果这个版本没有无线配对开关，华为建议用 USB 数据线把手机接到电脑上调试。

- [华为没有无线调试开关的系统版本](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [华为 Mate X3 的 EMUI 14.2 机型说明](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### 未成年人模式下打不开开发者选项或 USB 调试

华为手机或平板开启了「健康使用手机」的未成年人模式。

1. 请家长确认这台设备是否允许调试。

- [华为 USB 调试开关排查](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT 找不到 Android 的无线配对码

adb toolbox 无法通过 ADB 连接运行 HarmonyOS NEXT 的手机。这些手机使用的是 HDC 调试。

1. 先在「设置 → 关于手机」确认系统版本。
2. 如果在「卓易通」里点「开发者选项」没反应，也找不到六位配对码，请换一台支持 ADB 的 Android 设备。

- [机型和系统版本](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [型号和产品版本](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [ADB 和 HDC 分别在哪些系统上使用](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [HDC 调试说明](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [华为的 HarmonyOS 兼容应用说明](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### 切到设置后，配对搜索停了

EMUI 9.0 及以上，手机管家里有「应用启动管理」时。

1. 打开「手机管家 → 应用启动管理」，找到 adb toolbox。
2. 改为手动管理，允许后台活动，再回到 adb toolbox 配对。

- [华为后台运行设置](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Wi-Fi 信号弱时自动切到移动数据，调试断开

手机设置里有「Wi-Fi+」。

1. 在「设置 → Wi-Fi」里打开更多选项，找到「Wi-Fi+」。
2. 临时关闭「Wi-Fi+」，重新连上原来用于调试的可信 Wi-Fi。需要重连时，按[换了 Wi-Fi 或手机重启](#adb-reconnect-after-network)检查。

- [华为 Wi-Fi+ 说明](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### 开发者选项还能用，应用和文件却不见了

华为手机或平板正在使用「维修模式」。EMUI 12 至 15 的部分手机有这项设置。

1. 维修结束后，由机主打开通知栏的「维修模式」提醒，选「关闭」。也可以在「我的华为 → 服务 → 快捷服务 → 更多 → 维修模式」里关闭。
2. 按提示输入锁屏密码，退出后重新连接。需要保留维修期间新建的文件时，记得在退出前备份。

- [华为维修模式的应用和文件限制](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [华为维修模式适用的 EMUI 版本](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite 能连接，电脑的 ADB 工具却找不到手机

适用于已经用 HiSuite 的 HDB 功能连接、且支持「USB 调试」的手机。

1. HiSuite 的 HDB 和手机的「USB 调试」是两个开关。到手机的「开发者选项」里打开「USB 调试」。
2. 弹出「允许 USB 调试」提示时，确认是自己的可信电脑，再点「允许」。

- [华为 HiSuite 的 HDB 和 ADB 连接说明](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### 仅充电时无法使用 ADB

手机使用支持 ADB 的 EMUI 或 HarmonyOS 4.x。先在「开发者选项」里找仅充电时允许 ADB 调试的开关。

1. 在开发者选项开启「仅充电」模式下允许 ADB 调试。
2. 确认「USB 调试」已开启。

- [机型和系统版本](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [仅充电模式下的 ADB 调试](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### 第一次用 ADB 安装 APK，手机提示「通过 USB 安装」

XOS 16（Android 16）。

1. 在要安装应用的手机上看一下提示，确认是自己刚发起的安装。
2. 如果安装包来源可信，在手机上确认，再回到 adb toolbox 查看安装结果。

- Infinix HOT 60 Pro+（X6886）

- [Infinix HOT 60 Pro+ 的 XOS 16 更新范围](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB 已连上，安装 APK 却提示被拒绝

型号 X678B，运行 Android 14。

1. 先看看应用商店里有没有这款应用。
2. 如果应用只提供 APK，确认文件来自应用发布者，再到要安装应用的手机上用文件管理器打开。还被拦截时，看清提示，再向发布者确认适用的版本。

- Infinix NOTE 30 Pro（X678B）


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### 切到设置后，应用停止搜索配对服务

如果切到设置就停止搜索，看看电池设置里有没有「后台高耗电」或「后台耗电管理」。部分 OriginOS 6 设备也有这个设置。

1. 打开「设置 → 电池 → 后台高耗电」或「后台耗电管理」，找到 adb toolbox，允许后台运行，再重新开始配对。


<a id="iqoo-usb-simulated-touch"></a>

##### USB 已连上，但模拟点击没反应

部分 OriginOS 或 Funtouch OS 手机的「开发者选项」里有「USB 模拟点击」。

1. 在「开发者选项」打开「USB 模拟点击」，再点一次试试。
2. 调试结束后把开关恢复原样。


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### 受管理的手机打不开开发者选项或 USB 调试

如果你的手机由京瓷 Device Control 6.0 管理，管理员可以关闭开发者选项或 USB 调试。运行 Android 13 至 15 的 DuraForce EX 也可能遇到这种情况。

1. 如果整个「开发者选项」打不开，请管理员检查 Device Control 的「禁用调试功能（デバッグ機能の無効化）」。
2. 如果只是 USB 调试开关打不开，请管理员检查「USB 限制」中的「禁用 USB 调试（USB デバッグの無効化）」。

- [京瓷 Device Control 支持的设备和系统](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [京瓷 Device Control 6.0 的调试策略](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### 两个 USB-C 口同时使用时，电脑识别不到平板

如果两个 USB-C 口都接了配件或线缆，平板会优先使用侧边的 10 Gbps 接口。

1. 先断开另一个 USB-C 口的配件，只保留连到电脑的那条线。
2. 如果电脑接在底部，改用侧边的 10 Gbps 接口，再看电脑上能否找到平板。

- Lenovo Legion Tab（TB320FC）

- [联想 Legion Tab 的 USB-C 接口图和优先顺序](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### 已连上 Flyme 手机，但操作提示权限不足

先看看「开发者选项」里有没有「Flyme 支付保护」。

1. 如果确认是「Flyme 支付保护」拦住了操作，先记下开关状态，再临时关闭。关闭期间支付保护会暂停。
2. 重新连接，执行刚才被拦住的操作。调试结束后把开关恢复原样。


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### 已开启开发者模式，却找不到 USB 调试开关

Android 11，系统版本 MAS_EPD305_L81B804_T44_V09。

1. 打开阅读器自己的「设置 → 应用管理」，在里面开启「USB 调试」。
2. 在电脑上看看手机有没有出现。如果还是找不到，查看[USB 调试中断](#usb-debugging)。

- Moaan InkPalm Plus（墨案迷你阅 Plus）


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### USB 调试后重启，无线调试只显示 IP，没有端口

Android 15，使用过 USB 调试后又重启了手机。

1. 在目标手机的「开发者选项」里关闭「无线调试」，再打开。
2. 等「IP 地址和端口」都显示出来，再回到 adb toolbox 用新端口连接。

- motorola edge 40 neo

- [motorola edge 40 neo 的 Android 15 手册](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### 安全文件夹里的应用收不到配对通知

Android 13、14 或 16 上，如果 adb toolbox 装在 Moto Secure 的「安全文件夹」里，先看看文件夹是否隐藏了通知。

1. 可以直接用安全文件夹外的 adb toolbox 配对。
2. 需要在文件夹里配对时，先解锁安全文件夹，再打开菜单里的「通知管理器」。新版要先点「更多设置」。允许显示通知后再配对。

- [Moto Secure 的 Android 13 通知说明](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Moto Secure 的 Android 14 通知说明](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Moto Secure 的 Android 16 通知说明](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### 开启 Moto Unplugged 后，通知栏没有配对通知

Android 14 和 16 上，Moto Unplugged 会隐藏通知栏中的通知。

1. 从快捷设置或桌面小组件结束 Moto Unplugged。
2. 重新打开 adb toolbox 配对，下拉通知栏，确认能看到配对通知。

- [Moto Unplugged 的 Android 14 使用手册](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Moto Unplugged 的 Android 16 使用手册](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### 省电模式一开，adb toolbox 图标变灰，配对通知也没了

Android 16，已开启「最高省电模式（Maximum battery saver）」。

1. 下拉快捷设置，长按「省电模式」，切回「标准省电」或暂时关闭省电模式。
2. 等 adb toolbox 的图标恢复，再打开应用配对。

- [摩托罗拉 Android 16 的最高省电模式](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### 亮屏时连接正常，息屏后才掉线

Android 16。

1. 打开「设置 → 电池 → 应用待机优化」，选择 adb toolbox。
2. 关闭该应用的自动优化，将息屏待机优化（Standby sleep optimization）设为「不优化」，再息屏试一次。

- moto g35 5G

- [moto g35 5G 待机优化设置](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### 共享屏幕时，配对通知点不开

型号 CPH2451，系统为 OxygenOS 15.0.0.203。

1. 先结束屏幕共享，再配对一次。如果还是看不到通知，查看[手机有配对码，通知却没出现](#pairing-notification-missing)。

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### 一锁屏或解锁，调试就短暂掉线

Android 16，使用固定端口 5555 连接时。

1. 等设备重新上线，再继续刚才中断的操作。
2. 如果设备仍离线，在 adb toolbox 重新连接。

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### ADB 权限受限

OnePlus Nord CE5（OxygenOS 16.0.0）已连接但操作提示权限不足，或 OnePlus 15（ColorOS 16.0.8.301(CN01B60P01)）找不到「权限监控」时。

1. 进入「开发者选项」，找到下方列出的开关。更改之前，先记下它原来是开着还是关着。
2. 如果叫「权限监控」，就关闭它。如果叫「禁用权限监控」或「禁用系统优化（Disable system optimization）」，就临时开启。
3. 在 adb toolbox 重新连接，确认刚才被拦住的操作能不能用。调试结束后把开关恢复原样。


<a id="oneplus-12-file-transfer-no-adb"></a>

##### 能传文件，电脑却找不到 USB 调试设备

手机运行 OxygenOS 15（CPH2573_15.0.0.840(EX01V80P01)），电脑使用 Windows 10。

1. 如果开发者选项里有「禁用权限监控」，可临时开启，再重启手机并将 USB 用途选为「文件传输」。
2. 检查设备列表。手机恢复授权后，把「禁用权限监控」恢复原样，再确认连接仍可用。

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### 手机管家优化后，找不到「开发者选项」

1. 打开「设置 → 关于本机 → 版本」，连续点 7 次「版本号」。
2. 回到「开发者选项」，检查「无线调试」是否开启。

- [OPPO 开发者选项说明](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### 手机连着 Wi-Fi，只有 adb toolbox 连不上另一台设备

ColorOS 7 或更新版本，系统允许单独设置应用联网权限。

1. 打开「设置 → 移动网络」或「SIM 卡与移动数据」，进入「流量管理 → 联网权限」。
2. 找到 adb toolbox，允许使用 Wi-Fi。如果仍搜不到设备，查看[一直在搜索配对服务](#pairing-service-search)。

- [OPPO 联网权限设置](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### 断开连接或息屏后，TCP/IP 可能失效

部分 OPPO 手机断开连接或息屏后，TCP/IP 端口可能会失效。连不上时，先重新开启 TCP/IP。

1. 用 USB 数据线把手机连到电脑，按[用电脑开启无线调试](open-wireless-debugging.md)中的步骤重新开启 TCP/IP。
2. 回到 adb toolbox，再次连接设备。


<a id="oppo-adb-permissions"></a>

##### ADB 权限受限

如果操作提示权限不足，先到「开发者选项」找「权限监控」。

1. 记下开关原来的状态。开关叫「权限监控」就关掉，叫「禁用权限监控」就打开。
2. 重新连接，执行刚才被拦住的操作。调试结束后把开关恢复原样。


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### 手机管家扫描后，找不到「开发者选项」

1. 打开「关于手机」，连续点按 OS 或 MIUI 版本。
2. 回到「更多设置」，打开「开发者选项」，检查「USB 调试」。
3. 调试结束后再用手机管家扫描或优化。

- [手机管家优化后找不到开发者选项](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### 输入配对码后立即失败

先看看 MIUI 的「通知管理」里有没有「通知显示设置」。

1. 打开「通知管理 → 通知显示设置」，选择「原生样式」。
2. 重新打开配对码窗口，在配对通知里输入新的六位配对码。
3. 在「无线调试 → 已配对的设备」看到新记录后，用 adb toolbox 连接。


<a id="poco-adb-permissions"></a>

##### 已连上手机，但操作提示权限不足

先看看「开发者选项」里有没有「USB 调试（安全设置）」。

1. 在开发者选项中开启「USB 调试」和「USB 调试（安全设置）」两个开关。
2. 如果手机要求确认账号或 SIM 卡，按屏幕上的提示操作。
3. 重新连接后，执行刚才提示权限不足的操作。其他应用的私有文件仍可能读不到。


<a id="poco-miui-debugging-account"></a>

##### 打开调试开关时，手机要求登录账号或插入 SIM 卡

部分 MIUI 或 HyperOS 手机打开「USB 调试（安全设置）」或「USB 安装」时会弹出这个提示。

1. 让手机保持联网，再按屏幕上的提示登录自己的小米账号，或确认手机识别到了自己的 SIM 卡。
2. 回到「开发者选项」再开一次。还提示「被临时限制」时，联系小米客服。

- [小米 USB 安装的 SIM 卡限制](https://privacy.mi.com/security-pad-global/en_US/)

##### 已连上手机，但模拟按键没反应

Android 12，且开发者选项提供「USB 调试（安全设置）」。

1. 在开发者选项中打开「USB 调试」和「USB 调试（安全设置）」。
2. 如果系统提示确认账号或 SIM 卡，先按手机上的提示完成确认。
3. 重启手机，在 adb toolbox 重新连接，然后试试按键有没有反应。

- POCO F3

- [Android 官方设备调试设置](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### 无线调试已连上，操作仍提示权限不足

Android 13（realme UI 4.0），且开发者选项里有「禁用权限监控」。

1. 在「开发者选项」里往下找「应用」，打开这一组最下面的「禁用权限监控」。
2. 回到 adb toolbox，执行刚才提示权限不足的操作。调试结束后把开关恢复原样。

- realme GT 2 Pro

- [realme GT 2 Pro 的 Android 13 系统说明](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### 更新后 USB 只能充电，也不弹出用途选择

REDMAGICOS10.0.6MR1_EU，已开启 USB 调试，但设备只充电。

1. 先保存手头的内容。把手机完全关机，再按电源键开机。
2. 如果总是遇到这个问题，到「系统更新」看看有没有更新。

- REDMAGIC 9S Pro（NX769J）

- [REDMAGIC 9S Pro 官方更新记录](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### 息屏后搜不到设备，亮屏后恢复

HyperOS OS4.0.5（Android 16）。

1. 先唤醒目标手机，在「无线调试」主页面查看当前 IP 和连接端口。
2. 如果原配对记录仍在，在 adb toolbox 用这组地址重新连接。

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### 手机到点关机，调试跟着断开

每次都在同一时间掉线的话，先检查手机是否设了定时关机。

1. 打开「设置 → 电池 → 更多功能 → 定时开关机」，查看关机时间。
2. 把关机时间改到调试结束后。手机已经关机时，先开机解锁，再检查「无线调试」并重新连接。

- REDMI Note 13 Pro 5G

- [REDMI Note 13 Pro 5G 自动开关机排查](https://www.mi.com/global/support/faq/details/KA-569519/)

##### 已连上手机，但模拟按键没反应

Android 12，且开发者选项提供「USB 调试（安全设置）」。

1. 在开发者选项中打开「USB 调试」和「USB 调试（安全设置）」。
2. 如果系统提示确认账号或 SIM 卡，先按手机上的提示完成确认。
3. 重启手机，在 adb toolbox 重新连接，然后试试按键有没有反应。

- Redmi K40

- [Android 官方设备调试设置](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### 打开调试开关时，手机要求登录账号或插入 SIM 卡

部分 MIUI 或 HyperOS 手机打开「USB 调试（安全设置）」或「USB 安装」时会弹出这个提示。

1. 让手机保持联网，再按屏幕上的提示登录自己的小米账号，或确认手机识别到了自己的 SIM 卡。
2. 回到「开发者选项」再开一次。还提示「被临时限制」时，联系小米客服。

- [小米 USB 安装的 SIM 卡限制](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### 整个「开发者选项」都打不开

由组织管理的三星手机，运行 Android 11 或更新版本。

1. 请管理员检查 Knox Guard 是否禁用了 ADB 和开发者模式。

- [三星 Knox Guard 调试策略](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### 开了「自动拦截程序」，调试用不了

One UI 6.0 或更新版本。Galaxy S23 Ultra 的两个调试开关同时变灰时，也可以先检查「自动拦截程序」。

1. 打开「设置 → 安全和隐私 → 自动拦截程序」，查看是否开启。
2. 确认是自己的设备，且周围的设备和网络都可信，再临时关闭「自动拦截程序」。回到「开发者选项」，打开需要的调试开关。调试结束后把保护重新打开。
3. 如果刚才还能调试，过一会儿又被拦住，看看「自动开启」是否打开。One UI 8.5 或更新版本开启这项设置后，「自动拦截程序」约 30 分钟后会自己重新打开。
4. 公司或学校管理的设备如果改不了这个开关，请管理员查看自动拦截设置。

- [型号及 One UI 版本](https://www.samsung.com/us/support/answer/ANS10001639/)
- [型号及 One UI 更新公告](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [自动拦截程序及 USB 限制](https://www.samsung.com/us/support/answer/ANS10003636/)
- [三星自动拦截程序的 30 分钟恢复规则](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [三星组织设备的自动拦截策略](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### 手机有配对码，通知里找不到输入框

1. 打开「设置 → 通知 → 高级设置」，开启「管理每个应用的通知类别」。
2. 到「设置 → 应用 → adb toolbox → 通知 → 通知类别」开启「无线配对发现」。再配对一次。如果还是没收到通知，查看[手机有配对码，通知却没出现](#pairing-notification-missing)。

- [三星应用通知类别设置](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### 安全文件夹里的 adb toolbox 收不到配对通知

adb toolbox 安装在三星「安全文件夹」内。

1. 打开「安全文件夹 → 更多选项 → 设置 → 通知 → 应用通知」，确认 adb toolbox 已允许通知。
2. 如果只在安全文件夹锁定后收不到通知，先解锁安全文件夹，再打开里面的 adb toolbox 重新配对。

- [三星安全文件夹通知排查](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### 开启勿扰模式后，通知面板里也看不到配对通知

「勿扰模式」里选了「全部隐藏」或「从通知面板隐藏」。

1. 在快捷设置长按「勿扰模式」，打开「勿扰模式下允许 → 应用通知」。
2. 把 adb toolbox 加入允许通知的应用，再开始配对。

- [三星勿扰模式通知设置](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### 切到设置后，adb toolbox 停止搜索

1. 打开「设置 → 电池 → 后台使用限制 → 深度休眠应用」。
2. 如果列表里有 adb toolbox，把它移出去，再打开应用配对。如果还是搜不到，查看[一直在搜索配对服务](#pairing-service-search)。

- [三星深度休眠应用设置](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### 手机闲置时自己重启，调试掉线

如果手机会自己重启，先看看「设备维护」里有没有打开「需要时重启」或「按计划重启」。

1. 到「设置 → 设备维护 → 自动优化 → 自动重启」查看设置。
2. 调试时可以暂时关掉「需要时重启」，或把计划重启的时间延后。
3. 如果手机已经重启，先解锁，再检查「无线调试」并重新连接。

- [三星自动优化和重启说明](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### 输入锁屏 PIN 后，调试掉线

Android 16，使用 Wi-Fi 固定端口或 USB 连接时。

1. 解锁手机，等桌面出现后，再用 adb toolbox 连接。
2. 看到设备上线后，继续刚才中断的操作。

- Samsung Galaxy S21 FE 5G（SM-G990B）

- [三星 Galaxy S21 FE 的机型与 Android 16 手册](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### 进入维护模式后，找不到原来的应用或文件

One UI 5 或更新版本。

1. 维修结束后，由机主到「设置 → 设备维护 → 维护模式」，选择退出并重启，按提示验证身份。
2. 重启后回到自己的账户，再打开 adb toolbox 查看原来的应用或文件。

- [三星维护模式说明](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### 聊天应用分身保存的文件，在 adb toolbox 里找不到

Galaxy Note10+ 运行 Android 11 时，「应用分身（Dual Messenger）」下载的文件会单独存放。

1. 在手机上打开「我的文件 → 内部存储 → DualApp → DCIM」，再打开该聊天应用的文件夹。
2. 如果「我的文件」允许复制或分享，把文件存到机主账户的「Download」等普通文件夹，再回到 adb toolbox 查看。

- Samsung Galaxy Note10+

- [三星应用分身说明](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### 公司或学校管理的三星设备，多款应用都不能截图

Android 8 或更新版本，设备使用 Knox Manage，且管理员禁用了「屏幕截图权限」。

1. 在手机或工作资料里打开几个普通页面，用手机自带的截图功能试一下。
2. 如果手机提示管理员限制了截图，请管理员检查 Knox Manage 的截图权限。

- [三星 Knox Manage 屏幕截图权限](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### 接上电脑或切换 USB 用途时掉线

Galaxy S20（One UI 5.1、Android 13）接电脑时，或 Galaxy S23（One UI 9、Android 17）把 USB 用途切到「文件传输」时掉线。

1. 等手机重新出现在设备列表。
2. 重新连接后，继续刚才中断的操作。

- Samsung Galaxy S20
- Samsung Galaxy S23

- [三星 One UI 9 系统版本说明](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### 手机放在 DeX Station 上，接电脑调试就退出 DeX

手机正在通过 DeX Station 底座运行 DeX。

1. 如果想继续用 DeX，让手机和调试设备连上同一个可信网络。
2. 如果手机支持无线调试，可以用无线连接继续操作。

- [三星 DeX Station 调试说明](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### 锁屏一小时后，电脑连上手机只能充电

One UI 7，已打开「锁定时阻止 USB 连接」。锁屏满一小时后，新接入的 USB 设备会受限。

1. 看到系统提示解锁后重新连接时，先解锁手机。
2. 重新连接电脑，再检查 USB 调试是否恢复。

- [三星 One UI 7 锁屏 USB 限制](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### 打开省电模式后，搜不到配对服务

开启「長エネスイッチ」时。

1. 临时关闭「長エネスイッチ」，保持连接同一个 Wi-Fi。
2. 回到 adb toolbox 再配对一次。

- AQUOS sense8

- [AQUOS sense8 省电设置](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### 离开充电底座一会儿，手机自动关机

Android 14，「USB 省电」设为断开供电后自动关机。

1. 开机并解锁，在「设置 → 电池」找到「USB 省电（USB Power Saving）」。
2. 查看「断开供电后」的自动关机设置（Automatic power OFF）。如果是自己设的，可以延长等待时间或关掉，再回到 adb toolbox 连接。

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Sonim XP Pro 的 USB 省电说明](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Sonim XP Pro Thermal 的 USB 省电说明](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### 开启 STAMINA 后，切到设置就搜不到配对服务

先确认 STAMINA 已开启，系统也允许单独设置应用的后台用电。

1. 打开「设置 → 应用 → adb toolbox → 应用电池使用量」。
2. 打开「允许后台使用」，选「不受限制」，再回到 adb toolbox 配对。

- [Sony STAMINA 设置说明](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Sony 应用电池使用量设置](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### USB 连接后弹出选择用途的窗口

1. 保持当前用途，关闭弹窗。
2. 如果还弹出「允许 USB 调试」，确认是自己的电脑后再允许。
3. 回到电脑上，看看设备列表里还有没有这部手机。

- [Xperia USB 连接说明](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### 找不到版本号，按确认键也没有开发者选项

Android 11，且「软件信息」中有「SVN」。

1. 在手机上打开「设置 → 关于手机 → 软件信息」，把光标移到「SVN」。
2. 连续按屏幕下方的左软键，直到提示已开启开发者模式。返回设置，检查「开发者选项」是否出现。

- TCL FLIP Go（4058W）

- [TCL FLIP Go 官方型号与支持](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### 息屏后，配对搜索停了

Jelly 2（Android 11）和 Jelly Star（Android 13）。如果改过电池优化，息屏后搜索还是会停，再检查下面两处设置。

1. 打开「设置 → DuraSpeed」，允许 adb toolbox 在后台运行。
2. 到「设置 → 智能辅助 → App blocker」，确认它没有拦住 adb toolbox，然后重新配对。

- [Android 11 后台运行说明](https://www.unihertz.com/products/jelly-2)
- [Android 13 后台运行说明](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### 切到设置或息屏后，搜索停了

OriginOS 的电池设置里有「后台耗电管理」。

1. 如果只是 adb toolbox 停止搜索，到「设置 → 电池 → 后台耗电管理」选中 adb toolbox，打开「允许后台高耗电」。
2. 如果「睡眠模式」开启后 Wi-Fi 也断了，到「设置 → 电池」临时关掉它。连回 Wi-Fi 后，用 adb toolbox 重新连接。

- [vivo 后台耗电设置和联网说明](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [vivo 睡眠模式的无线断开排查](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### 调试掉线时，手机切到了移动数据

OriginOS 有「网络助理」，并已打开「自动切换数据网络」。

1. 到「设置 → WLAN → 网络助理」临时关闭「自动切换数据网络」。连回原来的 Wi-Fi，再打开 adb toolbox 重新连接。

- [vivo 自动切换数据网络排查](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### 密码输入页的截图是黑的

OriginOS 4（Android 14），已开启「安全输入」或防截屏、录屏保护。

1. 在手机上输入密码。等退出密码页后再截图。

- vivo S18

- [vivo S18 系统规格](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### USB 已连上，但模拟点击没反应

部分 OriginOS 或 Funtouch OS 手机的「开发者选项」里有「USB 模拟点击」。

1. 在「开发者选项」打开「USB 模拟点击」，再点一次试试。
2. 调试结束后把开关恢复原样。


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### 手机管家扫描后，找不到「开发者选项」

1. 打开「关于手机」，连续点按 OS 或 MIUI 版本。
2. 回到「更多设置」，打开「开发者选项」，检查「USB 调试」。
3. 调试结束后再用手机管家扫描或优化。

- [机型和系统版本](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [手机管家功能说明](https://www.mi.com/global/support/faq/details/KA-507670/)
- [优化后隐藏开发者选项](https://www.mi.com/global/support/faq/details/KA-168765/)
- [开发者选项入口说明](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### 输入配对码后立即失败

先看看 MIUI 的「通知管理」里有没有「通知显示设置」。

1. 打开「通知管理 → 通知显示设置」，选择「原生样式」。
2. 重新打开配对码窗口，在配对通知里输入新的六位配对码。
3. 在「无线调试 → 已配对的设备」看到新记录后，用 adb toolbox 连接。


<a id="xiaomi-network-switching"></a>

##### 手机自动切换网络后，调试断开

如果掉线时手机换了网络，看看设置里有没有「网络切换」。

1. 打开「设置 → Wi-Fi → 网络加速」，找到「网络切换」。
2. 临时关掉「网络切换」，连回用于调试的可信 Wi-Fi。调试还没连上时，查看[换了 Wi-Fi 或手机重启](#adb-reconnect-after-network)。

- [小米网络切换说明](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### 已连上手机，但模拟按键没反应

Android 12，且开发者选项提供「USB 调试（安全设置）」。

1. 在开发者选项中打开「USB 调试」和「USB 调试（安全设置）」。
2. 如果系统提示确认账号或 SIM 卡，先按手机上的提示完成确认。
3. 重启手机，在 adb toolbox 重新连接，然后试试按键有没有反应。

- Mi 11X

- [Android 官方设备调试设置](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### 已连上手机，但操作提示权限不足

先看看「开发者选项」里有没有「USB 调试（安全设置）」。

1. 在开发者选项中开启「USB 调试」和「USB 调试（安全设置）」两个开关。
2. 如果手机要求确认账号或 SIM 卡，按屏幕上的提示操作。
3. 重新连接后，执行刚才提示权限不足的操作。其他应用的私有文件仍可能读不到。
4. 模拟按键还是没反应，就重启手机。重新连接后，看看按键能不能用。


<a id="miui-debugging-sim-account"></a>

##### 打开调试开关时，手机要求登录账号或插入 SIM 卡

部分 MIUI 或 HyperOS 手机打开「USB 调试（安全设置）」或「USB 安装」时会弹出这个提示。

1. 让手机保持联网，再按屏幕上的提示登录自己的小米账号，或确认手机识别到了自己的 SIM 卡。
2. 回到「开发者选项」再开一次。还提示「被临时限制」时，联系小米客服。

- [小米 USB 安装的 SIM 卡限制](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### 想打开应用分身，却打开了原应用

手机使用 MIUI 或 HyperOS，并开启了「应用双开」。

1. 在目标手机的桌面上，点带双开标记的应用图标。
2. 看到分身里的账号后，再继续操作。

- [小米应用双开说明](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Android 按用户启动应用的说明](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB 已连接，通过 USB 安装 APK 却被拦截

MIUI 的「开发者选项」里有独立的「USB 安装」开关，且安装提示 INSTALL_FAILED_USER_RESTRICTED。

1. 先确认安装包来源可信。解锁手机，看看有没有安装提示等你确认。
2. 如果「USB 安装」关着，打开它，再安装 APK。也可以直接从原来的应用商店安装。
3. 如果打开「USB 安装」时要求登录账号或识别 SIM 卡，查看[手机要求登录账号或插入 SIM 卡](#miui-debugging-sim-account)。

- [小米 USB 安装限制](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### 选择系统

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### 防火墙拦住了无线连接

如果曾在「防火墙（Firewall）」里限制 adb toolbox 使用 Wi-Fi 或后台联网，检查这项设置。

1. 打开 CalyxOS 的防火墙，允许 adb toolbox 使用当前网络，然后重新配对。

- [在 CalyxOS 防火墙里允许应用联网](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### 锁屏后无法开始 USB 调试

使用默认 USB 设置时，锁屏会限制新接入的 USB 设备。如果 Fairphone 5 锁屏后仍能接入新的 USB 设备，可以更新到 CalyxOS 6.4.1 或更新版本。

1. 先解锁手机，再重新连接自己的电脑。
2. 解锁后还是只能充电，就到「设置 → 安全和隐私 → 限制 USB」，看看是否选了始终拒绝。如果已允许连接却没弹窗，查看[没有「允许 USB 调试」提示](#usb-authorization-missing)。

- [CalyxOS 默认 USB 限制](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Fairphone 5 的 USB 连接限制说明](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### 快捷设置里的「无线调试」按钮不见了

从旧版本升级到 Android 17 后，快捷按钮可能会消失。

1. 到「设置 → 系统 → 开发者选项」打开「无线调试」。

- [Android 的无线调试设置](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### 关闭应用的「网络」权限后，搜不到设备

如果关掉了 adb toolbox 的「网络」权限，应用也无法通过本机地址连到这部手机。

1. 在 adb toolbox 的应用信息里打开「网络」权限，再重新配对。仍搜不到设备时，查看[一直在搜索配对服务](#pairing-service-search)。

- [GrapheneOS 网络权限说明](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### 解锁后仍然只能充电

检查「USB-C 端口」是否设为「仅充电」。

1. 打开「设置 → 安全 → 漏洞防护 → USB-C 端口」，查看端口模式。
2. 要用 USB 调试时，选默认的「锁定时仅充电」，解锁手机后再连接自己的电脑。如果没弹出授权窗口，查看[没有「允许 USB 调试」提示](#usb-authorization-missing)。

- [GrapheneOS USB-C 端口设置](https://grapheneos.org/faq#file-transfer)

<a id="adyen-payment-terminal-no-adb"></a>

<a id="clover-station-sandbox-wifi-adb"></a>

<a id="epson-moverio-bo-ic400-wifi-channels"></a>

<a id="firefly-adb-over-network"></a>

<a id="pixel-watch-only-24ghz-wifi"></a>

<a id="htc-vive-focus-kiosk-usb-debugging"></a>

<a id="magic-leap-2-wireless-adb"></a>

<a id="meta-quest-2-horizon-26-wifi"></a>

<a id="meta-quest-v63-wireless-authorization-black-screen"></a>

<a id="meta-quest-adb-cloud-backup"></a>

<a id="oneplus-watch-power-saver-adb"></a>

<a id="pax-production-terminal-no-adb"></a>

<a id="philips-10bdl4551t-network-adb-disabled"></a>

<a id="prodvx-adb-over-tcp"></a>

<a id="raspberry-pi-konstakang-network-adb"></a>

<a id="realwear-fort-ari-adb-disabled"></a>

<a id="galaxy-watch-tizen-no-adb"></a>

<a id="galaxy-watch-bluetooth-debugging"></a>

<a id="sony-xperia-sailfish-os-debugging"></a>

<a id="viture-pro-neckband-wireless-prompt"></a>

<a id="wizarpos-q2-production-no-adb"></a>

<a id="zebra-et401-wireless-debugging-switches"></a>

<a id="zebra-device-guardian-lifeguard-adb-install"></a>

<a id="zebra-ehs-config-adb-file-access"></a>

<a id="wireless-pairing"></a>

## 无线配对失败


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### 找不到「无线调试」

1. 用配对码连接需要 Android 11 或更新版本。在「设置 → 关于手机」查看版本，再到「开发者选项」找「无线调试」。
2. 如果手机只开了热点或只接了网线，先连上可信 Wi-Fi。看到开关却点不动时，查看[调试开关灰色或打不开](#debugging-switch-blocked)。
3. 手机没有这个开关时，可以[用电脑开启无线调试](open-wireless-debugging.md)。

- [Android 无线调试说明](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### 一直在搜索配对服务

1. 先在要连接的设备上打开「使用配对码配对设备」，让配对窗口保持打开。在手机设置中找到 adb toolbox，允许它在后台运行。手机是 Android 17 或更新版本时，如果看到本地网络权限提示，点「允许」。如果之前点了拒绝，到 adb toolbox 的应用「权限」里开启本地网络权限。
2. 连接另一台设备时，让两台设备连上同一个可信 Wi-Fi。访客 Wi-Fi 如果拦住了设备间的连接，就换一个网络。
3. 如果手机上已经有配对记录，查看[显示已配对，却连不上](#adb-paired-no-connection)。

- [Android 无线调试说明](https://developer.android.com/tools/adb#wireless)
- [Android 本地网络权限说明](https://developer.android.com/privacy-and-security/local-network-permission)
- [路由器客户端隔离说明](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### 手机有配对码，通知却没出现

1. 先解锁手机，下拉通知栏找 adb toolbox 的配对通知。开启「通知冷却」时，通知可能只出现在通知栏里。
2. Android 13 或更新版本上，到「设置 → 应用 → adb toolbox → 通知」允许通知，然后重新配对。
3. 如果刚停止了 adb toolbox，就重新打开它。应用装在隐私空间或工作资料里时，先解锁空间或恢复工作资料，再打开应用。共享屏幕时通知内容被隐藏，就结束共享后重新配对。

- [Android 13 通知权限说明](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Android 15 屏幕共享说明](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### 配对码失效，或输入后马上失败

1. 返回「无线调试」，重新打开配对码窗口。
2. 保持配对码窗口打开。用通知连接自己的手机时，在配对通知里输入新的六位配对码。如果找不到通知，查看[手机有配对码，通知却没出现](#pairing-notification-missing)。连接另一台设备时，在 adb toolbox 的配对表单里更新配对码和配对端口。
3. 如果关闭或切出设置后配对码窗口消失，重新打开窗口，按对应的[本机配对步骤](local-connection.md#section-2)或[远程配对步骤](remote-connection.md#section-2)操作。

- [Android 无线配对说明](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## 掉线后恢复连接


<a id="adb-background-disconnect"></a>

### 锁屏或切到后台就掉线

1. 解锁手机，确认 Wi-Fi 已连上、「无线调试」已打开，再重新连接。
2. 如果一离开 adb toolbox 就掉线，到应用的电池设置里允许后台运行。


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### 换了 Wi-Fi 或手机重启

1. 用系统无线调试的设备，先解锁并连上 Wi-Fi，再打开「无线调试」页面，用现在显示的 IP 地址和连接端口重连。
2. 用固定端口 5555 连接另一台设备时，如果换了 Wi-Fi，请检查那台设备的 IP。重启后通常要重新开启固定端口。用通知配对开启的，按[本机恢复步骤](local-connection.md#tcpip-reconnect)操作。用电脑开启的，按[电脑开启步骤](open-wireless-debugging.md#after-restart)操作。

- [Android 无线调试连接排查](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### 显示已配对，却连不上

1. 配对记录还在时，使用「无线调试」页面当前的 IP 地址和连接端口。连自己的手机，按[本机重连步骤](local-connection.md#connection-check)操作；连另一台设备，按[远程重连步骤](remote-connection.md#already-paired)操作。
2. 只在开启 VPN 时连不上，就检查 VPN 是否允许访问局域网。
3. 提示未授权，或找不到原来的记录时，重新配对。如果刚清除了 adb toolbox 的应用存储，先在要连接的手机上删除旧配对记录，再配对。

- [Android 无线调试连接排查](https://developer.android.com/tools/adb#wireless)

<a id="clover-sandbox-app-market-signature"></a>

<a id="oppo-find-x8-ultra-pm-grant-denied"></a>

<a id="milesight-ds7610-32-bit-apps"></a>

<a id="pico-media-volume-command"></a>

<a id="intune-usb-debugging-compliance"></a>

<a id="wear-os-watch-face-format"></a>

<a id="apk-missing-required-library"></a>

<a id="apk-missing-component-exported"></a>

<a id="apk-platform-shared-uid-allowlist"></a>

<a id="apk-signature-scheme-v2"></a>

<a id="apk-duplicate-permission"></a>

<a id="apk-conflicting-provider"></a>

<a id="apk-test-only"></a>

<a id="android-16kb-app-compatibility"></a>

<a id="android-logcat-old-messages"></a>

<a id="grapheneos-dmesg-permission"></a>

<a id="android-screenrecord-external-display"></a>

<a id="android-input-external-display"></a>

<a id="android-screenrecord-audio-duration"></a>

<a id="wear-os-screenrecord"></a>

<a id="pm-grant-permission-type"></a>

<a id="adb-permissions"></a>

## ADB 权限受限


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### 调试开关灰色或打不开

1. 如果手机现在用的是访客或其他用户，先切回机主账户，再打开「开发者选项」。
2. 手机由家长、学校或公司管理时，请家长或管理员确认能否开启调试。

- [Android 管理策略](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Family Link 的 Android 设备设置](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### 已连接，操作仍提示权限不足

1. 如果只有带公文包图标的应用无法操作，请管理员确认工作资料是否允许调试。
2. 系统应用停用不了或卸载不了时，到手机的「设置 → 应用」，找「停用」或「卸载」按钮。文件或截图有问题时，查看[某些文件读不到，或截图是黑的](#adb-files-and-screenshots)。
3. 数字能输，中文或表情输不进去时，在 adb toolbox 切回「文本输入模式（默认）」，再输入刚才的文字。

- [Android 工作资料的调试策略](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### 某些文件读不到，或截图是黑的

1. 手机刚重启时，先解锁一次，再访问共享存储。如果文件在另一个用户或工作资料里，请在文件所属的用户或资料中打开原应用，使用系统允许的分享或导出功能。切换用户不会自动让 ADB 获得该用户的文件访问权限。
2. 在 Android 11 或更新版本上，adb toolbox 的「本地文件」打不开其他应用的 `Android/data` 文件夹。如果需要这些文件，请从原应用导出。
3. 截图是黑的，就回到手机桌面再截一张。桌面能正常截图的话，回到刚才的应用，看看能否分享或导出需要的内容。

- [Android 安全窗口的截图限制](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Android 对不同用户存储的访问限制](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### 安装或更新 APK 失败

1. 在下方找到 adb toolbox 显示的错误代码。手机弹出安装提示时，请先确认应用名称和安装包来源。

<a id="apk-signature-mismatch"></a>

#### 签名不匹配

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

新安装包的签名和已装应用不一致。可以从原来的应用商店更新，或找发布者要签名一致的安装包。必须先卸载时，记得备份应用数据。

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### 系统版本不兼容

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

看到 OLDER_SDK，说明安装包要求更新的 Android 系统。请换用支持手机当前系统的版本。看到 DEPRECATED_SDK_VERSION，说明系统拦下了针对旧版 Android 开发的应用。请从应用发布者处下载新版。

<a id="apk-missing-split"></a>

#### 安装包不完整

- `INSTALL_FAILED_MISSING_SPLIT`

这个应用由多个安装文件组成，其中有文件缺失。可以从原来的应用商店安装，或向应用发布者索取完整安装包。

<a id="apk-version-downgrade"></a>

#### 不能覆盖安装旧版

- `INSTALL_FAILED_VERSION_DOWNGRADE`

手里的安装包比手机上已装的版本旧。换成相同版本或更新的安装包。

<a id="apk-verification-failed"></a>

#### 安装验证失败

- `INSTALL_FAILED_VERIFICATION_FAILURE`

安装包没通过系统验证。先看手机上的提示，再从原来的应用商店或应用发布者处获取安装包。

<a id="apk-install-confirmation-cancelled"></a>

#### 取消了安装确认

- `INSTALL_FAILED_ABORTED: User rejected permissions`

安装请求在手机上被拒绝了。解锁手机后重新安装，看到提示时核对应用名称，再点确认。

- [Android 应用更新规则](https://developer.android.com/google/play/app-updates)
- [Android 应用最低系统版本说明](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Android 14 开始限制安装旧应用](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Android App Bundle 的分包安装限制](https://developer.android.com/guide/app-bundle#other_considerations)
- [Google Play 保护机制说明](https://support.google.com/googleplay/answer/2812853?hl=zh-Hans)

<a id="advantech-dlt-v73a-adb-at-boot"></a>

<a id="amazon-signage-stick-cms-debugging"></a>

<a id="cipherlab-communication-cradle-adb"></a>

<a id="clover-flex-3-usb-c-orientation"></a>

<a id="datalogic-memor-windows-driver"></a>

<a id="denso-wave-bhtsetting-usb-debugging"></a>

<a id="elo-backpack-5-dedicated-adb-port"></a>

<a id="elo-android-7-usb-device-mode"></a>

<a id="epson-moverio-controller-usb-in-use"></a>

<a id="firefly-px30-connect-to-pc"></a>

<a id="frameo-beta-program-adb-access"></a>

<a id="friendlyelec-nanopi-usb-debugging-reboot"></a>

<a id="honor-600-super-usb-adb-interface"></a>

<a id="honeywell-ct40-display-dock"></a>

<a id="htc-vive-focus-3-usb-compatibility"></a>

<a id="huawei-matebook-e-go-usb-adb-stalls"></a>

<a id="ingenico-axium-dev-mode-no-developer-options"></a>

<a id="khadas-vim4-recovery-ota"></a>

<a id="lenovo-thinkreality-vrx-developer-mode"></a>

<a id="meta-quest-developer-mode"></a>

<a id="meta-quest-vr-app-usb-detection"></a>

<a id="newland-nquire-350-otg-adb"></a>

<a id="nook-glowlight-4-plus-debug-password"></a>

<a id="orange-pi-3b-otg-device-mode"></a>

<a id="panasonic-toughbook-usb-type-c-adb"></a>

<a id="pico-legacy-headset-2d-debugging"></a>

<a id="poynt-v2-dock-usb-debugging"></a>

<a id="radxa-rock-4d-usb-otg"></a>

<a id="rokid-glasses-magnetic-debug-cable"></a>

<a id="sonim-scout-usb-debugging"></a>

<a id="sunmi-payment-usb-debugging"></a>

<a id="supernote-chauvet-sideloading"></a>

<a id="vuzix-connected-devices-allow-adb"></a>

<a id="xreal-beam-pro-glasses-usb-port"></a>

<a id="zebra-ehs-usb-debugging"></a>

<a id="zebra-ws50-ehs-privileged-settings"></a>

<a id="zebra-mx-usb-file-transfer-no-adb"></a>

<a id="zebra-et40-et45-usb-dock"></a>

<a id="zebra-tc22-tc27-charge-only-cradle"></a>

<a id="hexnode-kiosk-usb-authorization"></a>

<a id="grapheneos-android17-sideload-update"></a>

<a id="usb-debugging"></a>

## USB 调试中断


<a id="usb-authorization-missing"></a>

### 没有「允许 USB 调试」提示

1. 解锁手机，确认「开发者选项」里的「USB 调试」已开启。已授权的电脑可能不会再次触发提示。电脑上的 Open Wireless Debugging 列表显示「Ready」（已就绪）时，可以直接继续。
2. 如果手机的 USB 口接着 U 盘、键盘等配件，先拔掉配件。公司或学校管理的手机上，如果开关是灰色的，请管理员检查是否允许通过 USB 传数据。


<a id="usb-locked-charge-only"></a>

### 锁屏后只能充电

1. 先解锁手机，再看电脑能不能识别手机。


<a id="usb-mode-disconnect"></a>

### 切换 USB 用途后掉线

1. 解锁手机，把 USB 用途改回掉线前的设置。
2. 出现授权提示时，确认是自己的电脑，再点「允许」。如果没弹窗，查看[没有「允许 USB 调试」提示](#usb-authorization-missing)。


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

继续查看[电视连接教程里的排查步骤](android-tv.md#aurzen-boom-air-debugging-toggle-stale)。

<a id="samsung-older-adb-detection"></a>

继续查看[电脑连接教程里的排查步骤](open-wireless-debugging.md#samsung-older-adb-detection)。

<a id="tcl-google-tv-debug-port-unavailable"></a>

继续查看[电视连接教程里的排查步骤](android-tv.md#tcl-google-tv-debug-port-unavailable)。

<a id="chromebook-144-develop-android-apps-missing"></a>

继续查看[电脑连接教程里的排查步骤](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing)。

<a id="managed-chromebook-adb"></a>

继续查看[电脑连接教程里的排查步骤](open-wireless-debugging.md#managed-chromebook-adb)。

<a id="waydroid-default-bridge-adb"></a>

继续查看[电脑连接教程里的排查步骤](open-wireless-debugging.md#waydroid-default-bridge-adb)。

<a id="chromebook-usb-debugging-port"></a>

继续查看[电脑连接教程里的排查步骤](open-wireless-debugging.md#chromebook-usb-debugging-port)。
