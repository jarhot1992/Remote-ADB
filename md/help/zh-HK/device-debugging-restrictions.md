<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# 不同裝置的偵錯限制

按 Android 機型或提示查找偵錯故障的處理步驟，包括找不到 USB 或無線偵錯、配對後無法連線、連線中斷和權限不足。

[README](../../../README.md) · [幫助中心](README.md) · [常見問題](FAQ.md) · [教學](tutorials.md) · [Languages](../README.md)

## 章節目錄

- [按機型查找](#device-brands)
  - [選擇品牌](#choose-debugging-brand)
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
  - [選擇系統](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [無線配對失敗](#wireless-pairing)
  - [找不到「無線偵錯」](#wireless-setting-missing)
  - [一直在搜尋配對服務](#pairing-service-search)
  - [手機有配對碼，通知卻沒出現](#pairing-notification-missing)
  - [配對碼失效，或輸入後馬上失敗](#pairing-code-fails)
- [連線中斷後恢復連接](#reconnect-adb)
  - [鎖定螢幕或切換至背景就連線中斷](#adb-background-disconnect)
  - [換了 Wi-Fi 或手機重新啟動](#adb-reconnect-after-network)
  - [顯示已配對，卻無法連線](#adb-paired-no-connection)
- [ADB 權限受限](#adb-permissions)
  - [偵錯開關灰色或打不開](#debugging-switch-blocked)
  - [已連線，操作仍提示權限不足](#adb-operation-denied)
  - [某些檔案讀不到，或螢幕截圖是黑的](#adb-files-and-screenshots)
  - [安裝或更新 APK 失敗](#adb-apk-installation)
    - [簽名不匹配](#apk-signature-mismatch)
    - [系統版本不兼容](#apk-android-version)
    - [安裝檔不完整](#apk-missing-split)
    - [不能覆蓋安裝舊版](#apk-version-downgrade)
    - [安裝驗證失敗](#apk-verification-failed)
    - [取消了安裝確認](#apk-install-confirmation-cancelled)
- [USB 偵錯中斷](#usb-debugging)
  - [沒有「允許 USB 偵錯」提示](#usb-authorization-missing)
  - [鎖定螢幕後只能充電](#usb-locked-charge-only)
  - [切換 USB 用途後連線中斷](#usb-mode-disconnect)

找不到 USB 偵錯或無線偵錯開關時，查看手機或平板的[品牌說明](#device-brands)。無法連線時，查看[無線配對的檢查步驟](#wireless-pairing)。連上後如果[經常連線中斷](#reconnect-adb)或[提示權限不足](#adb-permissions)，可以直接查看對應的處理步驟。

<a id="device-brands"></a>

## 按機型查找


<a id="choose-debugging-brand"></a>

### 選擇品牌

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### Fire 平板開了 USB 偵錯，電腦還是找不到

Fire OS 7，USB 用途選了「相機」（PTP）或其他模式。

1. 拉下通知列，點開 USB 通知，選擇「檔案傳輸」。沒有通知時，到「設定 → 裝置選項 → 開發人員選項 → USB 電腦連接」裏更改。
2. 出現「允許 USB 偵錯」時，確認是自己的電腦，再點允許。

- [Amazon Fire 平板 ADB 連接說明](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### 側邊接了配件，電腦就識別不到手機

兩個 USB-C 口一起用時，側邊口通常優先，底部口的功能可能受限。

1. 先斷開側邊 USB-C 配件，只保留底部接電腦的數據線。
2. 看看電腦的裝置清單裏有沒有這部手機。

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [華碩雙 USB-C 連接埠說明](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### 點版本號沒有回應，打不開「開發人員選項」

Android 14，系統版本 2.4.8。

1. 打開 Bigme 應用程式商店，找到「系統 → 設定」，更新「設定」應用程式。
2. 更新後回到「關於手機」，再點版本號，看看「開發人員選項」有沒有出現。

- Bigme HiBreak Pro

- [HiBreak Pro 系統規格](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### 一離開 adb toolbox，配對搜尋就停了

Android 14，韌體 3.0.6，且設定裏有「背景應用程式重新整理（Background App Refresh）」。

1. 在「設定 → 背景應用程式重新整理」裏允許 adb toolbox 在背景運行。打開 adb toolbox 重新配對。

- Bigme HiBreak Pro Color

- [HiBreak Pro Color 系統規格](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### 閱讀器一休眠，Wi-Fi 就斷了

Android 12。

1. 打開「設定 → 電源」，延長休眠後斷網的等待時間。偵錯時也可以讓螢幕保持亮着。
2. 喚醒閱讀器，確認 Wi-Fi 連上且「無線偵錯」開着，再用 adb toolbox 連接。

- Note Air3 C

- [BOOX 電源與休眠設定](https://help.boox.com/653d4/bf180/f6bee)
- [BOOX 官方系統規格](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### 從設定切回來，adb toolbox 重新啟動了

Android 15，系統版本早於 FP5.VT2P.C.089。

1. 打開「設定 → 系統 → 系統更新」，安裝 FP5.VT2P.C.089 或更新版本。
2. 手機重新啟動後，在 adb toolbox 重新配對。

- Fairphone 5

- [Fairphone 5 版本記錄](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### 無線偵錯用的 6 GHz Wi-Fi 無法連線

Fairphone 5 使用原廠 Android 15，系統版本早於 FP5.VT31.C.114。這個問題在 FP5.VT31.C.114 中已修復。

1. 讓兩部裝置先連同一個可信的 2.4 GHz 或 5 GHz Wi-Fi，然後重新配對。
2. 需要用 6 GHz 時，在「設定 → 系統 → 系統更新」安裝 FP5.VT31.C.114 或更新版本。

- [Fairphone 5 的 6 GHz Wi-Fi 修復](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### 已開啟 USB 偵錯，手機仍只充電

/e/OS 4.2，「Trust」中的「限制 USB」設為始終拒絕 USB 連接。

1. 在「設定 → 安全和私隱 → 更多安全和私隱設定 → Trust」檢查「限制 USB（Restrict USB）」。
2. 如果是自己的手機，可以暫時改成僅在解鎖時允許 USB 連接。解鎖後，看看電腦能不能識別手機。偵錯完成後，再恢復原來的設定。

- Fairphone 5

- [Fairphone 5 的 /e/OS 版本支援](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### 選了「檔案傳輸」卻沒有 USB 偵錯授權提示

Android 15。

1. 打開「開發人員選項 → 預設 USB 設定」，選「不進行資料傳輸」。
2. 保持手機解鎖，看到「允許 USB 偵錯」時，確認是自己的電腦再授權。

- Fairphone 6（The Fairphone Gen. 6）

- [Fairphone 6 的 Android 支援版本](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### 清理記憶體後，配對通知消失了

au 版，Android 16。

1. 重新打開 adb toolbox，再開始配對。
2. 輸入配對碼前，暫時不要點「メモリクリーナー」（記憶體清理）。

- arrows We2

- [arrows We2 用戶手冊](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### 螢幕停在 Fastboot mode，ADB 找不到手機

1. 用音量鍵選取「Start」，按電源鍵確認。
2. 進入 Android 並解鎖後，重新檢查偵錯開關，再連接。

- [Android Fastboot 模式說明](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### 開啟超級省電後，收不到配對通知

支援超級省電模式的 Pixel 3 或更新機型。

1. 打開「設定 → 電池 → 省電模式 → 超級省電模式」。
2. 在允許繼續運行的應用程式中選取 adb toolbox，再開始配對。

- [Pixel 超級省電設定](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### 點了配對通知，鍵盤馬上消失

手機運行 Android 14，並且裝了 Edge Gestures。

1. 先暫停 Edge Gestures，再展開 adb toolbox 的配對通知，點輸入框填寫六位配對碼。

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### 連着 Wi-Fi 7，輸入配對碼後失敗

Android 15，Wi-Fi 7 同時使用 5 GHz 和 6 GHz 兩個頻段。

1. 讓手機連上同一路由器的可信 2.4 GHz 網絡。用另一部裝置配對時，也讓它連上這個網絡。
2. 在手機上打開新的配對碼視窗，用新的六位配對碼配對。

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### 手機顯示已配對，實際無法連線

Android 17 QPR1 Beta 1（CP31.260403.005.A1）。

1. 在「設定 → 關於手機」核對版本號。
2. 如果是這個版本，先安裝可用的系統更新，然後重新配對。

- [Android 17 QPR1 Beta 4 發佈說明](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### 點了 Wi-Fi 快捷按鈕後，偵錯連線中斷

Android 17（CP3A.261005.005）。Wi-Fi 開關即使還開着，手機也可能已經從原來的網絡斷開。

1. 長按 Wi-Fi 快捷按鈕，打開網絡列表。
2. 重新連上之前用來偵錯的可信 Wi-Fi。看到「已連線」後，再回到「無線偵錯」查看地址。

- Google Pixel 10a

- [Pixel 的 Wi-Fi 連接設定](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### 進入維修模式後，找不到原來的應用程式或檔案

Pixel 支援維修模式，已安裝 Android 14 的 2023 年 12 月更新或更新版本。

1. 維修結束後，由機主到「設定 → 系統 → 維修模式」退出，並按提示驗證身份。
2. 等手機重新啟動，再打開 adb toolbox 查看原來的應用程式或檔案。

- [Pixel 維修模式說明](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### 32 位 APK 裝不上

這兩款 Pixel 從出廠搭載的 Android 13 起只支援 64 位應用程式。裝 32 位 APK 時，可能會看到 INSTALL_FAILED_NO_MATCHING_ABIS。

1. 找應用程式發佈者獲取 64 位版本，再安裝。

- Google Pixel 7
- Google Pixel 7 Pro

- [Android 64 位應用程式兼容性說明](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### 提示 USB 連接埠有液體或異物，電腦找不到手機

1. 斷開 USB 線。如果連接埠潮濕，先關機，在室溫下晾乾。
2. 等系統提示可以使用 USB 連接埠後，再連接電腦。

- [Pixel USB 連接埠警告檢查](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### 鎖定螢幕後無法建立新的 USB 連接

Android 16 或更新版本，已打開高級保護裏的「USB 保護」。

1. 解鎖手機，再連接自己的電腦。

- [Pixel 機型和上市時間](https://support.google.com/pixelphone/answer/15738422)
- [USB 保護支援的 Android 版本](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [USB 保護](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### 「關於手機」裏找不到可點選的版本號

海信原廠 Android 11 系統。

1. 打開「設定 → 關於手機」，連續點「內核版本」，直到出現開發人員模式提示。
2. 回到設定，打開「開發人員選項」找偵錯開關。

- Hisense A9（HLTE556N）


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### 開啟「孩子使用」後，找不到開發人員選項

Magic UI 4–6 或 MagicOS 7–11，且「健康使用手機」或「健康使用平板」已開啟未成年人模式。

1. 在設定裏打開「健康使用手機」或「健康使用平板」，看看是否開啟了未成年人模式。
2. 請讓家長確認是否允許偵錯。需要保留這項保護時，換一部允許偵錯的裝置。

- [榮耀未成年人模式的 ADB 限制與系統範圍](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [HONOR Digital Balance 的裝置限制](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### 開發人員選項裏沒有「無線偵錯」

榮耀 50 使用 Magic UI 5.0，或榮耀 X30 使用 Magic UI 6.1（Android 12）。

1. 在「設定 → 關於手機」核對系統版本。榮耀 50 可以到「系統和更新 → 軟件更新」檢查是否提供 MagicOS 7.0 或更新版本。
2. 更新後還是找不到開關，可以[用電腦開啟無線偵錯](open-wireless-debugging.md)。

- HONOR 50 5G（榮耀 50）
- HONOR X30（榮耀 X30）


<a id="honor-70-wireless-auth-retry"></a>

##### 已經配對，第一次連接卻提示未授權

Android 14，使用自動搜到的地址連接時。

1. 確認「已配對的裝置」裏還有這條記錄。回到「無線偵錯」頁面，記下目前的 IP 地址和連接埠。
2. 在 adb toolbox 手動填入地址和連接埠。如果第一次提示未授權，就用同一組資訊再連一次。
3. 如果還是無法連線，可以[用電腦開啟無線偵錯](open-wireless-debugging.md)，改用固定連接埠連接。

- HONOR 70（榮耀 70，FNE-AN00）


<a id="honor-stay-connected-while-asleep"></a>

##### 關閉螢幕後連線中斷，Wi-Fi 也斷了

Magic UI 4 至 6 或 MagicOS 7 至 11，系統裏有「休眠時始終保持網絡連接」。

1. 在設定中搜尋並打開「休眠時始終保持網絡連接」，回到 adb toolbox 重新連接。

- [榮耀 Wi-Fi 斷開的設定與系統範圍](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [HONOR 休眠網絡連接說明](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### 關閉螢幕或切換至背景後，應用程式被系統關閉

MagicOS 中有「應用程式啟動管理」，且 adb toolbox 仍由系統自動管理。

1. 在設定裏搜尋「應用程式啟動管理」，找到 adb toolbox，關閉它的「自動管理」。
2. 打開「允許背景活動」。重新打開 adb toolbox，再鎖定螢幕試一次。

- [榮耀應用程式背景運行說明](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### 重新啟動後無線偵錯顯示已開啟，卻無法連線

MagicOS 11（Android 17）。

1. 解鎖手機，連上原來用於偵錯的可信 Wi-Fi。
2. 打開「開發人員選項 → 無線偵錯」，把開關關掉再打開。回到 adb toolbox，用頁面上目前的地址和連接埠重新連接。

- HONOR Magic8 Pro（BKQ-N49）

- [榮耀 Magic8 Pro 型號與更新說明](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### 進入維修模式後，找不到原來的資料

在支援維修模式的 Magic UI 或 MagicOS 上，機主的個人資料會在維修期間隱藏。

1. 維修結束後，由機主打開「我的榮耀 → 服務 → 更多 → 裝置維修 → 維修模式」。
2. 如果要保留維修期間新增的檔案，先備份。關閉維修模式，輸入螢幕鎖定密碼，再回到 adb toolbox 連接。

- [榮耀維修模式的退出路徑和系統範圍](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [榮耀維修模式如何保護個人資料](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB 已連上，手機沒彈出偵錯授權

MagicOS 7.0，USB 用途選了「僅充電」。

1. 確認「USB 偵錯」已開啟。在「開發人員選項 → 選擇 USB 設定」裏如果有「音訊來源」，可以臨時選它。
2. 彈出偵錯授權時，確認是自己的電腦再點「允許」，然後看裝置清單。偵錯結束後可以改回原來的 USB 用途。

- HONOR 80 GT（榮耀 80 GT，AGT-AN00）


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### 退出開發人員選項或閒置一會兒，USB 偵錯就關了

1. 回到「開發人員選項」，開啟「僅充電模式下允許 ADB 偵錯」。
2. 再開啟「USB 偵錯」，檢查電腦是否能識別手機。

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### 開發人員選項裏沒有「無線偵錯」

EMUI 10–13、EMUI 15.0 和 HarmonyOS 2–4 的部分版本，以及 Mate X3 的 EMUI 14.2。

1. 打開「設定 → 關於手機」，記下完整版本號，再對照以下的華為說明。
2. 如果這個版本沒有無線配對開關，華為建議用 USB 數據線把手機接到電腦上偵錯。

- [華為沒有無線偵錯開關的系統版本](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [華為 Mate X3 的 EMUI 14.2 機型說明](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### 未成年人模式下打不開開發人員選項或 USB 偵錯

華為手機或平板開啟了「健康使用手機」的未成年人模式。

1. 請家長確認這部裝置是否允許偵錯。

- [華為 USB 偵錯開關檢查](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT 找不到 Android 的無線配對碼

adb toolbox 無法通過 ADB 連接運行 HarmonyOS NEXT 的手機。這些手機使用的是 HDC 偵錯。

1. 先在「設定 → 關於手機」確認系統版本。
2. 如果在「卓易通」裏點「開發人員選項」沒有回應，也找不到六位配對碼，請換一部支援 ADB 的 Android 裝置。

- [機型和系統版本](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [型號和產品版本](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [ADB 和 HDC 分別在哪些系統上使用](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [HDC 偵錯說明](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [華為的 HarmonyOS 兼容應用程式說明](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### 切換至設定後，配對搜尋停了

EMUI 9.0 及以上，手機管家裏有「應用程式啟動管理」時。

1. 打開「手機管家 → 應用程式啟動管理」，找到 adb toolbox。
2. 改為手動管理，允許背景活動，再回到 adb toolbox 配對。

- [華為背景運行設定](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Wi-Fi 信號弱時自動切換至流動數據，偵錯連線中斷

手機設定裏有「Wi-Fi+」。

1. 在「設定 → Wi-Fi」裏打開更多選項，找到「Wi-Fi+」。
2. 臨時關閉「Wi-Fi+」，重新連上原來用於偵錯的可信 Wi-Fi。需要重新連線時，按[換了 Wi-Fi 或手機重新啟動](#adb-reconnect-after-network)檢查。

- [華為 Wi-Fi+ 說明](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### 開發人員選項還能用，應用程式和檔案卻不見了

華為手機或平板正在使用「維修模式」。EMUI 12 至 15 的部分手機有這項設定。

1. 維修結束後，由機主打開通知列的「維修模式」提醒，選「關閉」。也可以在「我的華為 → 服務 → 快捷服務 → 更多 → 維修模式」裏關閉。
2. 按提示輸入螢幕鎖定密碼，退出後重新連接。需要保留維修期間新增的檔案時，記得在退出前備份。

- [華為維修模式的應用程式和檔案限制](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [華為維修模式適用的 EMUI 版本](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite 能連接，電腦的 ADB 工具卻找不到手機

適用於已經用 HiSuite 的 HDB 功能連接、且支援「USB 偵錯」的手機。

1. HiSuite 的 HDB 和手機的「USB 偵錯」是兩個開關。到手機的「開發人員選項」裏打開「USB 偵錯」。
2. 彈出「允許 USB 偵錯」提示時，確認是自己的可信電腦，再點「允許」。

- [華為 HiSuite 的 HDB 和 ADB 連接說明](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### 僅充電時無法使用 ADB

手機使用支援 ADB 的 EMUI 或 HarmonyOS 4.x。先在「開發人員選項」裏找僅充電時允許 ADB 偵錯的開關。

1. 在開發人員選項中，開啟允許在「僅充電」模式下使用 ADB 偵錯的開關。
2. 確認「USB 偵錯」已開啟。

- [機型和系統版本](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [僅充電模式下的 ADB 偵錯](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### 第一次用 ADB 安裝 APK，手機提示「通過 USB 安裝」

XOS 16（Android 16）。

1. 在要安裝應用程式的手機上看一下提示，確認安裝是你剛才啟動的。
2. 如果安裝檔來源可信，在手機上確認，再回到 adb toolbox 查看安裝結果。

- Infinix HOT 60 Pro+（X6886）

- [Infinix HOT 60 Pro+ 的 XOS 16 更新範圍](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB 已連上，安裝 APK 卻提示被拒絕

型號 X678B，運行 Android 14。

1. 先看看應用程式商店裏有沒有這款應用程式。
2. 如果應用程式只提供 APK，確認檔案來自應用程式發佈者，再到要安裝應用程式的手機上用檔案管理器打開。還被攔截時，看清提示，再向發佈者確認適用的版本。

- Infinix NOTE 30 Pro（X678B）


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### 切換至設定後，應用程式停止搜尋配對服務

如果切換至設定就停止搜尋，看看電池設定裏有沒有「背景高耗電」或「背景耗電管理」。部分 OriginOS 6 裝置也有這個設定。

1. 打開「設定 → 電池 → 背景高耗電」或「背景耗電管理」，找到 adb toolbox，允許背景運行，再重新開始配對。


<a id="iqoo-usb-simulated-touch"></a>

##### USB 已連上，但模擬點選沒有回應

部分 OriginOS 或 Funtouch OS 手機的「開發人員選項」裏有「USB 模擬點選」。

1. 在「開發人員選項」打開「USB 模擬點選」，再試着點一下。
2. 偵錯結束後把開關恢復原樣。


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### 受管理的手機打不開開發人員選項或 USB 偵錯

如果你的手機由京瓷 Device Control 6.0 管理，管理員可以關閉開發人員選項或 USB 偵錯。運行 Android 13 至 15 的 DuraForce EX 也可能遇到這種情況。

1. 如果整個「開發人員選項」打不開，請管理員檢查 Device Control 的「禁用偵錯功能（デバッグ機能の無効化）」。
2. 如果只是 USB 偵錯開關打不開，請管理員檢查「USB 限制」中的「禁用 USB 偵錯（USB デバッグの無効化）」。

- [京瓷 Device Control 支援的裝置和系統](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [京瓷 Device Control 6.0 的偵錯策略](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### 兩個 USB-C 口同時使用時，電腦識別不到平板

如果兩個 USB-C 口都接了配件或連接線，平板會優先使用側邊的 10 Gbps 連接埠。

1. 先斷開另一個 USB-C 口的配件，只保留連到電腦的那條線。
2. 如果電腦接在底部，改用側邊的 10 Gbps 連接埠，再看電腦上能否找到平板。

- Lenovo Legion Tab（TB320FC）

- [聯想 Legion Tab 的 USB-C 連接埠圖和優先順序](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### 已連上 Flyme 手機，但操作提示權限不足

先看看「開發人員選項」裏有沒有「Flyme 支付保護」。

1. 如果確認是「Flyme 支付保護」攔住了操作，先記下開關狀態，再臨時關閉。關閉期間支付保護會暫停。
2. 重新連接，執行剛才被攔住的操作。偵錯結束後把開關恢復原樣。


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### 已開啟開發人員模式，卻找不到 USB 偵錯開關

Android 11，系統版本 MAS_EPD305_L81B804_T44_V09。

1. 打開閱讀器自己的「設定 → 應用程式管理」，在裏面開啟「USB 偵錯」。
2. 在電腦上看看手機有沒有出現。如果還是找不到，查看[USB 偵錯中斷](#usb-debugging)。

- Moaan InkPalm Plus（墨案迷你閱 Plus）


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### USB 偵錯後重新啟動，無線偵錯只顯示 IP，沒有連接埠

Android 15，使用過 USB 偵錯後又重新啟動了手機。

1. 在目標手機的「開發人員選項」裏關閉「無線偵錯」，再打開。
2. 等「IP 地址和連接埠」都顯示出來，再回到 adb toolbox 用新連接埠連接。

- motorola edge 40 neo

- [motorola edge 40 neo 的 Android 15 手冊](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### 安全資料夾裏的應用程式收不到配對通知

Android 13、14 或 16 上，如果 adb toolbox 裝在 Moto Secure 的「安全資料夾」裏，先看看資料夾是否隱藏了通知。

1. 可以直接用安全資料夾外的 adb toolbox 配對。
2. 需要在資料夾裏配對時，先解鎖安全資料夾，再打開選單裏的「通知管理器」。新版要先點「更多設定」。允許顯示通知後再配對。

- [Moto Secure 的 Android 13 通知說明](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Moto Secure 的 Android 14 通知說明](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Moto Secure 的 Android 16 通知說明](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### 開啟 Moto Unplugged 後，通知列沒有配對通知

Android 14 和 16 上，Moto Unplugged 會隱藏通知列中的通知。

1. 從快捷設定或桌面小工具結束 Moto Unplugged。
2. 重新打開 adb toolbox 配對，拉下通知列，確認能看到配對通知。

- [Moto Unplugged 的 Android 14 使用手冊](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Moto Unplugged 的 Android 16 使用手冊](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### 省電模式一開，adb toolbox 圖示變灰，配對通知也沒了

Android 16，已開啟「最高省電模式（Maximum battery saver）」。

1. 拉下快捷設定，長按「省電模式」，切回「標準省電」或暫時關閉省電模式。
2. 等 adb toolbox 的圖示恢復，再打開應用程式配對。

- [摩托羅拉 Android 16 的最高省電模式](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### 螢幕亮起時連接正常，關閉螢幕後才連線中斷

Android 16。

1. 打開「設定 → 電池 → 應用程式待機優化」，選擇 adb toolbox。
2. 關閉該應用程式的自動優化，將螢幕關閉時的待機優化（Standby sleep optimization）設為「不優化」，再關閉螢幕試一次。

- moto g35 5G

- [moto g35 5G 待機優化設定](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### 共享螢幕時，配對通知點不開

型號 CPH2451，系統為 OxygenOS 15.0.0.203。

1. 先結束螢幕共享，再配對一次。如果還是看不到通知，查看[手機有配對碼，通知卻沒出現](#pairing-notification-missing)。

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### 一鎖定螢幕或解鎖，偵錯連線就會短暫中斷

Android 16，使用固定連接埠 5555 連接時。

1. 等裝置重新上線，再繼續剛才中斷的操作。
2. 如果裝置仍離線，在 adb toolbox 重新連接。

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### ADB 權限受限

OnePlus Nord CE5（OxygenOS 16.0.0）已連線但操作提示權限不足，或 OnePlus 15（ColorOS 16.0.8.301(CN01B60P01)）找不到「權限監控」時。

1. 進入「開發人員選項」，找到下方列出的開關。更改之前，先記下它原來是開着還是關着。
2. 如果叫「權限監控」，就關閉它。如果叫「禁用權限監控」或「禁用系統優化（Disable system optimization）」，就臨時開啟。
3. 在 adb toolbox 重新連接，確認剛才被攔住的操作能不能用。偵錯結束後把開關恢復原樣。


<a id="oneplus-12-file-transfer-no-adb"></a>

##### 能傳輸檔案，電腦卻找不到 USB 偵錯裝置

手機運行 OxygenOS 15（CPH2573_15.0.0.840(EX01V80P01)），電腦使用 Windows 10。

1. 如果開發人員選項裏有「禁用權限監控」，可臨時開啟，再重新啟動手機並將 USB 用途選為「檔案傳輸」。
2. 檢查裝置清單。手機恢復授權後，把「禁用權限監控」恢復原樣，再確認連接仍可用。

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### 手機管家優化後，找不到「開發人員選項」

1. 打開「設定 → 關於本機 → 版本」，連續點 7 次「版本號」。
2. 回到「開發人員選項」，檢查「無線偵錯」是否開啟。

- [OPPO 開發人員選項說明](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### 手機連着 Wi-Fi，只有 adb toolbox 無法連接到另一部裝置

ColorOS 7 或更新版本，系統允許單獨設定應用程式聯網權限。

1. 打開「設定 → 流動網絡」或「SIM 卡與流動數據」，進入「流量管理 → 聯網權限」。
2. 找到 adb toolbox，允許使用 Wi-Fi。如果仍搜不到裝置，查看[一直在搜尋配對服務](#pairing-service-search)。

- [OPPO 聯網權限設定](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### 中斷連線或螢幕熄滅後，TCP/IP 可能失效

部分 OPPO 手機中斷連線或螢幕熄滅後，TCP/IP 連接埠可能會失效。連不上時，先重新開啟 TCP/IP。

1. 用 USB 數據線將手機連接電腦，按[用電腦開啟無線偵錯](open-wireless-debugging.md)的步驟重新開啟 TCP/IP。
2. 返回 adb toolbox，再次連線至裝置。


<a id="oppo-adb-permissions"></a>

##### ADB 權限受限

如果操作提示權限不足，先到「開發人員選項」找「權限監控」。

1. 記下開關原來的狀態。開關叫「權限監控」就關掉，叫「禁用權限監控」就打開。
2. 重新連接，執行剛才被攔住的操作。偵錯結束後把開關恢復原樣。


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### 手機管家掃描後，找不到「開發人員選項」

1. 打開「關於手機」，連續點選 OS 或 MIUI 版本。
2. 回到「更多設定」，打開「開發人員選項」，檢查「USB 偵錯」。
3. 偵錯結束後再用手機管家掃描或優化。

- [手機管家優化後找不到開發人員選項](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### 輸入配對碼後立即失敗

先看看 MIUI 的「通知管理」裏有沒有「通知顯示設定」。

1. 打開「通知管理 → 通知顯示設定」，選擇「原生樣式」。
2. 重新打開配對碼視窗，在配對通知裏輸入新的六位配對碼。
3. 在「無線偵錯 → 已配對的裝置」看到新記錄後，用 adb toolbox 連接。


<a id="poco-adb-permissions"></a>

##### 已連上手機，但操作提示權限不足

先看看「開發人員選項」裏有沒有「USB 偵錯（安全設定）」。

1. 在開發人員選項中開啟「USB 偵錯」和「USB 偵錯（安全設定）」兩個開關。
2. 如果手機要求確認帳戶或 SIM 卡，按螢幕上的提示操作。
3. 重新連接後，執行剛才提示權限不足的操作。其他應用程式的私有檔案仍可能讀不到。


<a id="poco-miui-debugging-account"></a>

##### 打開偵錯開關時，手機要求登入帳戶或插入 SIM 卡

部分 MIUI 或 HyperOS 手機打開「USB 偵錯（安全設定）」或「USB 安裝」時會彈出這個提示。

1. 讓手機保持聯網，再按螢幕上的提示登入自己的小米帳戶，或確認手機識別到了自己的 SIM 卡。
2. 回到「開發人員選項」再開一次。還提示「被臨時限制」時，聯絡小米客服。

- [小米 USB 安裝的 SIM 卡限制](https://privacy.mi.com/security-pad-global/en_US/)

##### 已連上手機，但模擬按鍵沒有回應

Android 12，且開發人員選項提供「USB 偵錯（安全設定）」。

1. 在開發人員選項中打開「USB 偵錯」和「USB 偵錯（安全設定）」。
2. 如果系統提示確認帳戶或 SIM 卡，先按手機上的提示完成確認。
3. 重新啟動手機，在 adb toolbox 重新連接，然後試着按鍵，看看有沒有反應。

- POCO F3

- [Android 官方裝置偵錯設定](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### 無線偵錯已連上，操作仍提示權限不足

Android 13（realme UI 4.0），且開發人員選項裏有「禁用權限監控」。

1. 在「開發人員選項」裏往下找「應用程式」，打開這一組最下方的「禁用權限監控」。
2. 回到 adb toolbox，執行剛才提示權限不足的操作。偵錯結束後把開關恢復原樣。

- realme GT 2 Pro

- [realme GT 2 Pro 的 Android 13 系統說明](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### 更新後 USB 只能充電，也不彈出用途選擇

REDMAGICOS10.0.6MR1_EU，已開啟 USB 偵錯，但裝置只充電。

1. 先儲存手頭的內容。把手機完全關機，再按電源鍵開機。
2. 如果總是遇到這個問題，到「系統更新」看看有沒有更新。

- REDMAGIC 9S Pro（NX769J）

- [REDMAGIC 9S Pro 官方更新記錄](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### 關閉螢幕後搜不到裝置，螢幕亮起後恢復

HyperOS OS4.0.5（Android 16）。

1. 先喚醒目標手機，在「無線偵錯」主頁面查看目前 IP 和連接埠。
2. 如果原配對記錄仍在，在 adb toolbox 用這組地址重新連接。

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### 手機定時關機，偵錯連線也跟着中斷

每次都在同一時間連線中斷的話，先檢查手機是否設了定時關機。

1. 打開「設定 → 電池 → 更多功能 → 定時開關機」，查看關機時間。
2. 把關機時間改到偵錯結束後。手機已經關機時，先開機解鎖，再檢查「無線偵錯」並重新連接。

- REDMI Note 13 Pro 5G

- [REDMI Note 13 Pro 5G 自動開關機檢查](https://www.mi.com/global/support/faq/details/KA-569519/)

##### 已連上手機，但模擬按鍵沒有回應

Android 12，且開發人員選項提供「USB 偵錯（安全設定）」。

1. 在開發人員選項中打開「USB 偵錯」和「USB 偵錯（安全設定）」。
2. 如果系統提示確認帳戶或 SIM 卡，先按手機上的提示完成確認。
3. 重新啟動手機，在 adb toolbox 重新連接，然後試着按鍵，看看有沒有反應。

- Redmi K40

- [Android 官方裝置偵錯設定](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### 打開偵錯開關時，手機要求登入帳戶或插入 SIM 卡

部分 MIUI 或 HyperOS 手機打開「USB 偵錯（安全設定）」或「USB 安裝」時會彈出這個提示。

1. 讓手機保持聯網，再按螢幕上的提示登入自己的小米帳戶，或確認手機識別到了自己的 SIM 卡。
2. 回到「開發人員選項」再開一次。還提示「被臨時限制」時，聯絡小米客服。

- [小米 USB 安裝的 SIM 卡限制](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### 整個「開發人員選項」都打不開

由機構管理的三星手機，運行 Android 11 或更新版本。

1. 請管理員檢查 Knox Guard 是否禁用了 ADB 和開發人員模式。

- [三星 Knox Guard 偵錯策略](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### 開了「自動攔截程式」，偵錯用不了

One UI 6.0 或更新版本。Galaxy S23 Ultra 的兩個偵錯開關同時變灰時，也可以先檢查「自動攔截程式」。

1. 打開「設定 → 安全和私隱 → 自動攔截程式」，查看是否開啟。
2. 確認是自己的裝置，且周圍的裝置和網絡都可信，再臨時關閉「自動攔截程式」。回到「開發人員選項」，打開需要的偵錯開關。偵錯結束後把保護重新打開。
3. 如果剛才還能偵錯，過一會兒又被攔住，看看「自動開啟」是否打開。One UI 8.5 或更新版本開啟這項設定後，「自動攔截程式」約 30 分鐘後會自己重新打開。
4. 公司或學校管理的裝置如果改不了這個開關，請管理員查看自動攔截設定。

- [型號及 One UI 版本](https://www.samsung.com/us/support/answer/ANS10001639/)
- [型號及 One UI 更新公告](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [自動攔截程式及 USB 限制](https://www.samsung.com/us/support/answer/ANS10003636/)
- [三星自動攔截程式的 30 分鐘恢復規則](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [三星機構管理裝置的自動攔截策略](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### 手機有配對碼，通知裏找不到輸入框

1. 打開「設定 → 通知 → 高級設定」，開啟「管理每個應用程式的通知類別」。
2. 到「設定 → 應用程式 → adb toolbox → 通知 → 通知類別」開啟「發現無線配對」。再配對一次。如果還是沒收到通知，查看[手機有配對碼，通知卻沒出現](#pairing-notification-missing)。

- [三星應用程式通知類別設定](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### 安全資料夾裏的 adb toolbox 收不到配對通知

adb toolbox 安裝在三星「安全資料夾」內。

1. 打開「安全資料夾 → 更多選項 → 設定 → 通知 → 應用程式通知」，確認 adb toolbox 已允許通知。
2. 如果只在安全資料夾鎖定後收不到通知，先解鎖安全資料夾，再打開裏面的 adb toolbox 重新配對。

- [三星安全資料夾通知檢查](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### 開啟勿擾模式後，通知面板裏也看不到配對通知

「勿擾模式」裏選了「全部隱藏」或「從通知面板隱藏」。

1. 在快捷設定長按「勿擾模式」，打開「勿擾模式下允許 → 應用程式通知」。
2. 把 adb toolbox 加入允許通知的應用程式，再開始配對。

- [三星勿擾模式通知設定](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### 切換至設定後，adb toolbox 停止搜尋

1. 打開「設定 → 電池 → 背景使用限制 → 深度休眠應用程式」。
2. 如果列表裏有 adb toolbox，將它移出去，再打開應用程式配對。如果還是搜不到，查看[一直在搜尋配對服務](#pairing-service-search)。

- [三星深度休眠應用程式設定](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### 手機閒置時自己重新啟動，偵錯連線中斷

如果手機會自己重新啟動，先看看「裝置維護」裏有沒有打開「需要時重新啟動」或「按計劃重新啟動」。

1. 到「設定 → 裝置維護 → 自動優化 → 自動重新啟動」查看設定。
2. 偵錯時可以暫時關掉「需要時重新啟動」，或把計劃重新啟動的時間延後。
3. 如果手機已經重新啟動，先解鎖，再檢查「無線偵錯」並重新連接。

- [三星自動優化和重新啟動說明](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### 輸入螢幕鎖定 PIN 後，偵錯連線中斷

Android 16，使用 Wi-Fi 固定連接埠或 USB 連接時。

1. 解鎖手機，等桌面出現後，再用 adb toolbox 連接。
2. 看到裝置上線後，繼續剛才中斷的操作。

- Samsung Galaxy S21 FE 5G（SM-G990B）

- [三星 Galaxy S21 FE 的機型與 Android 16 手冊](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### 進入維護模式後，找不到原來的應用程式或檔案

One UI 5 或更新版本。

1. 維修結束後，由機主到「設定 → 裝置維護 → 維護模式」，選擇退出並重新啟動，按提示驗證身份。
2. 重新啟動後回到自己的帳戶，再打開 adb toolbox 查看原來的應用程式或檔案。

- [三星維護模式說明](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### 聊天應用程式分身儲存的檔案，在 adb toolbox 裏找不到

Galaxy Note10+ 運行 Android 11 時，「應用程式分身（Dual Messenger）」下載的檔案會單獨存放。

1. 在手機上打開「我的檔案 → 內部儲存 → DualApp → DCIM」，再打開該聊天應用程式的資料夾。
2. 如果「我的檔案」允許複製或分享，把檔案存到機主帳戶的「Download」等普通資料夾，再回到 adb toolbox 查看。

- Samsung Galaxy Note10+

- [三星應用程式分身說明](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### 公司或學校管理的三星裝置，多款應用程式都不能截圖

Android 8 或更新版本，裝置使用 Knox Manage，且管理員禁用了「螢幕截圖權限」。

1. 在手機或工作設定檔裏打開幾個普通頁面，用手機自帶的螢幕截圖功能試一下。
2. 如果手機提示管理員限制了螢幕截圖，請管理員檢查 Knox Manage 的螢幕截圖權限。

- [三星 Knox Manage 螢幕截圖權限](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### 接上電腦或切換 USB 用途時連線中斷

Galaxy S20（One UI 5.1、Android 13）接電腦時，或 Galaxy S23（One UI 9、Android 17）把 USB 用途切換至「檔案傳輸」時連線中斷。

1. 等手機重新出現在裝置清單。
2. 重新連接後，繼續剛才中斷的操作。

- Samsung Galaxy S20
- Samsung Galaxy S23

- [三星 One UI 9 系統版本說明](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### 手機放在 DeX Station 上，接電腦偵錯就退出 DeX

手機正在通過 DeX Station 底座運行 DeX。

1. 如果想繼續用 DeX，讓手機和偵錯裝置連上同一個可信網絡。
2. 如果手機支援無線偵錯，可以用無線連接繼續操作。

- [三星 DeX Station 偵錯說明](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### 鎖定螢幕一小時後，電腦連上手機只能充電

One UI 7，已打開「鎖定時阻止 USB 連接」。鎖定螢幕滿一小時後，新接入的 USB 裝置會受限。

1. 看到系統提示解鎖後重新連接時，先解鎖手機。
2. 重新連接電腦，再檢查 USB 偵錯是否恢復。

- [三星 One UI 7 螢幕鎖定後的 USB 限制](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### 打開省電模式後，搜不到配對服務

開啟「長エネスイッチ」時。

1. 臨時關閉「長エネスイッチ」，保持連接同一個 Wi-Fi。
2. 回到 adb toolbox 再配對一次。

- AQUOS sense8

- [AQUOS sense8 省電設定](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### 離開充電底座一會兒，手機自動關機

Android 14，「USB 省電」設為斷開供電後自動關機。

1. 開機並解鎖，在「設定 → 電池」找到「USB 省電（USB Power Saving）」。
2. 查看「斷開供電後」的自動關機設定（Automatic power OFF）。如果是自己設的，可以延長等待時間或關掉，再回到 adb toolbox 連接。

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Sonim XP Pro 的 USB 省電說明](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Sonim XP Pro Thermal 的 USB 省電說明](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### 開啟 STAMINA 後，切換至設定就搜不到配對服務

先確認 STAMINA 已開啟，系統也允許單獨設定應用程式的背景用電。

1. 打開「設定 → 應用程式 → adb toolbox → 應用程式電池使用量」。
2. 打開「允許背景使用」，選「不受限制」，再回到 adb toolbox 配對。

- [Sony STAMINA 設定說明](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Sony 應用程式電池使用量設定](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### USB 連接後彈出選擇用途的視窗

1. 保持目前用途，關閉彈出視窗。
2. 如果還彈出「允許 USB 偵錯」，確認是自己的電腦後再允許。
3. 回到電腦上，看看裝置清單裏還有沒有這部手機。

- [Xperia USB 連接說明](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### 找不到版本號，按確認鍵也沒有開發人員選項

Android 11，且「軟件資訊」中有「SVN」。

1. 在手機上打開「設定 → 關於手機 → 軟件資訊」，把游標移到「SVN」。
2. 連續按螢幕下方的左軟鍵，直到提示已開啟開發人員模式。返回設定，檢查「開發人員選項」是否出現。

- TCL FLIP Go（4058W）

- [TCL FLIP Go 官方型號與支援](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### 關閉螢幕後，配對搜尋停了

Jelly 2（Android 11）和 Jelly Star（Android 13）。如果改過電池優化，關閉螢幕後搜尋還是會停，再檢查下面兩處設定。

1. 打開「設定 → DuraSpeed」，允許 adb toolbox 在背景運行。
2. 到「設定 → 智能輔助 → App blocker」，確認它沒有攔住 adb toolbox，然後重新配對。

- [Android 11 背景運行說明](https://www.unihertz.com/products/jelly-2)
- [Android 13 背景運行說明](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### 切換至設定或關閉螢幕後，搜尋停了

OriginOS 的電池設定裏有「背景耗電管理」。

1. 如果只是 adb toolbox 停止搜尋，到「設定 → 電池 → 背景耗電管理」選取 adb toolbox，打開「允許背景高耗電」。
2. 如果「睡眠模式」開啟後 Wi-Fi 也斷了，到「設定 → 電池」臨時關掉它。連回 Wi-Fi 後，用 adb toolbox 重新連接。

- [vivo 背景耗電設定和聯網說明](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [vivo 睡眠模式下無線連線中斷的檢查步驟](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### 偵錯連線中斷時，手機切換到了流動數據

OriginOS 有「網絡助理」，並已打開「自動切換資料網絡」。

1. 到「設定 → WLAN → 網絡助理」臨時關閉「自動切換資料網絡」。連回原來的 Wi-Fi，再打開 adb toolbox 重新連接。

- [vivo 自動切換資料網絡檢查](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### 密碼輸入頁的螢幕截圖是黑的

OriginOS 4（Android 14），已開啟「安全輸入」或防止截圖及螢幕錄影的保護功能。

1. 在手機上輸入密碼。等退出密碼頁後再截圖。

- vivo S18

- [vivo S18 系統規格](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### USB 已連上，但模擬點選沒有回應

部分 OriginOS 或 Funtouch OS 手機的「開發人員選項」裏有「USB 模擬點選」。

1. 在「開發人員選項」打開「USB 模擬點選」，再試着點一下。
2. 偵錯結束後把開關恢復原樣。


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### 手機管家掃描後，找不到「開發人員選項」

1. 打開「關於手機」，連續點選 OS 或 MIUI 版本。
2. 回到「更多設定」，打開「開發人員選項」，檢查「USB 偵錯」。
3. 偵錯結束後再用手機管家掃描或優化。

- [機型和系統版本](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [手機管家功能說明](https://www.mi.com/global/support/faq/details/KA-507670/)
- [優化後隱藏開發人員選項](https://www.mi.com/global/support/faq/details/KA-168765/)
- [開發人員選項入口說明](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### 輸入配對碼後立即失敗

先看看 MIUI 的「通知管理」裏有沒有「通知顯示設定」。

1. 打開「通知管理 → 通知顯示設定」，選擇「原生樣式」。
2. 重新打開配對碼視窗，在配對通知裏輸入新的六位配對碼。
3. 在「無線偵錯 → 已配對的裝置」看到新記錄後，用 adb toolbox 連接。


<a id="xiaomi-network-switching"></a>

##### 手機自動切換網絡後，偵錯連線中斷

如果連線中斷時手機換了網絡，看看設定裏有沒有「網絡切換」。

1. 打開「設定 → Wi-Fi → 網絡加速」，找到「網絡切換」。
2. 臨時關掉「網絡切換」，連回用於偵錯的可信 Wi-Fi。偵錯還沒連上時，查看[換了 Wi-Fi 或手機重新啟動](#adb-reconnect-after-network)。

- [小米網絡切換說明](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### 已連上手機，但模擬按鍵沒有回應

Android 12，且開發人員選項提供「USB 偵錯（安全設定）」。

1. 在開發人員選項中打開「USB 偵錯」和「USB 偵錯（安全設定）」。
2. 如果系統提示確認帳戶或 SIM 卡，先按手機上的提示完成確認。
3. 重新啟動手機，在 adb toolbox 重新連接，然後試着按鍵，看看有沒有反應。

- Mi 11X

- [Android 官方裝置偵錯設定](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### 已連上手機，但操作提示權限不足

先看看「開發人員選項」裏有沒有「USB 偵錯（安全設定）」。

1. 在開發人員選項中開啟「USB 偵錯」和「USB 偵錯（安全設定）」兩個開關。
2. 如果手機要求確認帳戶或 SIM 卡，按螢幕上的提示操作。
3. 重新連接後，執行剛才提示權限不足的操作。其他應用程式的私有檔案仍可能讀不到。
4. 模擬按鍵還是沒有回應，就重新啟動手機。重新連接後，看看按鍵能不能用。


<a id="miui-debugging-sim-account"></a>

##### 打開偵錯開關時，手機要求登入帳戶或插入 SIM 卡

部分 MIUI 或 HyperOS 手機打開「USB 偵錯（安全設定）」或「USB 安裝」時會彈出這個提示。

1. 讓手機保持聯網，再按螢幕上的提示登入自己的小米帳戶，或確認手機識別到了自己的 SIM 卡。
2. 回到「開發人員選項」再開一次。還提示「被臨時限制」時，聯絡小米客服。

- [小米 USB 安裝的 SIM 卡限制](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### 想打開應用程式分身，卻打開了原應用程式

手機使用 MIUI 或 HyperOS，並開啟了「應用程式雙開」。

1. 在目標手機的桌面上，點帶雙開標記的應用程式圖示。
2. 看到分身裏的帳戶後，再繼續操作。

- [小米應用程式雙開說明](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Android 按用戶啟動應用程式的說明](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB 已連線，通過 USB 安裝 APK 卻被攔截

MIUI 的「開發人員選項」裏有獨立的「USB 安裝」開關，且安裝提示 INSTALL_FAILED_USER_RESTRICTED。

1. 先確認安裝檔來源可信。解鎖手機，看看有沒有安裝提示等你確認。
2. 如果「USB 安裝」關着，打開它，再安裝 APK。也可以直接從原來的應用程式商店安裝。
3. 如果打開「USB 安裝」時要求登入帳戶或識別 SIM 卡，查看[手機要求登入帳戶或插入 SIM 卡](#miui-debugging-sim-account)。

- [小米 USB 安裝限制](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### 選擇系統

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### 防火牆攔住了無線連接

如果曾在「防火牆（Firewall）」裏限制 adb toolbox 使用 Wi-Fi 或背景聯網，檢查這項設定。

1. 打開 CalyxOS 的防火牆，允許 adb toolbox 使用目前網絡，然後重新配對。

- [在 CalyxOS 防火牆裏允許應用程式聯網](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### 鎖定螢幕後無法開始 USB 偵錯

使用預設 USB 設定時，鎖定螢幕會限制新接入的 USB 裝置。如果 Fairphone 5 鎖定螢幕後仍能接入新的 USB 裝置，可以更新到 CalyxOS 6.4.1 或更新版本。

1. 先解鎖手機，再重新連接自己的電腦。
2. 解鎖後仍然只能充電，就到「設定 → 安全和私隱 → 限制 USB」，看看是否選了始終拒絕。如果已允許連接卻沒有彈出視窗，查看[沒有「允許 USB 偵錯」提示](#usb-authorization-missing)。

- [CalyxOS 預設 USB 限制](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Fairphone 5 的 USB 連接限制說明](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### 快捷設定裏的「無線偵錯」按鈕不見了

從舊版本升級到 Android 17 後，快捷按鈕可能會消失。

1. 到「設定 → 系統 → 開發人員選項」打開「無線偵錯」。

- [Android 的無線偵錯設定](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### 關閉應用程式的「網絡」權限後，搜不到裝置

如果關掉了 adb toolbox 的「網絡」權限，應用程式也無法通過本機地址連到這部手機。

1. 在 adb toolbox 的應用程式資訊裏打開「網絡」權限，再重新配對。仍搜不到裝置時，查看[一直在搜尋配對服務](#pairing-service-search)。

- [GrapheneOS 網絡權限說明](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### 解鎖後仍然只能充電

檢查「USB-C 連接埠」是否設為「僅充電」。

1. 打開「設定 → 安全 → 漏洞防護 → USB-C 連接埠」，查看連接埠模式。
2. 要用 USB 偵錯時，選預設的「鎖定時僅充電」，解鎖手機後再連接自己的電腦。如果沒彈出授權視窗，查看[沒有「允許 USB 偵錯」提示](#usb-authorization-missing)。

- [GrapheneOS USB-C 連接埠設定](https://grapheneos.org/faq#file-transfer)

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

## 無線配對失敗


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### 找不到「無線偵錯」

1. 用配對碼連接需要 Android 11 或更新版本。在「設定 → 關於手機」查看版本，再到「開發人員選項」找「無線偵錯」。
2. 如果手機只開了熱點或只接了網絡線，先連上可信 Wi-Fi。看到開關卻點不動時，查看[偵錯開關灰色或打不開](#debugging-switch-blocked)。
3. 手機沒有這個開關時，可以[用電腦開啟無線偵錯](open-wireless-debugging.md)。

- [Android 無線偵錯說明](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### 一直在搜尋配對服務

1. 先在要連接的裝置上打開「使用配對碼配對裝置」，讓配對視窗保持打開。在手機設定中找到 adb toolbox，允許它在背景運行。手機是 Android 17 或更新版本時，如果看到本地網絡權限提示，點「允許」。如果之前點了拒絕，到 adb toolbox 的應用程式「權限」裏開啟本地網絡權限。
2. 連接另一部裝置時，讓兩部裝置連上同一個可信 Wi-Fi。訪客 Wi-Fi 如果攔住了裝置間的連接，就換一個網絡。
3. 如果手機上已經有配對記錄，查看[顯示已配對，卻無法連線](#adb-paired-no-connection)。

- [Android 無線偵錯說明](https://developer.android.com/tools/adb#wireless)
- [Android 本地網絡權限說明](https://developer.android.com/privacy-and-security/local-network-permission)
- [路由器用戶端隔離說明](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### 手機有配對碼，通知卻沒出現

1. 先解鎖手機，拉下通知列找 adb toolbox 的配對通知。開啟「通知冷卻」時，通知可能只出現在通知列裏。
2. Android 13 或更新版本上，到「設定 → 應用程式 → adb toolbox → 通知」允許通知，然後重新配對。
3. 如果剛停止了 adb toolbox，就重新打開它。應用程式裝在私隱空間或工作設定檔裏時，先解鎖空間或恢復工作設定檔，再打開應用程式。共享螢幕時通知內容被隱藏，就結束共享後重新配對。

- [Android 13 通知權限說明](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Android 15 螢幕共享說明](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### 配對碼失效，或輸入後馬上失敗

1. 返回「無線偵錯」，重新打開配對碼視窗。
2. 保持配對碼視窗打開。用通知連接自己的手機時，在配對通知裏輸入新的六位配對碼。如果找不到通知，查看[手機有配對碼，通知卻沒出現](#pairing-notification-missing)。連接另一部裝置時，在 adb toolbox 的配對表單裏更新配對碼和配對連接埠。
3. 如果關閉或切出設定後配對碼視窗消失，重新打開視窗，按對應的[本機配對步驟](local-connection.md#section-2)或[遠端配對步驟](remote-connection.md#section-2)操作。

- [Android 無線配對說明](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## 連線中斷後恢復連接


<a id="adb-background-disconnect"></a>

### 鎖定螢幕或切換至背景就連線中斷

1. 解鎖手機，確認 Wi-Fi 已連上、「無線偵錯」已打開，再重新連接。
2. 如果一離開 adb toolbox 就連線中斷，到應用程式的電池設定裏允許背景運行。


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### 換了 Wi-Fi 或手機重新啟動

1. 用系統無線偵錯的裝置，先解鎖並連上 Wi-Fi，再打開「無線偵錯」頁面，用現在顯示的 IP 地址和連接埠重新連線。
2. 用固定連接埠 5555 連接另一部裝置時，如果換了 Wi-Fi，請檢查那部裝置的 IP。重新啟動後通常要重新開啟固定連接埠。用通知配對開啟的，按[本機恢復步驟](local-connection.md#tcpip-reconnect)操作。用電腦開啟的，按[電腦開啟步驟](open-wireless-debugging.md#after-restart)操作。

- [Android 無線偵錯連接檢查](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### 顯示已配對，卻無法連線

1. 配對記錄還在時，使用「無線偵錯」頁面目前的 IP 地址和連接埠。連自己的手機，按[本機重新連線步驟](local-connection.md#connection-check)操作；連另一部裝置，按[遠端重新連線步驟](remote-connection.md#already-paired)操作。
2. 只在開啟 VPN 時無法連線，就檢查 VPN 是否允許存取區域網絡。
3. 提示未授權，或找不到原來的記錄時，重新配對。如果剛清除了 adb toolbox 的應用程式儲存空間，先在要連接的手機上刪除舊配對記錄，再配對。

- [Android 無線偵錯連接檢查](https://developer.android.com/tools/adb#wireless)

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

## ADB 權限受限


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### 偵錯開關灰色或打不開

1. 如果手機現在用的是訪客或其他用戶，先切回機主帳戶，再打開「開發人員選項」。
2. 手機由家長、學校或公司管理時，請家長或管理員確認能否開啟偵錯。

- [Android 管理策略](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Family Link 的 Android 裝置設定](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### 已連線，操作仍提示權限不足

1. 如果只有帶公文包圖示的應用程式無法操作，請管理員確認工作設定檔是否允許偵錯。
2. 無法停用或解除安裝系統應用程式時，到手機的「設定 → 應用程式」，找「停用」或「解除安裝」按鈕。檔案或螢幕截圖有問題時，查看[某些檔案讀不到，或螢幕截圖是黑的](#adb-files-and-screenshots)。
3. 可以輸入數字，卻無法輸入中文或表情符號時，在 adb toolbox 切回「文字輸入模式（預設）」，再輸入剛才的文字。

- [Android 工作設定檔的偵錯策略](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### 某些檔案讀不到，或螢幕截圖是黑的

1. 手機剛重新啟動時，先解鎖一次，再存取共用儲存空間。如果檔案在另一個用戶或工作設定檔裏，請在檔案所屬的用戶帳戶或工作設定檔中打開原應用程式，使用系統允許的分享或匯出功能。切換用戶不會自動讓 ADB 獲得該用戶的檔案存取權限。
2. 在 Android 11 或更新版本上，adb toolbox 的「本機檔案」打不開其他應用程式的 `Android/data` 資料夾。如果需要這些檔案，請從原應用程式匯出。
3. 螢幕截圖是黑的，就回到手機桌面再截一張。桌面能正常截圖的話，回到剛才的應用程式，看看能否分享或匯出需要的內容。

- [Android 安全視窗的螢幕截圖限制](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Android 對不同用戶儲存空間的存取限制](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### 安裝或更新 APK 失敗

1. 在下方找到 adb toolbox 顯示的錯誤代碼。手機彈出安裝提示時，請先確認應用程式名稱和安裝檔來源。

<a id="apk-signature-mismatch"></a>

#### 簽名不匹配

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

新安裝檔的簽名和已裝應用程式不一致。可以從原來的應用程式商店更新，或找發佈者要簽名一致的安裝檔。必須先解除安裝時，記得備份應用程式資料。

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### 系統版本不兼容

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

看到 OLDER_SDK，表示安裝檔要求較新的 Android 系統。請換用支援手機目前系統的版本。看到 DEPRECATED_SDK_VERSION，表示系統攔下了針對舊版 Android 開發的應用程式。請從應用程式發佈者處下載新版。

<a id="apk-missing-split"></a>

#### 安裝檔不完整

- `INSTALL_FAILED_MISSING_SPLIT`

這個應用程式由多個安裝檔案組成，其中有檔案缺失。可以從原來的應用程式商店安裝，或向應用程式發佈者索取完整安裝套件。

<a id="apk-version-downgrade"></a>

#### 不能覆蓋安裝舊版

- `INSTALL_FAILED_VERSION_DOWNGRADE`

你手上的安裝檔比手機上已裝的版本舊。換成相同版本或更新的安裝檔。

<a id="apk-verification-failed"></a>

#### 安裝驗證失敗

- `INSTALL_FAILED_VERIFICATION_FAILURE`

安裝檔沒通過系統驗證。先看手機上的提示，再從原來的應用程式商店或應用程式發佈者處獲取安裝檔。

<a id="apk-install-confirmation-cancelled"></a>

#### 取消了安裝確認

- `INSTALL_FAILED_ABORTED: User rejected permissions`

安裝請求在手機上被拒絕了。解鎖手機後重新安裝，看到提示時核對應用程式名稱，再點確認。

- [Android 應用程式更新規則](https://developer.android.com/google/play/app-updates)
- [Android 應用程式最低系統版本說明](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Android 14 開始限制安裝舊應用程式](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Android App Bundle 的分包安裝限制](https://developer.android.com/guide/app-bundle#other_considerations)
- [Google Play 保護機制說明](https://support.google.com/googleplay/answer/2812853)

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

## USB 偵錯中斷


<a id="usb-authorization-missing"></a>

### 沒有「允許 USB 偵錯」提示

1. 解鎖手機，確認「開發人員選項」裏的「USB 偵錯」已開啟。已授權的電腦可能不會再次觸發提示。電腦上的 Open Wireless Debugging 列表顯示「Ready」（已就緒）時，可以直接繼續。
2. 如果手機的 USB 口接着 USB 隨身碟、鍵盤等配件，先拔掉配件。公司或學校管理的手機上，如果開關是灰色的，請管理員檢查是否允許通過 USB 傳資料。


<a id="usb-locked-charge-only"></a>

### 鎖定螢幕後只能充電

1. 先解鎖手機，再看電腦能不能識別手機。


<a id="usb-mode-disconnect"></a>

### 切換 USB 用途後連線中斷

1. 解鎖手機，把 USB 用途改回連線中斷前的設定。
2. 出現授權提示時，確認是自己的電腦，再點「允許」。如果沒有彈出視窗，查看[沒有「允許 USB 偵錯」提示](#usb-authorization-missing)。


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

繼續查看[電視連接教學裏的檢查步驟](android-tv.md#aurzen-boom-air-debugging-toggle-stale)。

<a id="samsung-older-adb-detection"></a>

繼續查看[電腦連接教學裏的檢查步驟](open-wireless-debugging.md#samsung-older-adb-detection)。

<a id="tcl-google-tv-debug-port-unavailable"></a>

繼續查看[電視連接教學裏的檢查步驟](android-tv.md#tcl-google-tv-debug-port-unavailable)。

<a id="chromebook-144-develop-android-apps-missing"></a>

繼續查看[電腦連接教學裏的檢查步驟](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing)。

<a id="managed-chromebook-adb"></a>

繼續查看[電腦連接教學裏的檢查步驟](open-wireless-debugging.md#managed-chromebook-adb)。

<a id="waydroid-default-bridge-adb"></a>

繼續查看[電腦連接教學裏的檢查步驟](open-wireless-debugging.md#waydroid-default-bridge-adb)。

<a id="chromebook-usb-debugging-port"></a>

繼續查看[電腦連接教學裏的檢查步驟](open-wireless-debugging.md#chromebook-usb-debugging-port)。
