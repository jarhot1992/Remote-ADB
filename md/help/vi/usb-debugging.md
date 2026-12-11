<a id="tutorial-usb-debugging"></a>

# Kích hoạt tính năng gỡ lỗi USB trên Android

Tìm Số bản dựng, bật gỡ lỗi USB và cấp phép cho máy tính của bạn trên Android. Bao gồm ảnh chụp màn hình đầy đủ và các bản sửa lỗi cho các thiết bị trái phép hoặc bị thiếu.

[README](../../../README.md) · [Trung tâm trợ giúp](README.md) · [Câu hỏi thường gặp](FAQ.md) · [Hướng dẫn](tutorials.md) · [Languages](../README.md)

## Nội dung hướng dẫn

- [Trước khi bạn bắt đầu](#preparation-title)
- [Bật tùy chọn nhà phát triển](#enable-developer-options)
- [Bật gỡ lỗi USB](#turn-on-usb-debugging)
- [Kết nối và ủy quyền cho máy tính](#authorize-computer)
- [Xác minh kết nối USB](#connection-check)
- [Khắc phục sự cố gỡ lỗi USB](#troubleshoot-usb-debugging)

Để chạy các lệnh ADB từ máy tính, hãy bật gỡ lỗi USB trên điện thoại Android của bạn và cho phép máy tính đó kết nối.

<a id="preparation-title"></a>

## Trước khi bạn bắt đầu

- Cáp USB hỗ trợ truyền dữ liệu.
- Một chiếc điện thoại Android và một chiếc máy tính mà bạn tin tưởng.

<a id="enable-developer-options"></a>

## Bật tùy chọn nhà phát triển

1. Mở **Cài đặt → Giới thiệu về điện thoại** và tìm **Số bản dựng (Build number)**. Trên Samsung Galaxy, đi tới **Giới thiệu về điện thoại → Thông tin phần mềm → Số bản dựng**. Nếu menu trông khác, hãy tìm kiếm Cài đặt cho **Số bản dựng (Build number)**.

   ![Số bản dựng nằm gần cuối phần Giới thiệu về điện thoại.](../assets/tutorials/t2.webp)

   Số bản dựng nằm gần cuối phần Giới thiệu về điện thoại.

2. Nhấn vào **Số bản dựng (Build number)** bảy lần. Nhập mã PIN hoặc mật khẩu khóa màn hình của bạn nếu được nhắc. Khi Android xác nhận bạn là nhà phát triển, hãy quay lại Cài đặt.


- [Hướng dẫn của Android về các tùy chọn dành cho nhà phát triển](https://developer.android.com/studio/debug/dev-options) liệt kê vị trí Số bản dựng trên nhiều thiết bị hơn.

<a id="turn-on-usb-debugging"></a>

## Bật gỡ lỗi USB

1. Quay lại **Cài đặt (Settings)** và mở **Tùy chọn nhà phát triển (Developer options)**, thường là trong **Hệ thống (System)**. Nếu bạn không thấy nó ở đó, hãy tìm kiếm Cài đặt cho **Tùy chọn nhà phát triển (Developer options)**.

   ![Mở Tùy chọn nhà phát triển trong cài đặt Hệ thống.](../assets/tutorials/t3.webp)

   Mở Tùy chọn nhà phát triển trong cài đặt Hệ thống.

2. Cuộn đến **Gỡ lỗi** và bật **Gỡ lỗi USB (USB debugging)**. Nhấn **OK** nếu Android yêu cầu bạn xác nhận.

   ![Gỡ lỗi USB được bật trong tùy chọn Nhà phát triển.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Gỡ lỗi USB được bật trong tùy chọn Nhà phát triển.


<a id="authorize-computer"></a>

## Kết nối và ủy quyền cho máy tính

1. Mở khóa điện thoại và kết nối điện thoại với máy tính bằng cáp dữ liệu USB. Trên máy tính, khởi chạy **Open Wireless Debugging** hoặc chạy `adb devices` nếu bạn đã cài đặt ADB.

2. Khi **Cho phép gỡ lỗi USB?** xuất hiện trên điện thoại, hãy kiểm tra xem nó có dành cho máy tính bạn vừa kết nối hay không, sau đó nhấn **Cho phép (Allow)**. Lời nhắc bao gồm dấu vân tay RSA của máy tính.


<a id="connection-check"></a>

## Xác minh kết nối USB

1. Trong Open Wireless Debugging, tìm điện thoại của bạn trong **thiết bị USB**. Trạng thái **Sẵn sàng** xác nhận kết nối USB. Sau đó, bạn có thể [bật cổng ADB 5555 từ máy tính của mình](open-wireless-debugging.md#run-tool).

2. Nếu bạn đã cài đặt Công cụ nền tảng Android, hãy chạy `adb devices`. Nếu không tìm thấy lệnh, hãy mở một thiết bị đầu cuối trong thư mục Công cụ nền tảng. Chạy `.\adb.exe devices` trong Windows PowerShell hoặc `./adb devices` trên macOS hoặc Linux. Tìm số sê-ri điện thoại của bạn, theo sau là `device`. [Tham chiếu lệnh ADB](https://developer.android.com/tools/adb) giải thích danh sách thiết bị.


<a id="troubleshoot-usb-debugging"></a>

## Khắc phục sự cố gỡ lỗi USB


- **Công tắc bị thiếu hoặc chuyển sang màu xám.** Đảm bảo bật Tùy chọn nhà phát triển, sau đó [kiểm tra cài đặt cho nhãn hiệu hoặc hệ thống của thiết bị của bạn](device-debugging-restrictions.md#device-brands).
- **Không có lời nhắc ủy quyền nào xuất hiện.** Mở khóa điện thoại, mở ứng dụng dành cho máy tính để bàn và kết nối lại cáp. Trạng thái **Sẵn sàng** hoặc `device` có nghĩa là máy tính đã được cấp phép.
- **ADB hiển thị `unauthorized`.** Kiểm tra điện thoại và nhấn **Cho phép (Allow)**. Nếu ADB vẫn hiển thị `unauthorized`, hãy nhấn **Thu hồi ủy quyền gỡ lỗi USB (Revoke USB debugging authorizations)** trong tùy chọn Nhà phát triển, sau đó kết nối lại. Điều này thu hồi quyền truy cập gỡ lỗi USB cho mọi máy tính. Cho phép kết nối lại khi được nhắc.
- **Máy tính không phát hiện được điện thoại.** Thử cáp dữ liệu USB khác hoặc kết nối trực tiếp với cổng USB khác. Nếu nó vẫn không xuất hiện, [kiểm tra trình điều khiển và quyền của USB](open-wireless-debugging.md#computer-usb-problems).
