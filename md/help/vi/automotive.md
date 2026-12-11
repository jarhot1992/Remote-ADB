<a id="tutorial-automotive"></a>

# Kết nối màn hình ô tô Android

Kết nối màn hình ô tô Android hỗ trợ gỡ lỗi mạng với điểm phát sóng trên điện thoại của bạn. Thêm màn hình vào adb toolbox và kiểm tra kết nối trong Terminal.

[README](../../../README.md) · [Trung tâm trợ giúp](README.md) · [Câu hỏi thường gặp](FAQ.md) · [Hướng dẫn](tutorials.md) · [Languages](../README.md)

## Nội dung hướng dẫn

- [Trước khi bạn bắt đầu](#preparation-title)
- [Kết nối màn hình ô tô với điểm phát sóng của điện thoại](#section-1)
- [Bật gỡ lỗi và kết nối](#section-2)
- [Xác nhận kết nối](#connection-check)

Nếu màn hình ô tô Android của bạn hỗ trợ gỡ lỗi mạng, bạn có thể kết nối nó với adb toolbox thông qua điểm phát sóng điện thoại của bạn. Đỗ xe trước khi bắt đầu. Sau khi bạn kết nối và chọn màn hình, hãy chạy `pwd` trong **Terminal**. Nếu nó in đường dẫn thư mục, màn hình sẽ phản hồi.

<a id="preparation-title"></a>

## Trước khi bạn bắt đầu

- Kiểm tra hướng dẫn của nhà sản xuất để gỡ lỗi mạng. Nếu màn hình chỉ có công tắc **Gỡ lỗi USB (USB debugging)**, hãy hỏi nhà sản xuất xem nó có hỗ trợ ADB qua mạng hay không.
- Sau khi kết nối màn hình ô tô với điểm phát sóng, hãy bật gỡ lỗi trên màn hình.
- Nếu màn hình hiển thị mã ghép nối, hãy sử dụng địa chỉ, cổng và mã của mã đó rồi làm theo [các bước ghép nối thủ công](remote-connection.md#section-2) trên điện thoại của bạn. Nếu nhà sản xuất hỗ trợ kết nối trực tiếp bằng địa chỉ và cổng IP, hãy làm theo các bước bên dưới.

Cài đặt có thể trông khác nhau tùy thuộc vào phiên bản Android của bạn. Sử dụng địa chỉ, cổng và mã ghép nối IP được hiển thị trên thiết bị bạn đang kết nối.

<a id="section-1"></a>

## Kết nối màn hình ô tô với điểm phát sóng của điện thoại

1. Bật điểm phát sóng Wi-Fi trên điện thoại của bạn.

2. Trong cài đặt mạng của màn hình ô tô, chọn điểm phát sóng, nhập mật khẩu và kết nối.


<a id="section-2"></a>

## Bật gỡ lỗi và kết nối

1. Làm theo hướng dẫn của nhà sản xuất để bật gỡ lỗi mạng cho kết nối trực tiếp.

2. Sau khi màn hình ô tô hiển thị trên điểm phát sóng của bạn, hãy tìm địa chỉ IP của nó trong cài đặt mạng. Sử dụng cổng trong cài đặt của màn hình hoặc hướng dẫn của nhà sản xuất. Cổng 5555 là phổ biến.

3. Trong adb toolbox, mở **Thiết bị (Devices)** và nhấn **Thêm thiết bị mới (Add new device)**. Chọn **Kết nối từ xa (Remote connection)** và **Phương pháp phổ quát (Universal method)**, sau đó nhấn **Tiếp tục (Continue)**.

4. Trong adb toolbox, tắt **Mã ghép nối**.

5. Nhập địa chỉ IP của màn hình ô tô và cổng kết nối.

   ![Sử dụng địa chỉ và cổng từ màn hình ô tô của riêng bạn.](../assets/tutorials/t20.webp)

   Sử dụng địa chỉ và cổng từ màn hình ô tô của riêng bạn.

6. Nhấn vào **Kết nối (Connect)**.

7. Nếu màn hình ô tô yêu cầu quyền gỡ lỗi, hãy chọn **Cho phép (Allow)** trên màn hình.

   Nếu nó vẫn không kết nối, hãy kiểm tra xem màn hình có còn trên điểm phát sóng của bạn không. Xác minh địa chỉ IP hiện tại của nó và cổng do nhà sản xuất cung cấp. Nếu quyền truy cập bị từ chối, hãy hỏi nhà sản xuất hoặc quản trị viên của bạn xem phương tiện này có sẵn tính năng gỡ lỗi hay không.


### Tùy chọn nhà phát triển vẫn bị thiếu sau khi nhấn vào số bản dựng

Một số phương tiện chạy HĐH ô tô Android yêu cầu nhà sản xuất cấp quyền truy cập vào tùy chọn Nhà phát triển.

1. Kiểm tra hướng dẫn của nhà sản xuất để xem liệu Tùy chọn nhà phát triển hoặc ADB có bị hạn chế trên kiểu máy của bạn hay không.
2. Nếu chỉ có nhân viên được ủy quyền mới có thể kích hoạt nó, hãy yêu cầu nhà sản xuất hoặc trung tâm dịch vụ được ủy quyền trợ giúp.

- [Android Tài liệu ô tô về các tùy chọn Nhà phát triển bị hạn chế](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Xác nhận kết nối

1. Trong adb toolbox, quay lại **Thiết bị (Devices)** và xác nhận màn hình ô tô hiển thị **Đã kết nối**.
2. Nhấn vào bánh răng bên cạnh màn hình ô tô và chọn **Chọn thiết bị này**. Đợi **Thiết bị được chọn**.
3. Mở **Thiết bị đầu cuối (Terminal)**. Trong **Danh sách thiết bị (Device list)**, hãy nhấn vào tên thiết bị hoặc chuyển sang tab của thiết bị nếu thiết bị đã mở. Chạy `pwd`. Nếu nó in đường dẫn thư mục, thậm chí chỉ `/`, thiết bị sẽ phản hồi.
4. Nếu lệnh không trả về kết quả nào, hãy xem [việc cần làm khi lệnh ADB không chạy](FAQ.md#faq-command-not-working).
