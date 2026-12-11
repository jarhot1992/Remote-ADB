<a id="tutorial-android-tv"></a>

# Kết nối Android TV

Kết nối Android TV hoặc hộp phát trực tuyến hỗ trợ gỡ lỗi mạng. Sử dụng mã ghép nối của TV hoặc địa chỉ và cổng của TV, sau đó mở Điều khiển từ xa của TV trên điện thoại của bạn.

[README](../../../README.md) · [Trung tâm trợ giúp](README.md) · [Câu hỏi thường gặp](FAQ.md) · [Hướng dẫn](tutorials.md) · [Languages](../README.md)

## Nội dung hướng dẫn

- [Trước khi bạn bắt đầu](#preparation-title)
- [Bật gỡ lỗi trên TV](#section-1)
- [Ghép nối TV hiển thị mã](#section-2)
- [Kết nối TV bằng địa chỉ và cổng IP](#section-3)
- [Xác nhận kết nối](#connection-check)

Bạn có thể sử dụng adb toolbox để điều khiển Android TV hoặc hộp phát trực tuyến hỗ trợ gỡ lỗi mạng. Nếu TV hiển thị mã ghép nối, hãy sử dụng mã đó để ghép nối với điện thoại của bạn. Nếu nhà sản xuất hỗ trợ kết nối theo địa chỉ và cổng, thay vào đó hãy sử dụng những địa chỉ đó. Sau khi bạn kết nối và chọn TV, hãy mở **Điều khiển TV** và nhấn nút điều hướng. Mục được đánh dấu sẽ di chuyển trên TV.

<a id="preparation-title"></a>

## Trước khi bạn bắt đầu

- Đặt điện thoại và TV trên cùng một mạng Wi-Fi. Chuẩn bị sẵn điều khiển TV.
- Phương thức ghép nối sáu chữ số tiêu chuẩn trên Android TV yêu cầu Android 13 trở lên. Nếu TV của bạn cung cấp **Ghép nối thiết bị với mã ghép nối (Pair device with pairing code)**, hãy làm theo [các bước ghép nối TV](#section-2). Xem [Hướng dẫn gỡ lỗi không dây của Android](https://developer.android.com/tools/adb#wireless).
- Nếu tính năng gỡ lỗi mạng đã bật và TV của bạn chỉ cần địa chỉ và cổng IP để kết nối, hãy làm theo [Kết nối với địa chỉ và cổng](#section-3).
- Nếu TV của bạn chỉ có công tắc **Gỡ lỗi USB (USB debugging)**, hãy kiểm tra xem nhà sản xuất có hỗ trợ gỡ lỗi mạng trên kiểu máy đó hay không.
- Sau khi kết nối, bạn có thể [xác nhận kết nối TV trong Terminal](#connection-check).
- Nếu TV TCL của bạn cho biết địa chỉ và cổng của nó không khả dụng sau khi khởi động lại, hãy xem [cách kết nối lại TV TCL của bạn](#tcl-google-tv-debug-port-unavailable).
- Nếu Fire TV của bạn hiển thị cổng 5555 nhưng không kết nối, [kiểm tra xem nó chạy Fire OS hay Vega OS](#fire-tv-vega-os).

Cài đặt có thể trông khác nhau tùy thuộc vào phiên bản Android của bạn. Sử dụng địa chỉ, cổng và mã ghép nối IP được hiển thị trên thiết bị bạn đang kết nối.

<a id="section-1"></a>

## Bật gỡ lỗi trên TV

1. Sử dụng điều khiển từ xa để mở cài đặt của TV. Đi tới **Tùy chọn thiết bị → Giới thiệu**.

   ![Mở Giới thiệu để tìm số bản dựng.](../assets/tutorials/t101.webp)

   Mở Giới thiệu để tìm số bản dựng.

2. Đánh dấu **Android TV OS build** và nhấn liên tục nút xác nhận trên điều khiển từ xa cho đến khi tùy chọn Nhà phát triển được bật.

   ![Đánh dấu bản dựng hệ điều hành Android TV và nhấn nút xác nhận trên điều khiển từ xa nhiều lần.](../assets/tutorials/t102.webp)

   Đánh dấu bản dựng hệ điều hành Android TV và nhấn nút xác nhận trên điều khiển từ xa nhiều lần.

3. Quay lại **Tùy chọn thiết bị** và mở **Tùy chọn nhà phát triển (Developer options)**.

   ![Mở tùy chọn Nhà phát triển.](../assets/tutorials/t103.webp)

   Mở tùy chọn Nhà phát triển.

4. Bật **Gỡ lỗi USB (USB debugging)** hoặc tùy chọn **Gỡ lỗi ADB** của TV.

   ![Tìm gỡ lỗi USB hoặc gỡ lỗi ADB trong tùy chọn Nhà phát triển.](../assets/tutorials/t104.webp)

   Tìm gỡ lỗi USB hoặc gỡ lỗi ADB trong tùy chọn Nhà phát triển.

5. Nếu TV có **Gỡ lỗi không dây (Wireless debugging)**, hãy mở và bật nó lên.

   ![Chọn Đã bật để bật gỡ lỗi không dây.](../assets/tutorials/t105.webp)

   Chọn Đã bật để bật gỡ lỗi không dây.


<a id="sony-bravia-developer-options"></a>

### Tùy chọn nhà phát triển không xuất hiện sau khi nhấn số bản dựng bảy lần trên Sony BRAVIA

Các bước này áp dụng cho màn hình thương mại Sony BRAVIA BZ40P, BZ35P và BZ30P.

1. Nhấn **Tùy chọn** trên điều khiển từ xa. Đi tới **Cài đặt → Giới thiệu** và tô sáng **Bản dựng hệ điều hành Android TV**.
2. Nhấn nút xác nhận 10 lần, sau đó đi tới **Cài đặt → Hệ thống → Tùy chọn nhà phát triển** và bật Gỡ lỗi không dây.

- [Hướng dẫn sử dụng màn hình thương mại Sony BRAVIA](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### Máy tính không thể tìm thấy TV SHIELD ngay cả khi bật gỡ lỗi USB

Nếu TV SHIELD của bạn có hai cổng USB-A và không có cổng gỡ lỗi Micro-USB, hãy sử dụng các bước sau để kết nối TV với máy tính.

1. Đảm bảo **Tùy chọn nhà phát triển → Gỡ lỗi USB** được bật. Sau đó làm theo hướng dẫn của NVIDIA và kết nối máy tính với cổng USB xa HDMI nhất.
2. Khi bạn gỡ lỗi xong, hãy chuyển cổng về chế độ USB mặc định trước khi kết nối lại ổ đĩa flash, bàn phím hoặc phụ kiện khác.

- [Hướng dẫn cổng NVIDIA SHIELD TV MTP và ADB](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TCL hiển thị địa chỉ và cổng IP nhưng không có tùy chọn mã ghép nối

Điều này có thể xảy ra trên TCL 85Q9M Pro và 75Q9L Pro chạy V8-0015T11-LF1V487.

1. Trên TV, mở **Cài đặt → Giới thiệu** và kiểm tra kiểu máy cũng như phiên bản chương trình cơ sở.
2. Nếu việc bật ADB chỉ hiển thị địa chỉ và cổng IP và không có tùy chọn **Ghép nối thiết bị với mã ghép nối (Pair device with pairing code)**, hãy cung cấp cho TCL hỗ trợ kiểu máy và phiên bản chương trình cơ sở của bạn và hỏi cách ủy quyền kết nối.


<a id="insignia-f30-developer-options-sign-in"></a>

### Tùy chọn nhà phát triển không xuất hiện sau khi nhấn tên TV bảy lần trên Insignia F30

Nếu Insignia F30 của bạn chạy Fire OS và bạn chưa đăng nhập vào Amazon, hãy đăng nhập trước.

1. Đăng nhập vào tài khoản Amazon của bạn trên TV.
2. Đi tới **Cài đặt → My Fire TV → Giới thiệu**. Đánh dấu tên TV và nhấn nút xác nhận trên điều khiển từ xa bảy lần. Quay lại một màn hình và tìm **Tùy chọn nhà phát triển**.

- [Lưu ý thiết lập Home Assistant cho Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Hướng dẫn thiết lập Fire TV ADB của Amazon](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV có Tùy chọn nhà phát triển nhưng ADB không kết nối

Điều này áp dụng cho các mẫu Fire TV chạy Vega OS, chẳng hạn như Fire TV Stick 4K Select (2025).

1. Kiểm tra hệ điều hành trong **Cài đặt → My Fire TV → Giới thiệu** hoặc tra cứu kiểu máy của bạn trong danh sách thiết bị của Amazon.
2. Đối với Vega OS, hãy sử dụng hướng dẫn gỡ lỗi VDA của Amazon. Cổng 5555 có thể xuất hiện ngay cả khi các bước ADB trong hướng dẫn này không áp dụng.

- [Các mô hình và hệ điều hành Amazon Fire TV](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Hướng dẫn gỡ lỗi hệ điều hành Vega của Amazon](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### Máy tính không tìm thấy TV thông minh Fire TV qua USB

Hướng dẫn ADB của Amazon dành cho TV tích hợp Fire OS sử dụng Wi-Fi.

1. Trên TV, bật **ADB Debugging** trong **Tùy chọn nhà phát triển**.
2. Đặt TV và thiết bị chạy adb toolbox trên cùng một mạng Wi-Fi đáng tin cậy, sau đó [kết nối với địa chỉ và cổng của TV](#section-3).

- [Hướng dẫn gỡ lỗi TV thông minh Fire TV của Amazon](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Ổ đĩa flash hoặc bàn phím ngừng hoạt động sau khi bạn bật gỡ lỗi USB

Điều này áp dụng cho các thiết bị Fire OS có công tắc **Gỡ lỗi USB** riêng.

1. Khi bạn gỡ lỗi xong, hãy tắt **Gỡ lỗi USB** trong **Tùy chọn nhà phát triển** của Fire TV.
2. Kết nối lại ổ đĩa flash hoặc bàn phím và kiểm tra xem nó có hoạt động không.

- [Hướng dẫn gỡ lỗi Fire TV USB của Amazon](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Ghép nối TV hiển thị mã

1. Trên màn hình **Gỡ lỗi không dây (Wireless debugging)** chính của TV, hãy lưu ý địa chỉ IP và cổng kết nối.

   ![Nhập địa chỉ IP từ màn hình chính vào trường địa chỉ và cổng trong Cổng kết nối.](../assets/tutorials/t106.webp)

   Nhập địa chỉ IP từ màn hình chính vào trường địa chỉ và cổng trong Cổng kết nối.

2. Trên TV, mở hộp thoại ghép nối. Lưu ý cổng và mã ghép nối, đồng thời để hộp thoại mở.

3. Trên điện thoại của bạn, mở adb toolbox. Trong **Thiết bị (Devices)**, chạm vào **Thêm thiết bị mới → Kết nối từ xa → Phương pháp phổ quát → Tiếp tục**.

4. Bật **Mã ghép nối** và tắt **Bật TCP/IP 5555 (được khuyến nghị)**.

5. Trên điện thoại, nhập địa chỉ IP và **Cổng kết nối (Connection port)** từ màn hình **Gỡ lỗi không dây (Wireless debugging)** chính của TV. Nhập **Cổng ghép nối (Pairing port)** và **Mã ghép nối** gồm sáu chữ số từ hộp thoại ghép nối của TV.

   ![Điền vào Cổng ghép nối và Mã ghép nối bằng các số từ hộp thoại ghép nối của TV.](../assets/tutorials/t107.webp)

   Điền vào Cổng ghép nối và Mã ghép nối bằng các số từ hộp thoại ghép nối của TV.

6. Nhấn vào **Ghép nối** trên điện thoại của bạn và đợi **Thiết bị được ghép nối. Bây giờ bạn có thể kết nối.**

7. Nhấn vào **Kết nối (Connect)**. Nếu TV được ghép nối nhưng không kết nối, hãy kiểm tra địa chỉ IP hiện tại và cổng kết nối trên màn hình **Gỡ lỗi không dây (Wireless debugging)** chính. Nếu TV thay đổi mạng Wi-Fi, hãy đặt điện thoại của bạn vào cùng một mạng.


### Việc ghép nối không dây bị dừng khi Chromecast được kết nối bằng Ethernet

Nếu Chromecast với Google TV của bạn chạy Android 14 và quá trình ghép nối bị dừng khi sử dụng Ethernet, hãy thử Wi-Fi.

1. Rút cáp Ethernet và đặt Chromecast và điện thoại của bạn trên cùng một mạng Wi-Fi đáng tin cậy.
2. Bật lại **Gỡ lỗi không dây (Wireless debugging)** và nhận mã ghép nối mới.


<a id="section-3"></a>

## Kết nối TV bằng địa chỉ và cổng IP

1. Kiểm tra xem tính năng gỡ lỗi mạng đã được bật chưa. Nếu thiếu công tắc, hãy hỏi nhà sản xuất xem model của bạn có hỗ trợ công tắc này hay không.

2. Tra cứu địa chỉ và cổng IP trong phần cài đặt TV hoặc hướng dẫn của nhà sản xuất. Nhiều TV sử dụng cổng 5555. Nhập cổng cho mô hình của bạn.

3. Trên điện thoại của bạn, chọn **Thêm thiết bị mới → Kết nối từ xa → Phương pháp phổ quát** và nhấn **Tiếp tục (Continue)**.

4. Tắt **Mã ghép nối**.

5. Nhập địa chỉ IP của TV và cổng kết nối.

   ![Sử dụng địa chỉ và cổng IP từ TV của bạn.](../assets/tutorials/t20.webp)

   Sử dụng địa chỉ và cổng IP từ TV của bạn.

6. Nhấn vào **Kết nối (Connect)**.

7. Nếu TV hỏi có cho phép gỡ lỗi hay không, hãy sử dụng điều khiển từ xa để chọn Cho phép.


<a id="philips-tpm191e-network-adb"></a>

### TV Philips không có tùy chọn ghép nối và cho biết điều này là trái phép

Điều này có thể xảy ra ở kết nối đầu tiên qua Ethernet với các mẫu Philips 55OLED705/12, 43PUS7304/12 và 55PUS7334/12 chạy Android TV 12 (STT2.230526.001, 4215).

1. Trên TV, hãy bật **Gỡ lỗi USB (USB debugging)** trong **Tùy chọn nhà phát triển (Developer options)**, sau đó tìm địa chỉ IP của TV trong cài đặt mạng.
2. Đưa điện thoại vào mạng gia đình của TV, sau đó kết nối với địa chỉ IP của TV và cổng 5555. Khi TV hỏi **Cho phép gỡ lỗi USB?**, hãy sử dụng điều khiển từ xa để xác nhận và thử kết nối lại.


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant có thể điều khiển TV TCL nhưng adb toolbox không thể kết nối

Nếu tích hợp **Android Debug Bridge** của Home Assistant đang kiểm soát TCL 55C61B (Google TV 12, firmware V8-0008T01-LF1V548.002110), hãy tạm dừng và thử lại.

1. Tạm dừng tích hợp **Android Debug Bridge** của TV trong Home Assistant.
2. Quay lại adb toolbox và kết nối lại với TV.

- [Home Assistant ADB khắc phục sự cố](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### Bộ điều hợp Ethernet USB của hộp TV ngắt kết nối khi tính năng gỡ lỗi USB bật

Nếu Xiaomi TV Box S (Thế hệ thứ 3, MiTV-AFMU0, Google TV 14) mất kết nối mạng USB ngay khi bạn bật **Gỡ lỗi USB (USB debugging)**, hãy sử dụng Wi-Fi thay thế.

1. Đặt hộp trên mạng Wi-Fi đáng tin cậy để tiếp tục gỡ lỗi. Kết nối bằng địa chỉ IP hiện tại từ cài đặt mạng.
2. Tắt **Gỡ lỗi USB (USB debugging)** khi bạn hoàn tất và kiểm tra xem bộ điều hợp Ethernet USB có kết nối lại hay không.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### TV Xiaomi hoặc REDMI không kết nối lại sau khi khởi động lại

Trên Xiaomi hoặc REDMI MiTV-ASTP0 (mulan, Android 9), hãy kiểm tra xem **Gỡ lỗi ADB** có tắt sau khi khởi động lại hay không.

1. Quay lại tùy chọn Nhà phát triển của TV và bật lại **ADB debug**.
2. Kiểm tra địa chỉ IP hiện tại của TV trong cài đặt mạng, sau đó kết nối lại trong adb toolbox.


<a id="insignia-f30-screen-off-disconnect"></a>

### Insignia F30 ngắt kết nối khi màn hình tắt

Điều này áp dụng cho TV Insignia F30 chạy Fire OS có **Lệnh bằng giọng nói khi màn hình TV tắt**.

1. Đánh thức TV bằng điều khiển từ xa và kết nối lại trong adb toolbox.
2. Để duy trì kết nối trong khi màn hình tắt, hãy đi tới **Cài đặt → Màn hình & Âm thanh → Điều khiển nguồn** và bật **Lệnh bằng giọng nói khi màn hình TV tắt**.
3. Tắt màn hình và thử lại. Cài đặt này sử dụng nhiều năng lượng hơn ở chế độ chờ.

- [Trợ lý tại nhà lưu ý về việc ngắt kết nối Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Hướng dẫn về chế độ năng lượng thấp Fire TV của Amazon](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### Ghép nối vẫn hoạt động sau khi khởi động lại, nhưng địa chỉ và cổng IP không khả dụng

Điều này có thể ảnh hưởng đến TCL 65Q7D Pro (V8-T653T01-LF1V641) và TCL 65T8C (V8-T653T01-LF1V643) chạy Google TV (Android 14, UTT2.250416.001 AU02).

1. Đợi TV kết nối lại với Wi-Fi. Tắt **Gỡ lỗi không dây (Wireless debugging)** rồi bật lại.
2. Nếu 65T8C vẫn hiển thị địa chỉ và cổng là không khả dụng, hãy đảm bảo TV không đang cài đặt bản cập nhật trước khi tiếp tục. Tắt TV bình thường, rút ​​phích cắm và bật lại.
3. Khi **Địa chỉ & Cổng IP** hiển thị địa chỉ và cổng, hãy sử dụng các giá trị mới đó trong adb toolbox.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### Máy chiếu hiển thị chế độ gỡ lỗi đang bật nhưng từ chối kết nối mạng

Trên Aurzen BOOM air (Google TV, Android 11, RTMA.250416.043), **Gỡ lỗi USB (USB debugging)** vẫn có thể hiển thị như bật nếu trước đó bạn đã sử dụng lệnh để tắt ADB. Chuyển đổi công tắc để bật lại.

1. Trong tùy chọn Nhà phát triển của máy chiếu, hãy tắt **USB debug (USB debugging)** rồi bật lại, sau đó khởi động lại máy chiếu.
2. Đặt điện thoại và máy chiếu trên cùng một mạng Wi-Fi đáng tin cậy và [kết nối theo địa chỉ và cổng](#section-3). Trên phiên bản này, bạn có thể thử cổng 5555.

- [Trợ giúp không khí BOOM chính thức](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Xác nhận kết nối

1. Trong adb toolbox, hãy kiểm tra xem TV có hiển thị **Đã kết nối** trong **Thiết bị (Devices)** hay không.
2. Nhấn vào bánh răng bên cạnh TV và chọn **Chọn thiết bị này**. Đợi **Thiết bị được chọn**.
3. Mở **Thiết bị đầu cuối (Terminal)**. Trong **Danh sách thiết bị (Device list)**, hãy nhấn vào tên thiết bị hoặc chuyển sang tab của thiết bị nếu thiết bị đã mở. Chạy `pwd`. Nếu nó in đường dẫn thư mục, thậm chí chỉ `/`, thiết bị sẽ phản hồi.
4. Nếu lệnh không trả về kết quả nào, hãy xem [việc cần làm khi lệnh ADB không chạy](FAQ.md#faq-command-not-working).
5. Mở **Điều khiển TV** và nhấn nút điều hướng. Kiểm tra xem lựa chọn có di chuyển trên TV không.
