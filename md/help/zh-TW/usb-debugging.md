<a id="tutorial-usb-debugging"></a>

# 在 Android 手機上開啟 USB 偵錯

找到 Android 手機的版本號碼和開發人員選項，開啟 USB 偵錯並授權電腦。附完整截圖，以及未授權、電腦辨識不到手機時的檢查步驟。

[README](../../../README.md) · [說明中心](README.md) · [常見問題](FAQ.md) · [教學](tutorials.md) · [Languages](../README.md)

## 章節目錄

- [開始前](#preparation-title)
- [開啟開發人員選項](#enable-developer-options)
- [開啟 USB 偵錯開關](#turn-on-usb-debugging)
- [連線並授權電腦](#authorize-computer)
- [確認連線成功](#connection-check)
- [排解 USB 偵錯問題](#troubleshoot-usb-debugging)

要在電腦上透過 ADB 操作 Android 手機，先開啟手機的 USB 偵錯，再授權電腦連線。

<a id="preparation-title"></a>

## 開始前

- 一條支援資料傳輸的 USB 線。
- 一部 Android 手機和一臺你信任的電腦。

<a id="enable-developer-options"></a>

## 開啟開發人員選項

1. 開啟「設定 → 關於手機」，找到「版本號碼」（Build number），有些手機叫「內部版本號碼」。三星 Galaxy 通常在「關於手機 → 軟體資訊 → 版本號碼」。找不到時，在設定裡搜尋「版本號碼」。

   ![「版本號碼」（Build number）在關於手機頁面底部。](../assets/tutorials/t2.webp)

   「版本號碼」（Build number）在關於手機頁面底部。

2. 連續點選「版本號碼」七次，按提示輸入鎖定螢幕 PIN 碼或密碼。看到「您已處於開發人員模式」或類似提示，就可以返回設定。


- [Android 官方開發人員選項說明](https://developer.android.com/studio/debug/dev-options)列出了更多機型的版本號碼位置。

<a id="turn-on-usb-debugging"></a>

## 開啟 USB 偵錯開關

1. 返回「設定」，開啟「開發人員選項」（Developer options）。它通常在「系統」裡，也可以直接在設定裡搜尋。

   ![在「系統」裡開啟「開發人員選項」（Developer options）。](../assets/tutorials/t3.webp)

   在「系統」裡開啟「開發人員選項」（Developer options）。

2. 向下找到「偵錯」，開啟「USB 偵錯」（USB debugging）。彈出確認提示時，點「確定」。

   ![開發人員選項裡的「USB 偵錯」（USB debugging）開關已開啟。](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   開發人員選項裡的「USB 偵錯」（USB debugging）開關已開啟。


<a id="authorize-computer"></a>

## 連線並授權電腦

1. 解鎖手機，用支援資料傳輸的 USB 線連線電腦。在電腦上開啟 Open Wireless Debugging。如果已經安裝 ADB，也可以在終端機執行 `adb devices`。

2. 手機彈出「允許 USB 偵錯嗎？」並顯示電腦的 RSA 金鑰指紋時，確認是剛連線的電腦，再點「允許」。


<a id="connection-check"></a>

## 確認連線成功

1. 在 Open Wireless Debugging 的「USB devices」（USB 裝置）清單裡找到手機。顯示「Ready」（已就緒）就表示 USB 連線正常。接下來可以[用電腦開啟固定連接埠 5555](open-wireless-debugging.md#run-tool)。

2. 已安裝 Android Platform Tools 的電腦可以執行 `adb devices`。如果提示找不到指令，就在 Platform Tools 資料夾裡開啟終端機。Windows PowerShell 使用 `.\adb.exe devices`，macOS 或 Linux 使用 `./adb devices`。手機序號旁顯示 `device`，就說明連上了。[Android 官方 ADB 文件](https://developer.android.com/tools/adb)解釋了裝置清單中的狀態。


<a id="troubleshoot-usb-debugging"></a>

## 排解 USB 偵錯問題


- **找不到開關，或開關是灰色的。** 先確認開發人員選項已開啟，再[依品牌或系統尋找偵錯設定](device-debugging-restrictions.md#device-brands)。
- **沒有授權彈出視窗。** 解鎖手機，開啟電腦端應用程式，再重新插拔傳輸線。如果已經顯示「Ready」或 `device`，就可以繼續操作。
- **ADB 顯示 `unauthorized`。** 檢視手機上的授權提示並點「允許」。如果還是未授權，到開發人員選項裡點「撤銷 USB 偵錯授權」。這會清除所有電腦的授權記錄。重新連線後，再點「允許」。
- **電腦辨識不到手機。** 換一條支援資料傳輸的 USB 線，或直接插到電腦的另一個 USB 連接埠。如果還是找不到裝置，[檢查 USB 驅動程式和權限](open-wireless-debugging.md#computer-usb-problems)。
