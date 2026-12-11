<a id="faq"></a>

# Câu hỏi thường gặp

[README](../../../README.md) · [Trung tâm trợ giúp](README.md) · [Hướng dẫn](tutorials.md) · [Languages](../README.md)

## danh mục câu hỏi thường gặp

- [Kết nối và ghép nối](#faq-group-connection-and-pairing)
- [Sự cố kết nối](#faq-group-connection-troubleshooting)
- [Sự cố về ứng dụng và công cụ](#faq-group-app-and-tool-troubleshooting)
- [Lệnh và quyền](#faq-group-commands-and-permissions)
- [Phục hồi dữ liệu](#faq-group-data-recovery)
- [Sử dụng các công cụ](#faq-group-features-and-learning)
- [Quyền riêng tư và bảo mật](#faq-group-privacy-and-security)

[Khắc phục sự cố về quyền và kết nối ADB](device-debugging-restrictions.md)

Tìm thiết bị của bạn theo nhãn hiệu hoặc kiểu máy hoặc khắc phục lỗi bạn nhìn thấy. Nhận trợ giúp về các vấn đề thiếu công tắc gỡ lỗi, ghép nối không thành công, mất kết nối và lỗi cấp phép.

<a id="faq-group-connection-and-pairing"></a>

## Kết nối và ghép nối

<a id="faq-connection-methods"></a>

### Bạn muốn kết nối thiết bị nào?

Trong adb toolbox, mở **Thiết bị → Thêm thiết bị mới**. Chọn **Kết nối cục bộ (Local connection)** để kết nối điện thoại chạy adb toolbox. Chọn **Kết nối từ xa (Remote connection)** cho một thiết bị khác. Nếu bạn chọn thiết lập gỡ lỗi không dây từ máy tính, hãy chuẩn bị sẵn máy tính và cáp dữ liệu USB.

#### Kết nối điện thoại của riêng bạn · Kết nối cục bộ

Trong adb toolbox, nhấn **Thêm thiết bị mới (Add new device)**, sau đó chọn **Kết nối cục bộ (Local connection)**.

[Kết nối điện thoại của riêng bạn](local-connection.md#section-1)

##### Shizuku · Được đề xuất

Trên điện thoại có **Gỡ lỗi không dây (Wireless debugging)** (Android 11 trở lên), hãy mở hộp thoại ghép nối và nhập mã của nó vào thông báo adb toolbox trên cùng điện thoại đó.

[Xem cách ghép nối trên điện thoại của bạn](https://youtube.com/shorts/5k7PbHxuu_8)

##### Phương pháp phổ quát

Nhập địa chỉ và cổng hiển thị trên điện thoại của bạn. Nếu bạn ghép nối thủ công, hãy luôn mở Cài đặt và adb toolbox ở chế độ chia đôi màn hình.

[Xem hướng dẫn kết nối cục bộ](https://youtube.com/shorts/ePioznkFEVg)

##### Phương thức đầu cuối

Nhập lệnh ADB trong thiết bị đầu cuối adb toolbox để kết nối với điện thoại này.

[Xem cách kết nối cục bộ từ thiết bị đầu cuối](https://youtube.com/shorts/PPmwlESYqkw)

#### Kết nối thiết bị khác · Kết nối từ xa

Đặt điện thoại của bạn và điện thoại, máy tính bảng hoặc TV khác trên cùng một mạng Wi-Fi. Để màn hình ô tô Android hỗ trợ gỡ lỗi mạng, hãy làm theo các bước điểm phát sóng trong hướng dẫn màn hình ô tô.

[Kết nối điện thoại hoặc máy tính bảng khác](remote-connection.md#section-1)

[Kết nối Android TV hoặc hộp phát trực tuyến](android-tv.md#section-1)

[Kết nối màn hình ô tô Android](automotive.md#section-1)

##### Phương pháp phổ quát · Được đề xuất

Nhập địa chỉ và cổng kết nối của thiết bị kia. Nếu nó yêu cầu ghép nối, hãy nhập cả cổng và mã ghép nối của nó.

[Xem hướng dẫn kết nối từ xa](https://youtube.com/shorts/zF-EuqXL35c)

##### Phương thức đầu cuối

Nhập lệnh ADB trong thiết bị đầu cuối adb toolbox để kết nối với thiết bị khác.

[Xem cách kết nối từ xa từ thiết bị đầu cuối](https://youtube.com/shorts/07cEMJ6YHII)

#### Bật gỡ lỗi không dây từ máy tính

Thiết lập máy tính hoạt động trên Android 5.0 trở lên, bao gồm Android 11 trở lên. Điện thoại của bạn cần hỗ trợ ADB và cho phép bạn bật gỡ lỗi USB. Bật **Gỡ lỗi USB (USB debugging)**, cắm điện thoại vào máy tính bằng cáp dữ liệu USB và nhấn **Cho phép (Allow)** trên điện thoại nếu được nhắc. Sau khi máy tính cho biết tính năng gỡ lỗi không dây đang bật, hãy rút cáp và chọn **Phương pháp chung (Universal method)** trong adb toolbox. Để kết nối điện thoại Android 5 hoặc 6, hãy chạy adb toolbox trên một điện thoại riêng với Android 7.0 trở lên.

[Xem cách bật gỡ lỗi không dây từ máy tính](open-wireless-debugging.md#download)

Đối với **Gỡ lỗi không dây (Wireless debugging)** tích hợp của Android, hãy lấy địa chỉ IP và **Cổng kết nối (Connection port)** từ màn hình chính. Mở **Ghép nối thiết bị với mã ghép nối (Pair device with pairing code)** để tìm **Cổng ghép nối (Pairing port)** và mã gồm sáu chữ số.

**Không thể tìm thấy Gỡ lỗi không dây?** Trước tiên hãy xem trong **Tùy chọn nhà phát triển (Developer options)**. Nếu điện thoại không có nút chuyển đó, hãy thử bật gỡ lỗi không dây từ máy tính. Đối với TV, hãy kiểm tra hướng dẫn Android TV để xem liệu nó có hỗ trợ gỡ lỗi mạng hay không.

**Đã ghép nối nhưng không thể kết nối?** Nếu bạn đang sử dụng tính năng gỡ lỗi không dây tích hợp của Android, hãy đảm bảo tính năng này vẫn bật và kiểm tra cổng kết nối hiện tại trên màn hình chính. Khi kết nối hai thiết bị, hãy đặt chúng trên cùng một mạng Wi-Fi. Nếu bạn đang sử dụng mạng khách chặn kết nối giữa các thiết bị, hãy thử mạng Wi-Fi chính của bạn.

<a id="faq-connection-setup"></a>

### Tôi cần những gì để kết nối một thiết bị?

Tìm **Gỡ lỗi không dây (Wireless debugging)** trên thiết bị bạn muốn kết nối. Đối với điện thoại, máy tính bảng hoặc TV khác, hãy đặt cả hai thiết bị trên cùng một mạng Wi-Fi. Nếu bạn đang kết nối màn hình ô tô thông qua điểm phát sóng của điện thoại, hãy làm theo hướng dẫn về màn hình ô tô.

**Ghép nối không cần máy tính.** Sử dụng điện thoại chạy Android 11 trở lên có **Gỡ lỗi không dây (Wireless debugging)**. Kết nối nó với Wi-Fi trước khi bật gỡ lỗi.

Đối với điện thoại của bạn, hãy xem [cách bật Gỡ lỗi không dây](local-connection.md#section-1).

Đối với điện thoại hoặc máy tính bảng khác, hãy xem [cách thiết lập gỡ lỗi trên thiết bị đó](remote-connection.md#section-1).

**Thiết lập từ máy tính.** Bạn sẽ cần một máy tính và cáp USB có thể truyền dữ liệu. Phương pháp này hoạt động trên các thiết bị Android được hỗ trợ chạy Android 5.0 trở lên.

Thực hiện theo [các bước gỡ lỗi USB](open-wireless-debugging.md#prepare-phone) để kết nối điện thoại với máy tính của bạn và cho phép gỡ lỗi. Bật gỡ lỗi không dây trong ứng dụng máy tính, sau đó [nhập địa chỉ và cổng vào adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Màn hình TV hoặc ô tô.** Kiểm tra xem thiết bị có hỗ trợ ADB hay không, sau đó làm theo hướng dẫn của thiết bị. Chỉ riêng công tắc **Gỡ lỗi USB (USB debugging)** không đảm bảo rằng thiết bị chấp nhận kết nối mạng.

[Kết nối Android TV](android-tv.md#section-1)

[Kết nối màn hình ô tô Android](automotive.md)

<a id="faq-local-connection"></a>

### Làm cách nào để kết nối điện thoại của tôi?

Nếu điện thoại của bạn hỗ trợ ADB, bạn có thể sử dụng máy tính để bật cổng 5555 mà không cần mã ghép nối. Tính năng này hoạt động trên Android 5.0 trở lên, bao gồm Android 11 trở lên. Nếu điện thoại của bạn có nút chuyển **Gỡ lỗi không dây (Wireless debugging)**, bạn cũng có thể ghép nối ngay trên điện thoại.

#### Trên điện thoại có tính năng gỡ lỗi không dây

1. Mở **Thiết bị (Devices)** trong adb toolbox và nhấn **Thêm thiết bị mới (Add new device)**.
2. Chọn **Kết nối cục bộ → Shizuku**, sau đó nhấn **Tiếp tục (Continue)**.

Sử dụng [hướng dẫn kết nối điện thoại của riêng bạn](local-connection.md) để bật gỡ lỗi, cho phép truy cập và nhập mã ghép nối.

**Thiết lập từ máy tính.** Trước tiên hãy làm theo [hướng dẫn thiết lập máy tính](open-wireless-debugging.md#download). Trên Android 7.0 trở lên, hãy làm theo [các bước kết nối cục bộ](open-wireless-debugging.md#connect-own-phone) sau khi thiết lập. Đối với điện thoại chạy Android 5 hoặc 6, [kết nối từ xa](open-wireless-debugging.md#connect-another-phone) từ một điện thoại khác.

Nếu điện thoại đã được ghép nối nhưng không kết nối, hãy kiểm tra xem **Thiết bị (Devices)** có hiển thị **Chế độ ghép nối** hoặc **Chế độ không dây TCP/IP** dưới tên của điện thoại hay không. Sau đó làm theo [các bước kết nối lại cho điện thoại của bạn](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Tôi có thể kết nối điện thoại của mình mà không cần máy tính không?

Có, nếu nó chạy Android 11 trở lên và có **Gỡ lỗi không dây (Wireless debugging)**.

1. Kết nối điện thoại của bạn với Wi-Fi.
2. Làm theo [các bước ghép nối cho điện thoại của bạn](local-connection.md).

Trên Android 10 trở về trước hoặc khi thiếu nút chuyển **Gỡ lỗi không dây (Wireless debugging)**, thông thường bạn sẽ cần máy tính để thiết lập. Thực hiện theo [các bước thiết lập máy tính](open-wireless-debugging.md#prepare-phone). Sau khi máy tính xác nhận đã bật gỡ lỗi, hãy rút cáp và kết nối từ adb toolbox.

Nếu cổng cố định 5555 vẫn hoạt động, [nhập địa chỉ và cổng vào adb toolbox](open-wireless-debugging.md#connect-own-phone) để kết nối lại. Sau khi điện thoại khởi động lại, thông thường bạn sẽ cần bật lại cổng cố định.

<a id="faq-wireless-pairing-code"></a>

### Tôi có thể tìm mã ghép nối không dây ở đâu và nhập mã đó ở đâu?

Trên thiết bị bạn muốn kết nối, hãy đi tới **Tùy chọn nhà phát triển → Gỡ lỗi không dây → Ghép nối thiết bị với mã ghép nối** để xem mã gồm sáu chữ số. Để ghép nối điện thoại của bạn với **Shizuku**, hãy mở thông báo **Ghép nối không dây** và nhấn vào **Nhập mã ghép nối**. Đối với điện thoại hoặc máy tính bảng khác, hãy để lại mã trên màn hình và nhập mã đó vào adb toolbox trên điện thoại của bạn.

Nếu máy tính đã xác nhận rằng tính năng gỡ lỗi không dây đang bật, hãy tắt **Mã ghép nối** trong adb toolbox. Sử dụng địa chỉ và cổng từ [các bước kết nối](open-wireless-debugging.md#connect-in-adb-toolbox).

[Nhập mã từ bảng thông báo](local-connection.md#section-2)

Đối với điện thoại hoặc máy tính bảng khác, [nhập chi tiết ghép nối theo cách thủ công](remote-connection.md#section-2).

Để ghép nối thủ công trên điện thoại của bạn, hãy đặt Cài đặt và adb toolbox ở chế độ chia đôi màn hình. Nếu điện thoại của bạn không hỗ trợ chia đôi màn hình, hãy sử dụng thông báo để ghép nối.

Nếu bạn đang sử dụng hai điện thoại, hãy để hộp thoại ghép nối mở trên điện thoại kia trong khi bạn điền vào biểu mẫu adb toolbox trên điện thoại của bạn.

#### Ghép nối điện thoại của bạn ở chế độ chia đôi màn hình

1. Trong adb toolbox, chọn **Kết nối cục bộ → Phương thức chung**, sau đó nhấn **Tiếp tục (Continue)**.
2. Bật **Mã ghép nối** và tắt **Bật TCP/IP 5555 (được khuyến nghị)**. Sử dụng cổng kết nối từ màn hình **Gỡ lỗi không dây (Wireless debugging)** chính.
3. Đặt Cài đặt và adb toolbox ở chế độ chia đôi màn hình để cả hai vẫn hiển thị.
4. Trên màn hình **Gỡ lỗi không dây (Wireless debugging)** chính của điện thoại, hãy lưu ý địa chỉ IP và cổng kết nối.
5. Mở hộp thoại ghép nối, ghi lại cổng và mã ghép nối rồi để hộp thoại mở.
6. Trong adb toolbox, nhập địa chỉ IP, cổng kết nối, cổng ghép nối và mã. Luôn mở hộp thoại ghép nối trong Cài đặt.
7. Nhấn vào **Ghép nối** và đợi **Thiết bị được ghép nối. Bây giờ bạn có thể kết nối.** Sau đó nhấn **Kết nối (Connect)**.

Việc mở lại hộp thoại ghép nối có thể thay đổi mã và cổng ghép nối. Sử dụng các số trong hộp thoại mở.

<a id="faq-wireless-pairing-port"></a>

### Tôi phải nhập cổng nào khi ghép nối?

Trong adb toolbox, điền vào **Cổng kết nối (Connection port)** bằng số sau dấu hai chấm trên màn hình **Gỡ lỗi không dây (Wireless debugging)** chính. Đối với **Cổng ghép nối (Pairing port)**, hãy sử dụng số sau dấu hai chấm trong hộp thoại **Ghép nối thiết bị với mã ghép nối (Pair device with pairing code)**.

Cổng kết nối có thể thay đổi nếu bạn tắt và bật Gỡ lỗi không dây. Khi kết nối lại, hãy sử dụng cổng hiển thị trên màn hình chính ngay bây giờ.

**Sử dụng cổng cố định 5555?** Nếu cổng đã được bật, hãy nhập `5555` trong **Cổng kết nối (Connection port)** và tắt **Mã ghép nối**. Xem [ví dụ về địa chỉ](open-wireless-debugging.md#connect-in-adb-toolbox).

Đối với điện thoại hoặc máy tính bảng khác, hãy xem [ví dụ về biểu mẫu ghép nối](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Sự cố kết nối

<a id="faq-connection-troubleshooting"></a>

### Tại sao thiết bị của tôi không kết nối sau khi ghép nối hoặc hiển thị trên USB?

Nếu thiết bị được ghép nối nhưng không kết nối, hãy mở màn hình **Gỡ lỗi không dây (Wireless debugging)** chính trên thiết bị đó. Nhập địa chỉ IP hiện tại và cổng kết nối vào adb toolbox và nhấn **Kết nối (Connect)**. Bạn chỉ cần ghép nối lại nếu ghép nối cũ không còn hoạt động.

**Máy tính không phát hiện được điện thoại của bạn qua USB?** Mở khóa điện thoại, bật **Gỡ lỗi USB (USB debugging)** và nhấn **Cho phép (Allow)** nếu được nhắc. Kết nối lại nó bằng cáp dữ liệu USB. Nếu nó vẫn bị thiếu trong danh sách, hãy xem [Kiểm tra cáp, trình điều khiển và quyền USB](open-wireless-debugging.md#computer-usb-problems).

#### Thiết bị sẽ không kết nối

1. Nếu bạn sử dụng tính năng gỡ lỗi không dây tích hợp của Android, hãy đảm bảo rằng công tắc vẫn bật. Nếu bạn sử dụng cổng cố định 5555, thông thường bạn sẽ cần bật lại cổng này sau khi khởi động lại điện thoại.
2. Đối với điện thoại, máy tính bảng hoặc TV khác, hãy kết nối cả hai thiết bị với cùng một mạng Wi-Fi. Chuyển đổi mạng nếu máy khách Wi-Fi của bạn chặn kết nối giữa các thiết bị.
3. Để gỡ lỗi không dây tích hợp của Android, hãy kiểm tra địa chỉ và cổng kết nối IP trên màn hình **Gỡ lỗi không dây (Wireless debugging)** chính của thiết bị. Đối với cổng cố định 5555, hãy kiểm tra chúng dựa trên [các bước kết nối cổng cố định](open-wireless-debugging.md#connect-in-adb-toolbox).

**Bạn muốn thiết lập từ máy tính?** Trên điện thoại được hỗ trợ chạy Android 5.0 trở lên, bao gồm Android 11 trở lên, [bật gỡ lỗi không dây từ máy tính](open-wireless-debugging.md#prepare-phone).

**Máy tính có xác nhận rằng tính năng gỡ lỗi đang bật không?** Bạn có thể bỏ qua việc ghép nối. Kiểm tra loại kết nối, địa chỉ IP và cổng theo [các bước trong adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Công tắc đã tắt hoặc quá trình gỡ lỗi USB dừng ở chế độ chỉ sạc?** Kiểm tra [cài đặt gỡ lỗi USB cho kiểu máy của bạn](device-debugging-restrictions.md#usb-debugging).

Nếu bạn cần ghép nối lại, hãy làm theo các bước dành cho thiết bị của bạn.

Điện thoại của bạn: [ghép nối thông qua thông báo](local-connection.md#section-2).

Điện thoại hoặc máy tính bảng khác: [ghép nối thủ công](remote-connection.md#section-2).

Nếu điện thoại của bạn vẫn được ghép nối, hãy làm theo [các bước kết nối lại](local-connection.md#connection-check).

#### Thiết bị kết nối nhưng một công cụ hiển thị lỗi

1. Trong **Thiết bị (Devices)**, nhấn vào bánh răng bên cạnh thiết bị và chọn **Ngắt kết nối**.
2. Kết nối lại, sau đó mở lại menu bánh răng và chọn **Chọn thiết bị này**.
3. Mở lại công cụ báo lỗi.

Nếu lỗi tái diễn, hãy kiểm tra bản cập nhật nơi bạn đã tải xuống ứng dụng, sau đó mở lại. Nếu bạn đã cài đặt nó từ Google Play, hãy kiểm tra [danh sách adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

Việc gỡ cài đặt có thể xóa dữ liệu được lưu trữ trong ứng dụng. Trước khi cài đặt lại, hãy lưu các tệp và cài đặt bạn cần và đảm bảo rằng bản tải xuống ban đầu vẫn có sẵn.

<a id="faq-unauthorized-device"></a>

### Tại sao ADB lại nói “trái phép”?

Nếu ADB hiển thị `unauthorized` hoặc đề cập đến `$ADB_VENDOR_KEYS` thì điện thoại bạn đang kết nối thường không được cấp phép ADB. Để gỡ lỗi USB hoặc cổng cố định, hãy mở khóa điện thoại và nhấn **Cho phép (Allow)** khi được nhắc. Nếu bạn ghép nối bằng mã, hãy xóa ghép nối cũ trên điện thoại đó và ghép nối lại.

1. Mở khóa điện thoại bạn muốn kết nối. Nếu nó được cắm bởi USB, hãy khởi chạy **Open Wireless Debugging** trên máy tính. Nếu bạn đang sử dụng cổng cố định, hãy nhấn **Kết nối (Connect)** trong adb toolbox.
2. Nhấn **Cho phép (Allow)** khi điện thoại yêu cầu cho phép gỡ lỗi. Đối với kết nối cổng cố định, hãy kiểm tra xem thiết bị hiện có hiển thị **Đã kết nối** trong adb toolbox hay không.

Nếu bạn vẫn thấy “Không được phép” sau khi ghép nối không dây, hãy mở **Gỡ lỗi không dây (Wireless debugging)** trên điện thoại bạn muốn kết nối, quên ghép nối adb toolbox và ghép nối lại.

Điện thoại của bạn: [ghép nối thông qua thông báo](local-connection.md#section-2).

Điện thoại hoặc máy tính bảng khác: [ghép nối thủ công](remote-connection.md#section-2).

Nếu thiết bị vẫn hiển thị là trái phép, bạn có thể đặt lại khóa ADB trong adb toolbox. Bạn có thể cần phải cấp quyền lại cho các thiết bị khác vào lần tiếp theo bạn kết nối với chúng.

#### Đặt lại phím ADB

1. Trong cài đặt adb toolbox, nhấn **Đặt lại phím ADB**.
2. Ghép nối lại hoặc cho phép kết nối trên điện thoại khi được nhắc.

<a id="faq-pairing-client-error"></a>

### Điều gì sẽ xảy ra nếu adb toolbox không thể khởi động ứng dụng khách ghép nối?

Trên điện thoại bạn muốn kết nối, hãy mở **Gỡ lỗi không dây → Ghép nối thiết bị với mã ghép nối**. Để hộp thoại mở.

1. Đối với điện thoại khác, đặt cả hai điện thoại trên cùng một mạng Wi-Fi.
2. Trên điện thoại bạn muốn kết nối, hãy tắt và bật **Gỡ lỗi không dây (Wireless debugging)**, sau đó nhấn **Ghép nối thiết bị với mã ghép nối (Pair device with pairing code)**.
3. Tiếp tục mở hộp thoại rồi thử lại bằng cách sử dụng cổng ghép nối và mã mà nó hiển thị ngay bây giờ.

#### Không có thông báo ghép nối trên điện thoại của bạn

1. Cho phép thông báo từ adb toolbox trong Cài đặt Android.
2. Quay lại hướng dẫn kết nối trong ứng dụng và nhấn **Kết nối (Connect)**.

Bạn cũng có thể chọn **Phương thức chung (Universal method)** và [nhập chi tiết ghép nối theo cách thủ công](#faq-wireless-pairing-code).

Nếu ghép nối vẫn không thành công, hãy kiểm tra bản cập nhật nơi bạn đã tải xuống ứng dụng, sau đó mở lại và thử lại. Nếu bạn đã cài đặt nó từ Google Play, hãy kiểm tra [danh sách adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). [Hướng dẫn ghép nối không dây Android](https://developer.android.com/tools/adb#wireless)

Điện thoại của bạn: [ghép nối thông qua thông báo](local-connection.md#section-2).

Điện thoại hoặc máy tính bảng khác: [ghép nối thiết bị kia theo cách thủ công](remote-connection.md#section-2).

Nếu mã không thành công ngay khi bạn nhập hoặc ứng dụng tiếp tục tìm kiếm dịch vụ ghép nối, hãy làm theo [các bước khắc phục sự cố ghép nối không dây](device-debugging-restrictions.md#wireless-pairing).

Nếu bạn có máy tính, bạn cũng có thể [thiết lập gỡ lỗi không dây qua USB](open-wireless-debugging.md#prepare-phone) trên điện thoại được hỗ trợ chạy Android 5.0 trở lên. Sau khi bật, hãy kết nối từ adb toolbox mà không cần ghép nối lại.

<a id="faq-adb-server"></a>

### Điều gì sẽ xảy ra nếu dịch vụ ADB không khởi động hoặc ngừng phản hồi?

1. Trong adb toolbox, mở **Thiết bị (Devices)** và nhấn **Khởi động lại** trên thẻ **Dịch vụ ADB**.
2. Đợi đến khi dịch vụ hiển thị **Đang chạy** thì kết nối thiết bị.
3. Nhấn vào bánh răng bên cạnh thiết bị và chọn **Chọn thiết bị này**.
4. Chỉ thay đổi **ADB cổng dịch vụ** trong cài đặt nếu lỗi cho biết cổng đã được sử dụng.

**Cổng dịch vụ ADB** dành cho dịch vụ chạy trên điện thoại mà bạn đã mở adb toolbox.

Khi kết nối với điện thoại hoặc TV hãy nhập cổng kết nối hiển thị trên thiết bị đó.

<a id="faq-unstable-connection"></a>

### Tôi có thể làm gì nếu kết nối ADB của tôi liên tục bị rớt?

#### Gỡ lỗi không dây tích hợp của Android

1. Kiểm tra xem điện thoại có còn bật Wi-Fi không và **Gỡ lỗi không dây (Wireless debugging)** vẫn bật.
2. Sau khi thay đổi mạng hoặc bật lại Gỡ lỗi không dây, hãy kiểm tra địa chỉ và cổng kết nối IP trên màn hình chính của nó. Nhập chi tiết cập nhật vào adb toolbox.

**Nếu bạn đã bật cổng cố định 5555.** Đối với điện thoại của bạn, hãy tiếp tục sử dụng `127.0.0.1:5555`. Đối với điện thoại khác, hãy kiểm tra địa chỉ IP mới của điện thoại đó sau khi chuyển mạng và giữ nguyên cổng `5555`.

#### Kết nối bị ngắt khi màn hình khóa hoặc ứng dụng chạy ở chế độ nền

1. Trong cài đặt adb toolbox, hãy nhấn **Bỏ qua tối ưu hóa pin** để cho phép ứng dụng chạy ở chế độ nền.
2. Nếu điện thoại của bạn có cài đặt riêng cho ứng dụng nền, hãy cho phép adb toolbox chạy ở đó, sau đó kết nối lại.

Nếu bạn đang kết nối với điện thoại của mình và TCP/IP 5555 đang hoạt động, bạn có thể tắt Wi-Fi. Xem [sử dụng cổng cố định trên điện thoại của bạn](local-connection.md#tcpip-on-pairing).

Sau khi khởi động lại điện thoại, thông thường bạn sẽ cần bật lại cổng cố định. Nếu bạn sử dụng máy tính, hãy làm theo [các bước để bật lại tính năng gỡ lỗi](open-wireless-debugging.md#after-restart). Nếu bạn đã ghép nối từ một thông báo, hãy làm theo [các bước để kết nối lại điện thoại của chính bạn](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### Điều gì sẽ xảy ra nếu kết nối bị đình trệ hoặc lệnh bị treo?

#### Ứng dụng vẫn ở trạng thái “Đang kết nối”

1. Nếu bạn ghép nối bằng mã, hãy kiểm tra xem **Gỡ lỗi không dây (Wireless debugging)** đã bật chưa và xác nhận địa chỉ IP cũng như cổng kết nối trên màn hình chính của nó. Đối với một cổng cố định, hãy đảm bảo rằng nó vẫn hoạt động. Thông thường, bạn sẽ cần bật lại tính năng này sau khi khởi động lại.
2. Đối với điện thoại khác, hãy đảm bảo cả hai điện thoại đều nằm trên cùng một mạng Wi-Fi và kết nối lại.

#### Thiết bị được kết nối nhưng lệnh không trả về kết quả nào

1. Mở **Terminal** và chọn một phiên không chạy lệnh khác.
2. Nhập `pwd` để xem thư mục hiện tại.

Nếu `pwd` in đường dẫn thư mục thì kết nối đang hoạt động. Lệnh ban đầu của bạn có thể vẫn đang chạy.

Nếu `pwd` không trả về kết quả nào, hãy làm theo [các bước để kết nối lại và thử lại lệnh](#faq-command-not-working).

Các lệnh quét nhiều tệp hoặc tạo ra nhiều đầu ra có thể mất thời gian. Các lệnh như nhật ký trực tiếp sẽ tiếp tục chạy cho đến khi bạn dừng chúng lại.

<a id="faq-multiple-devices"></a>

### Làm cách nào để chọn giữa một số thiết bị hoặc trình mô phỏng?

Trong **Thiết bị (Devices)**, hãy sử dụng **Chọn thiết bị này** trên điện thoại, TV hoặc trình mô phỏng sẽ nhận lệnh của bạn. Hãy tìm **Thiết bị đã chọn** trước khi quay lại công cụ.

1. Mở **Thiết bị (Devices)** trong adb toolbox. Nếu thiếu thiết bị, hãy nhấn vào **Làm mới danh sách thiết bị**.
2. Tìm thiết bị, nhấn vào bánh răng bên phải và chọn **Chọn thiết bị này**.
3. Khi bạn thấy **Thiết bị được chọn**, hãy quay lại thiết bị đầu cuối và nhập lệnh của bạn.

Nếu bạn đang sử dụng ADB từ thiết bị đầu cuối máy tính, hãy sử dụng số sê-ri của thiết bị để chỉ định thiết bị nào sẽ nhận lệnh.

[Ví dụ về lựa chọn thiết bị](#r7-adb-设备选择命令) · [Tài liệu Android ADB](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### Lệnh ADB để chọn thiết bị

Nếu bạn chỉ cần bật TCP/IP 5555, hãy mở [Open Wireless Debugging](open-wireless-debugging.md), chọn điện thoại và nhấp vào **Bật gỡ lỗi không dây**. Ứng dụng đi kèm với ADB. Các ví dụ dưới đây cho thấy cách chọn thiết bị theo cách thủ công.

Chạy các lệnh này trên máy tính của bạn. Nếu bạn không có ADB, hãy tải gói dành cho máy tính của bạn từ [trang tải xuống Công cụ nền tảng chính thức](https://developer.android.com/tools/releases/platform-tools) và giải nén nó.

Mở một thiết bị đầu cuối trong thư mục `platform-tools` đã giải nén.

Trong Windows PowerShell, hãy thay thế `adb` khi bắt đầu mỗi lệnh bằng `.\adb`. Trên macOS hoặc Linux, hãy sử dụng `./adb`. Để lại phần còn lại của lệnh như được hiển thị.

1. Nhập lệnh sau để xem danh sách thiết bị của bạn.

   ```sh
   adb devices
   ```

   Ví dụ này liệt kê điện thoại, TV và trình mô phỏng. Sử dụng số sê-ri hiển thị trên máy tính của bạn.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Tìm thiết bị và sao chép mã định danh từ cột đầu tiên. Cột thứ hai ghi `device` khi được kết nối. Trong ví dụ này:

   `R58N123ABCD` là điện thoại được kết nối bởi USB.

   `192.168.1.50:5555` là TV được kết nối qua Wi-Fi.

   `emulator-5554` là trình giả lập Android chạy trên máy tính của bạn.

   Sử dụng mã định danh và cổng từ danh sách thiết bị của riêng bạn.

3. Trước khi chạy một trong hai ví dụ, hãy thay thế mã định danh sau `-s` bằng mã bạn đã sao chép.

   Kiểm tra phiên bản Android của điện thoại

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Kiểm tra phiên bản Android của TV

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Đọc số phiên bản được lệnh trả về.

   Đầu ra ví dụ

   ```text
   14
   ```

   Ở đây, `14` có nghĩa là thiết bị được chọn đang chạy Android 14. Thiết bị của bạn có thể hiển thị một phiên bản khác.

Tùy chọn `-s` chọn một thiết bị cho một lệnh tại một thời điểm. Bao gồm `-s DEVICE_ID` trong mỗi lệnh tiếp theo.

Nếu danh sách hiển thị `unauthorized`, hãy xem [cách cấp phép thiết bị](#faq-unauthorized-device).

Nếu danh sách hiển thị `offline`, hãy xem [khắc phục sự cố kết nối](#faq-connection-troubleshooting) và kết nối lại.

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Sự cố về ứng dụng và công cụ

<a id="faq-app-not-working"></a>

### Tại sao adb toolbox không mở hoặc hoạt động?

#### Ứng dụng không mở được hoặc liên tục bị lỗi

1. Kiểm tra bản cập nhật nơi bạn đã tải xuống ứng dụng. Nếu bạn đã cài đặt nó từ Google Play, hãy mở [danh sách adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Mở lại ứng dụng.

Nếu bản cập nhật không giúp ích, hãy thử cài đặt lại. Việc gỡ cài đặt có thể xóa dữ liệu ứng dụng. Trước tiên, hãy lưu mọi tệp và cài đặt bạn cần, đồng thời kiểm tra xem bạn vẫn có thể tải xuống ứng dụng từ cùng một nơi hay không.

#### Ứng dụng mở ra nhưng một công cụ không hoạt động

1. Mở **Thiết bị (Devices)** và kiểm tra xem thiết bị bạn muốn có hiển thị **Đã kết nối** hay không.
2. Nếu nó chưa được kết nối, hãy sử dụng [danh sách kiểm tra kết nối](#faq-connection-setup) để kiểm tra cài đặt gỡ lỗi, địa chỉ IP và cổng.
3. Nhấn vào bánh răng bên cạnh thiết bị và chọn **Chọn thiết bị này**.
4. Nếu chỉ có một công cụ hiển thị lỗi, hãy xem [việc cần làm khi một công cụ hiển thị lỗi](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### Tại sao các công cụ không mở được nếu thiết bị hiển thị “Đã kết nối”?

Trong **Thiết bị (Devices)**, mở menu bánh răng bên cạnh điện thoại hoặc TV được kết nối và chọn **Chọn thiết bị này**. Mở công cụ khi bạn thấy **Thiết bị đã chọn**. Nếu nó vẫn không tải, hãy kết nối lại và thử lại.

1. Trong **Thiết bị (Devices)**, nhấn vào bánh răng bên cạnh thiết bị và chọn **Ngắt kết nối**.
2. Kết nối lại thiết bị, sau đó chọn **Chọn thiết bị này** từ menu bánh răng của thiết bị.
3. Mở lại công cụ.

Nếu các lệnh đầu cuối hoạt động và chỉ một công cụ không mở được, hãy xem [việc cần làm khi một công cụ hiển thị lỗi](#faq-tool-errors).

Một số công cụ cần quyền truy cập vào thông tin thiết bị hoặc tính năng hệ thống. Kết nối đang hoạt động không cấp quyền cho mọi hành động.

Nếu bạn thấy lỗi về quyền ADB, hãy tra cứu lỗi đó trong [hướng dẫn về quyền gỡ lỗi](device-debugging-restrictions.md#adb-permissions).

<a id="faq-tool-errors"></a>

### Tôi nên làm gì nếu một công cụ hiển thị lỗi?

1. Trong **Thiết bị (Devices)**, tìm thiết bị bạn muốn và kiểm tra xem thiết bị có hiển thị **Đã kết nối** hay không.
2. Nhấn vào bánh răng bên phải và chọn **Chọn thiết bị này**.
3. Mở lại công cụ và lặp lại hành động. Copy toàn bộ lỗi hoặc chụp ảnh màn hình.
4. Nếu điều đó xảy ra lần nữa, hãy ghi lại kiểu điện thoại, phiên bản Android, phiên bản ứng dụng và nội dung bạn đã nhấn ngay trước khi xảy ra lỗi. Bao gồm toàn bộ lỗi trong báo cáo của bạn.
5. Trước khi chia sẻ ảnh chụp màn hình, hãy che mã ghép nối và các thông tin cá nhân khác.
6. Gửi báo cáo từ **Phản hồi** trong ứng dụng hoặc gửi email đến `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### Tại sao ứng dụng liên tục mở màn hình thông tin Ứng dụng của Android?

Kiểm tra bản cập nhật nơi bạn đã tải xuống ứng dụng, sau đó mở lại. Nếu bạn đã cài đặt nó từ Google Play, hãy sử dụng [danh sách adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### Thông tin ứng dụng sẽ mở ra khi bạn mở tệp hoặc lưu ảnh chụp màn hình

1. Trên điện thoại của bạn, hãy đi tới **Cài đặt → Ứng dụng**, tìm adb toolbox và kiểm tra quyền đối với tệp của nó.
2. Trên Android 11 trở lên, hãy tìm kiếm Cài đặt cho **Truy cập tất cả các tệp** và cho phép nó đối với adb toolbox. Trên các phiên bản Android cũ hơn, cho phép truy cập bộ nhớ.
3. Quay lại adb toolbox và thử mở tệp hoặc lưu lại ảnh chụp màn hình.

Nếu **Thông tin ứng dụng** mở ra mỗi khi bạn khởi động ứng dụng và bạn không được thông báo cần có quyền nào, hãy sử dụng tùy chọn phản hồi trong ứng dụng để mô tả điều gì đã xảy ra trước khi màn hình mở ra.

<a id="faq-libfs-error"></a>

### Điều gì sẽ xảy ra nếu không thể truy cập hoặc tìm thấy `lib/arm/libfs.so`?

Đọc toàn bộ lỗi đề cập đến `lib/arm/libfs.so`. Lưu ý xem nó xuất hiện khi ứng dụng mở hay sau khi bạn chạy lệnh.

1. Kiểm tra bản cập nhật nơi bạn đã tải xuống ứng dụng. Nếu bạn đã cài đặt nó từ Google Play, hãy mở [danh sách adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Sau khi cập nhật, hãy mở lại ứng dụng và thử lại.
2. Nếu điều này xuất phát từ lệnh bạn đã nhập, hãy kiểm tra xem liệu nó có đề cập đến đường dẫn từ phiên bản cũ hơn của ứng dụng hay không và liệu tệp có còn tồn tại ở đó hay không.
3. Nếu sự cố vẫn tiếp diễn, hãy gửi toàn bộ lỗi, phiên bản ứng dụng và các bước dẫn đến lỗi đó thông qua phản hồi trong ứng dụng.

<a id="faq-storage-permission"></a>

### Tại sao adb toolbox cần quyền truy cập vào các tập tin trên điện thoại của tôi?

adb toolbox cần quyền truy cập vào bộ nhớ điện thoại của bạn để duyệt các tệp cục bộ, lưu tệp từ thiết bị khác hoặc lưu ảnh chụp màn hình.

Trên Android 11 trở lên, Android yêu cầu **Quyền truy cập vào tất cả các tệp**. Trên các phiên bản cũ hơn, hãy cho phép truy cập bộ nhớ khi được nhắc.

Quyền này áp dụng cho bộ nhớ trên điện thoại chạy adb toolbox. Trên một điện thoại khác, quyền truy cập tệp phụ thuộc vào quyền hệ thống của điện thoại đó. Các thư mục riêng tư của ứng dụng khác luôn được bảo vệ. [Quyền lưu trữ chia sẻ Android](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Tại sao adb toolbox có trên điện thoại của tôi?

1. Mở **Cài đặt → Ứng dụng**, tìm adb toolbox và mở **Thông tin ứng dụng**.
2. Tìm nguồn cài đặt hoặc **Chi tiết ứng dụng**. Nếu có liên kết đến cửa hàng ứng dụng, hãy mở liên kết đó và kiểm tra tên ứng dụng cũng như nhà phát triển.

Ứng dụng có thể đã được cài đặt khi bạn chuyển dữ liệu từ điện thoại khác hoặc khôi phục bản sao lưu. Chỉ riêng tên ứng dụng không thể cho bạn biết ai đã cài đặt nó. Nếu không cần, bạn có thể gỡ cài đặt nó trong Cài đặt Android.

<a id="faq-group-commands-and-permissions"></a>

## Lệnh và quyền

<a id="faq-command-not-working"></a>

### Thiết bị đã được kết nối. Tại sao lệnh ADB không chạy?

#### Kiểm tra kết nối trước

1. Mở **Thiết bị (Devices)** trong adb toolbox và kiểm tra xem thiết bị bạn muốn có hiển thị **Đã kết nối** hay không.
2. Nhấn vào bánh răng bên cạnh thiết bị và chọn **Chọn thiết bị này**.
3. Mở **Thiết bị đầu cuối (Terminal)**. Trong **Danh sách thiết bị (Device list)**, hãy nhấn vào tên thiết bị hoặc chuyển sang tab của thiết bị nếu thiết bị đã mở. Nếu bạn không thấy danh sách, hãy nhấn vào biểu tượng trang chủ. Chạy `pwd`.

Nếu `pwd` in đường dẫn thư mục thì thiết bị đầu cuối sẽ phản hồi. Kiểm tra chính tả, đường dẫn và quyền trong lệnh ban đầu của bạn.

#### Nếu lệnh không trả về gì

1. Quay lại **Thiết bị (Devices)**, nhấn vào bánh răng bên cạnh thiết bị và chọn **Ngắt kết nối**.
2. Mở lại menu bánh răng, chọn **Chọn thiết bị này** và đợi **Thiết bị đã chọn**.
3. Quay lại thiết bị đầu cuối của thiết bị đó và nhập lại `pwd`.

Để biết lỗi về quyền ADB, hãy xem [quyền gỡ lỗi cho thiết bị của bạn](device-debugging-restrictions.md#adb-permissions). Nếu lỗi cho biết tệp không tồn tại, hãy kiểm tra xem tệp đó có trên thiết bị được kết nối không và đường dẫn có đúng không.

<a id="faq-command-errors"></a>

### Tại sao một lệnh không thành công hoặc trả về kết quả sai?

1. Kiểm tra thiết bị đã chọn trong **Thiết bị (Devices)**. Điện thoại của bạn và thiết bị khác có thể có các tệp, phiên bản Android và quyền khác nhau.
2. Nếu lệnh không thể tìm thấy tệp, hãy kiểm tra xem tệp đó có trên thiết bị bạn đã kết nối hay không và xác minh tên cũng như đường dẫn đầy đủ của tệp đó.
3. Nếu bạn thấy lỗi về quyền, hãy kiểm tra xem lệnh có cần đọc tệp riêng tư của ứng dụng khác hay thay đổi cài đặt được bảo vệ hay không.

Sử dụng đường dẫn đầy đủ đến tệp trên thiết bị đó, chẳng hạn như `"/sdcard/Download/My File.txt"`. Thay thế nó bằng đường dẫn thực tế của bạn. Nếu đường dẫn chứa khoảng trắng, hãy đặt dấu ngoặc kép quanh toàn bộ đường dẫn.

Một số lệnh chỉ hoạt động trên các phiên bản hoặc kiểu máy Android cụ thể. Kiểm tra xem lệnh thực hiện chức năng gì trước khi chạy xem lệnh đó có thể xóa tệp hoặc thay đổi cài đặt hệ thống hay không.

<a id="faq-permission-denied"></a>

### Tôi nên làm gì nếu lệnh có nội dung `Permission denied`?

`Permission denied` có nghĩa là Android đã chặn hành động trên thiết bị bạn kết nối. Kiểm tra xem lệnh đang cố gắng thực hiện điều gì: đọc tệp của ứng dụng khác, chạy tập lệnh hoặc thay đổi cài đặt hệ thống.

#### Đọc các tập tin riêng tư của ứng dụng khác

1. Android bảo vệ các tệp này. Mở ứng dụng gốc trên thiết bị chứa chúng và tìm tùy chọn **Xuất** hoặc **Chia sẻ**.
2. Nếu tùy chọn khả dụng, hãy lưu tệp vào thư mục thông thường chẳng hạn như **Tải xuống**, sau đó quay lại adb toolbox.

**Chạy tập lệnh.** Android không cho phép thực thi trực tiếp từ bộ nhớ dùng chung (`/sdcard`). Xem [cách chạy tập lệnh từ thư mục tạm thời ADB](#faq-sdcard-execute-permission).

**Thay đổi cài đặt hệ thống.** Một số hành động chỉ khả dụng với chính Android hoặc đối với các ứng dụng có quyền cụ thể.

Nếu lỗi liên quan đến cài đặt ADB bổ sung trên điện thoại của bạn, hãy kiểm tra [cài đặt gỡ lỗi cho kiểu máy của bạn](device-debugging-restrictions.md#adb-permissions). Các tệp riêng tư và chức năng hệ thống được bảo vệ của các ứng dụng khác vẫn bị hạn chế.

<a id="faq-stdin-error"></a>

### Tại sao `sh: <stdin>` báo thiếu tệp hoặc không thể mở được?

1. Kiểm tra chính tả của lệnh và tên tập tin.
2. Đảm bảo tệp nằm trên thiết bị bạn đã kết nối.
3. Nếu chỉ tên tệp không hoạt động, hãy sử dụng đường dẫn đầy đủ, ví dụ `/sdcard/Download/filename`. Thay thế nó bằng vị trí thực tế của tập tin.
4. Nếu tệp tồn tại nhưng bạn vẫn không thể truy cập nó, hãy kiểm tra xem lệnh có được phép đọc nó hay không.

`<stdin>` có nghĩa là shell đọc lệnh từ terminal. Phần còn lại của lỗi cho bạn biết tệp bị thiếu hay không thể đọc được.

<a id="faq-sdcard-execute-permission"></a>

### Tại sao tôi không thể tạo tập lệnh trong tệp thực thi `/sdcard`?

`/sdcard` là bộ nhớ dùng chung của điện thoại. Android chặn thực thi trực tiếp các tập lệnh và chương trình từ vị trí này. `chmod +x` không thể thay đổi hạn chế đó.

#### Chạy tập lệnh shell mà bạn tin tưởng

1. Trong adb toolbox, mở terminal cho thiết bị chứa tập lệnh. Ví dụ này sử dụng `example.sh` trong thư mục **Tải xuống** của thiết bị đó.
2. Nhập `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` để sao chép tập lệnh vào thư mục tạm thời ADB. Sử dụng đường dẫn thực tế đến tập lệnh của bạn. Nếu tệp có cùng tên đã tồn tại ở đó, hãy sử dụng tên đích khác trước khi thử lại.
3. Sau khi sao chép xong hãy nhập `sh "/data/local/tmp/example.sh"`. Nếu bạn đã thay đổi tên điểm đến, hãy sử dụng tên đó ở đây.

Nếu sao chép không thành công do lỗi quyền, hãy kiểm tra xem bạn có thể đọc tập lệnh hay không và thiết bị có cho phép ADB ghi vào thư mục tạm thời hay không. Nếu tập lệnh khởi động và sau đó báo lỗi quyền, hãy kiểm tra xem lệnh Android nào bị chặn.

<a id="faq-slow-commands"></a>

### Tại sao lệnh của tôi chậm?

1. Trong **Terminal**, nhập `pwd` vào phiên không chạy bất kỳ thứ gì khác. Nó in thư mục hiện tại.
2. Nếu `pwd` cũng chậm, hãy ngắt kết nối và kết nối lại. Nếu bạn đang kết nối một điện thoại hoặc TV khác, hãy kiểm tra xem cả hai thiết bị có kết nối Wi-Fi ổn định hay không.
3. Nếu chỉ có một lệnh chậm, hãy kiểm tra xem nó đang quét nhiều tệp hay in một lượng lớn đầu ra.

Các lệnh như nhật ký trực tiếp sẽ tiếp tục chạy cho đến khi bạn dừng chúng lại.

<a id="faq-group-data-recovery"></a>

## Phục hồi dữ liệu

<a id="faq-deleted-files"></a>

### Tôi có thể khôi phục các tập tin đã xóa không?

adb toolbox không thể khôi phục các tệp đã xóa. **Kéo** chỉ có thể sao chép các tập tin mà thiết bị vẫn có thể đọc được.

Bắt đầu bằng cách kiểm tra thùng rác và mọi bản sao lưu. Nếu bạn không biết tìm bản sao lưu của mình ở đâu, hãy hỏi nhà sản xuất điện thoại.

#### Ảnh và video

1. Mở **Đã xóa gần đây** hoặc **Thùng rác** trong ứng dụng thư viện của bạn. Trong Google Photos, đi tới **Bộ sưu tập → Thùng rác**.
2. Chọn ảnh hoặc video bạn muốn và nhấn **Khôi phục**. [Khôi phục ảnh trong Google Photos](https://support.google.com/photos/answer/9343482)

#### Tài liệu và tải xuống

1. Mở ứng dụng bạn đã sử dụng để xóa tệp và tìm thùng rác của nó. Trong Files by Google, mở menu ở góc trên bên trái và nhấn **Thùng rác**.
2. Chọn tệp và nhấn **Khôi phục**. Các tệp bị xóa khỏi thiết bị đầu cuối thường không đi vào thùng rác của ứng dụng. [Khôi phục tập tin trong Files by Google](https://support.google.com/files/answer/10607740)

Nếu thùng rác trống, hãy tìm bản sao trong bản sao lưu đám mây, trên máy tính hoặc trên thẻ nhớ.

Khôi phục cài đặt gốc sẽ xóa dữ liệu hiện có trên điện thoại và sẽ không khôi phục các tệp đã xóa.

<a id="faq-sms-and-chat-recovery"></a>

### Tôi có thể khôi phục tin nhắn văn bản hoặc tin nhắn trò chuyện không?

adb toolbox không thể khôi phục tin nhắn hoặc tin nhắn trò chuyện đã xóa. Kiểm tra các bản sao lưu được tạo bởi Android hoặc bởi ứng dụng đã lưu trữ tin nhắn.

#### Tin nhắn văn bản

1. Hỏi nhà sản xuất điện thoại nơi tìm bản sao lưu tin nhắn văn bản cho kiểu máy của bạn và cách khôi phục chúng.
2. Nếu bạn đã sử dụng bản sao lưu của Google, hãy tìm kiếm Cài đặt Android cho **Sao lưu** và kiểm tra xem nó có bao gồm SMS và MMS hay không.
3. Kiểm tra xem bản sao lưu chứa những gì và cách khôi phục nó trước khi bạn bắt đầu. [Sao lưu và khôi phục dữ liệu Android](https://support.google.com/android/answer/2819582)

Nếu việc khôi phục bản sao lưu yêu cầu đặt lại, hãy nhớ rằng việc đặt lại sẽ xóa dữ liệu cục bộ. Kiểm tra bản sao lưu của bạn trước khi quyết định có nên đặt lại hay không.

#### Tin nhắn trò chuyện

1. Trong ứng dụng nhắn tin gốc, hãy tìm **Sao lưu**, **Chuyển** hoặc hướng dẫn khôi phục chính thức của ứng dụng đó.
2. Kiểm tra xem tài khoản nào đã được sử dụng để sao lưu và nó được tạo khi nào.
3. Tìm hiểu xem việc khôi phục có thay thế tin nhắn hiện tại của bạn hay không. Trước tiên, hãy lưu mọi tin nhắn gần đây bạn cần.

<a id="faq-group-features-and-learning"></a>

## Sử dụng các công cụ

<a id="faq-capabilities"></a>

### Tôi có thể làm gì với adb toolbox?

Kết nối và chọn điện thoại, máy tính bảng hoặc TV để chạy lệnh, xem nhật ký, quản lý ứng dụng và truyền tệp. Bạn cũng có thể chụp ảnh màn hình, điều khiển TV, nhập văn bản hoặc kiểm tra CPU, bộ nhớ và trạng thái pin.

Các công cụ có sẵn tùy thuộc vào kiểu thiết bị, phiên bản Android và các quyền mà Android cấp.

<a id="faq-photos-and-videos"></a>

### Tôi có thể xem ảnh và video trên thiết bị khác không?

Bạn có thể phát video ngay trong trình duyệt của mình mà không cần tải chúng xuống trước.

1. Trong **Thiết bị (Devices)**, kết nối với thiết bị có ảnh hoặc video và chọn **Chọn thiết bị này**.
2. Mở **Tệp thiết bị** và đi tới thư mục chứa ảnh hoặc video. Danh sách hiển thị hình thu nhỏ cho hình ảnh và video.
3. Nhấn vào tên tệp của ảnh để xem trước. Đối với một video, hãy chạm vào tên tệp của video đó, sau đó chạm vào Phát trong trình duyệt.

Nếu video không phát, hãy kiểm tra xem trình duyệt của bạn có hỗ trợ định dạng của video hay không. Để lưu ảnh hoặc video vào điện thoại, hãy sử dụng **Kéo từ thiết bị (Pull from device)**.

#### Lưu ảnh hoặc video vào điện thoại của bạn

1. Đi tới **Cài đặt → Tệp cục bộ → Thư mục kéo mặc định**. Mở thư mục đích và nhấn **Đặt làm thư mục kéo mặc định**.
2. Quay lại **Tệp thiết bị**, tìm tệp, nhấn vào ba dấu chấm bên cạnh và chọn **Kéo từ thiết bị (Pull from device)**.
3. Khi ứng dụng xác nhận tệp đã được lưu, hãy mở thư mục bạn đã chọn trong trình quản lý tệp của điện thoại.

<a id="faq-scheduled-screenshots"></a>

### Tôi có thể chụp ảnh màn hình theo thời gian hoặc theo định kỳ không?

Vâng. Chọn thiết bị, mở **Ảnh chụp màn hình** và chọn **Ảnh chụp màn hình bị trì hoãn** cho một hình ảnh hoặc **Ảnh chụp màn hình lặp lại** để chụp nhiều lần. Các hình ảnh đi vào thư mục lưu ảnh chụp màn hình của bạn.

#### Chụp màn hình trễ

1. Chọn **thư mục lưu ảnh chụp màn hình** trong Cài đặt.
2. Chọn thiết bị bạn muốn chụp và mở **Ảnh chụp màn hình**. Từ menu của nó, hãy nhấn vào **Ảnh chụp màn hình bị trì hoãn**. Nếu Android yêu cầu quyền truy cập tệp, hãy nhấn **Cho phép (Allow)**.
3. Nhập độ trễ từ 1 đến 60 giây và nhấn vào dấu kiểm ở góc trên bên phải để bắt đầu hẹn giờ. Khi nó hoàn tất, hãy tìm trong thư mục bạn đã chọn.
4. Khi chụp chính điện thoại của mình, bạn có thể chuyển sang ứng dụng bạn muốn chụp. Để công cụ chụp màn hình mở.

#### Chụp màn hình lặp

1. Trong menu **Ảnh chụp màn hình**, hãy nhấn vào **Ảnh chụp màn hình vòng lặp**. Nhập khoảng thời gian từ 1 đến 60 giây và nhấn vào dấu kiểm ở góc trên bên phải. Mỗi hình ảnh được lưu trong thư mục ảnh chụp màn hình.
2. Giữ thiết bị được kết nối. Khi bạn hoàn tất, hãy nhấn vào biểu tượng dừng ở dưới cùng bên phải của công cụ chụp màn hình.

Nếu công cụ yêu cầu bạn chọn một thư mục trước, hãy chọn một thư mục rồi nhấn vào **Ảnh chụp màn hình bị trì hoãn** hoặc **Ảnh chụp màn hình lặp lại**. Giữ thiết bị được kết nối và chọn trong khi bộ hẹn giờ chạy. Bộ đếm thời gian vẫn tiếp tục khi bạn chuyển trang. Nhấn vào biểu tượng dừng hoặc đóng công cụ chụp màn hình để kết thúc.

<a id="faq-shell-profiles"></a>

### Làm cách nào để sử dụng lịch sử lệnh và cấu hình shell?

#### Chạy lại một lệnh

1. Trong thanh công cụ **Terminal**, hãy nhấn vào biểu tượng đồng hồ để xem lịch sử lệnh.
2. Nhấn vào một lệnh để đặt nó vào trường đầu vào. Nó sẽ không chạy cho đến khi bạn gửi nó.
3. Kiểm tra thiết bị đã chọn cũng như các đường dẫn và đối số trong lệnh trước khi bạn chạy nó.

#### Sử dụng hồ sơ đã lưu

1. Trong **Cài đặt → Biến môi trường**, lưu biến, bí danh lệnh hoặc `PATH`. Biến `PATH` cho shell biết thư mục nào cần tìm kiếm lệnh.
2. Quay lại thiết bị đầu cuối, mở rộng thanh công cụ và nhấn vào biểu tượng cấu hình hình thiết bị đầu cuối để mở **Áp dụng các biến môi trường**.
3. Chọn cấu hình cục bộ hoặc từ xa. Đợi adb toolbox xác nhận đã áp dụng cấu hình, sau đó nhập lệnh của bạn.

Sau khi chuyển đổi thiết bị, hãy kiểm tra xem đường dẫn trong lệnh của bạn có tồn tại trên thiết bị mới được chọn hay không.

<a id="faq-apk-backup-and-installation"></a>

### Làm cách nào để lưu hoặc cài đặt APK?

Để sao chép tệp cài đặt của ứng dụng, hãy mở thông tin chi tiết của ứng dụng đó và nhấn **Kéo ứng dụng này**. Để cài đặt APK độc lập, hãy mở nó trong trình quản lý tệp trên điện thoại của bạn.

Nhấn vào APK trong adb toolbox sẽ hiển thị thông báo và mở menu tác vụ tệp. [Chính sách của Google Play về quyền cài đặt ứng dụng](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Lưu trình cài đặt ứng dụng

1. Trong **Thiết bị (Devices)**, chọn thiết bị có ứng dụng. Mở **Ứng dụng**, sau đó mở thông tin chi tiết của ứng dụng đó.
2. Nhấn vào **Kéo ứng dụng này**. Nếu điện thoại của bạn yêu cầu quyền truy cập tập tin, hãy cho phép nó. Nếu bạn chưa đặt thư mục lưu, hãy chọn một thư mục khi được nhắc.
3. Khi ứng dụng xác nhận tệp đã được lưu, hãy mở đường dẫn hiển thị trong trình quản lý tệp trên điện thoại của bạn.

Trình cài đặt chứa các tệp cần thiết để cài đặt ứng dụng. Trò chuyện, tài khoản và cài đặt cần có bản sao lưu riêng thông qua ứng dụng gốc hoặc Android. [Sao lưu và khôi phục dữ liệu Android](https://support.google.com/android/answer/2819582)

Một số ứng dụng sử dụng một số tệp APK. Chỉ lưu một cái có thể khiến bạn có một trình cài đặt chưa hoàn chỉnh. Cài đặt ứng dụng từ cửa hàng ban đầu hoặc yêu cầu nhà xuất bản cung cấp trình cài đặt hoàn chỉnh cho thiết bị của bạn. [Giới thiệu về gói ứng dụng Android](https://developer.android.com/guide/app-bundle/)

#### Cài đặt APK độc lập

1. Kiểm tra xem bạn có tin cậy nguồn này không. Trên thiết bị bạn muốn cài đặt ứng dụng, hãy mở APK trong trình quản lý tệp của Android.
2. Làm theo lời nhắc trong trình cài đặt Android. Nếu ứng dụng có trên Google Play, bạn cũng có thể cài đặt ứng dụng từ đó.

<a id="faq-battery-simulation"></a>

### Tôi có thể làm gì với mô phỏng pin?

Mô phỏng pin tạm thời thay đổi mức pin hoặc trạng thái sạc mà Android báo cáo. Ví dụ: đặt mức thấp để xem liệu Android có hiển thị cảnh báo pin yếu hay không. Nó không thay đổi mức sạc thực tế hoặc bắt đầu hoặc ngừng sạc.

1. Chọn thiết bị, mở **Pin** và nhấn **Bắt đầu mô phỏng pin**.
2. Đặt mức pin hoặc trạng thái sạc mô phỏng, sau đó kiểm tra xem Android phản hồi như thế nào.
3. Khi bạn hoàn tất, hãy nhấn vào **Khôi phục trạng thái pin thực**. Trang Pin sẽ hiển thị lại mức hiện tại và trạng thái sạc.

<a id="faq-learn-adb"></a>

### Tôi có thể tìm hiểu về ADB ở đâu?

Bắt đầu với [hướng dẫn Android ADB chính thức](https://developer.android.com/tools/adb).

Nó bao gồm các kết nối Wi-Fi, liệt kê và chọn thiết bị cũng như chạy các lệnh shell.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Quyền riêng tư và bảo mật

<a id="faq-suspicious-device"></a>

### Tôi nên làm gì nếu nghi ngờ có phần mềm độc hại hoặc bị giám sát không mong muốn trên điện thoại của mình?

1. Liên hệ với nhà sản xuất điện thoại. Hãy cho họ biết kiểu máy và những điểm bạn nhận thấy để họ có thể giúp bạn kiểm tra thiết bị.
2. Nếu điện thoại của bạn có Google Play, hãy nhấn vào ảnh hồ sơ của bạn trong cửa hàng, đi tới **Play Protect → Cài đặt** và bật quét ứng dụng. [Trợ giúp bảo mật Android](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Kiểm tra các bản cập nhật bảo mật trong Cài đặt Android.
4. Nếu bạn nhận thấy hoạt động đăng nhập lạ, hãy sử dụng một thiết bị đáng tin cậy khác để xem lại hoạt động bảo mật và thiết bị đã đăng nhập cho tài khoản bị ảnh hưởng. Đối với Tài khoản Google, hãy kiểm tra cài đặt bảo mật của tài khoản đó.

Nếu bạn không thể đăng nhập, hãy sử dụng các bước khôi phục chính thức của nhà cung cấp tài khoản. [Bảo mật tài khoản Google](https://support.google.com/accounts/answer/6294825)

Nếu bạn cần đặt lại điện thoại, trước tiên hãy lưu dữ liệu quan trọng. Kiểm tra xem bạn có thể mở bản sao lưu và đăng nhập vào tài khoản đã có trên điện thoại hay không.

Khôi phục cài đặt gốc sẽ xóa dữ liệu cục bộ. [Trước khi khôi phục cài đặt gốc](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### adb toolbox có thể mở khóa điện thoại của tôi nếu tôi quên mã PIN, hình mở khóa hoặc mật khẩu không?

adb toolbox không thể khôi phục hoặc bỏ qua mã PIN, hình mở khóa hoặc mật khẩu khóa màn hình. Android kiểm tra nó ngay cả khi bạn sử dụng tác vụ **Mở khóa màn hình** của ứng dụng.

Hãy hỏi nhà sản xuất điện thoại để biết các bước chính thức cho kiểu máy của bạn. [Trợ giúp khóa màn hình Android](https://support.google.com/android/answer/7663172)

Nếu nhà sản xuất khuyến nghị thiết lập lại, trước tiên hãy thực hiện các bước kiểm tra bên dưới. Việc đặt lại sẽ xóa dữ liệu cục bộ và điện thoại có thể yêu cầu bạn xác minh tài khoản đã có trên đó.

#### Trước khi bạn đặt lại

1. Kiểm tra bản sao lưu. Khôi phục một số bản sao lưu yêu cầu khóa màn hình gốc.
2. Trên một thiết bị khác, hãy đảm bảo bạn có thể đăng nhập vào tài khoản đã có trên điện thoại.
3. Nếu gần đây bạn đã thay đổi mật khẩu Tài khoản Google của mình, Google khuyên bạn nên đợi 24 hàng giờ trước khi đặt lại điện thoại.
4. Sau khi bạn đã kiểm tra bản sao lưu và tài khoản của mình, hãy quyết định xem có làm theo hướng dẫn đặt lại của nhà sản xuất hay không. [Trước khi khôi phục cài đặt gốc](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### adb toolbox thu thập dữ liệu gì?

Ứng dụng ghi lại thông tin sử dụng, chẳng hạn như lượt truy cập trang. Nó cũng thu thập các báo cáo về sự cố và tình trạng treo máy để giúp chúng tôi chẩn đoán sự cố.

Các dịch vụ này có thể xử lý các chi tiết như địa chỉ IP, kiểu thiết bị, phiên bản Android và phiên bản ứng dụng của bạn. Họ có thể sử dụng địa chỉ IP để ước tính vị trí chung của bạn.

Nếu bạn gửi phản hồi, báo cáo sẽ bao gồm những gì bạn nhập và mọi tệp bạn đính kèm.

Xem [chính sách quyền riêng tư](https://nextaix.com/droidkit/privacy) để biết chi tiết về quy trình quảng cáo và các dịch vụ của bên thứ ba khác, cách họ sử dụng dữ liệu và cách liên hệ với chúng tôi.

<a id="faq-tracking-components"></a>

### Tại sao một máy quét lại gắn cờ các thành phần theo dõi?

Máy quét đôi khi phân loại các thành phần quảng cáo, phân tích và chẩn đoán là trình theo dõi.

**Quảng cáo** thành phần tải và hiển thị quảng cáo.

**Analytics** hiển thị cách mọi người sử dụng trang và tính năng.

**Chẩn đoán** giúp điều tra sự cố, treo máy và màn hình không phản hồi.

Để biết thêm về dữ liệu mà các dịch vụ này xử lý, hãy xem [Chính sách quyền riêng tư của adb toolbox](https://nextaix.com/droidkit/privacy) và [Tài liệu về sự cố và ANR của Firebase](https://firebase.google.com/docs/crashlytics/troubleshooting).

<a id="faq-malware-check"></a>

### adb toolbox có phải là phần mềm độc hại không?

adb toolbox là công cụ gỡ lỗi cho các thiết bị Android mà bạn được ủy quyền quản lý. Nếu bạn không chắc chắn về bản sao được cài đặt trên điện thoại của mình, hãy kiểm tra xem nó đến từ đâu.

1. Mở **Cài đặt → Ứng dụng**, tìm adb toolbox và mở **Thông tin ứng dụng**. Tìm nguồn cài đặt hoặc **Chi tiết ứng dụng**.
2. So sánh thông tin về nhà phát triển và ứng dụng với [danh sách cửa hàng adb toolbox chính thức](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

<a id="faq-phone-monitoring"></a>

### adb toolbox có thể giám sát điện thoại của người khác không?

Ứng dụng này không có tính năng giám sát ẩn. Xin phép chủ sở hữu trước khi kết nối, sau đó bật gỡ lỗi và cho phép kết nối trên điện thoại đó.

<a id="faq-unauthorized-access"></a>

### adb toolbox có thể đột nhập vào thiết bị của người khác không?

adb toolbox không thể vượt qua màn hình khóa hoặc xác minh tài khoản của người khác. Điện thoại phải cho phép gỡ lỗi trước khi bạn có thể kết nối. Nếu bạn quên mật mã của chính mình, hãy yêu cầu nhà sản xuất điện thoại trợ giúp.
