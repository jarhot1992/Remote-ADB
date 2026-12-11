<a id="tutorial-open-wireless-debugging"></a>

# Bật gỡ lỗi không dây từ máy tính

Sử dụng Open Wireless Debugging và cáp USB để bật cổng ADB 5555 trên điện thoại Android 5.0+ được hỗ trợ, sau đó kết nối trong adb toolbox.

[README](../../../README.md) · [Trung tâm trợ giúp](README.md) · [Câu hỏi thường gặp](FAQ.md) · [Hướng dẫn](tutorials.md) · [Languages](../README.md)

## Nội dung hướng dẫn

- [Trước khi bạn bắt đầu](#preparation-title)
- [Tải xuống và giải nén ứng dụng](#download)
- [Bật gỡ lỗi USB trên điện thoại](#prepare-phone)
- [Chạy Open Wireless Debugging](#run-tool)
- [Kết nối điện thoại trong adb toolbox](#connect-in-adb-toolbox)
  - [Kết nối điện thoại của riêng bạn](#connect-own-phone)
  - [Kết nối điện thoại khác](#connect-another-phone)
- [Xác nhận kết nối](#connection-check)
- [Các vấn đề thường gặp](#common-problems)
  - [Ứng dụng không mở hoặc điện thoại của bạn không được liệt kê](#computer-usb-problems)
  - [Không bật được gỡ lỗi không dây](#enable-problems)
  - [Đã bật gỡ lỗi nhưng kết nối không thành công hoặc bị ngắt](#connection-problems)
  - [Chromebook và Waydroid](#device-debugging-restrictions)

Kết nối điện thoại của bạn với máy tính bằng USB, sau đó sử dụng Open Wireless Debugging để bật cổng ADB `5555`. Sau đó, bạn có thể rút cáp và kết nối trong adb toolbox. Điện thoại của bạn phải chạy Android 5.0 trở lên và hỗ trợ gỡ lỗi USB.

1. [Chọn phiên bản cho máy tính](#download), sau đó tải và giải nén Open Wireless Debugging.

   [Tải xuống v1.0.6 từ GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Xem dự án GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Kết nối điện thoại bằng USB, sau đó [bật gỡ lỗi USB và ủy quyền cho máy tính của bạn](#prepare-phone).

3. Trong **Thiết bị USB**, đợi **Sẵn sàng**, chọn điện thoại của bạn và nhấp vào **Bật gỡ lỗi không dây**. Rút phích cắm khi ứng dụng xác nhận nó đang bật.

4. Trong adb toolbox, kết nối với [điện thoại của chính bạn](#connect-own-phone) hoặc [điện thoại khác](#connect-another-phone) trên cổng `5555`.


adb toolbox yêu cầu Android 7.0 trở lên. Đối với điện thoại Android 5 hoặc 6, hãy chạy adb toolbox trên điện thoại thứ hai và làm theo [các bước kết nối từ xa](#connect-another-phone).

<a id="preparation-title"></a>

## Trước khi bạn bắt đầu

- Có máy tính và cáp USB có thể truyền dữ liệu.
- Luôn mở khóa điện thoại để bạn có thể xem và phê duyệt lời nhắc gỡ lỗi USB.

<a id="download"></a>

## Tải xuống và giải nén ứng dụng

1. Chọn x64 cho Windows, Apple silicon hoặc Intel cho Mac và x64 hoặc ARM64 cho Linux. Giải nén mọi thứ trong tệp ZIP hoặc .tar.xz vào một thư mục.


[Tải xuống v1.0.6 từ GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Xem dự án GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

Tải xuống trang web v1.0.6

- [Tải xuống cho Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Dành cho PC x64 chạy Windows 10 hoặc 11. Trên Windows 11 ARM64, hãy thử chạy bản dựng này ở chế độ tương thích x64. · 17.0 MiB

  Sau khi giải nén, mở `Open Wireless Debugging.exe`

- [Tải xuống cho macOS (silicon Apple)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Dành cho máy Mac silicon Apple chạy macOS 12 trở lên. · 13.6 MiB

  Sau khi giải nén, mở `Open Wireless Debugging.app`

- [Tải xuống cho macOS (Intel)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Dành cho máy Mac Intel chạy macOS 12 trở lên. · 14.8 MiB

  Sau khi giải nén, mở `Open Wireless Debugging.app`

- [Tải xuống cho Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Yêu cầu máy tính để bàn Linux, GTK 3 và quyền truy cập các thiết bị USB. · 10.5 MiB

  Sau khi giải nén, mở `open-wireless-debugging`

- [Tải xuống cho Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Yêu cầu máy tính để bàn Linux, GTK 3 và quyền truy cập các thiết bị USB. · 9.2 MiB

  Sau khi giải nén, mở `open-wireless-debugging`

<a id="prepare-phone"></a>

## Bật gỡ lỗi USB trên điện thoại

1. Mở **Cài đặt → Giới thiệu về điện thoại** và tìm **Số bản dựng (Build number)**. Trên Samsung Galaxy, đi tới **Giới thiệu về điện thoại → Thông tin phần mềm → Số bản dựng**. Nếu menu trông khác, hãy tìm kiếm Cài đặt cho **Số bản dựng (Build number)**.

   ![Số bản dựng nằm gần cuối phần Giới thiệu về điện thoại.](../assets/tutorials/t2.webp)

   Số bản dựng nằm gần cuối phần Giới thiệu về điện thoại.

2. Nhấn vào **Số bản dựng (Build number)** bảy lần. Nhập mã PIN hoặc mật khẩu khóa màn hình của bạn nếu được nhắc. Khi Android xác nhận bạn là nhà phát triển, hãy quay lại Cài đặt.

3. Quay lại **Cài đặt (Settings)** và mở **Tùy chọn nhà phát triển (Developer options)**, thường là trong **Hệ thống (System)**. Nếu bạn không thấy nó ở đó, hãy tìm kiếm Cài đặt cho **Tùy chọn nhà phát triển (Developer options)**.

   ![Mở Tùy chọn nhà phát triển trong cài đặt Hệ thống.](../assets/tutorials/t3.webp)

   Mở Tùy chọn nhà phát triển trong cài đặt Hệ thống.

4. Cuộn đến **Gỡ lỗi** và bật **Gỡ lỗi USB (USB debugging)**. Nhấn **OK** nếu Android yêu cầu bạn xác nhận.

   ![Gỡ lỗi USB được bật trong tùy chọn Nhà phát triển.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Gỡ lỗi USB được bật trong tùy chọn Nhà phát triển.

5. Mở khóa điện thoại của bạn và kết nối nó với máy tính bằng cáp dữ liệu USB. Khởi chạy **Open Wireless Debugging** từ thư mục được giải nén.

6. Kiểm tra điện thoại của bạn để tìm **Cho phép gỡ lỗi USB?** và dấu vân tay RSA của máy tính. Nếu bạn nhận ra máy tính mình vừa kết nối, hãy nhấn **Cho phép (Allow)**.

   Nếu trước đây bạn đã cho phép máy tính này thì điện thoại có thể kết nối mà không hiển thị lại lời nhắc. Nếu ứng dụng không thể tìm thấy điện thoại của bạn hoặc vẫn yêu cầu ủy quyền, hãy xem [Sự cố máy tính hoặc USB](#computer-usb-problems).


- Nếu bạn vẫn đang chờ kết nối, [kiểm tra trạng thái thiết bị và ủy quyền USB](usb-debugging.md#connection-check).
- Nếu quá trình gỡ lỗi USB bị thiếu hoặc chuyển sang màu xám, hãy kiểm tra [hướng dẫn dành cho nhãn hiệu điện thoại hoặc hệ điều hành của bạn](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Chạy Open Wireless Debugging

1. Khởi chạy ứng dụng từ thư mục được giải nén. Trên Windows, mở `Open Wireless Debugging.exe`. Trên macOS, mở `Open Wireless Debugging.app`. Trên Linux, chạy `open-wireless-debugging`. Nếu điện thoại cần ủy quyền, [cho phép gỡ lỗi USB](#prepare-phone).

   ![Ứng dụng hiển thị “Cắm thiết bị Android của bạn” cho đến khi phát hiện kết nối USB.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   Ứng dụng hiển thị “Cắm thiết bị Android của bạn” cho đến khi phát hiện kết nối USB.

2. Tìm điện thoại trong **thiết bị USB**. Đợi **Sẵn sàng**, chọn hộp dành cho điện thoại đó và nhấp vào **Bật gỡ lỗi không dây**. Nếu có nhiều điện thoại được cắm vào, chỉ chọn điện thoại bạn muốn thiết lập.

   Nếu điện thoại không bao giờ hiển thị **Sẵn sàng**, hãy xem [Sự cố máy tính hoặc USB](#computer-usb-problems).

   ![Chọn hộp bên cạnh điện thoại của bạn, sau đó nhấp vào Bật gỡ lỗi không dây ở góc dưới bên phải.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Chọn hộp bên cạnh điện thoại của bạn, sau đó nhấp vào Bật gỡ lỗi không dây ở góc dưới bên phải.

3. Trong khi bạn nhìn thấy **Đang bật…**, hãy cắm cáp và chờ xác nhận.

   ![Đang bật… nghĩa là tính năng gỡ lỗi không dây đang được bật.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   Đang bật… nghĩa là tính năng gỡ lỗi không dây đang được bật.

4. Khi thông báo **Đã bật gỡ lỗi không dây** màu xanh lá cây xuất hiện bên cạnh điện thoại của bạn, hãy rút cáp ra. Một số phiên bản hiển thị **Đã bật gỡ lỗi không dây**.

   Tiếp theo, sử dụng adb toolbox để [kết nối điện thoại của chính bạn](#connect-own-phone) hoặc [kết nối điện thoại khác](#connect-another-phone).

   ![Địa chỉ và cổng IP của điện thoại xuất hiện bên dưới thông báo màu xanh lục.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   Địa chỉ và cổng IP của điện thoại xuất hiện bên dưới thông báo màu xanh lục.


<a id="connect-in-adb-toolbox"></a>

## Kết nối điện thoại trong adb toolbox


<a id="connect-own-phone"></a>

### Kết nối điện thoại của riêng bạn

1. Mở adb toolbox trên điện thoại bạn vừa thiết lập. Trong **Thiết bị (Devices)**, nhấn **Thêm thiết bị mới (Add new device)** và chọn **Kết nối cục bộ (Local connection)**.

2. Chọn **Phương pháp chung (Universal method)**, sau đó nhấn **Tiếp tục (Continue)**. Nếu bạn thấy lời nhắc **Bắt đầu**, hãy nhấn vào **OK** rồi cuộn trở lại đầu trang. Tắt **Mã ghép nối**.

3. Nhập `127.0.0.1` làm địa chỉ và `5555` làm cổng kết nối, sau đó nhấn **Kết nối (Connect)**. Wi-Fi không cần thiết cho kết nối này với điện thoại của bạn.


<a id="connect-another-phone"></a>

### Kết nối điện thoại khác

1. Kết nối cả hai điện thoại với cùng một mạng Wi-Fi.

2. Lưu ý địa chỉ IP của điện thoại kia trong ứng dụng máy tính. Nếu nó không hiển thị ở đó, hãy kiểm tra cài đặt Wi-Fi trên điện thoại đó.

3. Mở adb toolbox trên điện thoại của bạn. Trong **Thiết bị (Devices)**, nhấn **Thêm thiết bị mới (Add new device)** và chọn **Kết nối từ xa (Remote connection)**.

4. Chọn **Phương pháp chung (Universal method)**, sau đó nhấn **Tiếp tục (Continue)**. Nếu bạn thấy lời nhắc **Bắt đầu**, hãy nhấn vào **OK** rồi cuộn trở lại đầu trang. Tắt **Mã ghép nối**.

5. Trong **địa chỉ hoặc miền IP**, hãy nhập địa chỉ IP mà bạn đã ghi chú. Nhập `5555` vào **Cổng kết nối (Connection port)**, sau đó nhấn **Kết nối (Connect)**. Ảnh chụp màn hình sử dụng `192.0.2.10:5555` làm ví dụ. Sử dụng địa chỉ IP thực tế của điện thoại bạn đang kết nối.

   ![Nhập địa chỉ IP của điện thoại kia và sử dụng 5555 cho cổng kết nối.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Nhập địa chỉ IP của điện thoại kia và sử dụng 5555 cho cổng kết nối.


<a id="connection-check"></a>

## Xác nhận kết nối

1. Quay lại **Thiết bị (Devices)** và kiểm tra xem điện thoại có hiển thị **Đã kết nối** hay không.

2. Nhấn vào bánh răng bên cạnh điện thoại và chọn **Chọn thiết bị này**. Khi **Thiết bị được chọn** xuất hiện, hãy mở Terminal.

3. Mở **Thiết bị đầu cuối (Terminal)**. Trong **Danh sách thiết bị (Device list)**, hãy nhấn vào tên thiết bị hoặc chuyển sang tab của thiết bị nếu thiết bị đã mở. Chạy `pwd`. Nếu nó in đường dẫn thư mục, thậm chí chỉ `/`, thiết bị sẽ phản hồi.

   Nếu lệnh không trả về kết quả nào, hãy xem [việc cần làm khi lệnh ADB không chạy](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Các vấn đề thường gặp


<a id="computer-usb-problems"></a>

### Ứng dụng không mở hoặc điện thoại của bạn không được liệt kê

#### Máy Mac của bạn không thể xác minh nhà phát triển ứng dụng

1. Hãy thử mở ứng dụng một lần. Sau đó đi tới **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, nhấp vào **Vẫn mở** và xác nhận. Nếu máy Mac của bạn được cơ quan hoặc trường học quản lý, hãy liên hệ với quản trị viên của bạn.

- [Hướng dẫn mở ứng dụng trên máy Mac của Apple](https://support.apple.com/102445)

#### Điện thoại bị thiếu trong danh sách hoặc vẫn cần quyền gỡ lỗi USB

1. Mở khóa điện thoại và kiểm tra xem **USB debug (USB debugging)** đã bật chưa. Nếu bạn thấy **Cho phép gỡ lỗi USB?**, hãy nhấn **Cho phép (Allow)**.
2. Nếu điện thoại vẫn không xuất hiện, hãy rút cáp và kết nối lại. Hãy thử cáp dữ liệu khác hoặc cổng USB nếu cần.


#### Windows vẫn không thấy điện thoại hoặc Linux báo lỗi quyền USB

1. Trên Windows, cài đặt [trình điều khiển USB từ nhà sản xuất điện thoại](https://developer.android.com/studio/run/oem-usb). Windows trên ARM cần trình điều khiển hỗ trợ ARM64.
2. Nếu gặp lỗi quyền truy cập USB trên Linux, hãy làm theo [hướng dẫn thiết lập gỡ lỗi USB của Android](https://developer.android.com/studio/run/device#setting-up) để cấp cho tài khoản máy tính quyền truy cập thiết bị USB.
3. Sau khi cài trình điều khiển hoặc sửa quyền truy cập, hãy cắm lại cáp USB và mở lại ứng dụng.


#### Danh sách liên tục làm mới hoặc điện thoại biến mất

1. Đóng các công cụ khác đang dùng ADB trên máy tính, rồi mở lại Open Wireless Debugging. Nếu kết nối vẫn liên tục bị ngắt, hãy cập nhật công cụ gỡ lỗi trên máy tính.


<a id="samsung-older-adb-detection"></a>

#### Phiên bản ADB cũ không tìm thấy điện thoại Samsung

1. Nếu công cụ gỡ lỗi trên máy tính đi kèm ADB, hãy cập nhật công cụ đó trước. Nếu đã cài riêng Google Platform-Tools, hãy cập nhật lên phiên bản 36.0.2 trở lên.

- [Ghi chú phát hành Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Không bật được gỡ lỗi không dây

#### Không thể sử dụng nút bật

1. Nếu thấy **Đang bật… (Enabling…)**, hãy đợi quá trình hoàn tất. Nếu vẫn không nhấn được nút, hãy kiểm tra xem bạn đã chọn điện thoại có trạng thái **Sẵn sàng (Ready)** hay chưa.


#### Thiết lập thất bại sau khi nhấn Enable wireless debugging

1. Đọc lỗi bên cạnh thiết bị. Nếu lỗi là **Chưa được cấp quyền (Unauthorized)**, hãy xem lời nhắc gỡ lỗi trên điện thoại và nhấn **Cho phép (Allow)**. Nếu kết nối đã bị ngắt, hãy cắm lại cáp USB.
2. Nhấn **Thử lại (Retry)** bên cạnh thiết bị. Nếu nhiều điện thoại bị lỗi, hãy nhấn **Thử lại các thiết bị bị lỗi (Retry failed devices)** để thử lại cùng lúc.
3. Nếu điện thoại chạy Android 11 trở lên và có **Gỡ lỗi không dây (Wireless debugging)** trong Cài đặt, bạn cũng có thể [ghép đôi ngay trên điện thoại](local-connection.md).


<a id="connection-problems"></a>

### Đã bật gỡ lỗi nhưng kết nối không thành công hoặc bị ngắt

#### Máy tính báo thành công nhưng adb toolbox không kết nối được

1. Với chính điện thoại đang dùng, hãy kiểm tra địa chỉ và cổng theo [các bước kết nối cục bộ](#connect-own-phone). Đảm bảo **Mã ghép đôi (Pairing code)** đã tắt.
2. Với điện thoại khác, hãy đối chiếu địa chỉ IP và cổng với [các bước kết nối từ xa](#connect-another-phone). Kết nối hai điện thoại vào cùng mạng Wi-Fi. Mạng khách có thể chặn kết nối giữa các thiết bị.


<a id="after-restart"></a>

#### Điện thoại đã khởi động lại hoặc đổi mạng Wi-Fi

1. Sau khi khởi động lại, thông thường bạn cần kết nối lại điện thoại qua USB và [bật lại gỡ lỗi không dây](#run-tool) trong ứng dụng máy tính.
2. Nếu chỉ đổi mạng Wi-Fi, hãy kết nối hai điện thoại vào cùng mạng rồi kết nối lại bằng địa chỉ IP mới của điện thoại kia và cổng cũ. Miễn là cổng cố định vẫn hoạt động, bạn có thể kết nối lại mà không cần dùng máy tính.


<a id="device-debugging-restrictions"></a>

### Chromebook và Waydroid

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Mục “Phát triển ứng dụng Android” (Develop Android apps) biến mất sau khi cập nhật Chromebook

1. Kiểm tra các bản cập nhật trong **Cài đặt → Giới thiệu về ChromeOS**. Sau đó tìm **Phát triển ứng dụng Android** trong cài đặt môi trường phát triển Linux.


<a id="managed-chromebook-adb"></a>

#### ADB không khả dụng trên Chromebook được quản lý

1. Nếu Chromebook của bạn được quản lý bởi trường học hoặc công ty, hãy hỏi quản trị viên của bạn xem có thể bật tính năng gỡ lỗi ADB hay không.

- [Hạn chế gỡ lỗi ChromeOS ADB](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Một máy tính khác không thể tìm thấy Chromebook qua USB

1. Kiểm tra danh sách kiểu máy được hỗ trợ để xem Chromebook của bạn có hỗ trợ gỡ lỗi USB hay không và sử dụng cổng nào. Để kết nối mạng, hãy làm theo các bước gỡ lỗi mạng ChromeOS.

- [Danh sách các mô hình và cổng gỡ lỗi USB của Chrome](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [Hướng dẫn gỡ lỗi mạng ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### Máy tính kết nối được với Waydroid nhưng điện thoại thì không

1. Với mạng mặc định của Waydroid, điện thoại không thể truy cập địa chỉ IP do Waydroid hiển thị. Trên máy tính Linux chạy Waydroid, hãy làm theo [các bước kết nối chính thức](https://docs.waydro.id/faq/using-adb-with-waydroid).

- [Hướng dẫn kết nối Waydroid ADB chính thức](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Nếu thiếu quá trình gỡ lỗi hoặc ghép nối không thành công, hãy tra cứu [Vấn đề về quyền và kết nối ADB](device-debugging-restrictions.md) cho kiểu máy của bạn.
- Nếu Android từ chối lệnh sau khi bạn kết nối, hãy xem [những điều cần kiểm tra khi bạn bị từ chối Quyền](FAQ.md#faq-permission-denied).
