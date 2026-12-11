<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Khắc phục sự cố về quyền và kết nối ADB

Tìm thiết bị của bạn theo nhãn hiệu hoặc kiểu máy hoặc khắc phục lỗi bạn nhìn thấy. Nhận trợ giúp về các vấn đề thiếu công tắc gỡ lỗi, ghép nối không thành công, mất kết nối và lỗi cấp phép.

[README](../../../README.md) · [Trung tâm trợ giúp](README.md) · [Câu hỏi thường gặp](FAQ.md) · [Hướng dẫn](tutorials.md) · [Languages](../README.md)

## Nội dung hướng dẫn

- [Tìm thiết bị của bạn](#device-brands)
  - [Chọn một thương hiệu](#choose-debugging-brand)
    - [Amazon](#debugging-brand-amazon)
    - [ASUS](#debugging-brand-asus)
    - [Bigme](#debugging-brand-bigme)
    - [BOOX](#debugging-brand-boox)
    - [Fairphone](#debugging-brand-fairphone)
    - [FCNT](#debugging-brand-fcnt)
    - [Google](#debugging-brand-google)
    - [Hisense](#debugging-brand-hisense)
    - [HONOR](#debugging-brand-honor)
    - [Huawei](#debugging-brand-huawei)
    - [Infinix](#debugging-brand-infinix)
    - [iQOO](#debugging-brand-iqoo)
    - [Kyocera](#debugging-brand-kyocera)
    - [Lenovo](#debugging-brand-lenovo)
    - [Meizu](#debugging-brand-meizu)
    - [Moaan](#debugging-brand-moaan)
    - [Motorola](#debugging-brand-motorola)
    - [OnePlus](#debugging-brand-oneplus)
    - [OPPO](#debugging-brand-oppo)
    - [POCO](#debugging-brand-poco)
    - [realme](#debugging-brand-realme)
    - [REDMAGIC](#debugging-brand-redmagic)
    - [Redmi](#debugging-brand-redmi)
    - [Samsung](#debugging-brand-samsung)
    - [Sharp](#debugging-brand-sharp)
    - [Sonim](#debugging-brand-sonim)
    - [Sony](#debugging-brand-sony)
    - [TCL](#debugging-brand-tcl)
    - [Unihertz](#debugging-brand-unihertz)
    - [vivo](#debugging-brand-vivo)
    - [Xiaomi](#debugging-brand-xiaomi)
  - [Chọn một hệ điều hành](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Sự cố ghép nối không dây](#wireless-pairing)
  - [Thiếu gỡ lỗi không dây](#wireless-setting-missing)
  - [adb toolbox gặp khó khăn khi tìm kiếm dịch vụ ghép nối](#pairing-service-search)
  - [Mã ghép nối hiển thị nhưng không có thông báo](#pairing-notification-missing)
  - [Mã ghép nối hết hạn hoặc bị lỗi ngay lập tức](#pairing-code-fails)
- [Khi kết nối bị rớt](#reconnect-adb)
  - [Thiết bị ngắt kết nối khi khóa màn hình hoặc ứng dụng chạy ngầm](#adb-background-disconnect)
  - [Bạn đã chuyển mạng Wi-Fi hoặc khởi động lại điện thoại](#adb-reconnect-after-network)
  - [Thiết bị đã được ghép nối nhưng không kết nối](#adb-paired-no-connection)
- [Sự cố về quyền của ADB](#adb-permissions)
  - [Công tắc gỡ lỗi chuyển sang màu xám](#debugging-switch-blocked)
  - [Thiết bị kết nối nhưng hành động bị từ chối](#adb-operation-denied)
  - [Tệp không mở được hoặc ảnh chụp màn hình có màu đen](#adb-files-and-screenshots)
  - [APK sẽ không cài đặt hoặc cập nhật](#adb-apk-installation)
    - [Chữ ký không khớp](#apk-signature-mismatch)
    - [Phiên bản Android không tương thích](#apk-android-version)
    - [Trình cài đặt chưa hoàn chỉnh](#apk-missing-split)
    - [APK cũ hơn không thể thay thế phiên bản đã cài đặt](#apk-version-downgrade)
    - [Xác minh cài đặt không thành công](#apk-verification-failed)
    - [Cài đặt đã bị từ chối](#apk-install-confirmation-cancelled)
- [Gỡ lỗi USB ngừng hoạt động](#usb-debugging)
  - [Không có "Cho phép gỡ lỗi USB?" nhắc nhở](#usb-authorization-missing)
  - [Điện thoại chỉ sạc khi bị khóa](#usb-locked-charge-only)
  - [Kết nối bị rớt sau khi thay đổi chế độ USB](#usb-mode-disconnect)

Không tìm thấy Gỡ lỗi USB hoặc Gỡ lỗi không dây? Hãy xem [nhãn hiệu thiết bị của bạn](#device-brands). Nếu không kết nối được, hãy bắt đầu với [ghép đôi không dây](#wireless-pairing). Xem [kết nối bị ngắt](#reconnect-adb) hoặc [lỗi quyền truy cập](#adb-permissions) nếu sự cố xảy ra sau khi kết nối.

<a id="device-brands"></a>

## Tìm thiết bị của bạn


<a id="choose-debugging-brand"></a>

### Chọn một thương hiệu

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### Máy tính không thể tìm thấy máy tính bảng Fire ngay cả khi bật gỡ lỗi USB

Fire OS 7 với USB được đặt thành **Camera (PTP)** hoặc chế độ khác.

1. Kéo ngăn thông báo xuống, nhấn vào thông báo USB và chọn **Truyền tệp (File transfer)**. Nếu không có thông báo, hãy đi tới **Cài đặt → Tùy chọn thiết bị → Tùy chọn nhà phát triển → Kết nối máy tính USB**.
2. Khi được hỏi **Cho phép gỡ lỗi USB?**, hãy kiểm tra xem nó có dành cho máy tính của bạn hay không trước khi cho phép.

- [Hướng dẫn kết nối máy tính bảng Fire ADB của Amazon](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### Máy tính không nhìn thấy điện thoại có phụ kiện cắm vào cổng bên

Khi sử dụng cả hai cổng USB-C, cổng bên thường được ưu tiên. Cổng phía dưới có thể có chức năng hạn chế.

1. Rút phích cắm phụ kiện khỏi cổng USB-C bên cạnh và chỉ để lại cáp dữ liệu của máy tính được kết nối với cổng phía dưới.
2. Kiểm tra xem điện thoại hiện có xuất hiện trong danh sách thiết bị của máy tính hay không.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [Hướng dẫn cổng kép USB-C của ASUS](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Nhấn vào số bản dựng sẽ không mở khóa Tùy chọn nhà phát triển

Android 14, phiên bản hệ thống 2.4.8.

1. Trong cửa hàng ứng dụng Bigme, hãy đi tới **Hệ thống → Cài đặt** và cập nhật ứng dụng Cài đặt.
2. Quay lại **Giới thiệu về điện thoại**, nhấn lại vào số bản dựng và kiểm tra xem **Tùy chọn nhà phát triển (Developer options)** có xuất hiện hay không.

- Bigme HiBreak Pro

- [Thông số kỹ thuật hệ thống HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### Quá trình phát hiện ghép nối dừng lại khi bạn chuyển khỏi adb toolbox

Android 14, chương trình cơ sở 3.0.6, với **Làm mới ứng dụng nền** có sẵn trong Cài đặt.

1. Đi tới **Cài đặt → Làm mới ứng dụng nền** và cho phép adb toolbox chạy. Mở lại adb toolbox và ghép nối lại.

- Bigme HiBreak Pro Color

- [Thông số kỹ thuật hệ thống màu HiBreak Pro](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### Wi-Fi ngắt kết nối khi thiết bị đọc sách điện tử chuyển sang chế độ ngủ

Android 12.

1. Trong **Cài đặt → Nguồn**, tăng độ trễ trước khi Wi-Fi ngắt kết nối trong khi ngủ. Bạn cũng có thể giữ màn hình luôn sáng trong khi gỡ lỗi.
2. Đánh thức người đọc và kiểm tra xem Wi-Fi đã được kết nối chưa và **Gỡ lỗi không dây (Wireless debugging)** đã bật trước khi kết nối lại trong adb toolbox.

- Note Air3 C

- [Cài đặt nguồn và chế độ ngủ BOOX](https://help.boox.com/653d4/bf180/f6bee)
- [Thông số kỹ thuật BOOX chính thức](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### adb toolbox khởi động lại khi bạn chuyển về từ Cài đặt

Android 15 trên bản dựng cũ hơn FP5.VT2P.C.089.

1. Đi tới **Cài đặt → Hệ thống → Cập nhật hệ thống** và cài đặt FP5.VT2P.C.089 trở lên.
2. Sau khi điện thoại khởi động lại, hãy ghép nối lại adb toolbox.

- Fairphone 5

- [Ghi chú phát hành Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Gỡ lỗi không dây sẽ không kết nối trên 6 GHz Wi-Fi

Fairphone 5 đang chạy Android 15 trên bản dựng cũ hơn FP5.VT31.C.114. Bản dựng đó khắc phục được sự cố.

1. Đặt cả hai thiết bị trên cùng một mạng 2.4 GHz hoặc 5 GHz đáng tin cậy, sau đó ghép nối lại.
2. Để sử dụng 6 GHz, hãy đi tới **Cài đặt → Hệ thống → Cập nhật hệ thống** và cài đặt FP5.VT31.C.114 trở lên.

- [Sửa lỗi Fairphone 5 cho 6 GHz Wi-Fi](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### Tính năng gỡ lỗi USB đang bật nhưng điện thoại chỉ sạc

Trên /e/OS 4.2, **Hạn chế USB** trong **Trust** được đặt thành luôn từ chối các kết nối USB.

1. Đi tới **Cài đặt → Bảo mật và quyền riêng tư → Bảo mật và quyền riêng tư hơn → Tin cậy** và chọn **Hạn chế USB**.
2. Trên điện thoại của bạn, bạn chỉ có thể tạm thời cho phép USB khi đã mở khóa. Mở khóa điện thoại và kiểm tra xem máy tính có nhìn thấy nó không. Khôi phục cài đặt gốc của bạn khi bạn hoàn tất.

- Fairphone 5

- [Hỗ trợ Fairphone 5 /e/OS](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### Không có lời nhắc gỡ lỗi USB sau khi chọn Truyền tệp

Android 15.

1. Đi tới **Tùy chọn nhà phát triển → Cấu hình USB mặc định** và chọn **Không truyền dữ liệu**.
2. Giữ điện thoại luôn mở khóa. Nếu nó hỏi **Cho phép gỡ lỗi USB?**, hãy kiểm tra xem nó có dành cho máy tính của bạn hay không trước khi cho phép.

- Fairphone 6 (The Fairphone Gen. 6)

- [Các phiên bản Android được hỗ trợ cho Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### Thông báo ghép nối biến mất sau khi xóa bộ nhớ

Phiên bản au chạy Android 16.

1. Mở lại adb toolbox và bắt đầu ghép nối lại.
2. Để **メモリクリーナー** (Bộ nhớ dọn dẹp) đóng cho đến khi bạn nhập mã ghép nối.

- arrows We2

- [mũi tên Hướng dẫn sử dụng We2](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### Điện thoại đang ở chế độ Fastboot và ADB không nhìn thấy được

1. Sử dụng các nút âm lượng để tô sáng **Bắt đầu** và nhấn nút nguồn.
2. Khi Android khởi động, hãy mở khóa điện thoại, kiểm tra công tắc gỡ lỗi và kết nối lại.

- [Hướng dẫn chế độ Android Fastboot](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### Thông báo ghép nối không xuất hiện khi bật Extreme Battery Saver

Pixel 3 trở lên hỗ trợ Extreme Battery Saver.

1. Đi tới **Cài đặt → Pin → Trình tiết kiệm pin → Trình tiết kiệm pin tối đa**.
2. Chọn adb toolbox làm ứng dụng có thể tiếp tục chạy, sau đó bắt đầu ghép nối.

- [Cài đặt Trình tiết kiệm pin Pixel Extreme](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### Bàn phím sẽ đóng ngay khi bạn nhấn vào thông báo ghép nối

Điện thoại chạy Android 14 và đã cài đặt Edge Gestures.

1. Tạm dừng cử chỉ cạnh. Mở rộng thông báo ghép nối adb toolbox và nhập mã gồm sáu chữ số vào trường văn bản của nó.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### Mã ghép nối không thành công trên Wi-Fi 7

Android 15 với Wi-Fi 7 sử dụng cả hai băng tần 5 GHz và 6 GHz.

1. Đặt điện thoại trên mạng 2.4 GHz đáng tin cậy của bộ định tuyến. Nếu bạn đang ghép nối từ một thiết bị khác, hãy đặt thiết bị đó vào cùng một mạng.
2. Mở hộp thoại ghép nối mới trên điện thoại và sử dụng mã gồm sáu chữ số mới.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### Điện thoại đã được ghép nối nhưng không kết nối được

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Kiểm tra số bản dựng trong **Cài đặt → Giới thiệu về điện thoại**.
2. Nếu số bản dựng khớp, hãy cài đặt mọi bản cập nhật hệ thống có sẵn và ghép nối lại.

- [Ghi chú phát hành Android 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Gỡ lỗi ngắt kết nối sau khi chạm vào cài đặt nhanh Wi-Fi

Trên Android 17 (CP3A.261005.005), điện thoại có thể ngắt mạng trước đó ngay cả khi Wi-Fi vẫn bật.

1. Chạm và giữ cài đặt nhanh Wi-Fi để mở danh sách mạng.
2. Tham gia lại mạng Wi-Fi đáng tin cậy mà bạn đang gỡ lỗi. Khi nó hiển thị **Đã kết nối**, hãy kiểm tra lại địa chỉ trong **Gỡ lỗi không dây (Wireless debugging)**.

- Google Pixel 10a

- [Cài đặt kết nối Pixel Wi-Fi](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Ứng dụng hoặc tệp của bạn biến mất trong Chế độ sửa chữa

Áp dụng cho các mẫu Pixel được hỗ trợ đã cài bản cập nhật Android 14 tháng 12 năm 2023 hoặc mới hơn.

1. Sau khi sửa chữa, chủ sở hữu có thể thoát qua **Cài đặt → Hệ thống → Chế độ sửa chữa** và xác minh danh tính của họ khi được nhắc.
2. Sau khi điện thoại khởi động lại, hãy mở adb toolbox và kiểm tra các ứng dụng hoặc tệp gốc.

- [Hướng dẫn về Chế độ sửa chữa pixel](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### 32-bit APK sẽ không cài đặt

Hai mẫu Pixel này chỉ hỗ trợ các ứng dụng 64-bit kể từ khi phát hành Android 13 ban đầu. 32-bit APK có thể bị lỗi với INSTALL_FAILED_NO_MATCHING_ABIS.

1. Yêu cầu nhà xuất bản ứng dụng cung cấp bản phát hành 64-bit và cài đặt phiên bản đó.

- Google Pixel 7
- Google Pixel 7 Pro

- [Khả năng tương thích ứng dụng Android 64-bit](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### Cảnh báo chất lỏng hoặc mảnh vụn xuất hiện và máy tính không nhìn thấy điện thoại

1. Rút cáp USB. Nếu cổng bị ướt, hãy tắt điện thoại và để khô ở nhiệt độ phòng.
2. Kết nối lại máy tính sau khi Android cho biết việc sử dụng cổng USB là an toàn.

- [Trợ giúp về cảnh báo cổng Pixel USB](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Kết nối USB mới không thành công khi điện thoại bị khóa

Android 16 trở lên với **USB Protection** được bật trong Bảo vệ nâng cao.

1. Mở khóa điện thoại của bạn, sau đó kết nối lại với máy tính.

- [Mẫu Pixel và ngày phát hành](https://support.google.com/pixelphone/answer/15738422)
- [Các phiên bản Android có Bảo vệ USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [Bảo vệ USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### Về điện thoại không có số bản dựng bạn có thể nhấn

Cổ phiếu Android 11 của Hisense.

1. Đi tới **Cài đặt → Giới thiệu về điện thoại** và nhấn **Phiên bản hạt nhân** liên tục cho đến khi điện thoại bật Chế độ nhà phát triển.
2. Quay lại Cài đặt và mở **Tùy chọn nhà phát triển (Developer options)** để tìm nút chuyển gỡ lỗi.

- Hisense A9 (HLTE556N)


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### Tùy chọn nhà phát triển bị thiếu khi thiết lập thiết bị cho trẻ em

Magic UI 4–6 hoặc MagicOS 7–11, với chế độ trẻ em được bật trong Cân bằng kỹ thuật số trên điện thoại hoặc máy tính bảng.

1. Mở **Cân bằng kỹ thuật số** trong Cài đặt và kiểm tra xem chế độ trẻ em có bật hay không.
2. Yêu cầu phụ huynh xác nhận xem có cho phép gỡ lỗi hay không. Sử dụng thiết bị khác nếu cần giữ nguyên biện pháp bảo vệ trẻ em.

- [Các hạn chế và phiên bản được hỗ trợ của chế độ con HONOR](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [Hạn chế của thiết bị Cân kỹ thuật số HONOR](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### Gỡ lỗi không dây bị thiếu trong tùy chọn Nhà phát triển

HONOR 50 trên Magic UI 5.0 hoặc HONOR X30 trên Magic UI 6.1 (Android 12).

1. Kiểm tra phiên bản trong **Cài đặt → Giới thiệu về điện thoại**. Trên HONOR 50, hãy tìm MagicOS 7.0 trở lên trong **Hệ thống & cập nhật → Cập nhật phần mềm**.
2. Nếu vẫn thiếu công tắc sau khi cập nhật, [bật gỡ lỗi không dây từ máy tính](open-wireless-debugging.md).

- HONOR 50 5G
- HONOR X30


<a id="honor-70-wireless-auth-retry"></a>

##### Kết nối đầu tiên hiển thị “Không được phép” sau khi ghép nối

Android 14 khi sử dụng địa chỉ được phát hiện tự động.

1. Kiểm tra xem bản ghi vẫn xuất hiện trong **Thiết bị đã ghép nối**. Quay lại **Gỡ lỗi không dây (Wireless debugging)** và lưu ý địa chỉ và cổng kết nối IP hiện tại.
2. Nhập địa chỉ và cổng theo cách thủ công vào adb toolbox. Nếu kết nối đầu tiên không được phép, hãy thử lại với cùng chi tiết.
3. Nếu vẫn không kết nối, [bật gỡ lỗi không dây từ máy tính](open-wireless-debugging.md) và sử dụng cổng cố định.

- HONOR 70 (FNE-AN00)


<a id="honor-stay-connected-while-asleep"></a>

##### Wi-Fi giảm khi màn hình tắt

Magic UI 4–6 hoặc MagicOS 7–11 với tính năng **Luôn kết nối khi ở chế độ ngủ** trong Cài đặt.

1. Tìm kiếm Cài đặt cho **Luôn kết nối khi ngủ**, bật tính năng này rồi kết nối lại trong adb toolbox.

- [Cài đặt ngắt kết nối HONOR Wi-Fi và các phiên bản được hỗ trợ](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [Truy cập mạng HONOR trong khi ngủ](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### Android đóng ứng dụng khi màn hình tắt hoặc ứng dụng chạy ở chế độ nền

MagicOS có sẵn **Khởi chạy ứng dụng** và adb toolbox vẫn được quản lý tự động.

1. Tìm kiếm Cài đặt cho **Khởi chạy ứng dụng**, tìm adb toolbox và tắt **Quản lý tự động**.
2. Bật **Chạy ở chế độ nền**. Mở lại adb toolbox và khóa màn hình lại để kiểm tra.

- [Cài đặt ứng dụng nền HONOR](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Tính năng gỡ lỗi không dây được bật sau khi khởi động lại nhưng điện thoại không kết nối được

MagicOS 11 (Android 17).

1. Mở khóa điện thoại và tham gia lại mạng Wi-Fi đáng tin cậy mà bạn đã sử dụng để gỡ lỗi.
2. Đi tới **Tùy chọn nhà phát triển → Gỡ lỗi không dây** rồi tắt và bật lại. Kết nối lại trong adb toolbox với địa chỉ và cổng hiện tại.

- HONOR Magic8 Pro (BKQ-N49)

- [Các mẫu và bản cập nhật HONOR Magic8 Pro](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Tệp của bạn bị thiếu trong Chế độ bảo trì

Trên các phiên bản Magic UI hoặc MagicOS được hỗ trợ, Chế độ bảo trì sẽ ẩn dữ liệu cá nhân của chủ sở hữu trong quá trình sửa chữa.

1. Sau khi sửa chữa, chủ sở hữu có thể truy cập **HONOR của tôi → Dịch vụ → Khác → Sửa chữa thiết bị → Chế độ bảo trì**.
2. Sao lưu mọi tệp được tạo trong quá trình sửa chữa mà bạn muốn giữ lại. Tắt Chế độ bảo trì, mở khóa thiết bị khi được nhắc, sau đó kết nối lại trong adb toolbox.

- [Chế độ bảo trì HONOR: các bước thoát và các phiên bản được hỗ trợ](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [Chế độ bảo trì HONOR bảo vệ dữ liệu cá nhân như thế nào](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB đã được kết nối nhưng không có lời nhắc gỡ lỗi

MagicOS 7.0 với USB được đặt thành **Chỉ sạc**.

1. Đảm bảo **Gỡ lỗi USB (USB debugging)** được bật. Nếu **Nguồn âm thanh** có sẵn trong **Tùy chọn nhà phát triển → Chọn Cấu hình USB**, hãy thử chọn tạm thời.
2. Khi lời nhắc gỡ lỗi xuất hiện, hãy xác nhận rằng đó là dành cho máy tính của bạn và nhấn **Cho phép (Allow)**. Kiểm tra danh sách thiết bị. Khôi phục chế độ USB ban đầu của bạn khi bạn hoàn tất.

- HONOR 80 GT (AGT-AN00)


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### Gỡ lỗi USB tắt sau khi bạn thoát khỏi tùy chọn Nhà phát triển hoặc để điện thoại ở chế độ chờ

1. Trong **Tùy chọn nhà phát triển (Developer options)**, hãy bật **Cho phép gỡ lỗi ADB ở chế độ chỉ sạc**.
2. Bật lại **USB debug (USB debugging)** và kiểm tra xem máy tính có tìm thấy điện thoại hay không.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### Gỡ lỗi không dây bị thiếu trong tùy chọn Nhà phát triển

Một số bản phát hành EMUI 10–13, EMUI 15.0 và HarmonyOS 2–4, cùng với EMUI 14.2 trên Mate X3.

1. Mở **Cài đặt → Giới thiệu về điện thoại** và ghi lại số bản dựng đầy đủ. So sánh nó với hướng dẫn của Huawei bên dưới.
2. Nếu phiên bản đó không có công tắc ghép nối không dây, Huawei khuyên bạn nên gỡ lỗi USB bằng cáp dữ liệu và máy tính.

- [Các phiên bản Huawei không có công tắc gỡ lỗi không dây](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Thông tin Huawei Mate X3 cho EMUI 14.2](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### Tùy chọn nhà phát triển hoặc gỡ lỗi USB không khả dụng ở chế độ con

Chế độ trẻ em được bật trong Digital Balance trên điện thoại hoặc máy tính bảng Huawei.

1. Hãy yêu cầu phụ huynh xác nhận xem thiết bị này có được phép gỡ lỗi hay không.

- [Khắc phục sự cố chuyển đổi gỡ lỗi Huawei USB](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT không hiển thị mã ghép nối không dây Android

adb toolbox không thể kết nối qua ADB với điện thoại chạy HarmonyOS NEXT. Các thiết bị này sử dụng HDC để gỡ lỗi.

1. Kiểm tra phiên bản hệ thống trong **Cài đặt → Giới thiệu về điện thoại**.
2. Nếu việc nhấn vào **Tùy chọn nhà phát triển (Developer options)** trong Zhuoyitong không có tác dụng gì và không có mã gồm sáu chữ số, hãy sử dụng thiết bị Android hỗ trợ ADB.

- [Mô hình và phiên bản hệ thống](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Model và phiên bản sản phẩm](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [Hỗ trợ ADB và HDC theo hệ điều hành](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [Hướng dẫn gỡ lỗi HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Hướng dẫn tương thích ứng dụng HarmonyOS của Huawei](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### Quá trình phát hiện ghép nối sẽ dừng khi bạn chuyển sang Cài đặt

EMUI 9.0 trở lên với tính năng **Khởi chạy ứng dụng** trong trình quản lý hệ thống.

1. Mở **Trình tối ưu hóa → Khởi chạy ứng dụng** và tìm adb toolbox.
2. Quản lý ứng dụng theo cách thủ công và cho phép ứng dụng chạy ở chế độ nền. Sau đó quay lại adb toolbox và ghép nối.

- [Cài đặt ứng dụng nền Huawei](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Điện thoại chuyển sang dữ liệu di động và ngừng gỡ lỗi khi Wi-Fi yếu

Điện thoại có **Wi-Fi+** trong Cài đặt.

1. Mở thêm tùy chọn trong **Cài đặt → Wi-Fi** và tìm **Wi-Fi+**.
2. Tạm thời tắt **Wi-Fi+** và tham gia lại mạng Wi-Fi đáng tin cậy mà bạn đã sử dụng để gỡ lỗi. Nếu cần, hãy xem [cách kết nối lại sau khi thay đổi hoặc khởi động lại Wi-Fi](#adb-reconnect-after-network).

- [Hướng dẫn Huawei Wi-Fi+](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### Tùy chọn dành cho nhà phát triển vẫn hoạt động nhưng ứng dụng và tệp của bạn bị thiếu

Chế độ bảo trì đang hoạt động trên điện thoại hoặc máy tính bảng Huawei. Một số thiết bị EMUI 12–15 có cài đặt này.

1. Sau khi sửa chữa, chủ sở hữu có thể mở thông báo **Chế độ bảo trì (Maintenance mode)** và chọn **Đóng**. Một đường dẫn khác là **HUAWEI của tôi → Hỗ trợ → Dịch vụ nhanh → Khác → Chế độ bảo trì**.
2. Sao lưu mọi tệp bạn muốn giữ lại từ Chế độ bảo trì trước khi thoát. Nhập mã PIN, hình mở khóa hoặc mật khẩu màn hình khóa của bạn khi được nhắc, sau đó kết nối lại.

- [Hạn chế của Chế độ bảo trì Huawei đối với các ứng dụng và tệp](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Chế độ bảo trì Huawei và các phiên bản EMUI được hỗ trợ](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite kết nối được nhưng tool ADB của máy tính không tìm thấy điện thoại

Điều này áp dụng nếu HiSuite được kết nối qua HDB và điện thoại cũng hỗ trợ gỡ lỗi USB.

1. Cài đặt HDB của HiSuite tách biệt với **Gỡ lỗi USB (USB debugging)**. Trên điện thoại, bật **Gỡ lỗi USB (USB debugging)** trong **Tùy chọn nhà phát triển (Developer options)**.
2. Khi điện thoại hỏi **Cho phép gỡ lỗi USB?**, hãy xác minh rằng đó là dành cho máy tính đáng tin cậy của riêng bạn, sau đó nhấn **Cho phép (Allow)**.

- [Hướng dẫn kết nối Huawei HiSuite HDB và ADB](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### ADB không hoạt động ở chế độ chỉ sạc

Điện thoại chạy phiên bản EMUI hoặc HarmonyOS 4.x hỗ trợ ADB. Xem trong **Tùy chọn nhà phát triển (Developer options)** để biết cài đặt cho phép gỡ lỗi ADB ở chế độ chỉ sạc.

1. Trong **Tùy chọn nhà phát triển (Developer options)**, hãy bật cài đặt cho phép gỡ lỗi ADB ở chế độ **Chỉ sạc**.
2. Kiểm tra xem **Gỡ lỗi USB (USB debugging)** đã bật chưa.

- [Mô hình và phiên bản hệ thống](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [Gỡ lỗi ADB ở chế độ chỉ sạc](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### Điện thoại yêu cầu quyền vào lần đầu tiên bạn cài đặt APK thông qua ADB

XOS 16 (Android 16).

1. Đọc lời nhắc **Cài đặt qua USB** trên điện thoại mà bạn đang cài đặt ứng dụng. Xác nhận bạn đã bắt đầu cài đặt.
2. Nếu bạn tin tưởng vào nguồn của APK, hãy xác nhận trên điện thoại. Sau đó quay lại adb toolbox để kiểm tra kết quả.

- Infinix HOT 60 Pro+ (X6886)

- [Tính khả dụng của bản cập nhật XOS 16 cho Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB đã được kết nối nhưng điện thoại từ chối cài đặt APK

Model X678B chạy Android 14.

1. Kiểm tra xem ứng dụng có sẵn trong cửa hàng ứng dụng hay không.
2. Nếu ứng dụng chỉ có sẵn dưới dạng APK, hãy đảm bảo bạn nhận được ứng dụng đó từ nhà xuất bản. Mở nó trong trình quản lý tập tin trên điện thoại nơi bạn muốn cài đặt nó. Nếu nó vẫn bị chặn, hãy đọc lời nhắc và yêu cầu nhà xuất bản cung cấp phiên bản tương thích.

- Infinix NOTE 30 Pro (X678B)


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### Ứng dụng ngừng tìm kiếm dịch vụ ghép nối khi bạn chuyển sang Cài đặt

Nếu quá trình khám phá dừng lại khi bạn chuyển sang Cài đặt, hãy tìm **Tiêu thụ năng lượng nền cao** hoặc quản lý năng lượng nền trong cài đặt pin. Một số thiết bị OriginOS 6 cũng có tùy chọn này.

1. Vào **Cài đặt → Pin** và mở cài đặt sử dụng nguồn điện nền. Cho phép adb toolbox chạy ở chế độ nền, sau đó bắt đầu ghép nối lại.


<a id="iqoo-usb-simulated-touch"></a>

##### Các thao tác được gửi qua USB không làm gì cả

Một số điện thoại OriginOS hoặc Funtouch OS có tùy chọn mô phỏng nhấn USB trong **Tùy chọn nhà phát triển (Developer options)**.

1. Bật **Vòi mô phỏng USB** trong **Tùy chọn nhà phát triển (Developer options)** và thử nhấn lại.
2. Khôi phục cài đặt gốc khi bạn hoàn tất.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Tùy chọn nhà phát triển hoặc gỡ lỗi USB không khả dụng trên điện thoại được quản lý

Nếu điện thoại của bạn được quản lý bằng Kyocera Device Control 6.0, quản trị viên có thể tắt tùy chọn Nhà phát triển hoặc gỡ lỗi USB. Điều này cũng có thể ảnh hưởng đến DuraForce EX chạy Android 13–15.

1. Nếu bạn hoàn toàn không thể mở **Tùy chọn nhà phát triển (Developer options)**, hãy yêu cầu quản trị viên kiểm tra **Tắt tính năng gỡ lỗi** (デバッグ機能の無効化) trong Device Control.
2. Nếu chỉ gỡ lỗi USB không khả dụng, hãy yêu cầu quản trị viên kiểm tra **Tắt gỡ lỗi USB** (USB デバッグの無効化) trong các hạn chế của USB.

- [Các thiết bị và hệ thống được hỗ trợ của Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Chính sách gỡ lỗi của Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### Máy tính không thể nhìn thấy máy tính bảng có cả hai cổng USB-C đang được sử dụng

Nếu cả hai cổng USB-C đều đã cắm phụ kiện hoặc cáp thì máy tính bảng sẽ ưu tiên cho cổng 10 Gbps ở bên cạnh.

1. Rút phích cắm phụ kiện khỏi cổng USB-C khác. Chỉ để lại cáp kết nối với máy tính.
2. Nếu máy tính được kết nối với cổng dưới cùng, hãy di chuyển cáp sang cổng bên 10 Gbps và kiểm tra lại danh sách thiết bị.

- Lenovo Legion Tab (TB320FC)

- [Sơ đồ và cổng ưu tiên của Lenovo Legion Tab USB-C](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Điện thoại Flyme kết nối nhưng hành động bị từ chối

Tìm kiếm **Bảo vệ thanh toán Flyme** trong **Tùy chọn nhà phát triển (Developer options)**.

1. Nếu tính năng bảo vệ thanh toán Flyme đang chặn hành động, hãy lưu ý cài đặt hiện tại rồi tạm thời tắt nó đi. Bảo vệ thanh toán bị tạm dừng trong khi tắt.
2. Kết nối lại và thử lại hành động bị chặn. Khôi phục cài đặt gốc khi bạn hoàn tất.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### Chế độ nhà phát triển đang bật nhưng không có nút gỡ lỗi USB

Android 11, phiên bản hệ thống MAS_EPD305_L81B804_T44_V09.

1. Mở **Cài đặt → Quản lý ứng dụng** trên thiết bị đọc sách điện tử và bật **Gỡ lỗi USB (USB debugging)** tại đó.
2. Kiểm tra xem máy tính có thể nhìn thấy thiết bị hay không. Nếu nó vẫn bị thiếu, hãy xem [Gỡ lỗi USB ngừng hoạt động](#usb-debugging).

- Moaan InkPalm Plus


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Gỡ lỗi không dây hiển thị địa chỉ IP nhưng không có cổng sau khi khởi động lại

Điều này có thể xảy ra trên Android 15 nếu bạn khởi động lại sau khi sử dụng gỡ lỗi USB.

1. Trên điện thoại bạn muốn kết nối, hãy tắt **Gỡ lỗi không dây (Wireless debugging)** rồi bật lại trong **Tùy chọn nhà phát triển (Developer options)**.
2. Đợi cả hai giá trị xuất hiện trong **Địa chỉ & Cổng IP**, sau đó kết nối lại trong adb toolbox bằng cổng mới.

- motorola edge 40 neo

- [Hướng dẫn sử dụng Motorola Edge 40 Neo Android 15](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### Ứng dụng trong Thư mục bảo mật không hiển thị thông báo ghép nối

Nếu adb toolbox được cài đặt trong **Thư mục bảo mật** của Moto Secure trên Android 13, 14 hoặc 16, hãy kiểm tra xem thư mục đó có ẩn thông báo hay không.

1. Bạn có thể ghép nối bằng bản sao adb toolbox bên ngoài Thư mục bảo mật.
2. Để ghép nối bên trong thư mục, hãy mở khóa và mở **Trình quản lý thông báo** từ menu của thư mục đó. Trên các phiên bản mới hơn, trước tiên hãy mở **Cài đặt khác**. Cho phép thông báo trước khi ghép nối lại.

- [Thông báo Moto Secure trên Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Thông báo Moto Secure trên Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Thông báo Moto Secure trên Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### Thiếu thông báo ghép nối khi bật Moto Unplugged

Trên Android 14 và 16, Moto Unplugged ẩn thông báo khỏi bảng thông báo.

1. Kết thúc Moto Unplugged khỏi Cài đặt nhanh hoặc tiện ích màn hình chính của nó.
2. Mở lại adb toolbox và ghép nối lại. Kéo ngăn thông báo xuống và tìm thông báo ghép nối.

- [Hướng dẫn rút phích cắm Moto cho Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Hướng dẫn rút phích cắm Moto cho Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### Trình tiết kiệm pin chuyển sang màu xám adb toolbox và ẩn thông báo ghép nối

Trên Android 16 có bật **Trình tiết kiệm pin tối đa**.

1. Mở Cài đặt nhanh rồi chạm và giữ **Tiết kiệm pin**. Chuyển sang **Tiêu chuẩn** hoặc tạm thời tắt Trình tiết kiệm pin.
2. Đợi biểu tượng adb toolbox trở lại bình thường, sau đó mở ứng dụng và ghép nối.

- [Motorola Tiết kiệm pin tối đa trên Android 16](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### Kết nối chỉ bị rớt khi màn hình tắt

Android 16.

1. Đi tới **Cài đặt → Pin → Tối ưu hóa chế độ chờ ứng dụng** và chọn adb toolbox.
2. Tắt tính năng tự động tối ưu hóa cho ứng dụng. Đặt **Tối ưu hóa giấc ngủ ở chế độ chờ** thành **Không tối ưu hóa**, sau đó tắt màn hình và thử lại.

- moto g35 5G

- [Cài đặt tối ưu hóa chế độ chờ Moto G35 5G](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### Thông báo ghép nối sẽ không mở khi chia sẻ màn hình của bạn

Model CPH2451 chạy OxygenOS 15.0.0.203.

1. Dừng chia sẻ màn hình của bạn và ghép nối lại. Nếu vẫn không có thông báo, hãy xem [Mã ghép nối hiển thị nhưng không có thông báo](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### Gỡ lỗi ngắt kết nối nhanh chóng khi bạn khóa hoặc mở khóa màn hình

Android 16 sử dụng cổng cố định 5555.

1. Đợi điện thoại trực tuyến trở lại, sau đó tiếp tục công việc bạn đang làm.
2. Nếu nó vẫn ngoại tuyến, hãy kết nối lại trong adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### Sự cố về quyền của ADB

Trên OnePlus Nord CE5 (OxygenOS 16.0.0), một hành động bị từ chối ngay cả khi điện thoại được kết nối. Trên OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)), nút chuyển **Giám sát quyền** có thể bị thiếu.

1. Mở **Tùy chọn nhà phát triển (Developer options)** và tìm nút chuyển được mô tả bên dưới. Lưu ý cài đặt ban đầu của nó.
2. Hãy tắt **giám sát quyền** hoặc tạm thời bật **Tắt giám sát quyền** hoặc **Tắt tối ưu hóa hệ thống** nếu điện thoại của bạn sử dụng nhãn đó.
3. Kết nối lại trong adb toolbox và thử lại hành động. Khôi phục cài đặt chuyển đổi ban đầu khi bạn hoàn tất.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### Truyền tệp hoạt động nhưng máy tính không thể tìm thấy thiết bị gỡ lỗi USB

Điện thoại chạy OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) và máy tính chạy Windows 10.

1. Nếu tùy chọn Nhà phát triển có **Tắt giám sát quyền**, bạn có thể bật tạm thời. Khởi động lại điện thoại và chọn **Truyền tập tin (File transfer)** làm chế độ USB.
2. Kiểm tra danh sách thiết bị. Sau khi điện thoại được cấp phép lại, hãy khôi phục **Tắt giám sát quyền** về trạng thái ban đầu và đảm bảo kết nối vẫn hoạt động.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### Tùy chọn nhà phát triển bị thiếu sau khi tối ưu hóa trong Trình quản lý điện thoại

1. Đi tới **Cài đặt → Giới thiệu về thiết bị → Phiên bản** và nhấn **Số bản dựng (Build number)** bảy lần.
2. Quay lại **Tùy chọn nhà phát triển (Developer options)** và kiểm tra xem **Gỡ lỗi không dây (Wireless debugging)** có bật hay không.

- [Hướng dẫn tùy chọn dành cho nhà phát triển OPPO](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### adb toolbox không thể kết nối với thiết bị khác mặc dù điện thoại đang sử dụng Wi-Fi

ColorOS 7 trở lên với cài đặt truy cập mạng cho từng ứng dụng.

1. Đi tới **Cài đặt → Mạng di động** hoặc **Thẻ SIM và dữ liệu di động**, sau đó tìm quyền truy cập mạng ứng dụng trong **Sử dụng dữ liệu**.
2. Tìm adb toolbox và cho phép nó sử dụng Wi-Fi. Nếu ứng dụng vẫn không tìm thấy thiết bị, hãy xem [việc cần làm khi ghép nối bị kẹt](#pairing-service-search).

- [Quyền mạng ứng dụng OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### TCP/IP có thể ngừng hoạt động sau khi ngắt kết nối hoặc tắt màn hình

Trên một số điện thoại OPPO, cổng TCP/IP có thể ngừng hoạt động sau khi bạn ngắt kết nối hoặc màn hình tắt. Nếu bạn không thể kết nối lại, hãy bật lại TCP/IP.

1. Kết nối điện thoại với máy tính của bạn bằng cáp USB, sau đó làm theo [Bật gỡ lỗi không dây từ máy tính](open-wireless-debugging.md) để bật lại TCP/IP.
2. Quay lại adb toolbox và kết nối lại với thiết bị.


<a id="oppo-adb-permissions"></a>

##### Sự cố về quyền của ADB

Nếu một hành động bị từ chối, hãy tìm tính năng giám sát quyền trong **Tùy chọn nhà phát triển (Developer options)**.

1. Lưu ý cài đặt gốc. Tắt **Giám sát quyền** hoặc bật **Tắt giám sát quyền** nếu đó là cách công tắc được gắn nhãn.
2. Kết nối lại và thử lại hành động bị chặn. Khôi phục cài đặt gốc khi bạn hoàn tất.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### Tùy chọn nhà phát triển biến mất sau khi quét ứng dụng Bảo mật

1. Mở **Giới thiệu về điện thoại** và nhấn vào phiên bản OS hoặc MIUI nhiều lần.
2. Đi tới **Cài đặt bổ sung → Tùy chọn nhà phát triển** và kiểm tra **Gỡ lỗi USB (USB debugging)**.
3. Đợi cho đến khi bạn gỡ lỗi xong trước khi quét hoặc tối ưu hóa lại điện thoại.

- [Tùy chọn nhà phát triển biến mất sau khi tối ưu hóa trong ứng dụng Bảo mật](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### Ghép nối không thành công ngay khi bạn nhập mã

Kiểm tra xem cài đặt thông báo của MIUI có bao gồm **kiểu hiển thị thông báo (Notification display style)** hay không.

1. Trong cài đặt thông báo, hãy mở **kiểu hiển thị thông báo (Notification display style)** và chọn **Android** hoặc kiểu gốc.
2. Mở lại hộp thoại ghép nối và nhập mã gồm sáu chữ số mới vào thông báo ghép nối.
3. Khi một mục mới xuất hiện trong **Gỡ lỗi không dây → Thiết bị được ghép nối**, hãy kết nối trong adb toolbox.


<a id="poco-adb-permissions"></a>

##### Điện thoại kết nối nhưng Android chặn một hành động

Tìm **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))** trong **Tùy chọn nhà phát triển (Developer options)**.

1. Bật cả **Gỡ lỗi USB (USB debugging)** và **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))** trong tùy chọn Nhà phát triển.
2. Nếu điện thoại yêu cầu bạn xác minh tài khoản hoặc SIM, hãy làm theo lời nhắc.
3. Kết nối lại và thử lại hành động. Android vẫn có thể chặn quyền truy cập vào các tệp riêng tư của ứng dụng khác.


<a id="poco-miui-debugging-account"></a>

##### Điện thoại yêu cầu bạn đăng nhập hoặc lắp SIM

Một số điện thoại MIUI hoặc HyperOS yêu cầu bạn đăng nhập vào Tài khoản Xiaomi hoặc lắp SIM khi bạn bật **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))** hoặc **Cài đặt qua USB**.

1. Giữ điện thoại trực tuyến. Làm theo lời nhắc để đăng nhập vào Tài khoản Xiaomi của bạn hoặc kiểm tra xem điện thoại có nhận dạng SIM của bạn không.
2. Quay lại **Tùy chọn nhà phát triển (Developer options)** và thử lại công tắc tương tự. Nếu bạn vẫn không bật được, hãy liên hệ với bộ phận hỗ trợ của Xiaomi.

- [Hạn chế SIM của Xiaomi đối với việc cài đặt USB](https://privacy.mi.com/security-pad-global/en_US/)

##### Các lần nhấn phím được gửi từ adb toolbox không hoạt động

Android 12 với **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))** có sẵn trong tùy chọn Nhà phát triển.

1. Trong tùy chọn Nhà phát triển, hãy bật **Gỡ lỗi USB (USB debugging)** và **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))**.
2. Hoàn tất bất kỳ xác minh tài khoản hoặc SIM nào mà điện thoại yêu cầu.
3. Khởi động lại điện thoại, kết nối lại trong adb toolbox và thử lại khóa.

- POCO F3

- [Hướng dẫn thiết lập gỡ lỗi thiết bị của Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### Kết nối gỡ lỗi không dây nhưng một hành động bị từ chối

Android 13 (realme UI 4.0) với **Tắt giám sát quyền** trong tùy chọn Nhà phát triển.

1. Cuộn xuống **Ứng dụng** trong **Tùy chọn nhà phát triển (Developer options)** và bật **Tắt giám sát quyền** ở cuối phần đó.
2. Quay lại adb toolbox và thử lại hành động. Khôi phục cài đặt gốc khi bạn hoàn tất.

- realme GT 2 Pro

- [ghi chú realme GT 2 Pro Android 13](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Điện thoại chỉ sạc trên USB sau khi cập nhật

Trên REDMAGICOS10.0.6MR1_EU, điều này có thể xảy ra khi bật gỡ lỗi USB và không có lời nhắc chọn chế độ USB.

1. Lưu công việc của bạn. Tắt nguồn điện thoại hoàn toàn, sau đó nhấn nút nguồn để bật.
2. Nếu sự cố vẫn tiếp diễn, hãy kiểm tra **Bản cập nhật hệ thống** để biết bản phát hành mới hơn.

- REDMAGIC 9S Pro (NX769J)

- [Ghi chú phát hành REDMAGIC 9S Pro chính thức](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### Quá trình khám phá dừng khi màn hình tắt và tiếp tục lại khi thức dậy

HyperOS OS4.0.5 (Android 16).

1. Đánh thức điện thoại bạn muốn kết nối và kiểm tra địa chỉ IP hiện tại cũng như cổng kết nối trên màn hình **Gỡ lỗi không dây (Wireless debugging)** chính.
2. Nếu thiết bị vẫn được ghép nối, hãy nhập địa chỉ và cổng đó vào adb toolbox và kết nối lại.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### Gỡ lỗi ngắt quãng theo lịch trình

Nếu kết nối bị ngắt vào cùng một thời điểm mỗi ngày, hãy kiểm tra xem điện thoại có được đặt tắt theo lịch hay không.

1. Vào **Cài đặt → Pin → Tính năng bổ sung → Lên lịch bật/tắt nguồn** và kiểm tra thời gian tắt máy.
2. Lên lịch tắt máy sau khi bạn gỡ lỗi xong. Nếu điện thoại đã tắt, hãy bật và mở khóa. Kiểm tra **Gỡ lỗi không dây (Wireless debugging)** và kết nối lại.

- REDMI Note 13 Pro 5G

- [REDMI Note 13 Pro 5G xử lý sự cố về nguồn theo lịch trình](https://www.mi.com/global/support/faq/details/KA-569519/)

##### Các lần nhấn phím được gửi từ adb toolbox không hoạt động

Android 12 với **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))** có sẵn trong tùy chọn Nhà phát triển.

1. Trong tùy chọn Nhà phát triển, hãy bật **Gỡ lỗi USB (USB debugging)** và **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))**.
2. Hoàn tất bất kỳ xác minh tài khoản hoặc SIM nào mà điện thoại yêu cầu.
3. Khởi động lại điện thoại, kết nối lại trong adb toolbox và thử lại khóa.

- Redmi K40

- [Hướng dẫn thiết lập gỡ lỗi thiết bị của Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### Điện thoại yêu cầu bạn đăng nhập hoặc lắp SIM

Một số điện thoại MIUI hoặc HyperOS yêu cầu bạn đăng nhập vào Tài khoản Xiaomi hoặc lắp SIM khi bạn bật **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))** hoặc **Cài đặt qua USB**.

1. Giữ điện thoại trực tuyến. Làm theo lời nhắc để đăng nhập vào Tài khoản Xiaomi của bạn hoặc kiểm tra xem điện thoại có nhận dạng SIM của bạn không.
2. Quay lại **Tùy chọn nhà phát triển (Developer options)** và thử lại công tắc tương tự. Nếu bạn vẫn không bật được, hãy liên hệ với bộ phận hỗ trợ của Xiaomi.

- [Hạn chế SIM của Xiaomi đối với việc cài đặt USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### Tùy chọn nhà phát triển hoàn toàn không mở

Điện thoại Samsung do tổ chức quản lý và chạy Android 11 trở lên.

1. Hỏi quản trị viên xem Knox Guard có tắt chế độ ADB và Nhà phát triển hay không.

- [Chính sách gỡ lỗi của Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### Trình chặn tự động ngăn chặn việc gỡ lỗi

One UI 6.0 trở lên. Trên Galaxy S23 Ultra, hãy kiểm tra Trình chặn tự động nếu cả hai công tắc gỡ lỗi đều chuyển sang màu xám.

1. Mở **Cài đặt → Bảo mật và quyền riêng tư → Trình chặn tự động** và kiểm tra xem nó có bật hay không.
2. Chỉ tắt **Trình chặn tự động (Auto Blocker)** trên thiết bị của riêng bạn và trong khi sử dụng mạng đáng tin cậy với các thiết bị mà bạn tin cậy. Quay lại **Tùy chọn nhà phát triển (Developer options)** và bật nút gỡ lỗi mà bạn cần. Bật lại Trình chặn tự động khi bạn hoàn tất.
3. Nếu việc gỡ lỗi thành công nhưng sau đó dừng lại, hãy kiểm tra xem **Bật tự động** có đang bật hay không. Trên One UI 8.5 trở lên, Trình chặn tự động có thể tự bật lại sau khoảng 30 phút khi cài đặt này được bật.
4. Nếu thiết bị được quản lý bởi trường học hoặc công ty và bạn không thể thay đổi nút chuyển, hãy yêu cầu quản trị viên của bạn kiểm tra cài đặt Trình chặn tự động.

- [Model và phiên bản One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [Thông báo cập nhật One UI và các mẫu được hỗ trợ](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Trình chặn tự động và hạn chế USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Cài đặt khởi động lại 30-phút của Samsung Auto Blocker](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Chính sách của Samsung Auto Blocker dành cho các thiết bị được quản lý](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### Điện thoại hiển thị mã ghép nối nhưng thông báo không có trường nhập

1. Đi tới **Cài đặt → Thông báo → Cài đặt nâng cao** và bật **Quản lý danh mục thông báo cho từng ứng dụng**.
2. Đi tới **Cài đặt → Ứng dụng → adb toolbox → Thông báo → Danh mục thông báo** và bật **Khám phá ghép nối không dây**. Ghép nối lại. Nếu thông báo vẫn bị thiếu, hãy xem [Mã ghép nối hiển thị nhưng không có thông báo](#pairing-notification-missing).

- [Cài đặt danh mục thông báo của Samsung](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### adb toolbox trong Thư mục bảo mật không hiển thị thông báo ghép nối

adb toolbox được cài đặt bên trong **Thư mục bảo mật** của Samsung.

1. Đi tới **Thư mục bảo mật → Tùy chọn khác → Cài đặt → Thông báo → Thông báo ứng dụng** và kiểm tra xem adb toolbox có cho phép thông báo hay không.
2. Nếu thông báo chỉ biến mất khi thư mục bị khóa, hãy mở khóa, mở adb toolbox bên trong và ghép nối lại.

- [Khắc phục sự cố thông báo Thư mục bảo mật của Samsung](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### Không làm phiền ẩn thông báo ghép nối khỏi bảng thông báo

**Không làm phiền** được đặt thành **Ẩn tất cả** hoặc ẩn thông báo khỏi bảng điều khiển.

1. Chạm và giữ **Không làm phiền** trong Cài đặt nhanh, sau đó mở **Được phép trong chế độ Không làm phiền → Thông báo ứng dụng**.
2. Thêm adb toolbox vào các ứng dụng được phép hiển thị thông báo, sau đó bắt đầu ghép nối.

- [Cài đặt thông báo Không làm phiền của Samsung](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### adb toolbox dừng khám phá khi bạn chuyển sang Cài đặt

1. Đi tới **Cài đặt → Pin → Giới hạn sử dụng nền → Ứng dụng ngủ sâu**.
2. Nếu adb toolbox được liệt kê, hãy xóa nó và mở lại để ghép nối. Nếu ứng dụng vẫn không tìm thấy thiết bị, hãy xem [việc cần làm khi ghép nối bị kẹt](#pairing-service-search).

- [Cài đặt ứng dụng ngủ sâu của Samsung](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### Điện thoại khởi động lại khi không hoạt động và gỡ lỗi ngắt kết nối

Nếu điện thoại tự khởi động lại, hãy kiểm tra xem **Khởi động lại khi cần** hoặc **Khởi động lại theo lịch** có được bật trong Chăm sóc thiết bị hay không.

1. Mở **Cài đặt → Chăm sóc thiết bị → Tự động tối ưu hóa → Tự động khởi động lại**.
2. Tạm thời tắt **Khởi động lại khi cần** trong khi gỡ lỗi hoặc chuyển lịch khởi động lại sang thời điểm sau.
3. Nếu điện thoại đã khởi động lại, hãy mở khóa, chọn **Gỡ lỗi không dây (Wireless debugging)** và kết nối lại.

- [Hướng dẫn khởi động lại và tối ưu hóa tự động của Samsung](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### Gỡ lỗi ngắt kết nối sau khi nhập mã PIN khóa màn hình

Android 16 qua USB hoặc cổng Wi-Fi cố định.

1. Mở khóa điện thoại và đợi màn hình chính trước khi kết nối lại trong adb toolbox.
2. Khi thiết bị trực tuyến trở lại, hãy tiếp tục công việc bạn đang làm.

- Samsung Galaxy S21 FE 5G (SM-G990B)

- [Các mẫu Samsung Galaxy S21 FE và hướng dẫn sử dụng Android 16](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### Ứng dụng hoặc tệp của bạn bị thiếu trong chế độ Bảo trì

One UI 5 trở lên.

1. Sau khi sửa chữa, chủ sở hữu có thể vào **Cài đặt → Chăm sóc thiết bị → Chế độ bảo trì**, chọn thoát và khởi động lại, đồng thời xác minh danh tính của mình.
2. Sau khi khởi động lại, hãy quay lại tài khoản của chủ sở hữu và kiểm tra các ứng dụng và tệp gốc trong adb toolbox.

- [Hướng dẫn chế độ bảo trì Samsung](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### Các tệp được lưu bằng bản sao thứ hai của ứng dụng nhắn tin bị thiếu trong adb toolbox

Trên Galaxy Note10+ chạy Android 11, các tệp được tải xuống qua **Dual Messenger** được lưu trữ riêng.

1. Trên điện thoại, đi tới **Tệp của tôi → Bộ nhớ trong → DualApp → DCIM** và mở thư mục của ứng dụng nhắn tin.
2. Nếu Tệp của tôi cho phép bạn sao chép hoặc chia sẻ các mục, hãy lưu chúng vào thư mục bình thường như **Tải xuống** trong tài khoản của chủ sở hữu, sau đó kiểm tra adb toolbox.

- Samsung Galaxy Note10+

- [Hướng dẫn sử dụng Samsung Dual Messenger](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### Ảnh chụp màn hình không thành công ở một số ứng dụng trên thiết bị Samsung do cơ quan hoặc trường học quản lý

Android 8 trở lên với Knox Quản trị viên đã tắt tính năng quản lý và chụp ảnh màn hình.

1. Mở một vài màn hình thông thường trên điện thoại hoặc trong hồ sơ công việc và thử phím tắt chụp màn hình tích hợp của Android.
2. Nếu điện thoại thông báo quản trị viên hạn chế ảnh chụp màn hình, hãy yêu cầu quản trị viên kiểm tra cài đặt chụp ảnh màn hình trong Knox Management.

- [Samsung Knox Quản lý cài đặt chụp ảnh màn hình](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### Gỡ lỗi ngắt kết nối khi bạn cắm USB hoặc thay đổi chế độ USB

Trên Galaxy S20 (One UI 5.1, Android 13), điều này có thể xảy ra khi kết nối với máy tính. Trên Galaxy S23 (One UI 9, Android 17), điều này có thể xảy ra khi chuyển USB sang **Truyền tệp (File transfer)**.

1. Đợi điện thoại xuất hiện lại trong danh sách thiết bị.
2. Kết nối lại trước khi tiếp tục những gì bạn đang làm.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Thông tin phiên bản Samsung One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### DeX đóng khi bạn kết nối máy tính để gỡ lỗi

Điện thoại đang chạy DeX trên đế DeX Station.

1. Để tiếp tục sử dụng DeX, hãy kết nối điện thoại và thiết bị mà bạn gỡ lỗi với cùng một mạng đáng tin cậy.
2. Nếu điện thoại hỗ trợ gỡ lỗi không dây, hãy tiếp tục qua Wi-Fi.

- [Hướng dẫn gỡ lỗi Samsung DeX Station](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### Điện thoại chỉ sạc trên USB sau một giờ ở màn hình khóa

One UI 7 có **Chặn các kết nối USB khi bị khóa** bật. Cài đặt hạn chế các kết nối USB mới sau khi điện thoại bị khóa trong một giờ.

1. Nếu Android yêu cầu bạn mở khóa và kết nối lại, trước tiên hãy mở khóa điện thoại.
2. Kết nối lại máy tính và kiểm tra xem tính năng gỡ lỗi USB có hoạt động trở lại hay không.

- [Hạn chế của Samsung One UI 7 USB khi bị khóa](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### Quá trình phát hiện ghép nối dừng ở chế độ tiết kiệm năng lượng

Cài đặt tiết kiệm năng lượng **長エネスイッチ** đang bật.

1. Tạm thời tắt **長エネスイッチ** và vẫn sử dụng cùng mạng Wi-Fi.
2. Quay lại adb toolbox và ghép nối lại.

- AQUOS sense8

- [Cài đặt tiết kiệm năng lượng AQUOS sense8](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### Điện thoại tự tắt sau khi bạn tháo nó ra khỏi đế sạc

Android 14 với **USB Power Saving** được đặt để tắt điện thoại sau khi ngắt nguồn điện bên ngoài.

1. Bật và mở khóa điện thoại. Đi tới **Cài đặt → Pin → Tiết kiệm năng lượng USB**.
2. Kiểm tra **Tự động TẮT nguồn** sau khi ngắt nguồn. Nếu bạn tự đặt, hãy kéo dài độ trễ hoặc tắt nó, sau đó kết nối lại trong adb toolbox.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Hướng dẫn tiết kiệm điện Sonim XP Pro USB](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Hướng dẫn tiết kiệm điện Sonim XP Pro Thermal USB](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### Quá trình phát hiện ghép nối dừng trong Cài đặt khi STAMINA được bật

Các bước này áp dụng nếu STAMINA được bật và bạn có thể thay đổi cài đặt pin cho từng ứng dụng.

1. Đi tới **Cài đặt → Ứng dụng → adb toolbox → Sử dụng pin ứng dụng**.
2. Bật **Cho phép sử dụng nền**, chọn **Không hạn chế**, sau đó quay lại adb toolbox để ghép nối.

- [Cài đặt Sony STAMINA](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Cài đặt sử dụng pin của ứng dụng Sony](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### Điện thoại hỏi nên sử dụng chế độ USB nào

1. Giữ chế độ hiện tại và đóng hộp thoại.
2. Nếu **Cho phép gỡ lỗi USB?** xuất hiện, hãy kiểm tra xem nó có dành cho máy tính của bạn hay không trước khi cho phép.
3. Kiểm tra danh sách thiết bị của máy tính để xem điện thoại có còn ở đó không.

- [Hướng dẫn kết nối Xperia USB](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Không có số bản dựng và việc nhấn phím xác nhận sẽ không mở Tùy chọn nhà phát triển

Android 11 với **SVN** được liệt kê trong **Thông tin phần mềm**.

1. Đi tới **Cài đặt → Giới thiệu về điện thoại → Thông tin phần mềm** và tô sáng **SVN**.
2. Nhấn phím mềm bên trái bên dưới màn hình nhiều lần cho đến khi chế độ Nhà phát triển được bật. Quay lại Cài đặt và tìm **Tùy chọn nhà phát triển (Developer options)**.

- TCL FLIP Go (4058W)

- [Các mẫu và hỗ trợ TCL FLIP Go chính thức](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### Quá trình phát hiện ghép nối dừng khi màn hình tắt

Thạch 2 (Android 11) hoặc Thạch Sao (Android 13). Nếu việc thay đổi tối ưu hóa pin không hiệu quả, hãy kiểm tra hai cài đặt bên dưới.

1. Đi tới **Cài đặt → DuraSpeed** và cho phép adb toolbox chạy ở chế độ nền.
2. Trong **Cài đặt → Hỗ trợ thông minh → Trình chặn ứng dụng**, hãy đảm bảo adb toolbox không bị chặn. Sau đó ghép nối lại.

- [Hướng dẫn ứng dụng nền Android 11](https://www.unihertz.com/products/jelly-2)
- [Hướng dẫn ứng dụng nền Android 13](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### Tính năng khám phá dừng khi bạn mở Cài đặt hoặc tắt màn hình

OriginOS với cài đặt quản lý năng lượng nền trong Pin.

1. Nếu adb toolbox ngừng tìm kiếm thiết bị, hãy đi tới **Cài đặt → Pin → Quản lý nguồn điện nền**, chọn adb toolbox và cho phép sử dụng nguồn điện nền cao hơn.
2. Nếu **Chế độ ngủ** cũng ngắt kết nối Wi-Fi, hãy tạm thời tắt nó trong **Cài đặt → Pin**. Tham gia lại Wi-Fi và kết nối lại trong adb toolbox.

- [cài đặt mạng và nguồn nền vivo](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [ngắt kết nối vivo Wi-Fi ở chế độ Ngủ](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### Gỡ lỗi giảm khi điện thoại chuyển sang dữ liệu di động

OriginOS đã bật **Tự động chuyển đổi mạng dữ liệu** trong **Trợ lý mạng**.

1. Đi tới **Cài đặt → WLAN → Trợ lý mạng** và tạm thời tắt **Tự động chuyển đổi mạng dữ liệu**. Tham gia lại mạng Wi-Fi ban đầu và kết nối lại trong adb toolbox.

- [xử lý sự cố chuyển mạch mạng tự động vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### Ảnh chụp màn hình mật khẩu có màu đen

OriginOS 4 (Android 14) với tính năng bảo vệ đầu vào hoặc ảnh chụp màn hình và ghi âm an toàn.

1. Nhập mật khẩu trên điện thoại. Chụp ảnh màn hình sau khi thoát khỏi màn hình mật khẩu.

- vivo S18

- [thông số kỹ thuật hệ thống vivo S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### Các thao tác được gửi qua USB không làm gì cả

Một số điện thoại OriginOS hoặc Funtouch OS có tùy chọn mô phỏng nhấn USB trong **Tùy chọn nhà phát triển (Developer options)**.

1. Bật **Vòi mô phỏng USB** trong **Tùy chọn nhà phát triển (Developer options)** và thử nhấn lại.
2. Khôi phục cài đặt gốc khi bạn hoàn tất.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### Tùy chọn nhà phát triển biến mất sau khi quét ứng dụng Bảo mật

1. Mở **Giới thiệu về điện thoại** và nhấn vào phiên bản OS hoặc MIUI nhiều lần.
2. Đi tới **Cài đặt bổ sung → Tùy chọn nhà phát triển** và kiểm tra **Gỡ lỗi USB (USB debugging)**.
3. Đợi cho đến khi bạn gỡ lỗi xong trước khi quét hoặc tối ưu hóa lại điện thoại.

- [Mô hình và phiên bản hệ thống](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Tính năng của ứng dụng Xiaomi Security](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Tùy chọn nhà phát triển bị ẩn sau khi tối ưu hóa](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Tìm tùy chọn nhà phát triển](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### Ghép nối không thành công ngay khi bạn nhập mã

Kiểm tra xem cài đặt thông báo của MIUI có bao gồm **kiểu hiển thị thông báo (Notification display style)** hay không.

1. Trong cài đặt thông báo, hãy mở **kiểu hiển thị thông báo (Notification display style)** và chọn **Android** hoặc kiểu gốc.
2. Mở lại hộp thoại ghép nối và nhập mã gồm sáu chữ số mới vào thông báo ghép nối.
3. Khi một mục mới xuất hiện trong **Gỡ lỗi không dây → Thiết bị được ghép nối**, hãy kết nối trong adb toolbox.


<a id="xiaomi-network-switching"></a>

##### Gỡ lỗi ngắt kết nối khi điện thoại chuyển mạng

Nếu điện thoại thay đổi mạng khi mất kết nối, hãy kiểm tra cài đặt **Chuyển mạng**.

1. Đi tới **Cài đặt → Wi-Fi → Tăng tốc mạng** và tìm **Chuyển đổi mạng**.
2. Tạm thời tắt **Chuyển đổi mạng** và tham gia lại mạng Wi-Fi đáng tin cậy mà bạn sử dụng để gỡ lỗi. Nếu bạn vẫn không thể kết nối, hãy xem [cách kết nối lại sau khi thay đổi hoặc khởi động lại Wi-Fi](#adb-reconnect-after-network).

- [Hướng dẫn chuyển mạng Xiaomi](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### Các lần nhấn phím được gửi từ adb toolbox không hoạt động

Android 12 với **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))** có sẵn trong tùy chọn Nhà phát triển.

1. Trong tùy chọn Nhà phát triển, hãy bật **Gỡ lỗi USB (USB debugging)** và **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))**.
2. Hoàn tất bất kỳ xác minh tài khoản hoặc SIM nào mà điện thoại yêu cầu.
3. Khởi động lại điện thoại, kết nối lại trong adb toolbox và thử lại khóa.

- Mi 11X

- [Hướng dẫn thiết lập gỡ lỗi thiết bị của Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### Điện thoại kết nối nhưng Android chặn một hành động

Tìm **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))** trong **Tùy chọn nhà phát triển (Developer options)**.

1. Bật cả **Gỡ lỗi USB (USB debugging)** và **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))** trong tùy chọn Nhà phát triển.
2. Nếu điện thoại yêu cầu bạn xác minh tài khoản hoặc SIM, hãy làm theo lời nhắc.
3. Kết nối lại và thử lại hành động. Android vẫn có thể chặn quyền truy cập vào các tệp riêng tư của ứng dụng khác.
4. Nếu các phím mô phỏng vẫn không hoạt động, hãy khởi động lại điện thoại, kết nối lại và thử lại các phím.


<a id="miui-debugging-sim-account"></a>

##### Điện thoại yêu cầu bạn đăng nhập hoặc lắp SIM

Một số điện thoại MIUI hoặc HyperOS yêu cầu bạn đăng nhập vào Tài khoản Xiaomi hoặc lắp SIM khi bạn bật **Gỡ lỗi USB (Cài đặt bảo mật) (USB debugging (Security settings))** hoặc **Cài đặt qua USB**.

1. Giữ điện thoại trực tuyến. Làm theo lời nhắc để đăng nhập vào Tài khoản Xiaomi của bạn hoặc kiểm tra xem điện thoại có nhận dạng SIM của bạn không.
2. Quay lại **Tùy chọn nhà phát triển (Developer options)** và thử lại công tắc tương tự. Nếu bạn vẫn không bật được, hãy liên hệ với bộ phận hỗ trợ của Xiaomi.

- [Hạn chế SIM của Xiaomi đối với việc cài đặt USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Mở một ứng dụng kép sẽ khởi chạy ứng dụng gốc

MIUI hoặc HyperOS đã bật **Ứng dụng kép**.

1. Trên màn hình chính của điện thoại, hãy nhấn vào biểu tượng ứng dụng có huy hiệu Ứng dụng kép.
2. Kiểm tra xem bạn đã đăng nhập vào tài khoản mà bạn mong đợi ở bản sao thứ hai hay chưa trước khi tiếp tục.

- [Hướng dẫn ứng dụng Xiaomi Dual](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Hành vi khởi chạy ứng dụng Android của người dùng](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB đã được kết nối, nhưng quá trình cài đặt USB bị chặn

MIUI có nút chuyển **Cài đặt qua USB** riêng biệt trong **Tùy chọn nhà phát triển (Developer options)** và lỗi INSTALL_FAILED_USER_RESTRICTED.

1. Đảm bảo bạn tin cậy nguồn của APK. Mở khóa điện thoại và tìm lời nhắc cài đặt đang chờ xác nhận.
2. Nếu **Cài đặt qua USB** bị tắt, hãy bật nó lên và thử lại. Bạn cũng có thể cài đặt ứng dụng từ cửa hàng ban đầu của nó.
3. Nếu bật **Cài đặt qua USB** yêu cầu bạn đăng nhập hoặc xác minh SIM, hãy xem [Điện thoại yêu cầu bạn đăng nhập hoặc lắp SIM](#miui-debugging-sim-account).

- [Hạn chế cài đặt Xiaomi USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Chọn một hệ điều hành

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### Tường lửa chặn kết nối không dây

Nếu bạn đã hạn chế Wi-Fi hoặc quyền truy cập mạng nền cho adb toolbox trong **Tường lửa**, hãy kiểm tra cài đặt đó.

1. Mở tường lửa CalyxOS, cho phép adb toolbox sử dụng mạng hiện tại và ghép nối lại.

- [Cho phép truy cập mạng ứng dụng trong tường lửa CalyxOS](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### Việc gỡ lỗi USB sẽ không bắt đầu khi điện thoại bị khóa

Với cài đặt USB mặc định, màn hình khóa hạn chế các thiết bị USB mới được kết nối. Nếu Fairphone 5 bị khóa vẫn chấp nhận thiết bị USB mới, hãy cập nhật lên CalyxOS 6.4.1 trở lên.

1. Mở khóa điện thoại, sau đó kết nối lại với máy tính của bạn.
2. Nếu nó vẫn chỉ sạc khi mở khóa, hãy xem trong **Cài đặt → Bảo mật & quyền riêng tư → Hạn chế USB** và kiểm tra xem nó có được đặt thành luôn từ chối hay không. Nếu kết nối USB được cho phép nhưng không có lời nhắc, hãy xem [Không có lời nhắc “Cho phép gỡ lỗi USB?”](#usb-authorization-missing).

- [Các hạn chế mặc định của CalyxOS USB](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Hạn chế kết nối Fairphone 5 USB](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### Cài đặt nhanh gỡ lỗi không dây đã biến mất

Ô này có thể biến mất sau khi nâng cấp lên Android 17.

1. Đi tới **Cài đặt → Hệ thống → Tùy chọn nhà phát triển** và bật **Gỡ lỗi không dây (Wireless debugging)**.

- [Cài đặt gỡ lỗi không dây Android](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### adb toolbox không thể tìm thấy thiết bị sau khi bạn tắt quyền Mạng

Nếu không có sự cho phép **Mạng**, adb toolbox không thể kết nối với điện thoại của bạn ngay cả thông qua địa chỉ địa phương.

1. Trong Cài đặt Android, mở **Thông tin ứng dụng** cho adb toolbox, bật **Mạng** và ghép nối lại. Nếu ứng dụng vẫn không tìm thấy thiết bị, hãy xem [việc cần làm khi ghép nối bị kẹt](#pairing-service-search).

- [Quyền của mạng GrapheneOS](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### USB vẫn chỉ sạc sau khi bạn mở khóa điện thoại

Kiểm tra xem **Cổng USB-C** có được đặt thành **Chỉ sạc** hay không.

1. Đi tới **Cài đặt → Bảo mật → Bảo vệ khỏi khai thác → Cổng USB-C** và kiểm tra chế độ.
2. Để gỡ lỗi USB, hãy chọn mặc định **Chỉ sạc khi bị khóa**. Mở khóa điện thoại trước khi kết nối nó với máy tính của bạn. Nếu không có lời nhắc, hãy xem [Không có lời nhắc “Cho phép gỡ lỗi USB?”](#usb-authorization-missing).

- [Cài đặt cổng GrapheneOS USB-C](https://grapheneos.org/faq#file-transfer)

<a id="adyen-payment-terminal-no-adb"></a>

<a id="clover-station-sandbox-wifi-adb"></a>

<a id="epson-moverio-bo-ic400-wifi-channels"></a>

<a id="firefly-adb-over-network"></a>

<a id="pixel-watch-only-24ghz-wifi"></a>

<a id="htc-vive-focus-kiosk-usb-debugging"></a>

<a id="magic-leap-2-wireless-adb"></a>

<a id="meta-quest-2-horizon-26-wifi"></a>

<a id="meta-quest-v63-wireless-authorization-black-screen"></a>

<a id="meta-quest-adb-cloud-backup"></a>

<a id="oneplus-watch-power-saver-adb"></a>

<a id="pax-production-terminal-no-adb"></a>

<a id="philips-10bdl4551t-network-adb-disabled"></a>

<a id="prodvx-adb-over-tcp"></a>

<a id="raspberry-pi-konstakang-network-adb"></a>

<a id="realwear-fort-ari-adb-disabled"></a>

<a id="galaxy-watch-tizen-no-adb"></a>

<a id="galaxy-watch-bluetooth-debugging"></a>

<a id="sony-xperia-sailfish-os-debugging"></a>

<a id="viture-pro-neckband-wireless-prompt"></a>

<a id="wizarpos-q2-production-no-adb"></a>

<a id="zebra-et401-wireless-debugging-switches"></a>

<a id="zebra-device-guardian-lifeguard-adb-install"></a>

<a id="zebra-ehs-config-adb-file-access"></a>

<a id="wireless-pairing"></a>

## Sự cố ghép nối không dây


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### Thiếu gỡ lỗi không dây

1. Ghép nối bằng mã yêu cầu Android 11 trở lên trên điện thoại. Kiểm tra phiên bản trong **Cài đặt → Giới thiệu về điện thoại**, sau đó tìm **Gỡ lỗi không dây (Wireless debugging)** trong **Tùy chọn nhà phát triển (Developer options)**.
2. Nếu điện thoại của bạn chỉ lưu trữ một điểm phát sóng hoặc được kết nối bằng Ethernet, trước tiên hãy tham gia mạng Wi-Fi đáng tin cậy. Nếu nút chuyển hiển thị nhưng không khả dụng, hãy xem [Nút chuyển đổi gỡ lỗi chuyển sang màu xám](#debugging-switch-blocked).
3. Nếu điện thoại của bạn không có nút chuyển này, bạn có thể [bật gỡ lỗi không dây từ máy tính](open-wireless-debugging.md).

- [Hướng dẫn gỡ lỗi không dây của Android](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### adb toolbox gặp khó khăn khi tìm kiếm dịch vụ ghép nối

1. Trên thiết bị bạn muốn kết nối, hãy mở **Ghép nối thiết bị với mã ghép nối (Pair device with pairing code)** và để hộp thoại mở. Trên điện thoại chạy adb toolbox, hãy mở Cài đặt và cho phép ứng dụng chạy ở chế độ nền. Trên Android 17 trở lên, hãy nhấn **Cho phép (Allow)** nếu Android yêu cầu quyền truy cập mạng cục bộ. Nếu trước đây bạn đã từ chối quyền truy cập, hãy bật quyền truy cập trong phần **Quyền** của ứng dụng trong Cài đặt.
2. Đối với một thiết bị khác, hãy đặt cả hai thiết bị trên cùng một mạng Wi-Fi đáng tin cậy. Chuyển đổi mạng nếu máy khách Wi-Fi của bạn ngăn các thiết bị tiếp cận nhau.
3. Nếu adb toolbox đã được liệt kê trong **Thiết bị được ghép nối**, hãy xem [cách kết nối lại mà không cần ghép nối lại](#adb-paired-no-connection).

- [Hướng dẫn gỡ lỗi không dây của Android](https://developer.android.com/tools/adb#wireless)
- [Quyền mạng cục bộ Android](https://developer.android.com/privacy-and-security/local-network-permission)
- [Hướng dẫn cách ly máy khách bộ định tuyến](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### Mã ghép nối hiển thị nhưng không có thông báo

1. Mở khóa điện thoại và kéo bảng thông báo xuống để tìm thông báo adb toolbox. Khi bật **Thời gian hồi chiêu của thông báo**, nó chỉ có thể xuất hiện trong bảng thông báo.
2. Trên Android 13 trở lên, hãy đi tới **Cài đặt → Ứng dụng → adb toolbox → Thông báo** và cho phép thông báo, sau đó ghép nối lại.
3. Nếu bạn vừa dừng adb toolbox, hãy mở lại. Nếu ứng dụng ở trong Không gian riêng tư hoặc hồ sơ công việc, trước tiên hãy mở khóa không gian hoặc tiếp tục hồ sơ đó. Nếu tính năng chia sẻ màn hình ẩn thông báo, hãy dừng chia sẻ và ghép nối lại.

- [Quyền thông báo Android 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Chia sẻ màn hình Android 15](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### Mã ghép nối hết hạn hoặc bị lỗi ngay lập tức

1. Quay lại **Gỡ lỗi không dây (Wireless debugging)** và mở lại hộp thoại ghép nối.
2. Để hộp thoại mở. Nếu bạn đang sử dụng thông báo để ghép nối điện thoại của chính mình, hãy nhập mã gồm sáu chữ số mới vào thông báo. Nếu thiếu, hãy xem [Mã ghép nối hiển thị nhưng không có thông báo](#pairing-notification-missing). Nếu bạn đang ghép nối một thiết bị khác, hãy cập nhật mã và cổng ghép nối ở dạng adb toolbox.
3. Nếu hộp thoại ghép nối đóng khi bạn thoát khỏi Cài đặt, hãy mở lại hộp thoại đó và làm theo các bước dành cho [điện thoại của chính bạn](local-connection.md#section-2) hoặc [thiết bị khác](remote-connection.md#section-2).

- [Hướng dẫn ghép nối không dây của Android](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Khi kết nối bị rớt


<a id="adb-background-disconnect"></a>

### Thiết bị ngắt kết nối khi khóa màn hình hoặc ứng dụng chạy ngầm

1. Mở khóa điện thoại. Đảm bảo rằng nó ở trên Wi-Fi và **Gỡ lỗi không dây (Wireless debugging)** vẫn bật, sau đó kết nối lại.
2. Nếu nó ngắt kết nối ngay khi bạn rời khỏi adb toolbox, hãy cho phép ứng dụng chạy ở chế độ nền trong cài đặt pin của ứng dụng.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Bạn đã chuyển mạng Wi-Fi hoặc khởi động lại điện thoại

1. Để gỡ lỗi không dây tích hợp của Android, hãy mở khóa thiết bị và kết nối với Wi-Fi. Mở **Gỡ lỗi không dây (Wireless debugging)** và kết nối lại bằng địa chỉ IP và cổng kết nối được hiển thị ngay bây giờ.
2. Nếu bạn sử dụng cổng cố định 5555 để kết nối với thiết bị khác, hãy kiểm tra địa chỉ IP mới của nó sau khi chuyển đổi mạng Wi-Fi. Thông thường, bạn sẽ cần bật lại cổng sau khi khởi động lại. Nếu bạn đã bật tính năng này thông qua ghép nối thông báo, hãy xem [kết nối lại điện thoại của chính bạn](local-connection.md#tcpip-reconnect). Nếu bạn sử dụng máy tính, hãy làm theo [các bước thiết lập máy tính](open-wireless-debugging.md#after-restart).

- [Khắc phục sự cố gỡ lỗi không dây Android](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### Thiết bị đã được ghép nối nhưng không kết nối

1. Nếu adb toolbox vẫn được liệt kê trong **Thiết bị được ghép nối**, hãy sử dụng địa chỉ và cổng kết nối IP hiện tại từ **Gỡ lỗi không dây (Wireless debugging)**. Xem [kết nối lại điện thoại của bạn](local-connection.md#connection-check) hoặc [kết nối lại thiết bị khác](remote-connection.md#already-paired).
2. Nếu nó chỉ bị lỗi khi VPN bật, hãy kiểm tra xem VPN có cho phép truy cập vào mạng cục bộ của bạn hay không.
3. Ghép nối lại nếu bạn thấy lỗi ủy quyền hoặc thiếu ghép nối cũ. Nếu bạn đã xóa dữ liệu ứng dụng của adb toolbox, hãy quên ghép nối cũ trên điện thoại mà bạn đang kết nối trước khi ghép nối lại.

- [Khắc phục sự cố gỡ lỗi không dây Android](https://developer.android.com/tools/adb#wireless)

<a id="clover-sandbox-app-market-signature"></a>

<a id="oppo-find-x8-ultra-pm-grant-denied"></a>

<a id="milesight-ds7610-32-bit-apps"></a>

<a id="pico-media-volume-command"></a>

<a id="intune-usb-debugging-compliance"></a>

<a id="wear-os-watch-face-format"></a>

<a id="apk-missing-required-library"></a>

<a id="apk-missing-component-exported"></a>

<a id="apk-platform-shared-uid-allowlist"></a>

<a id="apk-signature-scheme-v2"></a>

<a id="apk-duplicate-permission"></a>

<a id="apk-conflicting-provider"></a>

<a id="apk-test-only"></a>

<a id="android-16kb-app-compatibility"></a>

<a id="android-logcat-old-messages"></a>

<a id="grapheneos-dmesg-permission"></a>

<a id="android-screenrecord-external-display"></a>

<a id="android-input-external-display"></a>

<a id="android-screenrecord-audio-duration"></a>

<a id="wear-os-screenrecord"></a>

<a id="pm-grant-permission-type"></a>

<a id="adb-permissions"></a>

## Sự cố về quyền của ADB


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### Công tắc gỡ lỗi chuyển sang màu xám

1. Nếu bạn đang sử dụng hồ sơ khách hoặc hồ sơ người dùng khác, hãy chuyển về hồ sơ chủ sở hữu trước khi mở **Tùy chọn nhà phát triển (Developer options)**.
2. Nếu phụ huynh, trường học hoặc công ty quản lý thiết bị, hãy hỏi phụ huynh hoặc quản trị viên xem có được phép gỡ lỗi hay không.

- [Hạn chế quản lý thiết bị Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Cài đặt Family Link cho thiết bị Android](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### Thiết bị kết nối nhưng hành động bị từ chối

1. Nếu chỉ những ứng dụng có biểu tượng chiếc cặp bị ảnh hưởng, hãy hỏi quản trị viên của bạn xem hồ sơ công việc có cho phép gỡ lỗi hay không.
2. Nếu bạn không thể tắt hoặc gỡ cài đặt ứng dụng hệ thống, hãy kiểm tra **Tắt (Disable)** hoặc **Gỡ cài đặt (Uninstall)** trong **Cài đặt → Ứng dụng** trên điện thoại. Đối với các sự cố về tệp hoặc ảnh chụp màn hình, hãy xem [Tệp không mở được hoặc ảnh chụp màn hình bị đen](#adb-files-and-screenshots).
3. Nếu số hoạt động nhưng ký tự tiếng Trung hoặc biểu tượng cảm xúc không hoạt động, hãy chuyển về **Chế độ nhập văn bản (mặc định)** trong adb toolbox và nhập lại văn bản.

- [Hạn chế gỡ lỗi hồ sơ công việc Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Tệp không mở được hoặc ảnh chụp màn hình có màu đen

1. Nếu bạn vừa khởi động lại điện thoại, hãy mở khóa điện thoại một lần trước khi thử đọc bộ nhớ dùng chung. Đối với các tệp trong hồ sơ công việc hoặc người dùng khác, hãy chuyển sang hồ sơ đó và chia sẻ hoặc xuất tệp từ ứng dụng đã tạo chúng, nếu được phép. Việc chuyển đổi cấu hình không tự động cấp cho ADB quyền truy cập vào các tệp của cấu hình đó.
2. Trên Android 11 trở lên, trang **Tệp cục bộ** trong adb toolbox không thể mở thư mục `Android/data` của ứng dụng khác. Xuất các tập tin từ ứng dụng gốc nếu bạn cần.
3. Nếu ảnh chụp màn hình có màu đen, hãy chụp ảnh màn hình chính để xem nó có hoạt động ở đó không. Nếu chỉ một màn hình cụ thể bị ảnh hưởng, hãy sử dụng tùy chọn chia sẻ hoặc xuất của chính ứng dụng nếu có.

- [Hạn chế ảnh chụp màn hình Android cho các cửa sổ an toàn](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Hạn chế lưu trữ Android trên hồ sơ người dùng](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### APK sẽ không cài đặt hoặc cập nhật

1. Tìm mã lỗi hiển thị trong adb toolbox bên dưới. Nếu điện thoại yêu cầu bạn cài đặt ứng dụng, hãy xác minh tên ứng dụng và nơi bạn lấy APK trước khi xác nhận.

<a id="apk-signature-mismatch"></a>

#### Chữ ký không khớp

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

APK có chữ ký khác với ứng dụng đã cài đặt. Cập nhật thông qua cửa hàng ứng dụng gốc hoặc yêu cầu APK có chữ ký phù hợp từ nhà xuất bản. Nếu bạn phải gỡ cài đặt trước, hãy sao lưu dữ liệu ứng dụng trước khi thực hiện.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Phiên bản Android không tương thích

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK có nghĩa là trình cài đặt cần có phiên bản Android mới hơn. Nhận bản phát hành hỗ trợ điện thoại của bạn. DEPRECATED_SDK_VERSION có nghĩa là Android đã chặn một ứng dụng được xây dựng cho phiên bản cũ hơn. Yêu cầu nhà xuất bản ứng dụng cung cấp bản phát hành mới hơn.

<a id="apk-missing-split"></a>

#### Trình cài đặt chưa hoàn chỉnh

- `INSTALL_FAILED_MISSING_SPLIT`

Ứng dụng này cần nhiều tệp cài đặt và thiếu ít nhất một tệp. Cài đặt nó từ cửa hàng ban đầu hoặc yêu cầu nhà xuất bản cung cấp trình cài đặt hoàn chỉnh.

<a id="apk-version-downgrade"></a>

#### APK cũ hơn không thể thay thế phiên bản đã cài đặt

- `INSTALL_FAILED_VERSION_DOWNGRADE`

APK cũ hơn phiên bản trên điện thoại của bạn. Nhận phiên bản tương tự hoặc phiên bản mới hơn.

<a id="apk-verification-failed"></a>

#### Xác minh cài đặt không thành công

- `INSTALL_FAILED_VERIFICATION_FAILURE`

Trình cài đặt không vượt qua được quá trình xác minh của Android. Đọc lời nhắc trên điện thoại, sau đó nhận APK từ cửa hàng ứng dụng hoặc nhà xuất bản gốc.

<a id="apk-install-confirmation-cancelled"></a>

#### Cài đặt đã bị từ chối

- `INSTALL_FAILED_ABORTED: User rejected permissions`

Điện thoại từ chối yêu cầu cài đặt. Hãy mở khóa và thử lại. Khi được nhắc, hãy kiểm tra tên ứng dụng trước khi xác nhận.

- [Quy tắc cập nhật ứng dụng Android](https://developer.android.com/google/play/app-updates)
- [Phiên bản Android tối thiểu cho một ứng dụng](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Hạn chế của Android 14 trên các ứng dụng cũ hơn](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Yêu cầu phân chia gói ứng dụng Android của APK](https://developer.android.com/guide/app-bundle#other_considerations)
- [Google Play Protect](https://support.google.com/googleplay/answer/2812853)

<a id="advantech-dlt-v73a-adb-at-boot"></a>

<a id="amazon-signage-stick-cms-debugging"></a>

<a id="cipherlab-communication-cradle-adb"></a>

<a id="clover-flex-3-usb-c-orientation"></a>

<a id="datalogic-memor-windows-driver"></a>

<a id="denso-wave-bhtsetting-usb-debugging"></a>

<a id="elo-backpack-5-dedicated-adb-port"></a>

<a id="elo-android-7-usb-device-mode"></a>

<a id="epson-moverio-controller-usb-in-use"></a>

<a id="firefly-px30-connect-to-pc"></a>

<a id="frameo-beta-program-adb-access"></a>

<a id="friendlyelec-nanopi-usb-debugging-reboot"></a>

<a id="honor-600-super-usb-adb-interface"></a>

<a id="honeywell-ct40-display-dock"></a>

<a id="htc-vive-focus-3-usb-compatibility"></a>

<a id="huawei-matebook-e-go-usb-adb-stalls"></a>

<a id="ingenico-axium-dev-mode-no-developer-options"></a>

<a id="khadas-vim4-recovery-ota"></a>

<a id="lenovo-thinkreality-vrx-developer-mode"></a>

<a id="meta-quest-developer-mode"></a>

<a id="meta-quest-vr-app-usb-detection"></a>

<a id="newland-nquire-350-otg-adb"></a>

<a id="nook-glowlight-4-plus-debug-password"></a>

<a id="orange-pi-3b-otg-device-mode"></a>

<a id="panasonic-toughbook-usb-type-c-adb"></a>

<a id="pico-legacy-headset-2d-debugging"></a>

<a id="poynt-v2-dock-usb-debugging"></a>

<a id="radxa-rock-4d-usb-otg"></a>

<a id="rokid-glasses-magnetic-debug-cable"></a>

<a id="sonim-scout-usb-debugging"></a>

<a id="sunmi-payment-usb-debugging"></a>

<a id="supernote-chauvet-sideloading"></a>

<a id="vuzix-connected-devices-allow-adb"></a>

<a id="xreal-beam-pro-glasses-usb-port"></a>

<a id="zebra-ehs-usb-debugging"></a>

<a id="zebra-ws50-ehs-privileged-settings"></a>

<a id="zebra-mx-usb-file-transfer-no-adb"></a>

<a id="zebra-et40-et45-usb-dock"></a>

<a id="zebra-tc22-tc27-charge-only-cradle"></a>

<a id="hexnode-kiosk-usb-authorization"></a>

<a id="grapheneos-android17-sideload-update"></a>

<a id="usb-debugging"></a>

## Gỡ lỗi USB ngừng hoạt động


<a id="usb-authorization-missing"></a>

### Không có "Cho phép gỡ lỗi USB?" nhắc nhở

1. Mở khóa điện thoại và đảm bảo **Gỡ lỗi USB (USB debugging)** được bật trong **Tùy chọn nhà phát triển (Developer options)**. Máy tính bạn đã ủy quyền có thể không kích hoạt lại lời nhắc. Nếu Open Wireless Debugging trên máy tính hiển thị **Sẵn sàng**, bạn có thể tiếp tục.
2. Rút phích cắm mọi phụ kiện USB khỏi điện thoại, chẳng hạn như ổ đĩa flash hoặc bàn phím. Nếu điện thoại của bạn được cơ quan hoặc trường học quản lý và nút chuyển chuyển sang màu xám, hãy hỏi quản trị viên xem có cho phép truyền dữ liệu USB hay không.


<a id="usb-locked-charge-only"></a>

### Điện thoại chỉ sạc khi bị khóa

1. Mở khóa điện thoại và kiểm tra xem máy tính có nhìn thấy được không.


<a id="usb-mode-disconnect"></a>

### Kết nối bị rớt sau khi thay đổi chế độ USB

1. Mở khóa điện thoại và chuyển về chế độ USB bạn đang sử dụng trước khi đánh rơi.
2. Khi lời nhắc ủy quyền xuất hiện, hãy kiểm tra xem nó có dành cho máy tính của bạn không và nhấn **Cho phép (Allow)**. Nếu không có lời nhắc, hãy xem [Không có lời nhắc “Cho phép gỡ lỗi USB?”](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Xem [các bước khắc phục sự cố trong hướng dẫn TV](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Xem [các bước khắc phục sự cố trong hướng dẫn thiết lập máy tính](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Xem [các bước khắc phục sự cố trong hướng dẫn TV](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Xem [các bước khắc phục sự cố trong hướng dẫn thiết lập máy tính](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Xem [các bước khắc phục sự cố trong hướng dẫn thiết lập máy tính](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Xem [các bước khắc phục sự cố trong hướng dẫn thiết lập máy tính](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Xem [các bước khắc phục sự cố trong hướng dẫn thiết lập máy tính](open-wireless-debugging.md#chromebook-usb-debugging-port).
