<a id="tutorial-remote-connection"></a>

# Kết nối điện thoại hoặc máy tính bảng khác

Kết nối với điện thoại hoặc máy tính bảng Android khác qua Wi-Fi. Tìm mã ghép nối và cổng cho kết nối đầu tiên hoặc kết nối lại nếu kết nối vẫn được ghép nối.

[README](../../../README.md) · [Trung tâm trợ giúp](README.md) · [Câu hỏi thường gặp](FAQ.md) · [Hướng dẫn](tutorials.md) · [Languages](../README.md)

## Nội dung hướng dẫn

- [Trước khi bạn bắt đầu](#preparation-title)
- [Bật Gỡ lỗi không dây trên Android 11 trở lên](#section-1)
- [Nhập chi tiết ghép nối và kết nối](#section-2)
  - [Kết nối lại thiết bị đã được ghép nối](#already-paired)
- [Bật gỡ lỗi không dây từ máy tính (Android 5.0 trở lên)](#section-3)
- [Xác nhận kết nối](#connection-check)

Đầu tiên, hãy bật gỡ lỗi trên điện thoại hoặc máy tính bảng Android mà bạn muốn kết nối. Trên điện thoại của bạn, hãy kết nối với nó qua Wi-Fi trong adb toolbox. Sau khi thiết bị kia hiển thị **Đã kết nối**, hãy mở menu bánh răng của thiết bị đó và chọn **Chọn thiết bị này**.

Nếu thiết bị kia có **Gỡ lỗi không dây (Wireless debugging)**, [kết nối bằng mã ghép nối](#section-1). Nếu thiếu công tắc hoặc bạn muốn sử dụng máy tính, hãy xem [Bật gỡ lỗi không dây từ máy tính](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Trước khi bạn bắt đầu

- Kết nối cả hai thiết bị với cùng một mạng Wi-Fi. Mạng khách có thể chặn kết nối giữa các thiết bị.
- Trên thiết bị còn lại, mở **Cài đặt → Giới thiệu về điện thoại** hoặc **Giới thiệu về máy tính bảng** để kiểm tra phiên bản Android. Kiểm tra xem nó có **Gỡ lỗi không dây (Wireless debugging)** hay không.

Cài đặt có thể trông khác nhau tùy thuộc vào phiên bản Android của bạn. Sử dụng địa chỉ, cổng và mã ghép nối IP được hiển thị trên thiết bị bạn đang kết nối.

<a id="section-1"></a>

## Bật Gỡ lỗi không dây trên Android 11 trở lên

1. Trên điện thoại hoặc máy tính bảng khác, hãy mở Cài đặt, sau đó **Giới thiệu về điện thoại** hoặc **Giới thiệu về máy tính bảng**.

   ![Trên điện thoại bạn muốn kết nối, hãy mở Giới thiệu về điện thoại.](../assets/tutorials/t1.webp)

   Trên điện thoại bạn muốn kết nối, hãy mở Giới thiệu về điện thoại.

2. Nhấn **Số bản dựng (Build number)** liên tục cho đến khi Android bật Tùy chọn nhà phát triển.

   ![Nhấn vào Số bản dựng nhiều lần.](../assets/tutorials/t2.webp)

   Nhấn vào Số bản dựng nhiều lần.

3. Quay lại Cài đặt và mở **Tùy chọn nhà phát triển (Developer options)**. Nếu bạn không nhìn thấy nó, hãy tìm kiếm Cài đặt cho nó.

   ![Mở tùy chọn Nhà phát triển.](../assets/tutorials/t3.webp)

   Mở tùy chọn Nhà phát triển.

4. Mở **Gỡ lỗi không dây (Wireless debugging)**. Bật **Gỡ lỗi USB (USB debugging)** nếu điện thoại yêu cầu bạn.

   ![Gỡ lỗi USB và Gỡ lỗi không dây đều có trong tùy chọn Nhà phát triển.](../assets/tutorials/t4.webp)

   Gỡ lỗi USB và Gỡ lỗi không dây đều có trong tùy chọn Nhà phát triển.

5. Bật gỡ lỗi không dây. Lưu ý địa chỉ và cổng kết nối IP trên màn hình chính của nó.

   ![Sử dụng địa chỉ IP và cổng kết nối được hiển thị trong địa chỉ & Cổng IP.](../assets/tutorials/t5.webp)

   Sử dụng địa chỉ IP và cổng kết nối được hiển thị trong địa chỉ & Cổng IP.


<a id="section-2"></a>

## Nhập chi tiết ghép nối và kết nối


### Ghép nối một thiết bị mới hoặc ghép nối lại thiết bị

1. Trên điện thoại hoặc máy tính bảng khác, hãy nhấn **Ghép nối thiết bị với mã ghép nối (Pair device with pairing code)**. Lưu ý cổng và mã ghép nối, đồng thời để hộp thoại mở.

2. Trên điện thoại của bạn, mở adb toolbox, đi tới **Thiết bị (Devices)** và nhấn **Thêm thiết bị mới (Add new device)**.

3. Chọn **Kết nối từ xa (Remote connection)** và **Phương pháp phổ quát (Universal method)**, sau đó nhấn **Tiếp tục (Continue)**.

4. Bật **Mã ghép nối** và tắt **Bật TCP/IP 5555 (được khuyến nghị)**. Sử dụng cổng kết nối bạn vừa lưu ý.

5. Trong adb toolbox trên điện thoại của bạn, nhập địa chỉ IP của thiết bị khác và **Cổng kết nối (Connection port)** từ màn hình **Gỡ lỗi không dây (Wireless debugging)** của thiết bị đó. Sau đó nhập **Cổng ghép nối (Pairing port)** và mã gồm sáu chữ số từ hộp thoại ghép nối. Giữ hộp thoại mở trên thiết bị kia trong khi bạn điền vào biểu mẫu trên điện thoại của mình.

   ![Sử dụng cổng kết nối từ màn hình Gỡ lỗi không dây chính và cổng ghép nối từ hộp thoại ghép nối.](../assets/tutorials/t9.webp)

   Sử dụng cổng kết nối từ màn hình Gỡ lỗi không dây chính và cổng ghép nối từ hộp thoại ghép nối.

6. Trên điện thoại của bạn, hãy nhấn vào **Ghép nối** và đợi **Thiết bị được ghép nối. Bây giờ bạn có thể kết nối.** Sau đó nhấn **Kết nối (Connect)** trên cùng một màn hình.

   Nếu ghép nối không thành công, [mở lại hộp thoại ghép nối để nhận mã mới](device-debugging-restrictions.md#pairing-code-fails).

7. Quay lại **Thiết bị (Devices)** và kiểm tra xem thiết bị kia có hiển thị **Đã kết nối** hay không. Nếu thiết bị không kết nối sau khi ghép nối, hãy xem [cách kết nối lại thiết bị đã ghép nối](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### Kết nối lại thiết bị đã được ghép nối

1. Trên màn hình **Gỡ lỗi không dây (Wireless debugging)** chính của thiết bị kia, hãy kiểm tra địa chỉ và cổng kết nối IP hiện tại của thiết bị kia.

2. Trong adb toolbox, chọn **Thêm thiết bị mới → Kết nối từ xa → Phương thức phổ quát → Tiếp tục**.

3. Tiếp tục **Mã ghép nối** bật và tắt **Bật TCP/IP 5555 (được khuyến nghị)**. Nhập địa chỉ IP và cổng kết nối. Bạn không cần nhập mã ghép nối mới.

4. Nhấn vào **Kết nối (Connect)**. Nếu bạn thấy `unauthorized`, hãy làm theo [các bước ủy quyền ADB](FAQ.md#faq-unauthorized-device) trước khi ghép nối lại.


- Nếu một trong hai thiết bị thay đổi mạng Wi-Fi hoặc thiết bị kia khởi động lại, hãy kết nối lại với [địa chỉ và cổng hiện tại](device-debugging-restrictions.md#adb-reconnect-after-network).
- Nếu thiết bị hiển thị là trái phép, hãy xem [cách ủy quyền](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Bật gỡ lỗi không dây từ máy tính (Android 5.0 trở lên)

1. Với cáp dữ liệu USB, [thiết lập gỡ lỗi không dây từ máy tính](open-wireless-debugging.md), sau đó kết nối trong adb toolbox. Điều này cũng hoạt động trên điện thoại hỗ trợ ADB chạy Android 11 trở lên. Ứng dụng máy tính bao gồm ADB và bạn có thể hoàn tất thiết lập mà không cần chạy lệnh.


[Hướng dẫn](open-wireless-debugging.md)


<a id="connection-check"></a>

## Xác nhận kết nối

1. Trong **Thiết bị (Devices)**, tìm điện thoại hoặc máy tính bảng bạn vừa kết nối.
2. Nhấn vào bánh răng bên cạnh tên của nó, sau đó nhấn **Chọn thiết bị này**. Đợi **Thiết bị được chọn** trước khi mở công cụ.
3. Mở **Thiết bị đầu cuối (Terminal)**. Trong **Danh sách thiết bị (Device list)**, hãy nhấn vào tên thiết bị hoặc chuyển sang tab của thiết bị nếu thiết bị đã mở. Chạy `pwd`. Nếu nó in đường dẫn thư mục, thậm chí chỉ `/`, thiết bị sẽ phản hồi.
4. Nếu lệnh không trả về kết quả nào, hãy xem [việc cần làm khi lệnh ADB không chạy](FAQ.md#faq-command-not-working).
5. Để xem video từ thiết bị khác, [tìm video đó trong tệp Thiết bị và phát video đó trong trình duyệt của bạn](FAQ.md#faq-photos-and-videos) mà không cần tải xuống trước.

### Nếu bạn không thể kết nối

#### Thiết bị sẽ không kết nối sau khi bật lại Gỡ lỗi không dây

1. Kiểm tra lại cổng kết nối trên màn hình **Gỡ lỗi không dây (Wireless debugging)** chính. Nó có thể đã thay đổi.
2. Nhập cổng kết nối hiện tại vào adb toolbox và nhấn **Kết nối (Connect)**. Nếu việc ghép nối của bạn vẫn hợp lệ, bạn không cần ghép nối lại.

#### Kết nối không dây do máy tính thiết lập ngừng hoạt động sau khi khởi động lại điện thoại

1. Kết nối lại điện thoại với máy tính bằng cáp dữ liệu USB.
2. Trên máy tính, mở lại [Open Wireless Debugging](open-wireless-debugging.md#run-tool). Cho phép gỡ lỗi trên điện thoại, sau đó chọn điện thoại trong ứng dụng máy tính và nhấp vào **Bật gỡ lỗi không dây**.
