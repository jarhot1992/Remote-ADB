<a id="tutorial-android-tv"></a>

# 連線 Android TV

在支援 ADB 網路偵錯的 Android TV 或電視盒上開啟偵錯，用手機輸入電視的配對碼或位址和連接埠。連線後可用手機遙控。

[README](../../../README.md) · [說明中心](README.md) · [常見問題](FAQ.md) · [教學](tutorials.md) · [Languages](../README.md)

## 章節目錄

- [開始前](#preparation-title)
- [在電視上開啟偵錯](#section-1)
- [電視提供配對碼時](#section-2)
- [電視只提供 IP 和連接埠時](#section-3)
- [確認連線成功](#connection-check)

這篇教學適用於支援 ADB 網路偵錯的 Android TV 和電視盒。電視提供配對碼時，用手機先配對。廠商支援直接連線時，在 adb toolbox 填電視的位址和連接埠。連好並選取電視後，可以開啟「電視遙控器」，試著移動電視上選取的項目。

<a id="preparation-title"></a>

## 開始前

- 讓手機和電視連上同一個 Wi-Fi，準備好遙控器。
- Android TV 的標準六位配對碼方式需要 Android 13 或更新版本。電視有「使用配對碼配對裝置」時，按[電視配對步驟](#section-2)連線。參見 [Android 無線偵錯說明](https://developer.android.com/tools/adb#wireless)。
- 電視已經開啟網路偵錯、只需 IP 和連接埠時，按[填寫位址和連接埠的步驟](#section-3)連線。
- 如果電視只有「USB 偵錯」開關，請先檢視廠商說明，確認這款電視是否支援透過網路連線。
- 連好後，可以[用終端機確認電視已連線](#connection-check)。
- 如果 TCL 電視重新啟動後顯示位址和連接埠不可用，請看[如何重新連線 TCL 電視](#tcl-google-tv-debug-port-unavailable)。
- Fire TV 顯示 5555 卻連不上？先[確認是 Fire OS 還是 Vega OS](#fire-tv-vega-os)。

設定介面可能因系統版本而異。填寫 IP 位址、連接埠和配對碼時，請以要連線的裝置上顯示的資訊為準。

<a id="section-1"></a>

## 在電視上開啟偵錯

1. 按遙控器開啟電視設定，進入「裝置偏好設定」（Device Preferences），再選擇「關於」（About）。

   ![從 About（關於）進入版本資訊頁面。](../assets/tutorials/t101.webp)

   從 About（關於）進入版本資訊頁面。

2. 選取「內部版本號碼」，連續按遙控器的確認鍵，直到提示開發人員選項已開啟。

   ![選取 Android TV OS build（內部版本號碼），連續按遙控器的確認鍵。](../assets/tutorials/t102.webp)

   選取 Android TV OS build（內部版本號碼），連續按遙控器的確認鍵。

3. 返回裝置偏好設定，開啟「開發人員選項」。

   ![開啟 Developer options（開發人員選項）。](../assets/tutorials/t103.webp)

   開啟 Developer options（開發人員選項）。

4. 開啟 USB 偵錯或電視提供的 ADB 偵錯。

   ![在開發人員選項中找到 USB 偵錯或 ADB 偵錯開關。](../assets/tutorials/t104.webp)

   在開發人員選項中找到 USB 偵錯或 ADB 偵錯開關。

5. 如果有「無線偵錯」，進入並開啟。

   ![選擇 Enabled 開啟無線偵錯。](../assets/tutorials/t105.webp)

   選擇 Enabled 開啟無線偵錯。


<a id="sony-bravia-developer-options"></a>

### Sony BRAVIA 按了 7 次版本號碼，還是找不到開發人員選項

適用於 Sony BRAVIA BZ40P、BZ35P 和 BZ30P 系列商用顯示器。

1. 按遙控器的「選項」鍵，開啟「設定 → 關於」，選取「Android TV 作業系統版本號碼」。
2. 連續按確認鍵 10 次，再到「設定 → 系統 → 開發人員選項」開啟無線偵錯。

- [Sony BRAVIA 商用顯示器手冊](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### SHIELD TV 開了 USB 偵錯，電腦仍找不到裝置

如果 SHIELD TV 有兩個 USB-A 連接埠，且沒有 Micro-USB 偵錯連接埠，可以按下面的步驟連線電腦。

1. 確認已開啟「開發人員選項 → USB 偵錯」，然後按廠商手冊使用離 HDMI 最遠的 USB 連接埠連線電腦。
2. 偵錯結束後，如果要在該連接埠重新接隨身碟、鍵盤等周邊裝置，先恢復預設 USB 模式。

- [NVIDIA SHIELD TV 的 MTP 和 ADB 連接埠說明](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TCL 電視顯示 IP 和連接埠，卻找不到配對碼入口

這兩款型號可能遇到這個問題：TCL 85Q9M Pro 和 75Q9L Pro，電視版本為 V8-0015T11-LF1V487。

1. 在電視的「設定 → 關於」核對型號和韌體版本。
2. 如果開啟 ADB 後只顯示 IP 位址和連接埠，找不到「使用配對碼配對裝置」，請告訴 TCL 客服你的電視型號和版本，詢問這臺電視應如何授權連線。


<a id="insignia-f30-developer-options-sign-in"></a>

### Insignia F30 按了 7 次，還是找不到開發人員選項

如果你的 Insignia F30 執行 Fire OS，而且還沒登入 Amazon 帳號，可以先登入再找「開發人員選項」。

1. 先在電視上登入 Amazon 帳號。
2. 開啟「設定 → 我的 Fire TV → 關於」，選取電視名稱，按遙控器確認鍵 7 次，再返回上一層檢視「開發人員選項」。

- [Home Assistant 的 Insignia F30 裝置準備說明](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Amazon Fire TV 開啟 ADB 偵錯說明](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV 有開發人員選項，ADB 卻連不上

適用於執行 Vega OS 的 Fire TV，例如 Fire TV Stick 4K Select（2025）。

1. 在「設定 → 我的 Fire TV → 關於」確認系統，或用型號查 Amazon 的裝置表。
2. 如果是 Vega OS，請按 Amazon 的 VDA 偵錯說明操作。即使看到連接埠 5555，也不能按這裡的 ADB 步驟連線。

- [Amazon Fire TV 型號與系統表](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Amazon Vega OS 偵錯說明](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### Fire TV 智慧電視有 USB 連接埠，電腦卻找不到 ADB 裝置

電視本身內建 Fire OS 時，Amazon 指定透過 Wi-Fi 連線 ADB。

1. 在電視的「開發人員選項」裡開啟「ADB 偵錯」。
2. 讓電視和執行 adb toolbox 的裝置連到同一個可信 Wi-Fi，再按[填寫位址和連接埠的步驟](#section-3)連線。

- [Amazon Fire TV 智慧電視偵錯說明](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Fire TV 開啟 USB 偵錯後，隨身碟或鍵盤用不了

Fire TV 執行 Fire OS，且開啟了獨立的「USB 偵錯」開關。

1. USB 偵錯結束後，在 Fire TV 的「開發人員選項」裡關閉「USB 偵錯」。
2. 重新接上隨身碟或鍵盤，確認可以使用。

- [Amazon Fire TV 的 USB 偵錯說明](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## 電視提供配對碼時

1. 在電視的無線偵錯主頁面記下 IP 和連線連接埠。

   ![把主頁面的 IP 填入 IP 位址欄位，連接埠填入「連線連接埠」。](../assets/tutorials/t106.webp)

   把主頁面的 IP 填入 IP 位址欄位，連接埠填入「連線連接埠」。

2. 在電視上開啟配對碼彈出視窗，記下配對連接埠和配對碼，保持彈出視窗開啟。

3. 在手機上開啟 adb toolbox，進入「裝置」頁，點選「新增裝置 → 遠端連線 → 通用方式 → 繼續」。

4. 開啟「配對碼」開關，關閉「啟用 TCP/IP 5555（推薦）」。

5. 在手機上填電視的 IP 和「連線連接埠」（來自電視的「無線偵錯」主頁），再填「配對連接埠」和六位「配對碼」（來自電視的配對視窗）。

   ![將彈出視窗中的連接埠填入「配對連接埠」，六位數字填入「配對碼」。](../assets/tutorials/t107.webp)

   將彈出視窗中的連接埠填入「配對連接埠」，六位數字填入「配對碼」。

6. 在手機上點「配對」，等待提示「裝置已配對。您現在可以連線了。」

7. 點「連線」。已配對卻連不上時，到電視的「無線偵錯」主頁重新檢視 IP 和連線連接埠。如果電視換了 Wi-Fi，手機也要連到同一個網路。


### Chromecast 接網路線時，無線偵錯配對卡住

如果執行 Android 14 的 Chromecast with Google TV 已接上網路線，配對一直沒有完成，可以試試改用 Wi-Fi。

1. 先斷開網路線，再讓 Chromecast 和手機連上同一個可信 Wi-Fi。
2. 在 Chromecast 上重新開啟「無線偵錯」，再取得新的配對碼。


<a id="section-3"></a>

## 電視只提供 IP 和連接埠時

1. 確認電視已經開啟網路偵錯。找不到開關時，先向廠商確認這個型號是否支援。

2. 在電視設定或廠商說明裡尋找 IP 位址和連接埠。常見連接埠是 5555，請以電視實際使用的連接埠為準。

3. 在手機的 adb toolbox 中，選擇「新增裝置 → 遠端連線 → 通用方式」，點選「繼續」。

4. 關閉「配對碼」開關。

5. 填寫電視的 IP 和連線連接埠。

   ![填寫電視的實際 IP 和連接埠。](../assets/tutorials/t20.webp)

   填寫電視的實際 IP 和連接埠。

6. 點選「連線」。

7. 電視出現偵錯授權提示時，用遙控器確認。


<a id="philips-tpm191e-network-adb"></a>

### Philips 電視沒有配對碼入口，第一次連線還提示未授權

這幾款 Philips 電視用網路線連網時，第一次連線可能會提示未授權。型號為 55OLED705/12、43PUS7304/12 和 55PUS7334/12，系統版本為 Android TV 12（STT2.230526.001，4215）。

1. 在電視的「開發人員選項」裡開啟「USB 偵錯」，再到網路設定檢視電視的 IP。
2. 讓手機連上電視所在的家庭網路，再用電視的 IP 位址和連接埠 5555 連線。電視彈出「允許 USB 偵錯」時，用遙控器確認，再連線一次。


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant 能控制 TCL 電視，adb toolbox 卻連不上

如果你的 TCL 55C61B（Google TV 12，韌體 V8-0008T01-LF1V548.002110）正由 Home Assistant 的「Android Debug Bridge」控制，可以先暫停它，再試一次。

1. 在 Home Assistant 暫停這臺電視的「Android Debug Bridge」整合。
2. 回到 adb toolbox，重新連線電視。

- [Home Assistant 的 ADB 連線問題排解](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### 開啟 USB 偵錯後，電視盒的 USB 網路卡斷開

如果 Xiaomi TV Box S 第 3 代（MiTV-AFMU0，Google TV 14）透過 USB 網路卡連網，一開啟「USB 偵錯」就斷網，可以先改用 Wi-Fi。

1. 需要繼續偵錯時，先讓電視盒連上可信 Wi-Fi，再用網路設定顯示的目前 IP 連線。
2. 偵錯完成後關閉「USB 偵錯」，確認 USB 網路卡恢復連線。


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### 小米或 REDMI 電視重新啟動後連不上

如果你用的是小米或 REDMI MiTV-ASTP0（mulan，Android 9），請檢查重新啟動後「ADB 偵錯」是否已經關閉。

1. 回到電視的開發人員選項，重新開啟 ADB 偵錯。
2. 在網路設定確認電視目前的 IP，再在 adb toolbox 重新連線。


<a id="insignia-f30-screen-off-disconnect"></a>

### Insignia F30 關閉螢幕後，ADB 連線斷開

適用於執行 Fire OS 的 Insignia F30 系列。以下設定需電視提供「螢幕關閉時使用語音指令」選項。

1. 用遙控器喚醒電視，再從 adb toolbox 連線。
2. 如果需要關閉螢幕後保持連線，開啟「設定 → 顯示和聲音 → 電源控制」，開啟「螢幕關閉時使用語音指令」。
3. 關閉螢幕後再試一次。開啟這項設定會增加待機耗電。

- [Home Assistant 的 Insignia F30 斷線說明](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Amazon Fire TV 低功耗模式說明](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### 重新啟動後還能配對，「IP 位址和連接埠」卻顯示不可用

這個問題可能出現在 TCL 65Q7D Pro（V8-T653T01-LF1V641）和 TCL 65T8C（V8-T653T01-LF1V643）上，涉及的系統版本是 Google TV（Android 14，UTT2.250416.001 AU02）。

1. 在電視上等 Wi-Fi 連好，再將「無線偵錯」關閉並重新開啟。
2. 如果 65T8C 仍顯示不可用，且電視沒有在更新，先正常關機，再斷電重開。
3. 等「IP 位址和連接埠」顯示數值後，在 adb toolbox 用新的位址和連線連接埠連線。


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### 投影機顯示偵錯已開啟，網路連線仍被拒絕

如果 Aurzen BOOM air（Google TV，Android 11，版本 RTMA.250416.043）之前透過指令關閉過 ADB，而設定裡仍顯示「USB 偵錯」已開啟，可以嘗試重新開啟這個開關。

1. 在投影機的「開發人員選項」將「USB 偵錯」關閉再開啟，然後重新啟動投影機。
2. 讓手機和投影機接入同一個可信 Wi-Fi，再按[填寫位址和連接埠的步驟](#section-3)連線。這個版本可以嘗試用連接埠 5555。

- [BOOM air 官方說明](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## 確認連線成功

1. 在 adb toolbox 的「裝置」頁，確認電視顯示「已連線」。
2. 點選電視右側的齒輪圖示，選擇「選擇此裝置」，等到提示「裝置已選擇」。
3. 開啟「終端機」，在「裝置列表」點帶有這臺裝置名稱的終端機卡片。如果這臺裝置的終端機已經開啟，切到它的分頁。輸入 `pwd` 並傳送。看到資料夾路徑（包括單獨的 `/`）就說明這臺裝置的終端機有回應。
4. 指令沒有結果時，按[已連線卻無法執行指令](FAQ.md#faq-command-not-working)檢查。
5. 開啟「電視遙控器」，按一次方向鍵，看看電視選單上選取的項目是否移動。
