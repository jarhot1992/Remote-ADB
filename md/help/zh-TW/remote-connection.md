<a id="tutorial-remote-connection"></a>

# 連線另一部手機或平板

用 adb toolbox 透過 Wi-Fi 連線另一部 Android 手機或平板。首次連線時，在另一臺裝置上檢視配對碼和連接埠。原來的配對仍有效時，可以直接重新連線。

[README](../../../README.md) · [說明中心](README.md) · [常見問題](FAQ.md) · [教學](tutorials.md) · [Languages](../README.md)

## 章節目錄

- [開始前](#preparation-title)
- [Android 11 以上：開啟無線偵錯](#section-1)
- [填寫配對資訊並連線](#section-2)
  - [已經配對，只需重新連線](#already-paired)
- [透過電腦開啟無線偵錯（Android 5.0 以上）](#section-3)
- [確認連線成功](#connection-check)

先在要連線的另一部 Android 手機或平板上開啟偵錯，再用自己手機上的 adb toolbox 透過 Wi-Fi 連線。看到另一臺裝置顯示「已連線」後，點它旁邊的齒輪，再點「選擇此裝置」。

另一臺裝置有「無線偵錯」開關時，可以[用配對碼連線](#section-1)。找不到開關，或希望用電腦設定時，檢視[用電腦開啟無線偵錯](open-wireless-debugging.md)。

<a id="preparation-title"></a>

## 開始前

- 讓兩臺裝置連上同一個 Wi-Fi。訪客 Wi-Fi 可能不允許裝置互相連線。
- 在另一部手機或平板的「設定 → 關於手機／關於平板」中檢視系統版本，並確認是否提供「無線偵錯」。

設定介面可能因系統版本而異。填寫 IP 位址、連接埠和配對碼時，請以要連線的裝置上顯示的資訊為準。

<a id="section-1"></a>

## Android 11 以上：開啟無線偵錯

1. 在另一部手機或平板上開啟設定，進入「關於手機」或「關於平板」。

   ![在要連線的手機上開啟「關於手機」。](../assets/tutorials/t1.webp)

   在要連線的手機上開啟「關於手機」。

2. 連續點選「版本號碼」或「內部版本號碼」，直到開發人員選項開啟。

   ![連續點選版本號碼。](../assets/tutorials/t2.webp)

   連續點選版本號碼。

3. 返回設定，開啟「開發人員選項」。找不到時，可以在設定裡搜尋這個名稱。

   ![進入 Developer options（開發人員選項）。](../assets/tutorials/t3.webp)

   進入 Developer options（開發人員選項）。

4. 進入「無線偵錯」。如果手機要求同時開啟 USB 偵錯，再開啟 USB 偵錯開關。

   ![USB 偵錯和無線偵錯都在開發人員選項中。](../assets/tutorials/t4.webp)

   USB 偵錯和無線偵錯都在開發人員選項中。

5. 開啟無線偵錯，記下主頁面上的 IP 位址和連線連接埠。

   ![IP address & Port 顯示 IP 位址和連線連接埠，用它們填寫連線資訊。](../assets/tutorials/t5.webp)

   IP address & Port 顯示 IP 位址和連線連接埠，用它們填寫連線資訊。


<a id="section-2"></a>

## 填寫配對資訊並連線


### 第一次配對，或原來的配對已失效

1. 在另一部手機或平板上點選「使用配對碼配對裝置」，記下配對連接埠和配對碼，保持彈出視窗開啟。

2. 在自己的手機上開啟 adb toolbox，進入「裝置」頁，點選「新增裝置」。

3. 選擇「遠端連線」和「通用方式」，點選「繼續」。

4. 開啟「配對碼」開關，關閉「啟用 TCP/IP 5555（推薦）」。這次使用剛才記下的連線連接埠。

5. 在自己的手機上填 IP 位址、連線連接埠、配對連接埠和六位配對碼。前兩項看另一臺裝置的「無線偵錯」主頁，後兩項看配對視窗。填完前讓視窗保持開啟。

   ![連線連接埠來自無線偵錯主頁面，配對連接埠來自配對碼彈出視窗。](../assets/tutorials/t9.webp)

   連線連接埠來自無線偵錯主頁面，配對連接埠來自配對碼彈出視窗。

6. 在自己的手機上點「配對」。看到「裝置已配對。您現在可以連線了。」後，在同一頁面點「連線」。

   如果配對失敗，先[重新開啟配對視窗取得新配對碼](device-debugging-restrictions.md#pairing-code-fails)。

7. 回到「裝置」頁，確認另一臺裝置顯示「已連線」。如果只顯示已配對，按[已配對卻連不上](device-debugging-restrictions.md#adb-paired-no-connection)檢查。


<a id="already-paired"></a>

### 已經配對，只需重新連線

1. 在另一部手機或平板的「無線偵錯」主頁面，檢視目前的 IP 和連線連接埠。

2. 在 adb toolbox 中選擇「新增裝置 → 遠端連線 → 通用方式 → 繼續」。

3. 保持「配對碼」開關開啟，關閉「啟用 TCP/IP 5555（推薦）」。填寫 IP 和連線連接埠，不用再次填寫配對碼。

4. 點選「連線」。如果提示未授權，先檢視[ADB 未授權的處理步驟](FAQ.md#faq-unauthorized-device)，再重新配對。


- 兩臺裝置換過 Wi-Fi 或要連線的裝置重新啟動後，用[現在顯示的位址和連接埠](device-debugging-restrictions.md#adb-reconnect-after-network)重新連線。
- 如果提示未授權，按[裝置未授權的處理方法](FAQ.md#faq-unauthorized-device)檢查。

<a id="section-3"></a>

## 透過電腦開啟無線偵錯（Android 5.0 以上）

1. 用電腦開啟的方法也適用於 Android 11 以上、支援 ADB 的手機。準備 USB 傳輸線，按[開啟無線偵錯](open-wireless-debugging.md)下載電腦應用程式、授權並開啟，再回到 adb toolbox 連線。無需另行安裝 ADB，也不用輸入指令。


[教學](open-wireless-debugging.md)


<a id="connection-check"></a>

## 確認連線成功

1. 在 adb toolbox 的「裝置」頁，找到剛連線的手機或平板。
2. 點裝置名稱右側的齒輪，再點「選擇此裝置」。等到提示「裝置已選擇」，再開啟工具。
3. 開啟「終端機」，在「裝置列表」點帶有這臺裝置名稱的終端機卡片。如果這臺裝置的終端機已經開啟，切到它的分頁。輸入 `pwd` 並傳送。看到資料夾路徑（包括單獨的 `/`）就說明這臺裝置的終端機有回應。
4. 指令沒有結果時，按[已連線卻無法執行指令](FAQ.md#faq-command-not-working)檢查。
5. 想看另一臺裝置上的影片，可以在[裝置檔案中找到影片，再用瀏覽器線上播放](FAQ.md#faq-photos-and-videos)，無需先下載。

### 連線失敗時

#### 重新開啟無線偵錯後連不上

1. 重新檢視無線偵錯主頁面上的連線連接埠，連接埠可能已經改變。
2. 把現在的連線連接埠填入 adb toolbox，再點選「連線」。配對授權還有效時，不用重新配對。

#### 手機重新啟動後，電腦開啟的無線連線失效

1. 用 USB 傳輸線把手機重新連線到電腦。
2. 在電腦上重新開啟[Open Wireless Debugging](open-wireless-debugging.md#run-tool)。在手機上允許偵錯，再在電腦上選取這部手機，點選「Enable wireless debugging」。
