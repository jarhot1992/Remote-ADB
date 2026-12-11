<a id="tutorial-open-wireless-debugging"></a>

# 用電腦開啟無線偵錯（Android 5.0 以上）

用 Open Wireless Debugging 和 USB 傳輸線，為支援 ADB 的 Android 5.0 以上手機開啟固定連接埠 5555，再透過 adb toolbox 連線。

[README](../../../README.md) · [說明中心](README.md) · [常見問題](FAQ.md) · [教學](tutorials.md) · [Languages](../README.md)

## 章節目錄

- [開始前](#preparation-title)
- [下載並解壓縮應用程式](#download)
- [在手機上開啟 USB 偵錯](#prepare-phone)
- [在電腦上開啟無線偵錯](#run-tool)
- [用 adb toolbox 連線手機](#connect-in-adb-toolbox)
  - [連線自己的手機](#connect-own-phone)
  - [連線另一部手機](#connect-another-phone)
- [確認連線成功](#connection-check)
- [常見問題](#common-problems)
  - [電腦打不開應用程式或辨識不到手機](#computer-usb-problems)
  - [無線偵錯開啟失敗](#enable-problems)
  - [開啟成功後連不上或斷線](#connection-problems)
  - [特殊裝置](#device-debugging-restrictions)

先用 USB 傳輸線把手機接到電腦，再用 Open Wireless Debugging 開啟 ADB 連接埠 `5555`。拔線後，就能在 adb toolbox 裡連線手機。手機需要執行 Android 5.0 或更新版本，並且支援 ADB、能開啟 USB 偵錯。

1. [選擇電腦版本](#download)，下載並解壓縮 Open Wireless Debugging。

   [從 GitHub 下載 v1.0.6](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [檢視 GitHub 專案](https://github.com/jarhot1992/adb-usb-to-wifi)

2. 用 USB 傳輸線連線手機，[開啟 USB 偵錯並授權電腦](#prepare-phone)。

3. 在「USB devices」裡看到「Ready」後，勾選手機，點「Enable wireless debugging」。等應用程式顯示開啟成功，再拔線。

4. 在 adb toolbox 裡選擇[連線自己的手機](#connect-own-phone)或[連線另一部手機](#connect-another-phone)，連接埠填 `5555`。


adb toolbox 需要 Android 7.0 或更新版本。要連線 Android 5 或 6 的手機，請在另一部手機上安裝 adb toolbox，按[遠端連線步驟](#connect-another-phone)連線。

<a id="preparation-title"></a>

## 開始前

- 準備一臺電腦和一條能傳輸檔案的 USB 傳輸線。
- 保持手機解鎖，留意 USB 偵錯授權提示。

<a id="download"></a>

## 下載並解壓縮應用程式

1. Windows 選 x64。Mac 按晶片選 Apple 晶片版或 Intel 版，Linux 按處理器選 x64 或 ARM64。下載後，把 ZIP 或 .tar.xz 壓縮檔裡的檔案都解壓縮到同一個資料夾。


[從 GitHub 下載 v1.0.6](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [檢視 GitHub 專案](https://github.com/jarhot1992/adb-usb-to-wifi)

官網下載 v1.0.6

- [下載 Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — 適用於 Windows 10 和 11 的 x64 電腦。Windows 11 ARM64 可嘗試使用 x64 相容模式。 · 17.0 MiB

  解壓縮後開啟 `Open Wireless Debugging.exe`

- [下載 macOS Apple 晶片](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — 適用於執行 macOS 12 以上版本的 Apple 晶片 Mac。 · 13.6 MiB

  解壓縮後開啟 `Open Wireless Debugging.app`

- [下載 macOS Intel](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — 適用於執行 macOS 12 以上版本的 Intel 晶片 Mac。 · 14.8 MiB

  解壓縮後開啟 `Open Wireless Debugging.app`

- [下載 Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — 需要 Linux 圖形桌面、GTK 3，以及存取 USB 裝置的權限。 · 10.5 MiB

  解壓縮後開啟 `open-wireless-debugging`

- [下載 Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — 需要 Linux 圖形桌面、GTK 3，以及存取 USB 裝置的權限。 · 9.2 MiB

  解壓縮後開啟 `open-wireless-debugging`

<a id="prepare-phone"></a>

## 在手機上開啟 USB 偵錯

1. 開啟「設定 → 關於手機」，找到「版本號碼」（Build number），有些手機叫「內部版本號碼」。三星 Galaxy 通常在「關於手機 → 軟體資訊 → 版本號碼」。找不到時，在設定裡搜尋「版本號碼」。

   ![「版本號碼」（Build number）在關於手機頁面底部。](../assets/tutorials/t2.webp)

   「版本號碼」（Build number）在關於手機頁面底部。

2. 連續點選「版本號碼」七次，按提示輸入鎖定螢幕 PIN 碼或密碼。看到「您已處於開發人員模式」或類似提示，就可以返回設定。

3. 返回「設定」，開啟「開發人員選項」（Developer options）。它通常在「系統」裡，也可以直接在設定裡搜尋。

   ![在「系統」裡開啟「開發人員選項」（Developer options）。](../assets/tutorials/t3.webp)

   在「系統」裡開啟「開發人員選項」（Developer options）。

4. 向下找到「偵錯」，開啟「USB 偵錯」（USB debugging）。彈出確認提示時，點「確定」。

   ![開發人員選項裡的「USB 偵錯」（USB debugging）開關已開啟。](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   開發人員選項裡的「USB 偵錯」（USB debugging）開關已開啟。

5. 解鎖手機，用支援資料傳輸的 USB 線連線電腦。在電腦上開啟剛解壓縮的 Open Wireless Debugging。

6. 手機彈出「允許 USB 偵錯嗎？」並顯示電腦的 RSA 金鑰指紋時，確認是剛連線的電腦，再點「允許」。

   以前允許過這臺電腦的話，手機可能不會再詢問。如果清單裡沒有手機或仍提示需要授權，檢視[電腦辨識不到手機的檢查步驟](#computer-usb-problems)。


- 還沒連上時，可以[檢查 USB 授權和連線狀態](usb-debugging.md#connection-check)。
- 找不到 USB 偵錯開關，或開關是灰色的，可以[依品牌尋找偵錯設定](device-debugging-restrictions.md#device-brands)。

<a id="run-tool"></a>

## 在電腦上開啟無線偵錯

1. 在解壓縮後的資料夾裡啟動應用程式。Windows 開啟 `Open Wireless Debugging.exe`，macOS 開啟 `Open Wireless Debugging.app`，Linux 執行 `open-wireless-debugging`。手機上的授權步驟見[開啟 USB 偵錯並授權電腦](#prepare-phone)。

   ![應用程式等待 USB 連線時會顯示「Plug in your Android device」。](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   應用程式等待 USB 連線時會顯示「Plug in your Android device」。

2. 在「USB devices」（USB 裝置）裡找到手機。等手機顯示「Ready」（已就緒），勾選這部手機，再點「Enable wireless debugging」（開啟無線偵錯）。接了多部手機時，只勾選要開啟無線偵錯的手機。

   手機一直沒顯示「Ready」時，檢視[電腦辨識不到手機的檢查步驟](#computer-usb-problems)。

   ![勾選手機後，點右下角的「Enable wireless debugging」。](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   勾選手機後，點右下角的「Enable wireless debugging」。

3. 顯示「Enabling…」時，先別拔傳輸線，等電腦顯示開啟成功。

   ![「Enabling…」表示正在開啟無線偵錯。](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   「Enabling…」表示正在開啟無線偵錯。

4. 手機旁出現綠色的「Wireless debugging is on」後，就可以拔掉傳輸線。有的版本會顯示「Wireless debugging enabled」。

   接下來，用 adb toolbox [連線自己的手機](#connect-own-phone)或[連線另一部手機](#connect-another-phone)。

   ![手機的 IP 位址和連接埠顯示在綠色提示下方。](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   手機的 IP 位址和連接埠顯示在綠色提示下方。


<a id="connect-in-adb-toolbox"></a>

## 用 adb toolbox 連線手機


<a id="connect-own-phone"></a>

### 連線自己的手機

1. 在剛開啟無線偵錯的這部手機上開啟 adb toolbox。在「裝置」頁點「新增裝置」，選「本機連線」。

2. 選「通用方式」，點「繼續」。如果彈出「新手指南」，點「好的」，再捲動到頁面頂端。關閉「配對碼」（Pairing code）開關。

3. IP 填 `127.0.0.1`，連線連接埠填 `5555`，然後點「連線」。連線自己的手機不用開 Wi-Fi。


<a id="connect-another-phone"></a>

### 連線另一部手機

1. 先讓兩部手機連上同一個 Wi-Fi。

2. 在電腦應用程式裡記下另一部手機的 IP。如果沒顯示，就到那部手機的 Wi-Fi 設定裡檢視 IP。

3. 在自己的手機上開啟 adb toolbox，在「裝置」頁點「新增裝置」，選「遠端連線」。

4. 選「通用方式」，點「繼續」。如果彈出「新手指南」，點「好的」，再捲動到頁面頂端。關閉「配對碼」（Pairing code）開關。

5. 在「IP 位址或網域名稱」（IP address or domain）填剛記下的 IP，在「連線連接埠」（Connection port）填 `5555`，再點「連線」（Connect）。圖中的 `192.0.2.10:5555` 是範例，請填寫要連線的那部手機的實際 IP。

   ![填寫另一部手機的 IP 位址，連線連接埠填 5555。](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   填寫另一部手機的 IP 位址，連線連接埠填 5555。


<a id="connection-check"></a>

## 確認連線成功

1. 回到 adb toolbox 的「裝置」頁，確認手機顯示「已連線」。

2. 點手機名稱右側的齒輪，再點「選擇此裝置」。看到「裝置已選擇」後，開啟終端機。

3. 開啟「終端機」，在「裝置列表」點帶有這臺裝置名稱的終端機卡片。如果這臺裝置的終端機已經開啟，切到它的分頁。輸入 `pwd` 並傳送。看到資料夾路徑（包括單獨的 `/`）就說明這臺裝置的終端機有回應。

   指令沒有結果時，按[已連線卻無法執行指令](FAQ.md#faq-command-not-working)檢查。


<a id="common-problems"></a>

## 常見問題


<a id="computer-usb-problems"></a>

### 電腦打不開應用程式或辨識不到手機

#### Mac 提示無法驗證開發者

1. 先嘗試開啟應用程式，再到「系統設定 → 隱私與安全性」點「仍要開啟」並確認。如果 Mac 由組織管理，可以聯絡管理員。

- [Apple 關於開啟應用程式的說明](https://support.apple.com/102445)

#### 清單裡沒有手機，或提示需要允許 USB 偵錯

1. 先解鎖手機，確認 USB 偵錯已經開啟。如果彈出「允許 USB 偵錯」，點「允許」。
2. 清單裡還是沒有手機時，重新插拔傳輸線。也可以換一條能傳輸檔案的線，或換個 USB 連接埠。


#### Windows 仍無法辨識手機，或 Linux 提示沒有 USB 權限

1. 在 Windows 上安裝[手機廠商提供的 USB 驅動程式](https://developer.android.com/studio/run/oem-usb)。ARM 版 Windows 需要支援 ARM64 的驅動程式。
2. Linux 提示沒有 USB 權限時，按 [Android 的 USB 偵錯設定步驟](https://developer.android.com/studio/run/device#setting-up)為目前使用的電腦帳戶設定 USB 存取權限。
3. 裝好驅動程式或設定好權限後，重新插拔傳輸線，再開啟應用程式。


#### 裝置清單一直重新整理，或手機突然從清單裡消失

1. 如果電腦還開著其他手機偵錯工具，先關掉它們，再重新開啟 Open Wireless Debugging。手機仍反覆斷開時，檢查電腦上的偵錯工具有沒有更新。


<a id="samsung-older-adb-detection"></a>

#### 舊版電腦端 ADB 辨識不到三星手機

1. 如果電腦上的偵錯工具內附 ADB，先更新工具再試。如果你單獨安裝過 Google 的 Platform-Tools，請更新到 36.0.2 或更新版本。

- [Google Platform-Tools 版本說明](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### 無線偵錯開啟失敗

#### 開啟按鈕點不了

1. 看到「Enabling…」就先等它完成。如果按鈕還點不了，確認已勾選一部顯示「Ready」的手機。


#### 點選開啟後失敗了

1. 先看裝置旁的錯誤訊息。提示未授權時，在手機上點「允許」。提示連線斷開時，重新插拔傳輸線。
2. 再點裝置旁的「Retry」（重試）。如果有多部手機失敗，點「Retry failed devices」（重試失敗裝置）一起重試。
3. Android 11 或更新版本的手機，設定裡有「無線偵錯」開關的話，也可以[直接在手機上配對](local-connection.md)。


<a id="connection-problems"></a>

### 開啟成功後連不上或斷線

#### 電腦顯示成功，但 adb toolbox 連不上

1. 連自己的手機時，按[本機連線步驟](#connect-own-phone)核對位址和連接埠，確認「配對碼」已關閉。
2. 連另一部手機時，按[遠端連線步驟](#connect-another-phone)核對那部手機的 IP 和連接埠。兩部手機要連同一個 Wi-Fi。訪客 Wi-Fi 有時會攔住裝置之間的連線。


<a id="after-restart"></a>

#### 手機重新啟動或換了 Wi-Fi

1. 手機重新啟動後，通常要用 USB 傳輸線接回電腦，用原來的應用程式[重新開啟無線偵錯](#run-tool)。
2. 如果只是換了 Wi-Fi，先讓兩部手機接入同一個網路，再用另一部手機的新 IP 和原連接埠重新連線。固定連接埠還開著時，無需用電腦再開啟一次。


<a id="device-debugging-restrictions"></a>

### 特殊裝置

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Chromebook 更新後找不到「開發 Android 應用程式」

1. 在「設定 → 關於 ChromeOS」檢查系統更新，再到 Linux 開發環境設定裡找「開發 Android 應用程式」。


<a id="managed-chromebook-adb"></a>

#### 學校或公司管理的 Chromebook 打不開 ADB

1. 如果這臺 Chromebook 由學校或公司管理，請聯絡管理員，詢問是否可以開啟 ADB 偵錯。

- [ChromeOS 的 ADB 偵錯限制](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### 另一臺電腦透過 USB 找不到 Chromebook

1. 先在支援清單裡查你的 Chromebook 型號，看看能否用 USB 偵錯，以及傳輸線該插在哪個連接埠。需要改用網路連線時，按 ChromeOS 的網路偵錯步驟操作。

- [Chromium 的 USB 偵錯機型與連接埠清單](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [ChromeOS 的網路偵錯步驟](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### 電腦能連上 Waydroid，手機卻連不上

1. 使用 Waydroid 的預設網路時，手機無法直接存取它顯示的 IP。在執行 Waydroid 的 Linux 電腦上，按 [Waydroid 官方步驟](https://docs.waydro.id/faq/using-adb-with-waydroid)連線。

- [Waydroid 官方 ADB 連線步驟](https://docs.waydro.id/faq/using-adb-with-waydroid)

- 如果找不到偵錯開關，或用配對碼連不上，可以按機型檢視[不同裝置的偵錯限制](device-debugging-restrictions.md)。
- 已經連線成功但執行指令提示權限不足時，檢視[遇到 Permission denied 怎麼辦](FAQ.md#faq-permission-denied)。
