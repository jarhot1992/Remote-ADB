<a id="tutorial-usb-debugging"></a>

# 在 Android 手機上開啟 USB 偵錯

找到 Android 手機的版本號和開發人員選項，開啟 USB 偵錯並授權電腦。附完整螢幕截圖，以及未授權、電腦識別不到手機時的檢查步驟。

[README](../../../README.md) · [幫助中心](README.md) · [常見問題](FAQ.md) · [教學](tutorials.md) · [Languages](../README.md)

## 章節目錄

- [開始前](#preparation-title)
- [開啟開發人員選項](#enable-developer-options)
- [打開 USB 偵錯開關](#turn-on-usb-debugging)
- [連接並授權電腦](#authorize-computer)
- [確認連線成功](#connection-check)
- [檢查 USB 偵錯問題](#troubleshoot-usb-debugging)

要在電腦上通過 ADB 操作 Android 手機，先打開手機的 USB 偵錯，再授權電腦連接。

<a id="preparation-title"></a>

## 開始前

- 一條支援資料傳輸的 USB 線。
- 一部 Android 手機和一部你信任的電腦。

<a id="enable-developer-options"></a>

## 開啟開發人員選項

1. 打開「設定 → 關於手機」，找到「版本號」（Build number），有些手機叫「內部版本號」。三星 Galaxy 通常在「關於手機 → 軟件資訊 → 版本號」。找不到時，在設定裏搜尋「版本號」。

   ![「版本號」（Build number）在關於手機頁面底部。](../assets/tutorials/t2.webp)

   「版本號」（Build number）在關於手機頁面底部。

2. 連續點選「版本號」七次，按提示輸入螢幕鎖定 PIN 碼或密碼。看到「您已處於開發人員模式」或類似提示，就可以返回設定。


- [Android 官方開發人員選項說明](https://developer.android.com/studio/debug/dev-options)列出了更多機型的版本號位置。

<a id="turn-on-usb-debugging"></a>

## 打開 USB 偵錯開關

1. 返回「設定」，打開「開發人員選項」（Developer options）。它通常在「系統」裏，也可以直接在設定裏搜尋。

   ![在「系統」裏打開「開發人員選項」（Developer options）。](../assets/tutorials/t3.webp)

   在「系統」裏打開「開發人員選項」（Developer options）。

2. 向下找到「偵錯」，打開「USB 偵錯」（USB debugging）。彈出確認提示時，點「確定」。

   ![開發人員選項裏的「USB 偵錯」（USB debugging）開關已打開。](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   開發人員選項裏的「USB 偵錯」（USB debugging）開關已打開。


<a id="authorize-computer"></a>

## 連接並授權電腦

1. 解鎖手機，用支援資料傳輸的 USB 線連接電腦。在電腦上打開 Open Wireless Debugging。如果已經安裝 ADB，也可以在終端機運行 `adb devices`。

2. 手機彈出「允許 USB 偵錯嗎？」並顯示電腦的 RSA 密鑰指紋時，確認是剛連接的電腦，再點「允許」。


<a id="connection-check"></a>

## 確認連線成功

1. 在 Open Wireless Debugging 的「USB devices」（USB 裝置）列表裏找到手機。顯示「Ready」（已就緒）就表示 USB 連接正常。接下來可以[用電腦開啟固定連接埠 5555](open-wireless-debugging.md#run-tool)。

2. 已安裝 Android Platform Tools 的電腦可以運行 `adb devices`。如果提示找不到命令，就在 Platform Tools 資料夾裏打開終端機。Windows PowerShell 使用 `.\adb.exe devices`，macOS 或 Linux 使用 `./adb devices`。手機序列號旁顯示 `device`，就說明連上了。[Android 官方 ADB 文件](https://developer.android.com/tools/adb)解釋了裝置清單中的狀態。


<a id="troubleshoot-usb-debugging"></a>

## 檢查 USB 偵錯問題


- **找不到開關，或開關是灰色的。** 先確認開發人員選項已開啟，再[按品牌或系統查找偵錯設定](device-debugging-restrictions.md#device-brands)。
- **沒有授權彈出視窗。** 解鎖手機，打開電腦端應用程式，再拔插數據線。如果已經顯示「Ready」或 `device`，就可以繼續操作。
- **ADB 顯示 `unauthorized`。** 查看手機上的授權提示並點「允許」。如果還是未授權，到開發人員選項裏點「撤銷 USB 偵錯授權」。這會清除所有電腦的授權記錄。重新連接後，再點「允許」。
- **電腦識別不到手機。** 換一條支援資料傳輸的 USB 線，或直接插到電腦的另一個 USB 連接埠。如果還是找不到裝置，[檢查 USB 驅動程式和權限](open-wireless-debugging.md#computer-usb-problems)。
