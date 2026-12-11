<a id="faq"></a>

# 常見問題

[README](../../../README.md) · [幫助中心](README.md) · [教學](tutorials.md) · [Languages](../README.md)

## 常見問題分類

- [連接與配對](#faq-group-connection-and-pairing)
- [連接故障](#faq-group-connection-troubleshooting)
- [應用程式和工具問題](#faq-group-app-and-tool-troubleshooting)
- [命令和權限問題](#faq-group-commands-and-permissions)
- [資料恢復](#faq-group-data-recovery)
- [功能使用與學習](#faq-group-features-and-learning)
- [私隱與安全](#faq-group-privacy-and-security)

[不同裝置的偵錯限制](device-debugging-restrictions.md)

按 Android 機型或提示查找偵錯故障的處理步驟，包括找不到 USB 或無線偵錯、配對後無法連線、連線中斷和權限不足。

<a id="faq-group-connection-and-pairing"></a>

## 連接與配對

<a id="faq-connection-methods"></a>

### 要連接哪部裝置？

在 adb toolbox 裏打開「裝置 → 新增裝置」。要連接運行 adb toolbox 的這部手機，選「本機連線」。要連接另一部裝置，選「遠端連線」。如果選擇用電腦開啟無線偵錯，準備電腦和一條能傳輸檔案的 USB 數據線。

#### 連接自己的手機 · 本機連線

打開 adb toolbox，在「新增裝置」裏選「本機連線」。

[連接自己的手機](local-connection.md#section-1)

##### Shizuku · 推薦

適合支援無線偵錯的 Android 11 及以上手機。打開配對視窗後，拉下通知列輸入配對碼，無需電腦。

[看本機無線配對影片](https://youtube.com/shorts/5k7PbHxuu_8)

##### 通用方式

填寫這部手機的地址和連接埠。手動配對時，請用分割畫面讓配對碼視窗保持打開。

[看本機通用連接影片](https://youtube.com/shorts/ePioznkFEVg)

##### 終端機方式

在工具箱的終端機中輸入 ADB 命令連接本機。

[看本機連線影片（終端機方式）](https://youtube.com/shorts/PPmwlESYqkw)

#### 連接另一部裝置 · 遠端連線

連接另一部手機、平板或 Android TV 時，先讓兩部裝置連上同一個 Wi-Fi。連接支援網絡偵錯的車載系統時，按車載系統教學連接手機熱點。

[連接另一部手機或平板](remote-connection.md#section-1)

[連接 Android TV 或電視盒](android-tv.md#section-1)

[連接 Android 車載系統](automotive.md#section-1)

##### 通用方式 · 推薦

先填另一部裝置的地址和連接埠。需要配對時，再填配對連接埠和配對碼。

[看遠端通用連接影片](https://youtube.com/shorts/zF-EuqXL35c)

##### 終端機方式

在工具箱的終端機中輸入 ADB 命令連接另一部裝置。

[看遠端連線影片（終端機方式）](https://youtube.com/shorts/07cEMJ6YHII)

#### 用電腦開啟無線偵錯

手機支援 ADB、能開啟 USB 偵錯，Android 5.0 及以上就可以用電腦開啟無線偵錯，Android 11 及更新版本也一樣。先開啟「USB 偵錯」，再用能傳輸檔案的 USB 數據線接上電腦。手機彈出授權提示時，點「允許」。等電腦顯示開啟成功，再拔線，用 adb toolbox 的「通用方式」連接。要連接的手機如果是 Android 5 或 6，請在另一部 Android 7.0 或更新的手機上使用 adb toolbox。

[查看用電腦開啟無線偵錯的步驟](open-wireless-debugging.md#download)

**配對用與連線用的連接埠**：配對用的連接埠和配對碼在「使用配對碼配對裝置」的彈出視窗裏。使用系統無線偵錯連接時，IP 和連線用的連接埠在「無線偵錯」主頁面，配對和連線時要分別填寫，不要把配對用的連接埠填到連線用的連接埠欄位。

**找不到無線偵錯**：先在「開發人員選項」裏找這個開關。手機沒有這個開關時，可以用電腦開啟。連接電視時，按 Android TV 教學確認電視是否支援網絡偵錯。

**配對成功但無法連線**：使用系統無線偵錯時，確認開關仍開啟，並重新查看主頁面的連接埠。連接其他裝置時，讓兩部裝置連上同一個 Wi-Fi；訪客網絡不允許互相連接時，換普通 Wi-Fi 再試一次。

<a id="faq-connection-setup"></a>

### 連接裝置前要做哪些準備？

先在要連接的裝置上找「無線偵錯」開關。連接另一部手機、平板或電視時，讓兩部裝置連上同一個 Wi-Fi。車載系統用手機熱點連接時，請按車載系統教學操作。

**不用電腦配對**：手機須運行 Android 11 或更新版本，並提供「無線偵錯」。先連接 Wi-Fi，再開啟無線偵錯。

連接自己的手機，查看[開啟無線偵錯的步驟](local-connection.md#section-1)。

連接另一部手機或平板，查看[另一部手機的偵錯設定](remote-connection.md#section-1)。

**通過電腦開啟**：準備電腦和支援傳輸檔案的 USB 數據線。Android 5.0 及以上、支援 ADB 的手機可以嘗試這個方法。

先按[在手機上開啟 USB 偵錯的步驟](open-wireless-debugging.md#prepare-phone)連接並授權，再用電腦應用程式開啟。成功後，按[在 adb toolbox 裏連接的步驟](open-wireless-debugging.md#connect-in-adb-toolbox)填寫地址和連接埠。

**電視或車載系統**：先確認裝置提供 ADB 偵錯，再按裝置類型操作。只有 USB 偵錯開關，不代表已經可以無線連接。

[連接 Android TV](android-tv.md#section-1)

[連接 Android 車載裝置](automotive.md)

<a id="faq-local-connection"></a>

### 如何連接自己的手機？

支援 ADB 的 Android 5.0 及以上手機可以用電腦開啟固定連接埠 5555，連接時不用輸入配對碼。Android 11 及更新版本也能用這個方法。手機設定裏有「無線偵錯」開關的話，還可以直接在手機上配對。

#### 不用電腦：手機支援無線偵錯時

1. 打開 adb toolbox 的「裝置」頁，點選「新增裝置」。
2. 選擇「本機連線 → Shizuku」，點選「繼續」。

開啟偵錯、授權和輸入配對碼的完整操作見[連接自己的手機](local-connection.md)。

**用電腦開啟**：先按[電腦開啟步驟](open-wireless-debugging.md#download)操作。成功後，Android 7.0 或更新的手機可以按[本機連接步驟](open-wireless-debugging.md#connect-own-phone)連接。Android 5 或 6 的手機需要從另一部手機[遠端連線](open-wireless-debugging.md#connect-another-phone)。

已經配對但無法連線時，在「裝置」頁查看手機名稱下方的「配對模式」或「TCP/IP 無線模式」，再按[本機重新連接的方法](local-connection.md#connection-check)處理。

<a id="faq-local-connection-without-computer"></a>

### 沒有電腦，如何連接自己的手機？

Android 11 及以上、支援「無線偵錯」的手機可以不用電腦連接。

1. 先讓手機連上 Wi-Fi。
2. 按[連接自己的手機](local-connection.md)完成配對。

如果手機是 Android 10 或更早的版本，或者設定裏沒有「無線偵錯」開關，首次開啟通常需要電腦。按[用電腦開啟無線偵錯的步驟](open-wireless-debugging.md#prepare-phone)操作。看到開啟成功的提示後，就可以拔掉數據線，用手機連接。

如果固定連接埠 5555 還開着，可以[在 adb toolbox 裏填地址和連接埠](open-wireless-debugging.md#connect-own-phone)直接連接。手機重新啟動後，通常要重新開啟固定連接埠。

<a id="faq-wireless-pairing-code"></a>

### 無線配對碼在哪裏？如何輸入？

在要連接的裝置上打開「開發人員選項 → 無線偵錯 → 使用配對碼配對裝置」，就能看到六位配對碼。用「Shizuku」連本機時，拉下通知列，展開「無線配對」通知，再點「輸入配對碼」。連另一部手機或平板時，讓配對視窗保持打開，在自己手機的 adb toolbox 裏填寫。

電腦顯示無線偵錯已開啟後，在 adb toolbox 裏關閉「配對碼」。地址和連接埠按[連接步驟](open-wireless-debugging.md#connect-in-adb-toolbox)填寫。

[在通知列輸入配對碼](local-connection.md#section-2)

連接另一部手機或平板：[手動填寫配對資訊](remote-connection.md#section-2)。

手動連接自己的手機時，需要以分割畫面同時顯示手機設定和 adb toolbox。不支援分割畫面時，請使用通知配對。

連另一部手機時，讓那部手機一直顯示配對碼。在自己的手機上填寫配對資訊，無需分割畫面。

#### 以分割畫面連接自己的手機

1. 在 adb toolbox 中選擇「本機連線 → 通用方式」，點選「繼續」。
2. 開啟「配對碼」開關，關閉「啟用 TCP/IP 5555（推薦）」。這次使用無線偵錯頁面顯示的連接埠。
3. 以分割畫面同時顯示手機設定和 adb toolbox，讓兩個應用程式都留在螢幕上。
4. 在手機的無線偵錯主頁面記下 IP 和連接埠。
5. 打開配對碼彈出視窗，記下配對連接埠和配對碼，並保持彈出視窗打開。
6. 在分割畫面中的 adb toolbox 填寫 IP、連接埠、配對連接埠和配對碼，保持設定裏的配對碼彈出視窗打開。
7. 點「配對」。看到「裝置已配對。您現在可以連接了」後，再點「連接」。

重新打開配對碼彈出視窗後，配對碼和連接埠可能會變，請填寫手機現在顯示的值。

<a id="faq-wireless-pairing-port"></a>

### 無線配對時該填哪個連接埠？

在「無線偵錯」主頁面查看連線用的連接埠，在「使用配對碼配對裝置」彈出視窗查看配對用的連接埠。連接埠是各自地址裏冒號右邊的數字。

關掉再打開「無線偵錯」後，連接埠可能會變。重新連接時，填主頁面上現在顯示的連接埠。

**已經成功開啟固定連接埠 5555 時**：連接埠填 `5555`，關閉「配對碼」，不用填寫配對連接埠和配對碼。可參照[地址填寫示例](open-wireless-debugging.md#connect-in-adb-toolbox)。

連接另一部手機或平板時，可查看[配對資訊填寫示例](remote-connection.md#section-2)。

<a id="faq-group-connection-troubleshooting"></a>

## 連接故障

<a id="faq-connection-troubleshooting"></a>

### 無線偵錯配對成功但無法連線，或電腦識別不到手機怎樣處理？

如果配對成功卻無法連線，在要連接的裝置上打開「無線偵錯」主頁面，查看目前的 IP 地址和連接埠。把這兩項填進 adb toolbox，再點「連接」。原來的配對仍有效時，不用重新配對。

**電腦識別不到手機時**：先解鎖手機，打開「USB 偵錯」，彈出授權提示時點「允許」。再用能傳輸檔案的 USB 數據線重新接上電腦。列表裏還是找不到手機時，按[數據線、驅動程式和權限的檢查步驟](open-wireless-debugging.md#computer-usb-problems)檢查。

#### 一直無法連線

1. 用系統無線偵錯連接時，先看「無線偵錯」開關是否還開着。如果原來用的是固定連接埠 5555，手機重新啟動後通常要重新開啟。
2. 連接另一部手機、平板或電視時，讓雙方連上同一個 Wi-Fi。訪客 Wi-Fi 不允許裝置互相連接時，換一個網絡。
3. 用系統無線偵錯時，在要連接的裝置上打開「無線偵錯」主頁面，核對 IP 地址和連接埠。用固定連接埠 5555 時，按[固定連接埠的連接步驟](open-wireless-debugging.md#connect-in-adb-toolbox)核對地址和連接埠。

**改用電腦開啟時**：支援 ADB 的 Android 5.0 及以上手機，包括 Android 11 及更新版本，都可以按[用電腦開啟無線偵錯](open-wireless-debugging.md#prepare-phone)操作。

**電腦已經顯示開啟成功時**：不用再配對，按[在 adb toolbox 裏連接的步驟](open-wireless-debugging.md#connect-in-adb-toolbox)檢查連接類型、IP 和連接埠。

**偵錯開關自己關閉，或僅充電時 USB 偵錯中斷**：按機型查看[USB 偵錯中斷時的裝置設定](device-debugging-restrictions.md#usb-debugging)。

需要重新配對時，按你要連接的裝置選擇以下的步驟。

自己的手機：[通知配對步驟](local-connection.md#section-2)。

另一部手機或平板：[手動配對步驟](remote-connection.md#section-2)。

已經配對的本機仍無法連線：[本機重新連接的方法](local-connection.md#connection-check)。

#### 已連線，但工具顯示錯誤

1. 在 adb toolbox 的「裝置」頁點選裝置右側的齒輪圖示，選擇「斷開連接」。
2. 重新連接裝置，再從右側齒輪選單中選擇「選擇裝置」。
3. 重新打開剛才顯示錯誤的工具。

如果仍然顯示錯誤，回到下載應用程式的地方檢查更新，再重新打開應用程式。如果當初是從 Google Play 安裝的，就到[adb toolbox 的 Google Play 頁面](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)看看有沒有更新。

解除安裝可能清除應用程式內的資料。如果要重裝，先儲存檔案和設定，再確認原來的下載渠道還能下載。

<a id="faq-unauthorized-device"></a>

### ADB 顯示未授權（`unauthorized`）怎樣處理？

看到 `unauthorized` 或 `$ADB_VENDOR_KEYS`，通常表示要連接的手機還沒授權偵錯。通過 USB 或固定連接埠連接時，解鎖那部手機並確認授權。用配對碼連接時，在那部手機上刪除舊配對，再重新配對。

1. 先解鎖要連接的手機。用 USB 連接時，在電腦上打開 Open Wireless Debugging。用固定連接埠連接時，在 adb toolbox 裏點「連接」。
2. 手機彈出偵錯授權提示時，點「允許」。用固定連接埠連接的裝置授權後，在 adb toolbox 的「裝置」頁查看是否顯示「已連線」。

無線配對後仍提示未授權時，打開要連接的手機上的「無線偵錯」，刪除 adb toolbox 的配對記錄，再重新配對。

自己的手機：[通知配對步驟](local-connection.md#section-2)。

另一部手機或平板：[手動配對步驟](remote-connection.md#section-2)。

仍提示未授權時，可以重設 adb toolbox 的 ADB 密鑰。此前授權給這個應用程式的其他裝置，之後也可能需要重新配對或允許連接。

#### 重設密鑰

1. 在 adb toolbox 設定中點選「重設ADB密鑰」。
2. 重新配對，或在手機上允許連接。

<a id="faq-pairing-client-error"></a>

### 提示無法啟動配對用戶端怎樣處理？

看到這個提示時，先在要連接的手機上打開「無線偵錯」，調出配對碼，然後讓配對碼視窗保持打開。

1. 連接另一部手機時，先讓兩部手機連上同一個 Wi-Fi。
2. 在要連接的手機上關閉再打開「無線偵錯」，點選「使用配對碼配對裝置」。
3. 保持彈出視窗打開，用現在顯示的配對連接埠和配對碼重試。

#### 連接自己的手機，沒有配對通知時

1. 在系統設定中允許 adb toolbox 發送通知。
2. 回到引導頁點選「連接」。

也可以選擇「通用方式」，[自己填寫配對資訊](#faq-wireless-pairing-code)。

如果還是配對失敗，回到下載應用程式的地方檢查更新，然後重新打開應用程式再試一次。如果是從 Google Play 安裝的，請在[adb toolbox 的 Google Play 頁面](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)檢查更新。[Android 無線配對指南](https://developer.android.com/tools/adb#wireless)

自己的手機：[本機通知配對](local-connection.md#section-2)。

另一部手機或平板：[另一部手機或平板的手動配對](remote-connection.md#section-2)。

配對碼輸入後馬上失敗，或一直顯示正在搜尋配對服務時，查看[無線配對失敗時的檢查步驟](device-debugging-restrictions.md#wireless-pairing)。

有電腦可用時，Android 5.0 及以上手機也可以[用電腦開啟無線偵錯](open-wireless-debugging.md#prepare-phone)。透過 USB 開啟成功後，再回到 adb toolbox 連接，不用反覆嘗試無線配對。

<a id="faq-adb-server"></a>

### ADB 服務無法啟動或沒有回應時，怎樣處理？

1. 打開 adb toolbox 的「裝置」頁，在「ADB 服務」卡片上點選「重新啟動」。
2. 等服務顯示「已啟動」，再連接裝置。
3. 點選裝置右側的齒輪圖示，選擇「選擇裝置」。
4. 只有錯誤訊息明確提示連接埠被佔用時，再到設定中修改「ADB服務端口」。

「ADB服務端口」是工具箱自身使用的連接埠。

連接手機或電視時，請填那部裝置顯示的連接埠。

<a id="faq-unstable-connection"></a>

### ADB 連接不穩定怎樣處理？

#### 使用普通無線偵錯時

1. 先看手機有沒有斷開 Wi-Fi，再檢查「無線偵錯」開關是否開着。
2. 切換 Wi-Fi 或重新打開無線偵錯後，重新查看主頁面上的 IP 和連接埠，再填寫到 adb toolbox。

**已經開啟固定連接埠 5555 時**：連接自己的手機仍用 `127.0.0.1:5555`；連接另一部手機時，換網後重新查看那部手機的 IP，連接埠仍填 `5555`。

#### 只在鎖定螢幕或切換至背景後斷開

1. 在 adb toolbox 設定中點選「忽略電池優化」，允許應用程式在背景運行。
2. 如果系統還有單獨的背景管理設定，允許 adb toolbox 在背景運行，再重新連接。

連接自己的手機時，成功開啟 TCP/IP 5555 後可以關閉 Wi-Fi。[在本機連接時啟用固定連接埠](local-connection.md#tcpip-on-pairing)。

手機重新啟動後通常需要重新開啟固定連接埠。用電腦開啟的，按[重新啟動後重新開啟的方法](open-wireless-debugging.md#after-restart)操作；用通知配對開啟的，按[重新啟動後如何恢復連接](local-connection.md#tcpip-reconnect)操作。

<a id="faq-slow-connection"></a>

### 一直無法連線，或命令遲遲沒有結果時，怎樣處理？

#### 一直顯示「連線中」

1. 用配對碼連過的裝置，先檢查「無線偵錯」是否開着，並核對主頁的 IP 地址和連接埠。如果用的是固定連接埠，先確認它還開着。手機重新啟動後通常要重新開啟固定連接埠。
2. 連接另一部手機時，確認兩部手機連上同一個 Wi-Fi，再重新連接。

#### 已連線，但命令沒有結果

1. 打開「終端機」，找到沒有運行其他命令的視窗。
2. 輸入 `pwd`，查看目前資料夾的位置。

**能顯示資料夾的位置**：說明連接正常，原來的命令可能還在處理檔案或資料。

**沒有顯示結果**：按[已連線但無法執行命令](#faq-command-not-working)的步驟重新連接，再試一次。

掃描大量檔案或顯示很多內容的命令可能需要等一會兒。即時日誌等命令會一直運行，需要手動停止。

<a id="faq-multiple-devices"></a>

### 檢測到多個裝置或模擬器時，如何選擇？

打開「裝置」頁，在要操作的手機、電視或模擬器旁點「選擇裝置」。看到「裝置已選擇」後，再返回工具或終端機繼續操作。

1. 打開 adb toolbox 的「裝置」頁。列表中沒有要連接的裝置時，點選「重新整理裝置清單」。
2. 找到要操作的裝置，點選右側的齒輪圖示，選擇「選擇裝置」。
3. 看到「裝置已選擇」後，再回到終端機輸入命令。

如果你直接輸入 ADB 命令，例如在電腦終端機裏，用裝置序列號指定要操作哪一部。

[裝置選擇命令示例](#r7-adb-设备选择命令) · [Android ADB 文件](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### ADB 裝置選擇命令

只想開啟 TCP/IP 5555 時，可以使用[Open Wireless Debugging](open-wireless-debugging.md)，打開應用程式，選擇手機後點選「Enable wireless debugging」，不必另行安裝 ADB。以下是手動選擇裝置的示例。

以下命令在電腦上執行。還沒有 ADB 時，先從[Platform-Tools 官方下載頁](https://developer.android.com/tools/releases/platform-tools)按電腦系統選擇下載套件，下載後解壓。

進入解壓後的 `platform-tools` 資料夾，在這個資料夾中打開終端機。

Windows PowerShell 把命令開頭的 `adb` 換成 `.\adb`；macOS/Linux 換成 `./adb`，後面的參數保持不變。

1. 輸入以下的命令，查看裝置清單。

   ```sh
   adb devices
   ```

   以下的列表裏有一部手機、一部電視和一個模擬器。操作時請用你電腦上顯示的編號。

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. 找到要操作的裝置，複製第一欄的編號。第二欄的 `device` 表示已連線。以上的示例中：

   `R58N123ABCD`：用 USB 線連接的手機。

   `192.168.1.50:5555`：通過 Wi-Fi 連接的電視。

   `emulator-5554`：電腦上的 Android 模擬器。

   請使用你的裝置清單裏顯示的編號和連接埠。

3. 以下以手機和電視分別舉例。把 `-s` 後的示例編號換成你剛複製的裝置編號，再執行命令。

   查看手機的 Android 版本

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   查看電視的 Android 版本

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. 查看命令返回的版本號。

   示例輸出（不需要輸入）：

   ```text
   14
   ```

   輸出 `14` 表示所選裝置運行 Android 14。你的裝置可能顯示其他版本號。

`-s` 只指定這一次命令要操作的裝置，後續命令仍需帶上 `-s 设备编号`。

列表顯示 `unauthorized` 時，表示尚未授權，先查看[裝置未授權的處理方法](#faq-unauthorized-device)。

列表顯示 `offline` 時，表示連接不正常，先按[連接故障排除](#faq-connection-troubleshooting)重新連接。

<a id="faq-group-app-and-tool-troubleshooting"></a>

## 應用程式和工具問題

<a id="faq-app-not-working"></a>

### adb toolbox 打不開或無法使用，怎樣處理？

#### 應用程式打不開或閃退

1. 回到下載應用程式的地方檢查更新。如果是從 Google Play 安裝的，請打開[adb toolbox 的 Google Play 頁面](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)。
2. 重新打開應用程式。

更新後還是打不開，可以嘗試重裝。解除安裝可能清除應用程式內的資料，請先儲存需要的檔案和設定，並確認還能從原來的地方下載應用程式。

#### 能打開應用程式，但工具用不了

1. 打開「裝置」頁，確認要操作的裝置顯示「已連線」。
2. 裝置沒有連接時，先按[連接前的準備](#faq-connection-setup)檢查偵錯設定、IP 和連接埠。
3. 點選裝置右側的齒輪圖示，選擇「選擇裝置」。
4. 如果只有一個工具顯示錯誤，按[個別工具顯示錯誤的檢查步驟](#faq-tool-errors)處理。

<a id="faq-toolbox-initialization"></a>

### 裝置顯示「已連線」，但工具箱打不開怎樣處理？

在「裝置」頁打開已連線的手機或電視旁邊的齒輪選單，點「選擇裝置」。看到「裝置已選擇」後再打開工具。仍然無法打開時，重新連接後再試一次。

1. 在 adb toolbox 的「裝置」頁點選裝置右側的齒輪圖示，選擇「斷開連接」。
2. 重新連接裝置，從右側齒輪選單中選擇「選擇裝置」。
3. 重新打開工具。

如果終端機能正常執行命令，只有某個工具打不開，按[個別工具顯示錯誤的處理方法](#faq-tool-errors)檢查。

有些工具需要讀取裝置資訊或存取系統功能，能連接裝置不代表所有操作都有權限。

提示 ADB 權限受限時，查看[裝置的偵錯權限說明](device-debugging-restrictions.md#adb-permissions)，找到錯誤訊息對應的處理步驟。系統仍會限制部分操作。

<a id="faq-tool-errors"></a>

### 使用工具時顯示錯誤，怎樣處理？

1. 在 adb toolbox 的「裝置」頁找到要操作的裝置，確認顯示「已連線」。
2. 點選右側的齒輪圖示，選擇「選擇裝置」。
3. 重新打開發生錯誤的工具，再操作一次，記下或截下完整錯誤訊息。
4. 如果仍然顯示錯誤，請記下手機型號、Android 版本和應用程式版本，並說明出現錯誤前點了哪些按鈕。回報問題時，請附上完整錯誤訊息。
5. 發送螢幕截圖前，先遮住配對碼等私人資訊。
6. 通過應用程式內的「建議與回饋」提交問題，或發郵件到 `support@nextaix.com`。

<a id="faq-app-info-redirect"></a>

### 應用程式一直跳到 Android 的「應用程式資訊」頁面怎樣處理？

回到下載應用程式的地方檢查更新，再重新打開應用程式。如果是從 Google Play 安裝的，請在[adb toolbox 的 Google Play 頁面](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)檢查更新。

#### 打開檔案或儲存螢幕截圖時跳轉

1. 在手機的「設定 → 應用程式」中找到 adb toolbox，查看檔案存取權限。
2. Android 11 及以上可在設定中搜尋「所有檔案存取權限」，找到 adb toolbox 並允許；舊版 Android 則需允許儲存權限。
3. 回到 adb toolbox，重新打開檔案或儲存螢幕截圖。

如果每次啟動都跳到「應用程式資訊」，卻沒有說明需要允許什麼權限，請透過應用程式內的回饋功能，說明出現問題前做了哪些操作。

<a id="faq-libfs-error"></a>

### `lib/arm/libfs.so` 無法存取或找不到怎樣處理？

先看 `lib/arm/libfs.so` 後面的完整提示。應用程式組件載入失敗和命令裏的檔案找不到，處理方法不同。

1. 回到下載應用程式的地方檢查更新。如果是從 Google Play 安裝的，請打開[adb toolbox 的 Google Play 頁面](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)。更新後重新打開應用程式，再試一次。
2. 如果是自己輸入的命令，檢查裏面是否寫了舊版應用程式的檔案路徑，以及檔案現在是否還在那個位置。
3. 如果仍然出現同樣的錯誤，請透過應用程式的回饋功能，提供完整錯誤訊息、應用程式版本和發生錯誤前的操作。

<a id="faq-storage-permission"></a>

### 為什麼需要存取手機裏的檔案？

查看手機裏的檔案、把另一部裝置的檔案儲存到手機，或儲存螢幕截圖時，都需要允許 adb toolbox 存取手機的儲存空間。

在 Android 11 及以上版本中，系統會要求「所有檔案存取權限」。舊版 Android 會要求儲存權限。

這項權限只適用於本機儲存。連接另一部手機時，能讀到哪些檔案取決於那部手機的系統權限。其他應用程式的私有資料夾仍受保護。[Android 共享儲存權限](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### 為什麼我的手機上有這個應用程式？

1. 打開手機的「設定 → 應用程式」，找到 adb toolbox，進入「應用程式資訊」。
2. 查看安裝來源或「應用程式詳情」。如果有商店入口，打開並核對應用程式名稱與開發者。

應用程式也可能隨手機遷移或備份恢復而安裝。僅憑應用程式名稱無法確定是誰安裝的。確認不再需要時，可以在系統設定中解除安裝。

<a id="faq-group-commands-and-permissions"></a>

## 命令和權限問題

<a id="faq-command-not-working"></a>

### ADB 已連線，但無法執行命令怎樣處理？

#### 先檢查連接

1. 打開 adb toolbox 的「裝置」頁，確認要操作的裝置顯示「已連線」。
2. 點選裝置右側的齒輪圖示，選擇「選擇裝置」。
3. 打開「終端機」，在「裝置列表」點選顯示裝置名稱的終端機卡片。如果已打開這部裝置的終端機，直接使用原來的分頁。找不到列表時，點房子圖示返回列表。輸入 `pwd` 並傳送。

**能顯示資料夾的位置**：說明連接正常，再檢查原命令的拼寫、檔案路徑和權限。

#### 沒有顯示結果時

1. 回到「裝置」頁，點選裝置右側的齒輪圖示，選擇「斷開連接」。
2. 再次打開齒輪選單，點「選擇裝置」，等到提示「裝置已選擇」。
3. 回到這部裝置的終端機，再輸入一次 `pwd`。

如果命令提示 ADB 權限受限，請查看[裝置的偵錯權限說明](device-debugging-restrictions.md#adb-permissions)。如果提示檔案不存在，先確認檔案是否在目前連接的裝置上，再核對路徑。

<a id="faq-command-errors"></a>

### 命令執行失敗，或結果不對怎樣處理？

1. 先在「裝置」頁確認選取的是哪一部裝置。自己的手機和另一部裝置，檔案位置、系統版本和權限可能不同。
2. 提示「找不到檔案」時，確認檔案在這次連接的裝置上，再檢查檔案名和完整路徑是否寫對。
3. 提示沒有權限時，檢查命令是否要讀取其他應用程式的私有檔案，或修改受系統保護的設定。

請使用檔案在這部裝置上的完整路徑，例如 `"/sdcard/Download/My File.txt"`。把示例換成實際路徑。如果檔案名裏有空格，把整個路徑放在引號裏。

有些命令只適用於特定 Android 版本或機型。會刪除檔案或修改系統設定的命令，先弄清用途再執行。

<a id="faq-permission-denied"></a>

### 執行命令時提示 `Permission denied` 怎樣處理？

`Permission denied` 表示命令被所連接裝置的 Android 系統攔下了。先看這條命令要做什麼，再按以下對應的情況處理。

#### 讀取其他應用程式的私有檔案時

1. 這類檔案受系統保護。先在檔案所在的裝置上打開原應用程式，查看是否有「匯出」或「分享」功能。
2. 如果有，把需要的檔案儲存到「下載」等普通資料夾，再回到 adb toolbox 操作。

**執行腳本時**：Android 的共享儲存 `/sdcard` 禁止直接執行檔案。請按[如何在 ADB 臨時目錄運行腳本](#faq-sdcard-execute-permission)操作。

**修改系統設定時**：有些操作只允許系統或獲得特定權限的應用程式執行。

如果錯誤訊息與手機額外的 ADB 設定有關，可按機型檢查[裝置的額外偵錯設定](device-debugging-restrictions.md#adb-permissions)。即使改了這些設定，其他應用程式的私有檔案和受保護的系統功能仍有存取限制。

<a id="faq-stdin-error"></a>

### `sh: <stdin>` 提示無法存取或找不到怎樣處理？

1. 檢查命令拼寫，以及檔案名是否寫對。
2. 確認檔案在這次連接的裝置上。
3. 只寫檔案名找不到時，改用完整路徑，例如 `/sdcard/Download/文件名`。請換成實際檔案的位置。
4. 檔案明明存在卻仍然無法存取時，檢查命令是否有權讀取這個檔案。

`<stdin>` 是 Shell 的標準輸入，在這裏指終端機輸入。繼續看後面的錯誤訊息，確認是找不到檔案，還是沒有讀取權限。

<a id="faq-sdcard-execute-permission"></a>

### 為什麼無法給 `/sdcard` 裏的腳本加上執行權限？

`/sdcard` 是手機的共享儲存區。Android 禁止從這裏直接執行腳本或程式，`chmod +x` 改不了這個限制。

#### 運行你信任的 Shell 腳本

1. 在 adb toolbox 打開存有腳本的那部裝置的終端機。以下以該裝置「下載」目錄裏的 `example.sh` 舉例。
2. 輸入 `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"`，把腳本複製到 ADB 的臨時目錄。請換成腳本的實際路徑。如果提示臨時目錄裏有同名檔案，請換個目標檔案名再複製。
3. 複製成功後，輸入 `sh "/data/local/tmp/example.sh"`。如果上一步換了目標檔案名，這裏也要一起改。

如果複製時提示沒有權限，請先確認能否讀取腳本，以及裝置是否允許 ADB 寫入臨時目錄。腳本運行後才報權限錯誤時，請檢查是哪條命令被系統攔下。

<a id="faq-slow-commands"></a>

### 命令執行太慢怎樣處理？

1. 打開「終端機」，在沒有運行其他命令的視窗裏輸入 `pwd`，查看目前資料夾的位置。
2. 如果 `pwd` 也很慢，先斷開後重新連接。連接另一部手機或電視時，還要確認兩部裝置的 Wi-Fi 穩定。
3. 如果只有某條命令很慢，檢查它是否正在掃描大量檔案，或顯示很多內容。

即時日誌等命令會一直運行，通常需要手動停止。

<a id="faq-group-data-recovery"></a>

## 資料恢復

<a id="faq-deleted-files"></a>

### 能恢復已刪除的檔案嗎？

adb toolbox 無法找回已經刪除的檔案。「拉取」只能複製裝置上還能讀取的檔案。

誤刪後，先查垃圾桶和以前的備份；不知道備份在哪裏時，可以向手機廠商詢問。

#### 照片和影片

1. 打開手機相簿的「最近刪除」或垃圾桶。使用 Google 相簿時，進入「集錦 → 垃圾桶」。
2. 選取要找回的照片或影片，點選「還原」。 [Google 相簿還原指南](https://support.google.com/photos/answer/9343482)

#### 文件與下載檔案

1. 打開刪除檔案時用的應用程式，查找垃圾桶。Files by Google 可從左上角選單進入「垃圾桶」。
2. 選取檔案，點選「還原」。通過終端機刪除的檔案通常不會進入這些應用程式的垃圾桶。 [Files by Google 還原指南](https://support.google.com/files/answer/10607740)

垃圾桶裏找不到時，再查看雲端備份、電腦或儲存卡上有沒有副本。

恢復原廠設定會清除現有本地資料，不能用來找回誤刪的檔案。

<a id="faq-sms-and-chat-recovery"></a>

### 能恢復短訊或聊天記錄嗎？

adb toolbox 不能恢復已刪除的短訊或聊天記錄。這些記錄由系統或聊天應用程式儲存，找回時需要檢查它們原來的備份。

#### 短訊

1. 先向手機廠商確認，這個機型的短訊備份在哪裏、怎樣恢復。
2. 使用過 Google 備份時，在系統設定中搜尋「備份」，查看是否包含短訊和多媒體訊息。
3. 恢復前，先確認備份內容和恢復方法。[Android 備份與恢復](https://support.google.com/android/answer/2819582)

若恢復短訊需要重設手機，重設會清除本地資料。不要為了試着恢復而直接重設。

#### 聊天記錄

1. 在原聊天應用程式中查找「備份」「遷移」或官方恢復指南。
2. 確認備份使用的帳戶和備份時間。
3. 確認恢復是否會覆蓋現有記錄，並先儲存近期的重要訊息。

<a id="faq-group-features-and-learning"></a>

## 功能使用與學習

<a id="faq-capabilities"></a>

### adb toolbox 能做什麼？

連接並選取手機、平板或電視後，可以輸入命令、查看日誌、管理應用程式和傳輸檔案。常用工具還有螢幕截圖、電視遙控和文字輸入，也可以查看 CPU、記憶體和電池狀態。

能使用哪些功能，還要看裝置的 Android 版本、機型，以及系統允許的權限。

<a id="faq-photos-and-videos"></a>

### 能查看另一部裝置的圖片和影片嗎？

影片可以在瀏覽器中直接播放，無需提前下載。

1. 在「裝置」頁連接並選取存有圖片或影片的那部裝置。
2. 打開「裝置檔案」，進入圖片或影片所在的資料夾。列表會顯示圖片和影片的縮圖。
3. 點檔案名打開預覽。看影片時，在瀏覽器裏點播放。

播放失敗時，先確認瀏覽器是否支援該影片格式。想把圖片或影片儲存到手機，可以按以下的步驟使用「從裝置拉取」。

#### 把圖片或影片儲存到手機

1. 打開「設定 → 本機檔案 → 預設拉取目錄」。進入要儲存到的資料夾，再點「設為預設拉取目錄」。
2. 回到「裝置檔案」，找到要儲存的檔案，點檔案右側的三個點，再點「從裝置拉取」。
3. 看到「儲存成功」後，用手機的檔案管理器打開剛選的資料夾。

<a id="faq-scheduled-screenshots"></a>

### 可以延時或重複截圖嗎？

可以。先選取裝置，再打開「螢幕截圖」。只截一次，選「延時截圖」；想隔一段時間截一張，選「循環截圖」。圖片會儲存到設定的螢幕截圖資料夾。

#### 延時截圖

1. 在 adb toolbox 的「設定」裏選好「截圖保存目錄」。
2. 選取要截圖的裝置，打開「螢幕截圖」，在操作選單點「延時截圖」。如果系統詢問是否允許存取檔案，請點「允許」。
3. 輸入 1 至 60 秒，點右上角的勾號開始倒數。倒數結束後，到剛選的資料夾找截圖。
4. 連接自己的手機時，可以切換至要截圖的應用程式，但不要關閉螢幕截圖工具。

#### 循環截圖

1. 在「螢幕截圖」的操作選單點「循環截圖」，填入 1 至 60 秒的間隔，再點右上角的勾號。每張圖片都會存到「截圖保存目錄」。
2. 保持裝置連接。結束時，點選螢幕截圖工具右下角的停止圖示。

如果截圖工具先讓你選目錄，選好後再點一次「延時截圖」或「循環截圖」。截圖前保持裝置連接，計時期間暫時不要切換選取的裝置。切換至其他頁面時，計時還會繼續。點停止圖示或關閉截圖工具可以結束計時。

<a id="faq-shell-profiles"></a>

### 如何使用歷史命令和 Shell 設定？

#### 再次執行以前的命令

1. 在「終端機」工具欄點選時鐘形狀的歷史圖示，顯示以前執行過的命令。
2. 點選一條歷史命令，將它填入輸入框。此時不會立即執行。
3. 確認目前選擇的裝置，以及命令中的路徑和參數，再執行。

#### 使用已儲存的設定

1. 在 adb toolbox 的「設定 → 環境變數」中儲存常用變數、命令別名或 `PATH`。`PATH` 用來指定要從哪些資料夾尋找命令。
2. 回到終端機，展開工具欄，點選終端機形狀的設定圖示，打開「套用環境變數」。
3. 選擇要使用的本地或遠端設定，看到「已套用環境變數」後，再輸入命令。

切換裝置後，先看看命令中的檔案路徑在那部裝置上是否存在。

<a id="faq-apk-backup-and-installation"></a>

### 在哪裏儲存或安裝 APK？

要儲存已安裝應用程式的安裝檔，可以在應用程式詳情頁點「拉取此應用程式」。取得的是一個可以單獨安裝的 APK 時，可以用系統檔案管理器打開。

在 adb toolbox 的檔案工具裏點 APK，會先看到提示，然後打開檔案操作選單。[Google Play 安裝權限說明](https://support.google.com/googleplay/android-developer/answer/12085295)

#### 儲存安裝檔

1. 在「裝置」頁選取裝有該應用程式的裝置，再打開「應用程式」，進入該應用程式的詳情頁。
2. 點選「拉取此應用程式」。如果手機提示需要存取檔案，先授權。如果還沒設定儲存目錄，按提示選一個資料夾。
3. 看到「儲存成功」後，用手機的檔案管理器打開提示中顯示的路徑。

安裝檔只包含安裝應用程式所需的檔案，不包含聊天記錄、帳戶和設定。這些資料要通過原應用程式或 Android 的備份功能另行儲存。 [Android 備份與恢復](https://support.google.com/android/answer/2819582)

部分應用程式由多個 APK 檔案組成，單獨儲存其中一個檔案不一定能重新安裝。遇到這種情況，請從原來的應用程式商店安裝，或向發佈者索取適用於你的裝置的完整安裝套件。[Android 應用程式安裝檔說明](https://developer.android.com/guide/app-bundle/)

#### 安裝可以單獨使用的 APK

1. 先確認安裝檔來源可信，再在要安裝應用程式的裝置上，用系統檔案管理器打開 APK。
2. 使用系統安裝器完成安裝。如果應用程式已經上架 Google Play，也可以直接從商店安裝。

<a id="faq-battery-simulation"></a>

### 電池模擬可以用來做什麼？

電池模擬會暫時改變系統顯示的電量或充電狀態。例如把電量調低後，可以查看系統會不會彈出低電量提醒。模擬不會改變實際電量，也不會開始或停止充電。

1. 先選取要操作的裝置，打開「電池」，點選「開始電池模擬」。
2. 把電量調到你想查看的數值，或切換充電狀態，再看手機上的提示。
3. 結束模擬時，點「恢復真實電池狀態」。電池頁會重新顯示實際電量和充電狀態。

<a id="faq-learn-adb"></a>

### 在哪裏學習 ADB？

可以從 [Android 官方 ADB 指南](https://developer.android.com/tools/adb)開始。

指南介紹了如何通過 Wi-Fi 連接、查看裝置清單、指定裝置和運行 Shell 命令。

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## 私隱與安全

<a id="faq-suspicious-device"></a>

### 懷疑手機被入侵、安裝了惡意軟件或被監控怎樣處理？

1. 先聯絡手機廠商，說明機型和出現的異常，請廠商協助檢查。
2. 如果手機有 Google Play，點選商店裏的頭像，進入「Play 保護機制 → 設定」，開啟應用程式掃描。[Android 安全檢查](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. 到系統設定中檢查安全更新。
4. 發現陌生登入時，用另一部可信裝置檢查受影響帳戶的安全事件和已登入裝置。使用 Google 帳戶時，可在帳戶的安全設定中查看。

無法登入時，使用帳戶服務商的官方復原流程。[Google 帳戶安全指南](https://support.google.com/accounts/answer/6294825)

確實需要恢復原廠設定時，先儲存重要資料，確認備份能打開、原帳戶能登入，再操作。

重設會清除手機上的本地資料。[恢復原廠設定前的準備](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### 忘了螢幕鎖定密碼，能用 adb toolbox 解鎖嗎？

adb toolbox 不能找回或跳過螢幕鎖定 PIN、圖案或密碼。螢幕鎖定密碼由 Android 系統驗證，應用程式裏的「解鎖螢幕」也需要通過驗證。

請先聯絡手機廠商，根據機型查看官方處理辦法。[Android 解鎖指南](https://support.google.com/android/answer/7663172)

如果廠商建議重設，先完成以下的檢查。重設會清除本地資料，之後還可能要求驗證原帳戶。

#### 重設前的檢查

1. 查看以前有沒有備份。部分備份還需要原來的螢幕鎖定密碼才能恢復。
2. 在另一部裝置上，確認能登入手機原來的帳戶。
3. 如果最近改過 Google 帳戶密碼，Google 建議等 24 小時再重設手機。
4. 確認備份和帳戶情況後，再決定是否按廠商流程重設。[恢復原廠設定前的準備](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### adb toolbox 會收集哪些資料？

應用程式會記錄頁面瀏覽等使用資訊，也會收集崩潰或沒有回應的報告，幫助我們排查故障。

相關服務還可能處理 IP 地址、裝置型號、系統和應用程式版本等資訊，或從 IP 推算大致地區。

主動傳送回饋時，填寫的內容和附加檔案也會一併提交。

廣告和其他第三方服務會處理哪些資料、用來做什麼，以及怎樣聯絡我們，請參閱[私隱政策](https://nextaix.com/droidkit/privacy)。

<a id="faq-tracking-components"></a>

### 為什麼檢測工具會標出「追蹤組件」？

檢測工具可能會把廣告、使用統計和故障診斷組件標為「追蹤組件」。

**廣告組件**：負責載入和展示廣告。

**使用統計**：了解頁面和功能的使用情況。

**故障診斷**：用於排查閃退、卡住和沒有回應的問題。

想了解會處理哪些資料，請查看[adb toolbox 私隱政策](https://nextaix.com/droidkit/privacy) · [Firebase 崩潰與 ANR 說明](https://firebase.google.com/docs/crashlytics/troubleshooting)

<a id="faq-malware-check"></a>

### adb toolbox 是惡意軟件嗎？

adb toolbox 是用於管理已授權 Android 裝置的偵錯工具。如果對手機上的版本有疑問，可以先核對它的安裝來源。

1. 打開手機的「設定 → 應用程式」，找到 adb toolbox，進入「應用程式資訊」，查看安裝來源或「應用程式詳情」。
2. 與官方商店頁面上的開發者和應用程式資訊核對。 [adb toolbox 官方商店頁](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)

<a id="faq-phone-monitoring"></a>

### adb toolbox 能監控別人的手機嗎？

工具箱沒有隱藏監控功能。連接別人的手機前，必須先得到機主同意，再在要連接的手機上開啟偵錯、允許連接。

<a id="faq-unauthorized-access"></a>

### adb toolbox 能入侵他人的裝置嗎？

adb toolbox 不能繞過別人的螢幕鎖定密碼或帳戶驗證。連接手機前，需要先在手機上允許偵錯。如果是自己的手機忘了密碼，請向手機廠商查詢處理辦法。
