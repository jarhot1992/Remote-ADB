<a id="tutorial-local-connection"></a>

# Kết nối điện thoại của riêng bạn

Kết nối với điện thoại của bạn mà không cần máy tính bằng cách sử dụng Gỡ lỗi không dây trên Android 11 trở lên. Tìm hiểu nơi nhập mã ghép nối và cách kết nối lại.

[README](../../../README.md) · [Trung tâm trợ giúp](README.md) · [Câu hỏi thường gặp](FAQ.md) · [Hướng dẫn](tutorials.md) · [Languages](../README.md)

## Nội dung hướng dẫn

- [Trước khi bạn bắt đầu](#preparation-title)
- [Bật gỡ lỗi không dây](#section-1)
- [Nhập mã ghép nối](#section-2)
- [Tùy chọn: Sử dụng cổng cố định khi ghép nối](#tcpip-on-pairing)
- [Tùy chọn: Đặt cổng cố định trên thiết bị được kết nối](#tcpip-connected-device)
- [Kết nối lại sau khi khởi động lại](#tcpip-reconnect)
- [Xác nhận kết nối](#connection-check)

Nếu điện thoại của bạn chạy Android 11 trở lên và có **Gỡ lỗi không dây (Wireless debugging)**, bạn có thể ghép nối và kết nối mà không cần máy tính. Sau khi điện thoại hiển thị **Đã kết nối** trong adb toolbox, hãy chọn điện thoại đó để bạn có thể chạy lệnh hoặc mở công cụ.

Nếu công tắc đó bị thiếu hoặc bạn muốn sử dụng máy tính hơn, hãy xem [Bật gỡ lỗi không dây từ máy tính](open-wireless-debugging.md). Để giữ cùng một cổng giữa các kết nối, hãy làm theo các bước bên dưới để đặt cổng cố định.

<a id="preparation-title"></a>

## Trước khi bạn bắt đầu

- Điện thoại của bạn cần Android 11 trở lên và **Gỡ lỗi không dây (Wireless debugging)**.
- Kết nối điện thoại của bạn với Wi-Fi.
- Cho phép thông báo từ adb toolbox để bạn có thể nhập mã ghép nối từ bảng thông báo.

Cài đặt có thể trông khác nhau tùy thuộc vào phiên bản Android của bạn. Sử dụng địa chỉ, cổng và mã ghép nối IP được hiển thị trên thiết bị bạn đang kết nối.

<a id="section-1"></a>

## Bật gỡ lỗi không dây

1. Trong Cài đặt của điện thoại, hãy mở **Giới thiệu về điện thoại**.

   ![Tìm Giới thiệu về điện thoại trong Cài đặt.](../assets/tutorials/t1.webp)

   Tìm Giới thiệu về điện thoại trong Cài đặt.

2. Nhấn **Số bản dựng (Build number)** liên tục cho đến khi Android thông báo Tùy chọn nhà phát triển được bật.

   ![Nhấn vào số Bản dựng được đánh dấu nhiều lần.](../assets/tutorials/t2.webp)

   Nhấn vào số Bản dựng được đánh dấu nhiều lần.

3. Quay lại **Cài đặt → Hệ thống → Tùy chọn nhà phát triển**. Nếu bạn không thấy nó trong **Hệ thống (System)**, hãy tìm kiếm Cài đặt cho **Tùy chọn nhà phát triển (Developer options)**.

   ![Mở tùy chọn Nhà phát triển.](../assets/tutorials/t3.webp)

   Mở tùy chọn Nhà phát triển.

4. Nếu điện thoại yêu cầu bạn bật **Gỡ lỗi USB (USB debugging)** hoặc **Cho phép gỡ lỗi ADB ở chế độ chỉ sạc**, hãy thực hiện việc đó trước. Sau đó bật Gỡ lỗi không dây ở bước tiếp theo.

   ![Tìm công tắc gỡ lỗi USB trong cài đặt gỡ lỗi.](../assets/tutorials/t4.webp)

   Tìm công tắc gỡ lỗi USB trong cài đặt gỡ lỗi.

5. Mở **Gỡ lỗi không dây (Wireless debugging)** và bật nó lên.

   ![Bật gỡ lỗi không dây.](../assets/tutorials/t5.webp)

   Bật gỡ lỗi không dây.


<a id="section-2"></a>

## Nhập mã ghép nối

1. Trong adb toolbox, mở **Thiết bị (Devices)** và nhấn **Thêm thiết bị mới (Add new device)**.

2. Chọn **Kết nối cục bộ (Local connection)** và **Shizuku**, sau đó nhấn **Tiếp tục (Continue)**.

3. Nhấn vào **Kết nối (Connect)** trên màn hình thiết lập. **Bật TCP/IP 5555 (được khuyến nghị)** được bật theo mặc định. Sau khi bạn ghép nối và kết nối, ứng dụng sẽ cố gắng sử dụng cổng cố định 5555.

4. Nếu ứng dụng yêu cầu quyền truy cập mạng cục bộ, hãy nhấn vào **Cho phép truy cập** và phê duyệt lời nhắc Android. Quá trình thiết lập sẽ tiếp tục khi bạn quay lại adb toolbox. Bạn không cần nhấn lại vào **Kết nối (Connect)**.

5. Nếu adb toolbox hiển thị **Cho phép thông báo**, hãy nhấn **OK**. Trong lời nhắc Android, hãy nhấn vào **Cho phép (Allow)**, sau đó nhấn lại vào **Kết nối (Connect)** trên màn hình thiết lập.

6. Khi adb toolbox hiển thị **Ghép nối thiết bị với mã ghép nối**, hãy nhấn vào **OK** để mở **Gỡ lỗi không dây (Wireless debugging)** trong Cài đặt.

7. Nhấn **Ghép nối thiết bị với mã ghép nối (Pair device with pairing code)** và để hộp thoại mở.

   ![Số có sáu chữ số trong hộp thoại là mã ghép nối.](../assets/tutorials/t6.webp)

   Số có sáu chữ số trong hộp thoại là mã ghép nối.

8. Vuốt xuống từ trên cùng của màn hình và mở thông báo **Ghép nối không dây** từ adb toolbox. Nhấn vào **Nhập mã ghép nối**, nhập mã gồm sáu chữ số và nhấn vào biểu tượng gửi.

   Nếu bạn không thấy thông báo, hãy [kiểm tra xem thông báo có được phép không](device-debugging-restrictions.md#pairing-notification-missing). Nếu mã bị lỗi ngay lập tức, [nhận mã ghép nối mới](device-debugging-restrictions.md#pairing-code-fails).

   ![Nhập mã vào thông báo, sau đó nhấn vào biểu tượng gửi.](../assets/tutorials/t7.webp)

   Nhập mã vào thông báo, sau đó nhấn vào biểu tượng gửi.

9. Khi bạn thấy **Ghép nối thành công**, hãy quay lại **Thiết bị (Devices)** trong adb toolbox và đợi điện thoại này hiển thị **Đã kết nối**.

   Đã ghép nối nhưng vẫn ngoại tuyến? Trong **Thiết bị (Devices)**, hãy kiểm tra xem điện thoại có hiển thị **Chế độ ghép nối** hay **Chế độ không dây TCP/IP** hay không, sau đó làm theo [các bước cho chế độ đó](#connection-check).

10. Nhấn vào bánh răng bên cạnh điện thoại và chọn **Chọn thiết bị này**. Khi bạn thấy **Thiết bị được chọn**, [chạy lệnh](#connection-check) để kiểm tra kết nối.


<a id="tcpip-on-pairing"></a>

## Tùy chọn: Sử dụng cổng cố định khi ghép nối

1. Trong **Thiết bị (Devices)**, nhấn **Thêm thiết bị mới (Add new device)** và chọn **Kết nối cục bộ → Shizuku → Tiếp tục**.

2. Để **Bật TCP/IP 5555 (được khuyến nghị)** bật. Nó được bật theo mặc định.

3. Nhấn vào **Kết nối (Connect)** và làm theo [các bước ghép nối thông báo](#section-2). Sau khi kết nối, ứng dụng sẽ cố gắng chuyển sang cổng cố định.


- Sau khi chuyển sang cổng 5555 thành công, hãy sử dụng cổng đó vào lần kết nối tiếp theo. Thông thường, bạn sẽ cần bật lại tính năng này sau khi khởi động lại điện thoại.

<a id="tcpip-connected-device"></a>

## Tùy chọn: Đặt cổng cố định trên thiết bị được kết nối

1. Trong **Thiết bị (Devices)**, nhấn vào bánh răng bên cạnh thiết bị và chọn **Chọn thiết bị này**.

2. Mở lại menu bánh răng và nhấn **Bật hoặc đặt lại cổng gỡ lỗi TCP/IP**.

3. Nhập `5555` làm cổng và xác nhận.

4. Đợi adb toolbox tự động kết nối lại.

5. Khi thiết bị hiển thị **Đã kết nối**, hãy mở menu bánh răng và nhấn lại vào **Chọn thiết bị này**.


<a id="tcpip-reconnect"></a>

## Kết nối lại sau khi khởi động lại

1. Nếu bạn đã sử dụng cổng cố định 5555, thông thường bạn sẽ cần bật lại cổng này sau khi khởi động lại điện thoại. Nếu điện thoại của bạn hỗ trợ Gỡ lỗi không dây, hãy làm theo [các bước ghép nối thông báo](#section-2). Bạn cũng có thể kết nối điện thoại với máy tính bằng cáp dữ liệu USB và làm theo [các bước thiết lập máy tính](open-wireless-debugging.md#run-tool).

2. Nếu việc chuyển sang cổng cố định không thành công, hãy tắt **Bật TCP/IP 5555 (được khuyến nghị)** trong thiết lập ghép nối và làm theo [các bước ghép nối thông báo](#section-2). Luôn bật Wi-Fi và gỡ lỗi không dây, đồng thời sử dụng cổng kết nối hiện tại từ màn hình gỡ lỗi không dây chính.

   ![Trong địa chỉ & Cổng IP, số sau dấu hai chấm là cổng kết nối.](../assets/tutorials/t21.webp)

   Trong địa chỉ & Cổng IP, số sau dấu hai chấm là cổng kết nối.


<a id="connection-check"></a>

## Xác nhận kết nối

1. Mở **Thiết bị đầu cuối (Terminal)**. Trong **Danh sách thiết bị (Device list)**, hãy nhấn vào tên thiết bị hoặc chuyển sang tab của thiết bị nếu thiết bị đã mở. Chạy `pwd`. Nếu nó in đường dẫn thư mục, thậm chí chỉ `/`, thiết bị sẽ phản hồi.
2. Nếu lệnh không trả về kết quả nào, hãy xem [việc cần làm khi lệnh ADB không chạy](FAQ.md#faq-command-not-working).

### Nếu bạn không thể kết nối

#### Thiết bị hiển thị “Chế độ ghép nối”

1. Luôn bật Wi-Fi và gỡ lỗi không dây. Lưu ý địa chỉ và cổng kết nối IP trên màn hình Gỡ lỗi không dây chính.
2. Trong adb toolbox, chọn **Thêm thiết bị mới → Kết nối cục bộ → Phương thức chung → Tiếp tục**.
3. Tiếp tục **Mã ghép nối** bật và tắt **Bật TCP/IP 5555 (được khuyến nghị)**. Ghép nối hiện có vẫn đang được sử dụng nên bạn không cần nhập mã.
4. Nhập địa chỉ IP và cổng kết nối, sau đó nhấn **Kết nối (Connect)**. Bạn có thể bỏ qua **Cặp**.
5. Nếu bạn thấy `unauthorized`, hãy kiểm tra [các bước ủy quyền ADB](FAQ.md#faq-unauthorized-device), sau đó [nhập mã ghép nối mới](#section-2).

#### Thiết bị hiển thị “Chế độ không dây TCP/IP” trên cổng 5555

1. Trong **Thiết bị (Devices)**, nhấn vào **Thêm thiết bị mới (Add new device)** và chọn **Kết nối cục bộ → Phương pháp chung → Tiếp tục**.
2. Tắt **Mã ghép nối**.
3. Sử dụng `127.0.0.1` làm địa chỉ IP và `5555` làm cổng kết nối.
4. Nhấn vào **Kết nối (Connect)**.

#### Việc chuyển sang TCP/IP 5555 không thành công

1. Quay lại màn hình thiết lập Shizuku và tắt **Bật TCP/IP 5555 (được khuyến nghị)**.
2. Luôn bật Wi-Fi và Gỡ lỗi không dây, sau đó làm theo [Nhập mã ghép nối](#section-2) để kết nối lại.

#### Ứng dụng sẽ không kết nối lại sau khi bạn đặt cổng cố định

1. Nhấn vào **Thêm thiết bị mới (Add new device)**. Chọn **Kết nối cục bộ (Local connection)** cho điện thoại của bạn hoặc **Kết nối từ xa (Remote connection)** cho thiết bị khác.
2. Chọn **Phương thức chung (Universal method)**, nhấn **Tiếp tục (Continue)** và tắt **Mã ghép nối**.
3. Đối với điện thoại của bạn, nhập `127.0.0.1`. Đối với thiết bị khác, hãy nhập địa chỉ IP được hiển thị trong cài đặt Wi-Fi của thiết bị đó.
4. Nhập `5555` làm cổng kết nối, sau đó nhấn **Kết nối (Connect)**.
