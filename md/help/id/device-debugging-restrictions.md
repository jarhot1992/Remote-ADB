<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Batasan debug menurut perangkat

Cari langkah pemecahan masalah debug berdasarkan model perangkat Android atau pesan yang muncul, termasuk Debug USB atau Debug nirkabel yang tidak ditemukan, gagal terhubung setelah pemasangan, koneksi terputus, dan izin yang tidak memadai.

[README](../../../README.md) · [Pusat bantuan](README.md) · [Pertanyaan umum](FAQ.md) · [Tutorial](tutorials.md) · [Languages](../README.md)

## Daftar bab

- [Mencari menurut model](#device-brands)
  - [Pilih merek](#choose-debugging-brand)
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
  - [Pilih sistem](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Pemasangan nirkabel gagal](#wireless-pairing)
  - [“Debug nirkabel” tidak ditemukan](#wireless-setting-missing)
  - [Terus mencari layanan pemasangan](#pairing-service-search)
  - [Kode pemasangan tersedia tetapi notifikasi tidak muncul](#pairing-notification-missing)
  - [Kode pemasangan tidak lagi berlaku atau langsung gagal setelah dimasukkan](#pairing-code-fails)
- [Memulihkan koneksi setelah terputus](#reconnect-adb)
  - [Terputus saat layar terkunci atau aplikasi di latar belakang](#adb-background-disconnect)
  - [Berganti Wi-Fi atau ponsel dimulai ulang](#adb-reconnect-after-network)
  - [Sudah dipasangkan tetapi tidak dapat terhubung](#adb-paired-no-connection)
- [Izin ADB dibatasi](#adb-permissions)
  - [Sakelar debug abu-abu atau tidak dapat diaktifkan](#debugging-switch-blocked)
  - [Sudah terhubung, tetapi operasi tetap ditolak karena izin](#adb-operation-denied)
  - [Sebagian file tidak dapat dibaca atau tangkapan layar hitam](#adb-files-and-screenshots)
  - [Pemasangan atau pembaruan APK gagal](#adb-apk-installation)
    - [Tanda tangan tidak cocok](#apk-signature-mismatch)
    - [Versi sistem tidak kompatibel](#apk-android-version)
    - [Paket pemasangan tidak lengkap](#apk-missing-split)
    - [Tidak dapat menimpa dengan versi lama](#apk-version-downgrade)
    - [Verifikasi pemasangan gagal](#apk-verification-failed)
    - [Konfirmasi pemasangan dibatalkan](#apk-install-confirmation-cancelled)
- [Debug USB terputus](#usb-debugging)
  - [Permintaan “Izinkan debug USB” tidak muncul](#usb-authorization-missing)
  - [Hanya dapat mengisi daya setelah layar terkunci](#usb-locked-charge-only)
  - [Terputus setelah mengganti penggunaan USB](#usb-mode-disconnect)

Jika sakelar Debug USB atau Debug nirkabel tidak ditemukan, lihat [petunjuk merek](#device-brands) ponsel atau tablet. Jika tidak terhubung, lihat [pemeriksaan pemasangan nirkabel](#wireless-pairing). Jika setelah terhubung [sering terputus](#reconnect-adb) atau [izin ditolak](#adb-permissions), buka langkah penanganan terkait.

<a id="device-brands"></a>

## Mencari menurut model


<a id="choose-debugging-brand"></a>

### Pilih merek

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### Debug USB tablet Fire aktif, tetapi komputer tidak mendeteksi

Fire OS 7 dengan penggunaan USB “Kamera” (PTP) atau mode lainnya.

1. Tarik panel notifikasi ke bawah, buka notifikasi USB, lalu pilih “Transfer file”. Jika tidak ada notifikasi, ubah melalui “Pengaturan → Opsi Perangkat → Opsi Pengembang → Koneksi komputer USB”.
2. Saat “Izinkan debug USB” muncul, pastikan komputer milik Anda, lalu izinkan.

- [Petunjuk koneksi ADB tablet Amazon Fire](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### Komputer tidak mendeteksi ponsel saat aksesori terhubung ke port samping

Jika kedua port USB-C dipakai bersamaan, port samping biasanya diprioritaskan dan fungsi port bawah dapat dibatasi.

1. Cabut aksesori USB-C samping dan sisakan hanya kabel data dari port bawah ke komputer.
2. Periksa apakah ponsel muncul dalam daftar perangkat komputer.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [Penjelasan dua port USB-C ASUS](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Mengetuk Nomor build tidak menghasilkan respons dan “Opsi pengembang” tidak terbuka

Android 14, versi sistem 2.4.8.

1. Buka toko aplikasi Bigme, cari “Sistem → Pengaturan”, lalu perbarui aplikasi “Pengaturan”.
2. Setelah diperbarui, kembali ke “Tentang ponsel”, ketuk Nomor build lagi, dan periksa apakah “Opsi pengembang” muncul.

- Bigme HiBreak Pro

- [Spesifikasi sistem HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### Pencarian pemasangan berhenti begitu meninggalkan adb toolbox

Android 14, firmware 3.0.6, dengan “Penyegaran aplikasi di latar belakang” (Background App Refresh) di Pengaturan.

1. Izinkan adb toolbox berjalan di latar belakang melalui “Pengaturan → Background App Refresh”. Buka adb toolbox dan pasangkan ulang.

- Bigme HiBreak Pro Color

- [Spesifikasi sistem HiBreak Pro Color](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### Wi-Fi perangkat baca elektronik terputus saat masuk mode tidur

Android 12.

1. Buka “Pengaturan → Daya” dan perpanjang waktu tunggu pemutusan jaringan setelah tidur. Anda juga dapat mempertahankan layar aktif saat debug.
2. Bangunkan perangkat baca elektronik, pastikan Wi-Fi terhubung dan “Debug nirkabel” aktif, lalu hubungkan melalui adb toolbox.

- Note Air3 C

- [Pengaturan daya dan tidur BOOX](https://help.boox.com/653d4/bf180/f6bee)
- [Spesifikasi sistem resmi BOOX](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### adb toolbox dimulai ulang saat kembali dari Pengaturan

Android 15 dengan versi sistem sebelum FP5.VT2P.C.089.

1. Buka “Pengaturan → Sistem → Pembaruan sistem” dan pasang FP5.VT2P.C.089 atau yang lebih baru.
2. Setelah ponsel dimulai ulang, pasangkan ulang di adb toolbox.

- Fairphone 5

- [Catatan rilis Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Wi-Fi 6 GHz untuk Debug nirkabel tidak dapat terhubung

Fairphone 5 dengan Android 15 bawaan dan versi sebelum FP5.VT31.C.114. Masalah ini telah diperbaiki pada FP5.VT31.C.114.

1. Hubungkan kedua perangkat ke Wi-Fi tepercaya 2,4 GHz atau 5 GHz yang sama, lalu pasangkan ulang.
2. Jika memerlukan 6 GHz, pasang FP5.VT31.C.114 atau yang lebih baru melalui “Pengaturan → Sistem → Pembaruan sistem”.

- [Perbaikan Wi-Fi 6 GHz Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### Debug USB aktif, tetapi ponsel hanya mengisi daya

/e/OS 4.2 dengan “Restrict USB” di “Trust” diatur selalu menolak koneksi USB.

1. Periksa “Restrict USB” (Batasi USB) di “Pengaturan → Keamanan dan privasi → Pengaturan keamanan dan privasi lainnya → Trust”.
2. Jika ponsel milik Anda sendiri, ubah sementara pengaturannya agar koneksi USB hanya diizinkan saat ponsel tidak terkunci. Buka kunci ponsel, lalu periksa apakah komputer dapat mendeteksinya. Pulihkan pengaturan semula setelah debug selesai.

- Fairphone 5

- [Dukungan versi /e/OS Fairphone 5](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### “Transfer file” dipilih, tetapi permintaan otorisasi Debug USB tidak muncul

Android 15.

1. Buka “Opsi pengembang → Konfigurasi USB default”, lalu pilih “Tanpa transfer data”.
2. Biarkan ponsel tetap tidak terkunci. Saat “Izinkan debug USB” muncul, pastikan komputer milik Anda sebelum memberikan otorisasi.

- Fairphone 6（The Fairphone Gen. 6）

- [Versi Android yang didukung Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### Notifikasi pemasangan hilang setelah pembersihan memori

Versi au, Android 16.

1. Buka kembali adb toolbox, lalu mulai pemasangan.
2. Jangan ketuk “メモリクリーナー” (pembersih memori) sebelum memasukkan kode pemasangan.

- arrows We2

- [Panduan pengguna arrows We2](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### Layar berhenti di Fastboot mode dan ADB tidak menemukan ponsel

1. Pilih “Start” dengan tombol volume, lalu konfirmasikan dengan tombol daya.
2. Setelah masuk Android dan membuka kunci, periksa lagi sakelar debug, lalu hubungkan.

- [Penjelasan mode Fastboot Android](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### Notifikasi pemasangan tidak diterima saat Penghemat Baterai Ekstrem aktif

Pixel 3 atau lebih baru yang mendukung Penghemat Baterai Ekstrem.

1. Buka “Pengaturan → Baterai → Penghemat Baterai → Penghemat Baterai Ekstrem”.
2. Pilih adb toolbox dalam aplikasi yang diizinkan tetap berjalan, lalu mulai pemasangan.

- [Pengaturan Penghemat Baterai Ekstrem Pixel](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### Keyboard langsung hilang saat notifikasi pemasangan diketuk

Ponsel memakai Android 14 dan Edge Gestures terpasang.

1. Jeda Edge Gestures terlebih dahulu, luaskan notifikasi pemasangan adb toolbox, lalu ketuk kolom input untuk mengisi kode enam digit.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### Pemasangan gagal setelah kode dimasukkan saat memakai Wi-Fi 7

Android 15 dengan Wi-Fi 7 yang memakai pita 5 GHz dan 6 GHz secara bersamaan.

1. Hubungkan ponsel ke jaringan tepercaya 2,4 GHz pada router yang sama. Jika memasangkan melalui perangkat lain, hubungkan juga perangkat itu ke jaringan ini.
2. Buka jendela kode pemasangan baru di ponsel, lalu gunakan kode enam digit baru.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### Ponsel menampilkan status sudah dipasangkan, tetapi tidak dapat terhubung

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Periksa Nomor build di “Pengaturan → Tentang ponsel”.
2. Jika versinya sesuai, pasang pembaruan sistem yang tersedia, lalu pasangkan ulang.

- [Catatan rilis Android 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Koneksi debug terputus setelah tombol cepat Wi-Fi diketuk

Android 17 (CP3A.261005.005). Meskipun sakelar Wi-Fi masih aktif, ponsel mungkin sudah terputus dari jaringan semula.

1. Tekan lama tombol cepat Wi-Fi untuk membuka daftar jaringan.
2. Hubungkan kembali ke Wi-Fi tepercaya yang sebelumnya dipakai untuk debug. Setelah “Terhubung” terlihat, kembali ke “Debug nirkabel” untuk memeriksa alamat.

- Google Pixel 10a

- [Pengaturan koneksi Wi-Fi Pixel](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Aplikasi atau file semula tidak ditemukan dalam mode perbaikan

Pixel yang mendukung mode perbaikan dan sudah memasang pembaruan Android 14 Desember 2023 atau yang lebih baru.

1. Setelah perbaikan selesai, pemilik keluar melalui “Pengaturan → Sistem → Mode perbaikan” dan memverifikasi identitas sesuai petunjuk.
2. Tunggu ponsel dimulai ulang, lalu buka adb toolbox untuk melihat aplikasi atau file semula.

- [Penjelasan mode perbaikan Pixel](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### APK 32 bit tidak dapat dipasang

Kedua Pixel ini hanya mendukung aplikasi 64 bit sejak Android 13 bawaan pabrik. APK 32 bit dapat menghasilkan INSTALL_FAILED_NO_MATCHING_ABIS.

1. Dapatkan versi 64 bit dari penerbit aplikasi, lalu pasang.

- Google Pixel 7
- Google Pixel 7 Pro

- [Penjelasan kompatibilitas aplikasi Android 64 bit](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### Peringatan cairan atau kotoran di port USB; komputer tidak mendeteksi ponsel

1. Cabut kabel USB. Jika port basah, matikan ponsel dan biarkan kering pada suhu ruang.
2. Hubungkan kembali ponsel ke komputer setelah sistem menyatakan port USB dapat digunakan.

- [Pemecahan masalah peringatan port USB Pixel](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Tidak dapat membuat koneksi USB baru saat layar terkunci

Android 16 atau lebih baru dengan “Perlindungan USB” pada Perlindungan Lanjutan aktif.

1. Buka kunci ponsel, lalu hubungkan ponsel ke komputer Anda sendiri.

- [Model Pixel dan tanggal peluncuran](https://support.google.com/pixelphone/answer/15738422)
- [Versi Android yang mendukung Perlindungan USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [Perlindungan USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### Nomor build yang dapat diketuk tidak ditemukan di “Tentang ponsel”

Android 11 bawaan Hisense.

1. Buka “Pengaturan → Tentang ponsel”, lalu ketuk “Versi kernel” berulang kali hingga pesan mode pengembang muncul.
2. Kembali ke Pengaturan dan buka “Opsi pengembang” untuk mencari sakelar debug.

- Hisense A9（HLTE556N）


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### Opsi pengembang hilang setelah mode penggunaan anak aktif

Magic UI 4–6 atau MagicOS 7–11 dengan mode anak pada “Digital Balance” ponsel atau tablet aktif.

1. Buka “Digital Balance” ponsel atau tablet di Pengaturan dan periksa apakah mode anak aktif.
2. Minta orang tua memastikan apakah debug diizinkan. Jika perlindungan perlu dipertahankan, gunakan perangkat lain yang mengizinkan debug.

- [Batasan ADB dan cakupan sistem mode anak HONOR](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [Batasan perangkat HONOR Digital Balance](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### “Debug nirkabel” tidak ada di Opsi pengembang

HONOR 50 memakai Magic UI 5.0 atau HONOR X30 memakai Magic UI 6.1 (Android 12).

1. Periksa versi sistem di “Pengaturan → Tentang ponsel”. Pada HONOR 50, periksa ketersediaan MagicOS 7.0 atau lebih baru di “Sistem & pembaruan → Pembaruan perangkat lunak”.
2. Jika sakelar tetap tidak ada setelah diperbarui, [aktifkan debug nirkabel melalui komputer](open-wireless-debugging.md).

- HONOR 50 5G（荣耀 50）
- HONOR X30（荣耀 X30）


<a id="honor-70-wireless-auth-retry"></a>

##### Sudah dipasangkan, tetapi koneksi pertama belum diotorisasi

Android 14 saat menghubungkan dengan alamat yang ditemukan otomatis.

1. Pastikan catatan masih ada di “Perangkat yang dipasangkan”. Kembali ke “Debug nirkabel”, lalu catat alamat IP dan port koneksi saat ini.
2. Isi alamat dan port secara manual di adb toolbox. Jika koneksi pertama belum diotorisasi, coba lagi dengan informasi yang sama.
3. Jika tetap gagal, [aktifkan debug nirkabel melalui komputer](open-wireless-debugging.md) dan gunakan port tetap.

- HONOR 70（荣耀 70，FNE-AN00）


<a id="honor-stay-connected-while-asleep"></a>

##### Koneksi dan Wi-Fi terputus saat layar mati

Magic UI 4–6 atau MagicOS 7–11 dengan “Tetap terhubung saat tidur”.

1. Cari dan aktifkan “Tetap terhubung saat tidur” di Pengaturan, lalu hubungkan kembali di adb toolbox.

- [Pengaturan dan cakupan sistem pemutusan Wi-Fi HONOR](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [Penjelasan koneksi jaringan saat tidur HONOR](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### Sistem menutup aplikasi saat layar mati atau aplikasi di latar belakang

MagicOS menyediakan “Manajemen peluncuran aplikasi” dan adb toolbox masih dikelola otomatis oleh sistem.

1. Cari “Manajemen peluncuran aplikasi” di Pengaturan, temukan adb toolbox, lalu matikan “Kelola secara otomatis”.
2. Aktifkan “Izinkan aktivitas latar belakang”. Buka kembali adb toolbox, lalu coba kunci layar.

- [Penjelasan aplikasi latar belakang HONOR](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Debug nirkabel tampak aktif setelah mulai ulang, tetapi tidak terhubung

MagicOS 11 (Android 17).

1. Buka kunci ponsel dan hubungkan ke Wi-Fi tepercaya yang sebelumnya dipakai untuk debug.
2. Buka “Opsi pengembang → Debug nirkabel”, matikan lalu aktifkan kembali. Gunakan alamat dan port yang sekarang ditampilkan untuk menghubungkan kembali di adb toolbox.

- HONOR Magic8 Pro（BKQ-N49）

- [Model dan pembaruan HONOR Magic8 Pro](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Data semula tidak ditemukan dalam mode perbaikan

Pada Magic UI atau MagicOS yang mendukung mode perbaikan, data pribadi pemilik disembunyikan selama perbaikan.

1. Setelah selesai, pemilik membuka “My HONOR → Layanan → Lainnya → Perbaikan perangkat → Mode perbaikan”.
2. Cadangkan dahulu file yang dibuat selama perbaikan jika diperlukan. Matikan mode perbaikan, masukkan sandi layar, lalu kembali ke adb toolbox untuk menghubungkan.

- [Cara keluar dan cakupan sistem mode perbaikan HONOR](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [Cara mode perbaikan HONOR melindungi data pribadi](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB terhubung, tetapi ponsel tidak meminta otorisasi debug

MagicOS 7.0 dengan penggunaan USB “Hanya mengisi daya”.

1. Pastikan “Debug USB” aktif. Jika “Opsi pengembang → Pilih konfigurasi USB” menyediakan “Sumber audio”, pilih sementara.
2. Saat otorisasi debug muncul, pastikan komputer milik Anda, lalu ketuk “Izinkan” dan periksa daftar perangkat. Setelah debug selesai, penggunaan USB dapat dikembalikan seperti semula.

- HONOR 80 GT（荣耀 80 GT，AGT-AN00）


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### Debug USB mati setelah keluar dari Opsi pengembang atau saat ponsel tidak digunakan selama beberapa saat

1. Kembali ke “Opsi pengembang” dan aktifkan “Izinkan debug ADB dalam mode hanya mengisi daya”.
2. Aktifkan “Debug USB” lagi dan periksa apakah komputer mendeteksi ponsel.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### “Debug nirkabel” tidak ada di Opsi pengembang

Sebagian versi EMUI 10–13, EMUI 15.0, HarmonyOS 2–4, serta EMUI 14.2 pada Mate X3.

1. Buka “Pengaturan → Tentang ponsel”, catat versi lengkap, lalu cocokkan dengan penjelasan Huawei di bawah.
2. Jika versi ini tidak menyediakan sakelar pemasangan nirkabel, Huawei menyarankan debug melalui kabel USB ke komputer.

- [Versi sistem Huawei tanpa sakelar Debug nirkabel](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Penjelasan EMUI 14.2 pada Huawei Mate X3](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### Opsi pengembang atau Debug USB tidak dapat dibuka dalam mode anak

Mode anak pada “Digital Balance” ponsel atau tablet Huawei aktif.

1. Minta orang tua memastikan apakah perangkat ini mengizinkan debug.

- [Pemeriksaan sakelar Debug USB Huawei](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### Kode pemasangan nirkabel Android tidak ditemukan di HarmonyOS NEXT

adb toolbox tidak dapat menghubungkan ponsel HarmonyOS NEXT melalui ADB. Ponsel tersebut memakai debug HDC.

1. Periksa versi sistem di “Pengaturan → Tentang ponsel” terlebih dahulu.
2. Jika mengetuk “Opsi pengembang” di “卓易通” tidak menghasilkan respons dan kode pemasangan enam digit juga tidak ditemukan, gunakan perangkat Android lain yang mendukung ADB.

- [Model dan versi sistem](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Model dan versi produk](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [Sistem yang menggunakan ADB dan HDC](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [Penjelasan debug HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Penjelasan aplikasi kompatibilitas HarmonyOS Huawei](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### Pencarian pemasangan berhenti saat beralih ke Pengaturan

EMUI 9.0 atau lebih baru dengan “Manajemen peluncuran aplikasi” di Pengelola Ponsel.

1. Buka “Pengelola Ponsel → Manajemen peluncuran aplikasi”, lalu temukan adb toolbox.
2. Beralih ke pengelolaan manual, izinkan aktivitas latar belakang, lalu kembali ke adb toolbox untuk memasangkan.

- [Pengaturan latar belakang Huawei](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Beralih otomatis ke data seluler saat Wi-Fi lemah dan debug terputus

Pengaturan ponsel menyediakan “Wi-Fi+”.

1. Buka opsi lainnya di “Pengaturan → Wi-Fi”, lalu cari “Wi-Fi+”.
2. Matikan “Wi-Fi+” sementara dan hubungkan kembali ke Wi-Fi tepercaya semula. Untuk koneksi ulang, lihat [langkah pemeriksaan saat berganti Wi-Fi atau ponsel dimulai ulang](#adb-reconnect-after-network).

- [Penjelasan Wi-Fi+ Huawei](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### Opsi pengembang masih tersedia, tetapi aplikasi dan file hilang

Ponsel atau tablet Huawei sedang memakai “Mode perbaikan”. Sebagian ponsel EMUI 12–15 menyediakan pengaturan ini.

1. Setelah perbaikan selesai, pemilik membuka pengingat “Mode perbaikan” di panel notifikasi dan memilih “Tutup”. Mode ini juga dapat ditutup melalui “My HUAWEI → Layanan → Layanan cepat → Lainnya → Mode perbaikan”.
2. Masukkan sandi layar sesuai petunjuk, lalu hubungkan kembali setelah keluar. Cadangkan file yang dibuat selama perbaikan sebelum keluar jika perlu disimpan.

- [Batasan aplikasi dan file mode perbaikan Huawei](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Versi EMUI yang mendukung mode perbaikan Huawei](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite terhubung, tetapi alat ADB komputer tidak menemukan ponsel

Berlaku untuk ponsel yang sudah terhubung melalui HDB HiSuite dan mendukung “Debug USB”.

1. HDB HiSuite dan “Debug USB” adalah dua sakelar berbeda. Aktifkan “Debug USB” di “Opsi pengembang” ponsel.
2. Saat “Izinkan debug USB” muncul, pastikan komputer tersebut tepercaya dan milik Anda, lalu ketuk “Izinkan”.

- [Penjelasan koneksi HDB dan ADB Huawei HiSuite](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### ADB tidak dapat digunakan saat hanya mengisi daya

Ponsel memakai EMUI atau HarmonyOS 4.x yang mendukung ADB. Cari sakelar yang mengizinkan debug ADB saat hanya mengisi daya di “Opsi pengembang”.

1. Aktifkan izin debug ADB dalam mode “Hanya mengisi daya” di Opsi pengembang.
2. Pastikan “Debug USB” aktif.

- [Model dan versi sistem](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [Debug ADB dalam mode hanya mengisi daya](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### Ponsel meminta “Instal via USB” saat pertama kali memasang APK melalui ADB

XOS 16 (Android 16).

1. Periksa pesan pada ponsel tujuan dan pastikan pemasangan memang Anda mulai sendiri.
2. Jika sumber paket tepercaya, konfirmasikan di ponsel, lalu periksa hasil pemasangan di adb toolbox.

- Infinix HOT 60 Pro+（X6886）

- [Cakupan pembaruan XOS 16 Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB terhubung, tetapi pemasangan APK ditolak

Model X678B dengan Android 14.

1. Periksa terlebih dahulu apakah aplikasi tersedia di toko aplikasi.
2. Jika hanya tersedia APK, pastikan file berasal dari penerbit dan buka dengan pengelola file pada ponsel tujuan. Jika tetap diblokir, baca pesan dan tanyakan versi yang sesuai kepada penerbit.

- Infinix NOTE 30 Pro（X678B）


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### Aplikasi berhenti mencari layanan pemasangan saat beralih ke Pengaturan

Jika pencarian berhenti saat membuka Pengaturan, cari “Konsumsi daya latar belakang tinggi” atau “Manajemen daya latar belakang” di pengaturan baterai. Sebagian perangkat OriginOS 6 juga menyediakannya.

1. Buka “Pengaturan → Baterai → Konsumsi daya latar belakang tinggi” atau “Manajemen daya latar belakang”, temukan adb toolbox, izinkan berjalan di latar belakang, lalu mulai pemasangan lagi.


<a id="iqoo-usb-simulated-touch"></a>

##### USB terhubung, tetapi simulasi ketukan tidak merespons

Sebagian ponsel OriginOS atau Funtouch OS memiliki “Simulasi ketukan USB” di “Opsi pengembang”.

1. Aktifkan “Simulasi ketukan USB” di “Opsi pengembang”, lalu coba ketuk lagi.
2. Pulihkan sakelar ke posisi semula setelah debug selesai.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Ponsel terkelola tidak dapat membuka Opsi pengembang atau Debug USB

Jika ponsel Anda dikelola Kyocera Device Control 6.0, administrator dapat menonaktifkan Opsi pengembang atau Debug USB. DuraForce EX dengan Android 13–15 juga dapat mengalami hal ini.

1. Jika seluruh “Opsi pengembang” tidak terbuka, minta administrator memeriksa “Nonaktifkan fungsi debug (デバッグ機能の無効化)” di Device Control.
2. Jika hanya Debug USB yang tidak dapat diaktifkan, minta administrator memeriksa “Nonaktifkan Debug USB (USB デバッグの無効化)” pada “Batasan USB”.

- [Perangkat dan sistem yang didukung Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Kebijakan debug Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### Komputer tidak mendeteksi tablet saat dua port USB-C dipakai bersamaan

Jika kedua port USB-C dipakai untuk aksesori atau kabel, tablet memprioritaskan port samping 10 Gbps.

1. Cabut aksesori dari port USB-C lain dan sisakan hanya kabel ke komputer.
2. Jika komputer terhubung ke port bawah, pindahkan ke port samping 10 Gbps, lalu periksa apakah tablet terdeteksi di komputer.

- Lenovo Legion Tab（TB320FC）

- [Diagram dan prioritas port USB-C Lenovo Legion Tab](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Ponsel Flyme terhubung, tetapi izin operasi ditolak

Cari “Perlindungan pembayaran Flyme” di “Opsi pengembang”.

1. Jika memang perlindungan pembayaran Flyme yang memblokir operasi, catat posisi sakelar lalu matikan sementara. Perlindungan pembayaran akan dijeda selama sakelar mati.
2. Hubungkan kembali dan ulangi operasi yang diblokir. Pulihkan sakelar ke posisi semula setelah debug selesai.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### Mode pengembang aktif, tetapi sakelar Debug USB tidak ditemukan

Android 11, versi sistem MAS_EPD305_L81B804_T44_V09.

1. Buka “Pengaturan → Manajemen aplikasi” pada perangkat baca elektronik itu sendiri, lalu aktifkan “Debug USB” di sana.
2. Periksa apakah perangkat muncul di komputer. Jika tetap tidak ditemukan, lihat [Debug USB terputus](#usb-debugging).

- Moaan InkPalm Plus（墨案迷你阅 Plus）


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Setelah Debug USB dan mulai ulang, Debug nirkabel hanya menampilkan IP tanpa port

Android 15 setelah memakai Debug USB dan memulai ulang ponsel.

1. Matikan lalu aktifkan “Debug nirkabel” di “Opsi pengembang” ponsel tujuan.
2. Tunggu hingga “Alamat IP dan port” ditampilkan, lalu kembali ke adb toolbox dan hubungkan dengan port baru.

- motorola edge 40 neo

- [Panduan Android 15 motorola edge 40 neo](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### Aplikasi dalam Folder Aman tidak menerima notifikasi pemasangan

Pada Android 13, 14, atau 16, jika adb toolbox dipasang di “Folder Aman” Moto Secure, periksa apakah folder menyembunyikan notifikasi.

1. Anda dapat langsung memasangkan memakai adb toolbox di luar Folder Aman.
2. Jika perlu memasangkan di dalam folder, buka kunci Folder Aman, lalu buka “Manajer notifikasi” pada menu. Pada versi baru, ketuk “Setelan lainnya” terlebih dahulu. Izinkan notifikasi sebelum memasangkan.

- [Petunjuk notifikasi Moto Secure Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Petunjuk notifikasi Moto Secure Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Petunjuk notifikasi Moto Secure Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### Notifikasi pemasangan hilang dari panel saat Moto Unplugged aktif

Pada Android 14 dan 16, Moto Unplugged menyembunyikan notifikasi di panel.

1. Akhiri Moto Unplugged melalui Setelan Cepat atau widget layar utama.
2. Buka kembali adb toolbox untuk memasangkan, tarik panel notifikasi, dan pastikan notifikasi pemasangan terlihat.

- [Panduan Moto Unplugged Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Panduan Moto Unplugged Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### Ikon adb toolbox abu-abu dan notifikasi pemasangan hilang saat penghemat baterai aktif

Android 16 dengan “Penghemat baterai maksimum (Maximum battery saver)” aktif.

1. Tarik Setelan Cepat, tekan lama “Penghemat baterai”, lalu pilih mode standar atau matikan sementara.
2. Setelah ikon adb toolbox kembali normal, buka aplikasi dan pasangkan.

- [Penghemat baterai maksimum Motorola Android 16](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### Terhubung saat layar menyala, terputus setelah layar mati

Android 16.

1. Buka “Pengaturan → Baterai → Optimasi siaga aplikasi”, lalu pilih adb toolbox.
2. Matikan optimasi otomatis aplikasi dan atur “Optimasi siaga saat layar mati” (Standby sleep optimization) ke “Jangan optimalkan”, lalu coba matikan layar lagi.

- moto g35 5G

- [Pengaturan optimasi siaga moto g35 5G](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### Notifikasi pemasangan tidak dapat diketuk saat berbagi layar

Model CPH2451 dengan OxygenOS 15.0.0.203.

1. Akhiri berbagi layar, lalu pasangkan lagi. Jika notifikasi tetap tidak terlihat, lihat [kode pemasangan tersedia tetapi notifikasi tidak muncul](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### Debug terputus sebentar saat layar dikunci atau dibuka kuncinya

Android 16 saat memakai port tetap 5555.

1. Tunggu perangkat kembali online, lalu lanjutkan operasi yang terputus.
2. Jika perangkat tetap offline, hubungkan kembali di adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### Izin ADB dibatasi

OnePlus Nord CE5 (OxygenOS 16.0.0) terhubung tetapi izin operasi ditolak, atau “Pemantauan izin” tidak ditemukan pada OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)).

1. Buka “Opsi pengembang” dan cari sakelar berikut. Catat posisi semula sebelum mengubahnya.
2. Jika namanya “Pemantauan izin”, matikan. Jika “Nonaktifkan pemantauan izin” atau “Nonaktifkan optimasi sistem” (Disable system optimization), aktifkan sementara.
3. Hubungkan kembali di adb toolbox dan coba operasi yang sebelumnya diblokir. Pulihkan posisi sakelar setelah debug selesai.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### Transfer file berfungsi, tetapi komputer tidak menemukan perangkat Debug USB

Ponsel memakai OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) dan komputer Windows 10.

1. Jika Opsi pengembang menyediakan “Nonaktifkan pemantauan izin”, aktifkan sementara, mulai ulang ponsel, lalu pilih penggunaan USB “Transfer file”.
2. Periksa daftar perangkat. Setelah otorisasi pulih, kembalikan “Nonaktifkan pemantauan izin” ke posisi semula dan pastikan koneksi tetap berfungsi.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### “Opsi pengembang” hilang setelah optimasi Pengelola Ponsel

1. Buka “Pengaturan → Tentang perangkat → Versi”, lalu ketuk “Nomor build” 7 kali.
2. Kembali ke “Opsi pengembang” dan pastikan “Debug nirkabel” aktif.

- [Penjelasan Opsi pengembang OPPO](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### Ponsel terhubung ke Wi-Fi, tetapi hanya adb toolbox yang gagal menghubungkan perangkat lain

ColorOS 7 atau lebih baru yang mengizinkan pengaturan akses jaringan per aplikasi.

1. Buka “Pengaturan → Jaringan seluler” atau “Kartu SIM & data seluler”, lalu “Manajemen data → Izin jaringan”.
2. Temukan adb toolbox dan izinkan aplikasi menggunakan Wi-Fi. Jika perangkat tetap tidak ditemukan, lihat [terus mencari layanan pemasangan](#pairing-service-search).

- [Pengaturan izin jaringan OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### TCP/IP bisa berhenti berfungsi saat koneksi terputus atau layar mati

Di beberapa ponsel OPPO, port TCP/IP bisa berhenti berfungsi setelah koneksi terputus atau layar mati. Jika tidak bisa terhubung lagi, aktifkan kembali TCP/IP.

1. Sambungkan ponsel ke komputer dengan kabel USB, lalu aktifkan kembali TCP/IP dengan mengikuti panduan [Mengaktifkan debug nirkabel melalui komputer](open-wireless-debugging.md).
2. Kembali ke adb toolbox dan sambungkan lagi ke perangkat.


<a id="oppo-adb-permissions"></a>

##### Izin ADB dibatasi

Jika izin operasi ditolak, cari “Pemantauan izin” di “Opsi pengembang”.

1. Catat posisi semula sakelar. Matikan jika namanya “Pemantauan izin”; aktifkan jika namanya “Nonaktifkan pemantauan izin”.
2. Hubungkan kembali dan ulangi operasi yang diblokir. Pulihkan sakelar ke posisi semula setelah debug selesai.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### “Opsi pengembang” hilang setelah pemindaian pengelola ponsel

1. Buka “Tentang ponsel”, lalu ketuk versi OS atau MIUI berulang kali.
2. Kembali ke “Setelan tambahan”, buka “Opsi pengembang”, lalu periksa “Debug USB”.
3. Lakukan pemindaian atau optimasi pengelola ponsel setelah debug selesai.

- [Opsi pengembang hilang setelah optimasi pengelola ponsel](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### Langsung gagal setelah kode pemasangan dimasukkan

Periksa apakah “Manajemen notifikasi” MIUI menyediakan “Pengaturan tampilan notifikasi”.

1. Buka “Manajemen notifikasi → Pengaturan tampilan notifikasi”, lalu pilih “Gaya Android”.
2. Buka kembali jendela kode pemasangan, lalu masukkan kode enam digit baru di notifikasi pemasangan.
3. Setelah catatan baru terlihat di “Debug nirkabel → Perangkat yang dipasangkan”, hubungkan melalui adb toolbox.


<a id="poco-adb-permissions"></a>

##### Ponsel terhubung, tetapi izin operasi ditolak

Periksa apakah “Opsi pengembang” menyediakan “Debug USB (Setelan keamanan)”.

1. Aktifkan “Debug USB” dan “Debug USB (Setelan keamanan)” di Opsi pengembang.
2. Jika ponsel meminta konfirmasi akun atau kartu SIM, ikuti petunjuk di layar.
3. Hubungkan kembali dan ulangi operasi yang ditolak. File pribadi aplikasi lain mungkin tetap tidak dapat dibaca.


<a id="poco-miui-debugging-account"></a>

##### Ponsel meminta Anda login ke akun atau memasukkan kartu SIM saat sakelar debug diaktifkan

Sebagian ponsel MIUI atau HyperOS meminta ini saat “Debug USB (Setelan keamanan)” atau “Instal via USB” diaktifkan.

1. Pertahankan koneksi internet dan ikuti petunjuk untuk login ke akun Xiaomi sendiri atau pastikan ponsel mendeteksi kartu SIM Anda.
2. Kembali ke “Opsi pengembang” dan coba aktifkan lagi. Jika pesan “Dibatasi sementara” masih muncul, hubungi dukungan Xiaomi.

- [Batasan kartu SIM untuk pemasangan USB Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

##### Ponsel terhubung, tetapi simulasi tombol tidak merespons

Android 12 dengan “Debug USB (Setelan keamanan)” di Opsi pengembang.

1. Aktifkan “Debug USB” dan “Debug USB (Setelan keamanan)” di Opsi pengembang.
2. Jika sistem meminta konfirmasi akun atau kartu SIM, selesaikan sesuai petunjuk di ponsel.
3. Mulai ulang ponsel, hubungkan kembali di adb toolbox, lalu coba tombol lagi.

- POCO F3

- [Pengaturan debug perangkat resmi Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### Debug nirkabel terhubung, tetapi izin operasi tetap ditolak

Android 13 (realme UI 4.0) dengan “Nonaktifkan pemantauan izin” di Opsi pengembang.

1. Di “Opsi pengembang”, gulir ke bagian “Aplikasi” dan aktifkan “Nonaktifkan pemantauan izin” di bagian paling bawah kelompok tersebut.
2. Kembali ke adb toolbox dan ulangi operasi yang ditolak. Pulihkan sakelar setelah debug selesai.

- realme GT 2 Pro

- [Penjelasan Android 13 realme GT 2 Pro](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Setelah pembaruan, USB hanya mengisi daya tanpa pilihan penggunaan

REDMAGICOS10.0.6MR1_EU dengan Debug USB aktif, tetapi perangkat hanya mengisi daya.

1. Simpan pekerjaan terlebih dahulu. Matikan ponsel sepenuhnya, lalu nyalakan dengan tombol daya.
2. Jika sering terjadi, periksa pembaruan pada “Pembaruan sistem”.

- REDMAGIC 9S Pro（NX769J）

- [Catatan pembaruan resmi REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### Perangkat tidak ditemukan saat layar mati dan kembali saat layar menyala

HyperOS OS4.0.5 (Android 16).

1. Bangunkan ponsel tujuan, lalu lihat alamat IP dan port koneksi saat ini di halaman utama “Debug nirkabel”.
2. Jika catatan pemasangan masih ada, hubungkan kembali di adb toolbox menggunakan alamat tersebut.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### Ponsel mati sesuai jadwal dan debug ikut terputus

Jika selalu terputus pada waktu yang sama, periksa jadwal mati ponsel.

1. Buka “Pengaturan → Baterai → Fitur lainnya → Jadwal hidup/mati” dan periksa waktu mati.
2. Ubah waktu mati ke setelah debug selesai. Jika ponsel sudah mati, nyalakan, buka kunci, lalu periksa “Debug nirkabel” dan hubungkan kembali.

- REDMI Note 13 Pro 5G

- [Pemeriksaan jadwal hidup/mati REDMI Note 13 Pro 5G](https://www.mi.com/global/support/faq/details/KA-569519/)

##### Ponsel terhubung, tetapi simulasi tombol tidak merespons

Android 12 dengan “Debug USB (Setelan keamanan)” di Opsi pengembang.

1. Aktifkan “Debug USB” dan “Debug USB (Setelan keamanan)” di Opsi pengembang.
2. Jika sistem meminta konfirmasi akun atau kartu SIM, selesaikan sesuai petunjuk di ponsel.
3. Mulai ulang ponsel, hubungkan kembali di adb toolbox, lalu coba tombol lagi.

- Redmi K40

- [Pengaturan debug perangkat resmi Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### Ponsel meminta Anda login ke akun atau memasukkan kartu SIM saat sakelar debug diaktifkan

Sebagian ponsel MIUI atau HyperOS meminta ini saat “Debug USB (Setelan keamanan)” atau “Instal via USB” diaktifkan.

1. Pertahankan koneksi internet dan ikuti petunjuk untuk login ke akun Xiaomi sendiri atau pastikan ponsel mendeteksi kartu SIM Anda.
2. Kembali ke “Opsi pengembang” dan coba aktifkan lagi. Jika pesan “Dibatasi sementara” masih muncul, hubungi dukungan Xiaomi.

- [Batasan kartu SIM untuk pemasangan USB Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### Seluruh “Opsi pengembang” tidak dapat dibuka

Ponsel Samsung yang dikelola organisasi dengan Android 11 atau lebih baru.

1. Minta administrator memeriksa apakah Knox Guard menonaktifkan ADB dan mode pengembang.

- [Kebijakan debug Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### Debug tidak berfungsi saat Pemblokir Otomatis aktif

One UI 6.0 atau lebih baru. Jika kedua sakelar debug Galaxy S23 Ultra menjadi abu-abu bersamaan, periksa juga Pemblokir Otomatis.

1. Buka “Pengaturan → Keamanan dan privasi → Pemblokir Otomatis” dan periksa apakah aktif.
2. Pastikan perangkat milik Anda dan perangkat serta jaringan sekitar tepercaya, lalu matikan Pemblokir Otomatis sementara. Kembali ke Opsi pengembang dan aktifkan debug yang diperlukan. Aktifkan perlindungan kembali setelah selesai.
3. Jika debug kembali diblokir setelah beberapa saat, periksa “Aktifkan otomatis”. Pada One UI 8.5 atau lebih baru, jika pengaturan ini diaktifkan, Pemblokir Otomatis akan aktif kembali setelah sekitar 30 menit.
4. Jika sakelar tidak dapat diubah pada perangkat perusahaan atau sekolah, minta administrator memeriksa pengaturan pemblokir otomatis.

- [Model dan versi One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [Model dan pengumuman pembaruan One UI](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Pemblokir Otomatis dan batasan USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Aturan pengaktifan kembali 30 menit Pemblokir Otomatis Samsung](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Kebijakan Pemblokir Otomatis perangkat organisasi Samsung](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### Kode pemasangan tersedia, tetapi kolom input tidak ada di notifikasi

1. Buka “Pengaturan → Notifikasi → Pengaturan lanjutan”, lalu aktifkan “Kelola kategori notifikasi untuk setiap aplikasi”.
2. Aktifkan “Penemuan pemasangan nirkabel” di “Pengaturan → Aplikasi → adb toolbox → Notifikasi → Kategori notifikasi”, lalu pasangkan lagi. Jika notifikasi tetap tidak diterima, lihat [kode tersedia tetapi notifikasi tidak muncul](#pairing-notification-missing).

- [Pengaturan kategori notifikasi aplikasi Samsung](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### adb toolbox di Folder Aman tidak menerima notifikasi pemasangan

adb toolbox dipasang di “Folder Aman” Samsung.

1. Buka “Folder Aman → Opsi lainnya → Pengaturan → Notifikasi → Notifikasi aplikasi” dan pastikan notifikasi adb toolbox diizinkan.
2. Jika notifikasi tidak diterima hanya saat Folder Aman terkunci, buka kunci folder, lalu buka adb toolbox di dalamnya dan pasangkan ulang.

- [Pemeriksaan notifikasi Folder Aman Samsung](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### Notifikasi pemasangan tidak terlihat di panel saat Jangan Ganggu aktif

“Jangan Ganggu” memakai “Sembunyikan semua” atau “Sembunyikan dari panel notifikasi”.

1. Tekan lama “Jangan Ganggu” di Setelan Cepat, lalu buka “Diizinkan selama Jangan Ganggu → Notifikasi aplikasi”.
2. Tambahkan adb toolbox ke aplikasi yang boleh mengirim notifikasi, lalu mulai pemasangan.

- [Pengaturan notifikasi Jangan Ganggu Samsung](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### adb toolbox berhenti mencari saat beralih ke Pengaturan

1. Buka “Pengaturan → Baterai → Batas penggunaan latar belakang → Aplikasi tidur nyenyak”.
2. Jika adb toolbox ada di daftar, keluarkan lalu buka aplikasi untuk memasangkan. Jika tetap tidak ditemukan, lihat [terus mencari layanan pemasangan](#pairing-service-search).

- [Pengaturan aplikasi tidur nyenyak Samsung](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### Ponsel dimulai ulang sendiri saat tidak digunakan dan debug terputus

Jika ponsel dimulai ulang sendiri, periksa apakah “Mulai ulang bila diperlukan” atau “Mulai ulang sesuai jadwal” di “Perawatan perangkat” diaktifkan.

1. Periksa “Pengaturan → Perawatan perangkat → Optimasi otomatis → Mulai ulang otomatis”.
2. Saat debug, matikan sementara “Mulai ulang bila diperlukan” atau tunda jadwal mulai ulang.
3. Jika ponsel sudah dimulai ulang, buka kunci, periksa “Debug nirkabel”, lalu hubungkan kembali.

- [Penjelasan optimasi otomatis dan mulai ulang Samsung](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### Debug terputus setelah PIN layar dimasukkan

Android 16 saat memakai koneksi Wi-Fi port tetap atau USB.

1. Buka kunci dan tunggu layar utama muncul, lalu hubungkan melalui adb toolbox.
2. Setelah perangkat online, lanjutkan operasi yang terputus.

- Samsung Galaxy S21 FE 5G（SM-G990B）

- [Model dan panduan Android 16 Samsung Galaxy S21 FE](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### Aplikasi atau file semula tidak ditemukan dalam Mode Pemeliharaan

One UI 5 atau lebih baru.

1. Setelah perbaikan selesai, pemilik membuka “Pengaturan → Perawatan perangkat → Mode Pemeliharaan”, memilih keluar dan mulai ulang, lalu memverifikasi identitas sesuai petunjuk.
2. Setelah mulai ulang, kembali ke akun sendiri, lalu buka adb toolbox untuk melihat aplikasi atau file semula.

- [Penjelasan Mode Pemeliharaan Samsung](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### File dari aplikasi percakapan ganda tidak ditemukan di adb toolbox

Pada Galaxy Note10+ dengan Android 11, file unduhan “Dual Messenger” disimpan terpisah.

1. Buka “File Saya → Penyimpanan internal → DualApp → DCIM” di ponsel, lalu buka folder aplikasi percakapan terkait.
2. Jika “File Saya” mengizinkan penyalinan atau berbagi, simpan ke folder biasa seperti “Download” milik akun pemilik, lalu lihat lagi di adb toolbox.

- Samsung Galaxy Note10+

- [Penjelasan Dual Messenger Samsung](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### Tangkapan layar tidak dapat diambil di beberapa aplikasi pada perangkat Samsung yang dikelola perusahaan atau sekolah

Android 8 atau lebih baru dengan Knox Manage dan “Izin tangkapan layar” dinonaktifkan administrator.

1. Buka beberapa halaman biasa di ponsel atau profil kerja, lalu coba fungsi tangkapan layar bawaan.
2. Jika ponsel menampilkan pesan bahwa tangkapan layar dibatasi administrator, minta administrator memeriksa izin tangkapan layar Knox Manage.

- [Izin tangkapan layar Samsung Knox Manage](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### Terputus saat terhubung ke komputer atau penggunaan USB diubah

Galaxy S20 (One UI 5.1, Android 13) terputus saat terhubung ke komputer, atau Galaxy S23 (One UI 9, Android 17) terputus saat USB diubah ke “Transfer file”.

1. Tunggu ponsel muncul kembali dalam daftar perangkat.
2. Setelah terhubung kembali, lanjutkan operasi yang terputus.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Penjelasan versi sistem Samsung One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### Ponsel keluar dari DeX saat terpasang di DeX Station dan dihubungkan ke komputer untuk debug

Ponsel sedang menjalankan DeX melalui dok DeX Station.

1. Untuk tetap memakai DeX, hubungkan ponsel dan perangkat debug ke jaringan tepercaya yang sama.
2. Jika ponsel mendukung Debug nirkabel, lanjutkan menggunakan koneksi nirkabel.

- [Penjelasan debug Samsung DeX Station](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### Setelah layar terkunci satu jam, koneksi komputer hanya mengisi daya

One UI 7 dengan “Blokir koneksi USB saat terkunci” aktif. Perangkat USB baru dibatasi setelah layar terkunci satu jam.

1. Jika sistem meminta membuka kunci sebelum menghubungkan kembali, buka kunci ponsel terlebih dahulu.
2. Hubungkan kembali ponsel ke komputer, lalu periksa apakah Debug USB pulih.

- [Batasan USB layar terkunci Samsung One UI 7](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### Layanan pemasangan tidak ditemukan saat penghemat daya aktif

Saat “長エネスイッチ” aktif.

1. Matikan “長エネスイッチ” sementara dan pertahankan koneksi ke Wi-Fi yang sama.
2. Kembali ke adb toolbox dan pasangkan lagi.

- AQUOS sense8

- [Pengaturan penghemat daya AQUOS sense8](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### Ponsel mati otomatis beberapa saat setelah dilepas dari dok pengisian

Android 14 dengan “Penghemat daya USB” (USB Power Saving) diatur mati otomatis setelah daya terputus.

1. Nyalakan dan buka kunci, lalu cari “Penghemat daya USB” (USB Power Saving) di “Pengaturan → Baterai”.
2. Periksa pengaturan mati otomatis (Automatic power OFF) pada bagian “Setelah daya terputus”. Jika Anda yang mengaturnya, perpanjang waktu tunggu atau matikan, lalu hubungkan kembali di adb toolbox.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Penjelasan penghemat daya USB Sonim XP Pro](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Penjelasan penghemat daya USB Sonim XP Pro Thermal](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### Layanan pemasangan tidak ditemukan saat beralih ke Pengaturan dengan STAMINA aktif

Pastikan STAMINA aktif dan sistem mengizinkan pengaturan baterai latar belakang per aplikasi.

1. Buka “Pengaturan → Aplikasi → adb toolbox → Penggunaan baterai aplikasi”.
2. Aktifkan “Izinkan penggunaan latar belakang”, pilih “Tidak dibatasi”, lalu kembali ke adb toolbox untuk memasangkan.

- [Penjelasan pengaturan Sony STAMINA](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Pengaturan penggunaan baterai aplikasi Sony](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### Jendela pilihan penggunaan muncul setelah USB terhubung

1. Pertahankan penggunaan saat ini dan tutup jendela.
2. Jika “Izinkan debug USB” juga muncul, pastikan komputer milik Anda sebelum mengizinkan.
3. Kembali ke komputer dan periksa apakah ponsel masih ada di daftar perangkat.

- [Penjelasan koneksi USB Xperia](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Nomor build tidak ditemukan dan tombol konfirmasi tidak membuka Opsi pengembang

Android 11 dengan “SVN” di “Informasi perangkat lunak”.

1. Buka “Pengaturan → Tentang ponsel → Informasi perangkat lunak” dan pindahkan kursor ke “SVN”.
2. Tekan tombol fungsi kiri (soft key) di bawah layar berulang kali hingga muncul pesan bahwa mode pengembang aktif. Kembali ke Pengaturan dan periksa apakah “Opsi pengembang” muncul.

- TCL FLIP Go（4058W）

- [Model dan dukungan resmi TCL FLIP Go](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### Pencarian pemasangan berhenti saat layar mati

Jelly 2 (Android 11) dan Jelly Star (Android 13). Jika optimasi baterai sudah diubah tetapi pencarian tetap berhenti saat layar mati, periksa dua pengaturan berikut.

1. Buka “Pengaturan → DuraSpeed” dan izinkan adb toolbox berjalan di latar belakang.
2. Buka “Pengaturan → Bantuan pintar → App blocker”, pastikan adb toolbox tidak diblokir, lalu pasangkan ulang.

- [Penjelasan menjalankan aplikasi di latar belakang pada Android 11](https://www.unihertz.com/products/jelly-2)
- [Penjelasan menjalankan aplikasi di latar belakang pada Android 13](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### Pencarian berhenti saat beralih ke Pengaturan atau layar mati

Pengaturan baterai OriginOS menyediakan “Manajemen daya latar belakang”.

1. Jika hanya adb toolbox yang berhenti mencari, pilih adb toolbox di “Pengaturan → Baterai → Manajemen daya latar belakang”, lalu aktifkan “Izinkan konsumsi daya latar belakang tinggi”.
2. Jika Wi-Fi juga terputus saat “Mode tidur” aktif, matikan sementara di “Pengaturan → Baterai”. Hubungkan kembali Wi-Fi, lalu hubungkan ulang melalui adb toolbox.

- [Pengaturan daya latar belakang dan jaringan vivo](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [Pemecahan masalah koneksi nirkabel yang terputus saat mode tidur vivo aktif](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### Ponsel beralih ke data seluler saat debug terputus

OriginOS menyediakan “Asisten jaringan” dengan “Beralih jaringan data otomatis” aktif.

1. Matikan “Beralih jaringan data otomatis” sementara di “Pengaturan → WLAN → Asisten jaringan”. Hubungkan kembali ke Wi-Fi semula, lalu hubungkan ulang melalui adb toolbox.

- [Pemeriksaan peralihan jaringan data otomatis vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### Tangkapan layar halaman sandi berwarna hitam

OriginOS 4 (Android 14) dengan “Input aman” atau perlindungan yang mencegah pengambilan tangkapan layar atau perekaman layar aktif.

1. Masukkan sandi di ponsel. Ambil tangkapan layar setelah keluar dari halaman sandi.

- vivo S18

- [Spesifikasi sistem vivo S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### USB terhubung, tetapi simulasi ketukan tidak merespons

Sebagian ponsel OriginOS atau Funtouch OS memiliki “Simulasi ketukan USB” di “Opsi pengembang”.

1. Aktifkan “Simulasi ketukan USB” di “Opsi pengembang”, lalu coba ketuk lagi.
2. Pulihkan sakelar ke posisi semula setelah debug selesai.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### “Opsi pengembang” hilang setelah pemindaian pengelola ponsel

1. Buka “Tentang ponsel”, lalu ketuk versi OS atau MIUI berulang kali.
2. Kembali ke “Setelan tambahan”, buka “Opsi pengembang”, lalu periksa “Debug USB”.
3. Lakukan pemindaian atau optimasi pengelola ponsel setelah debug selesai.

- [Model dan versi sistem](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Penjelasan fitur Pengelola Ponsel](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Opsi pengembang disembunyikan setelah optimasi](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Penjelasan akses Opsi pengembang](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### Langsung gagal setelah kode pemasangan dimasukkan

Periksa apakah “Manajemen notifikasi” MIUI menyediakan “Pengaturan tampilan notifikasi”.

1. Buka “Manajemen notifikasi → Pengaturan tampilan notifikasi”, lalu pilih “Gaya Android”.
2. Buka kembali jendela kode pemasangan, lalu masukkan kode enam digit baru di notifikasi pemasangan.
3. Setelah catatan baru terlihat di “Debug nirkabel → Perangkat yang dipasangkan”, hubungkan melalui adb toolbox.


<a id="xiaomi-network-switching"></a>

##### Debug terputus setelah ponsel berganti jaringan otomatis

Jika jaringan berubah saat koneksi terputus, cari “Peralihan jaringan” di Pengaturan.

1. Buka “Pengaturan → Wi-Fi → Akselerasi jaringan” dan cari “Peralihan jaringan”.
2. Matikan “Peralihan jaringan” sementara dan hubungkan ke Wi-Fi tepercaya untuk debug. Jika belum terhubung, lihat [berganti Wi-Fi atau ponsel dimulai ulang](#adb-reconnect-after-network).

- [Penjelasan peralihan jaringan Xiaomi](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### Ponsel terhubung, tetapi simulasi tombol tidak merespons

Android 12 dengan “Debug USB (Setelan keamanan)” di Opsi pengembang.

1. Aktifkan “Debug USB” dan “Debug USB (Setelan keamanan)” di Opsi pengembang.
2. Jika sistem meminta konfirmasi akun atau kartu SIM, selesaikan sesuai petunjuk di ponsel.
3. Mulai ulang ponsel, hubungkan kembali di adb toolbox, lalu coba tombol lagi.

- Mi 11X

- [Pengaturan debug perangkat resmi Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### Ponsel terhubung, tetapi izin operasi ditolak

Periksa apakah “Opsi pengembang” menyediakan “Debug USB (Setelan keamanan)”.

1. Aktifkan “Debug USB” dan “Debug USB (Setelan keamanan)” di Opsi pengembang.
2. Jika ponsel meminta konfirmasi akun atau kartu SIM, ikuti petunjuk di layar.
3. Hubungkan kembali dan ulangi operasi yang ditolak. File pribadi aplikasi lain mungkin tetap tidak dapat dibaca.
4. Jika simulasi tombol tetap tidak merespons, mulai ulang ponsel. Hubungkan kembali dan coba tombol lagi.


<a id="miui-debugging-sim-account"></a>

##### Ponsel meminta Anda login ke akun atau memasukkan kartu SIM saat sakelar debug diaktifkan

Sebagian ponsel MIUI atau HyperOS meminta ini saat “Debug USB (Setelan keamanan)” atau “Instal via USB” diaktifkan.

1. Pertahankan koneksi internet dan ikuti petunjuk untuk login ke akun Xiaomi sendiri atau pastikan ponsel mendeteksi kartu SIM Anda.
2. Kembali ke “Opsi pengembang” dan coba aktifkan lagi. Jika pesan “Dibatasi sementara” masih muncul, hubungi dukungan Xiaomi.

- [Batasan kartu SIM untuk pemasangan USB Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Ingin membuka aplikasi ganda, tetapi aplikasi asli yang terbuka

Ponsel memakai MIUI atau HyperOS dengan “Aplikasi ganda” aktif.

1. Ketuk ikon aplikasi bertanda ganda di layar utama ponsel tujuan.
2. Setelah akun dalam aplikasi ganda terlihat, lanjutkan operasi.

- [Penjelasan aplikasi ganda Xiaomi](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Penjelasan peluncuran aplikasi menurut pengguna Android](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB terhubung, tetapi pemasangan APK melalui USB diblokir

“Opsi pengembang” MIUI menyediakan sakelar “Instal via USB” tersendiri dan pemasangan menampilkan INSTALL_FAILED_USER_RESTRICTED.

1. Pastikan sumber paket tepercaya. Buka kunci ponsel dan periksa apakah ada permintaan pemasangan yang menunggu konfirmasi.
2. Jika “Instal via USB” mati, aktifkan lalu pasang APK. Anda juga dapat memasang langsung dari toko aplikasi asal.
3. Jika saat mengaktifkan “Instal via USB” Anda diminta login ke akun atau memastikan kartu SIM terdeteksi, lihat [ponsel meminta login ke akun atau memasukkan kartu SIM](#miui-debugging-sim-account).

- [Batasan pemasangan USB Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Pilih sistem

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### Firewall memblokir koneksi nirkabel

Jika akses Wi-Fi atau akses jaringan di latar belakang untuk adb toolbox pernah dibatasi melalui “Firewall”, periksa pengaturannya.

1. Buka firewall CalyxOS, izinkan adb toolbox memakai jaringan saat ini, lalu pasangkan ulang.

- [Mengizinkan aplikasi mengakses jaringan melalui firewall CalyxOS](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### Debug USB tidak dapat dimulai saat layar terkunci

Dengan pengaturan USB default, perangkat USB baru dibatasi saat layar terkunci. Jika Fairphone 5 masih menerima perangkat USB baru saat terkunci, perbarui ke CalyxOS 6.4.1 atau lebih baru.

1. Buka kunci ponsel, lalu hubungkan kembali ponsel ke komputer Anda sendiri.
2. Jika ponsel tetap hanya mengisi daya setelah dibuka kuncinya, periksa apakah “Pengaturan → Keamanan dan privasi → Batasi USB” diatur selalu menolak. Jika koneksi sudah diizinkan tetapi tidak ada dialog, lihat [permintaan Izinkan debug USB tidak muncul](#usb-authorization-missing).

- [Batasan USB default CalyxOS](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Penjelasan batasan koneksi USB Fairphone 5](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### Tombol “Debug nirkabel” hilang dari Setelan Cepat

Tombol cepat dapat hilang setelah peningkatan dari versi lama ke Android 17.

1. Aktifkan “Debug nirkabel” di “Pengaturan → Sistem → Opsi pengembang”.

- [Pengaturan Debug nirkabel Android](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### Perangkat tidak ditemukan setelah izin “Jaringan” aplikasi dimatikan

Jika izin “Jaringan” adb toolbox dimatikan, aplikasi juga tidak dapat menghubungkan ponsel ini melalui alamat lokal.

1. Aktifkan izin “Jaringan” pada Info aplikasi adb toolbox, lalu pasangkan ulang. Jika perangkat tetap tidak ditemukan, lihat [terus mencari layanan pemasangan](#pairing-service-search).

- [Penjelasan izin jaringan GrapheneOS](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### Tetap hanya mengisi daya setelah ponsel dibuka kuncinya

Periksa apakah “Port USB-C” diatur ke “Hanya mengisi daya”.

1. Buka “Pengaturan → Keamanan → Perlindungan eksploitasi → Port USB-C” dan periksa mode port.
2. Untuk Debug USB, pilih mode default “Hanya mengisi daya saat terkunci”, buka kunci ponsel, lalu hubungkan ponsel ke komputer Anda sendiri. Jika dialog otorisasi tidak muncul, lihat [permintaan Izinkan debug USB tidak muncul](#usb-authorization-missing).

- [Pengaturan port USB-C GrapheneOS](https://grapheneos.org/faq#file-transfer)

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

## Pemasangan nirkabel gagal


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### “Debug nirkabel” tidak ditemukan

1. Koneksi dengan kode pemasangan memerlukan Android 11 atau lebih baru. Periksa versi di “Pengaturan → Tentang ponsel”, lalu cari “Debug nirkabel” di “Opsi pengembang”.
2. Jika ponsel hanya mengaktifkan hotspot atau memakai Ethernet, hubungkan ke Wi-Fi tepercaya terlebih dahulu. Jika sakelar terlihat tetapi tidak dapat digunakan, lihat [sakelar debug abu-abu atau tidak dapat diaktifkan](#debugging-switch-blocked).
3. Jika ponsel tidak memiliki sakelar ini, [aktifkan debug nirkabel melalui komputer](open-wireless-debugging.md).

- [Penjelasan Debug nirkabel Android](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### Terus mencari layanan pemasangan

1. Buka “Pasangkan perangkat dengan kode pemasangan” di perangkat tujuan dan biarkan jendela tetap terbuka. Temukan adb toolbox di Pengaturan ponsel dan izinkan berjalan di latar belakang. Pada Android 17 atau lebih baru, ketuk “Izinkan” jika diminta izin jaringan lokal. Jika sebelumnya ditolak, aktifkan izin jaringan lokal pada “Izin” aplikasi adb toolbox.
2. Untuk perangkat lain, hubungkan kedua perangkat ke Wi-Fi tepercaya yang sama. Jika Wi-Fi tamu memblokir komunikasi antarperangkat, gunakan jaringan lain.
3. Jika catatan pemasangan sudah ada di ponsel, lihat [sudah dipasangkan tetapi tidak terhubung](#adb-paired-no-connection).

- [Penjelasan Debug nirkabel Android](https://developer.android.com/tools/adb#wireless)
- [Penjelasan izin jaringan lokal Android](https://developer.android.com/privacy-and-security/local-network-permission)
- [Penjelasan isolasi klien router](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### Kode pemasangan tersedia tetapi notifikasi tidak muncul

1. Buka kunci ponsel, tarik panel notifikasi ke bawah, lalu cari notifikasi pemasangan adb toolbox. Jika “Pendinginan notifikasi” aktif, notifikasi mungkin hanya terlihat di panel tersebut.
2. Pada Android 13 atau lebih baru, izinkan notifikasi di “Pengaturan → Aplikasi → adb toolbox → Notifikasi”, lalu pasangkan ulang.
3. Jika adb toolbox baru dihentikan, buka kembali. Jika aplikasi dipasang di ruang pribadi atau profil kerja, buka kunci ruang atau aktifkan kembali profil terlebih dahulu, lalu buka aplikasi. Jika isi notifikasi disembunyikan saat berbagi layar, akhiri berbagi layar dan pasangkan ulang.

- [Penjelasan izin notifikasi Android 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Penjelasan berbagi layar Android 15](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### Kode pemasangan tidak lagi berlaku atau langsung gagal setelah dimasukkan

1. Kembali ke “Debug nirkabel” dan buka lagi jendela kode pemasangan.
2. Biarkan jendela kode pemasangan terbuka. Untuk ponsel sendiri melalui notifikasi, masukkan kode enam digit baru pada notifikasi pemasangan. Jika notifikasi tidak ditemukan, lihat [kode tersedia tetapi notifikasi tidak muncul](#pairing-notification-missing). Untuk perangkat lain, perbarui kode dan port pemasangan pada formulir adb toolbox.
3. Jika jendela kode hilang setelah Pengaturan ditutup atau ditinggalkan, buka kembali dan ikuti [pemasangan lokal](local-connection.md#section-2) atau [pemasangan jarak jauh](remote-connection.md#section-2) yang sesuai.

- [Penjelasan pemasangan nirkabel Android](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Memulihkan koneksi setelah terputus


<a id="adb-background-disconnect"></a>

### Terputus saat layar terkunci atau aplikasi di latar belakang

1. Buka kunci ponsel, pastikan Wi-Fi terhubung dan “Debug nirkabel” aktif, lalu hubungkan kembali.
2. Jika terputus setiap kali meninggalkan adb toolbox, izinkan berjalan di latar belakang pada pengaturan baterai aplikasi.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Berganti Wi-Fi atau ponsel dimulai ulang

1. Untuk Debug nirkabel bawaan sistem, buka kunci, hubungkan ke Wi-Fi, lalu buka halaman “Debug nirkabel” dan hubungkan kembali dengan alamat IP serta port koneksi yang sekarang ditampilkan.
2. Jika menghubungkan perangkat lain melalui port tetap 5555 dan Wi-Fi berubah, periksa alamat IP perangkat tujuan. Setelah mulai ulang, port tetap biasanya perlu diaktifkan kembali. Jika diaktifkan melalui notifikasi pemasangan, ikuti [pemulihan lokal](local-connection.md#tcpip-reconnect). Jika melalui komputer, ikuti [langkah di komputer](open-wireless-debugging.md#after-restart).

- [Pemeriksaan koneksi Debug nirkabel Android](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### Sudah dipasangkan tetapi tidak dapat terhubung

1. Jika catatan pemasangan masih ada, gunakan alamat IP dan port koneksi saat ini di halaman “Debug nirkabel”. Untuk ponsel sendiri, ikuti [langkah koneksi ulang lokal](local-connection.md#connection-check). Untuk perangkat lain, ikuti [langkah koneksi ulang jarak jauh](remote-connection.md#already-paired).
2. Jika koneksi hanya gagal saat VPN aktif, periksa apakah VPN mengizinkan akses jaringan lokal.
3. Jika belum diotorisasi atau catatan lama tidak ditemukan, pasangkan ulang. Jika penyimpanan aplikasi adb toolbox baru dihapus, hapus catatan pemasangan lama di ponsel tujuan sebelum memasangkan lagi.

- [Pemeriksaan koneksi Debug nirkabel Android](https://developer.android.com/tools/adb#wireless)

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

## Izin ADB dibatasi


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### Sakelar debug abu-abu atau tidak dapat diaktifkan

1. Jika memakai akun tamu atau pengguna lain, beralih ke akun pemilik terlebih dahulu, lalu buka “Opsi pengembang”.
2. Jika ponsel dikelola orang tua, sekolah, atau perusahaan, tanyakan kepada orang tua atau administrator apakah debug diizinkan.

- [Kebijakan pengelolaan Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Pengaturan perangkat Android Family Link](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### Sudah terhubung, tetapi operasi tetap ditolak karena izin

1. Jika hanya aplikasi berikon tas kerja yang tidak dapat dioperasikan, minta administrator memeriksa apakah profil kerja mengizinkan debug.
2. Jika aplikasi sistem tidak dapat dinonaktifkan atau dihapus, cari tombol “Nonaktifkan” atau “Uninstal” di “Pengaturan → Aplikasi”. Untuk masalah file atau tangkapan layar, lihat [file tidak dapat dibaca atau tangkapan layar hitam](#adb-files-and-screenshots).
3. Jika angka dapat dimasukkan tetapi teks Mandarin atau emoji tidak, kembali ke “Mode masukan teks (bawaan)” di adb toolbox dan masukkan teks tersebut lagi.

- [Kebijakan debug profil kerja Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Sebagian file tidak dapat dibaca atau tangkapan layar hitam

1. Setelah mulai ulang, buka kunci ponsel sekali sebelum mengakses penyimpanan bersama. Jika file ada di pengguna lain atau profil kerja, buka aplikasi asal pada pengguna atau profil pemilik file dan gunakan fungsi berbagi atau ekspor yang diizinkan sistem. Berganti pengguna tidak otomatis memberikan ADB akses file pengguna tersebut.
2. Pada Android 11 atau lebih baru, “File lokal” adb toolbox tidak dapat membuka folder `Android/data` milik aplikasi lain. Ekspor file yang diperlukan melalui aplikasi asal.
3. Jika tangkapan layar hitam, kembali ke layar utama ponsel dan ambil tangkapan layar lagi. Jika berhasil, kembali ke aplikasi sebelumnya dan periksa apakah isi yang diperlukan dapat dibagikan atau diekspor.

- [Batasan tangkapan layar jendela aman Android](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Batasan akses penyimpanan antarpengguna Android](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### Pemasangan atau pembaruan APK gagal

1. Cari kode kesalahan yang ditampilkan adb toolbox di bawah. Saat permintaan pemasangan muncul di ponsel, periksa nama aplikasi dan sumber paket terlebih dahulu.

<a id="apk-signature-mismatch"></a>

#### Tanda tangan tidak cocok

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

Tanda tangan paket baru berbeda dengan aplikasi yang terpasang. Perbarui melalui toko asal atau minta paket bertanda tangan sama kepada penerbit. Jika harus menghapus aplikasi terlebih dahulu, cadangkan datanya.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Versi sistem tidak kompatibel

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK berarti paket memerlukan Android yang lebih baru. Gunakan versi aplikasi yang mendukung sistem ponsel saat ini. DEPRECATED_SDK_VERSION berarti sistem memblokir aplikasi yang ditujukan untuk Android lama. Unduh versi baru dari penerbit.

<a id="apk-missing-split"></a>

#### Paket pemasangan tidak lengkap

- `INSTALL_FAILED_MISSING_SPLIT`

Aplikasi terdiri atas beberapa file pemasangan dan sebagian tidak ada. Pasang dari toko asal atau minta paket lengkap kepada penerbit.

<a id="apk-version-downgrade"></a>

#### Tidak dapat menimpa dengan versi lama

- `INSTALL_FAILED_VERSION_DOWNGRADE`

Paket yang tersedia lebih lama daripada aplikasi terpasang. Gunakan versi yang sama atau lebih baru.

<a id="apk-verification-failed"></a>

#### Verifikasi pemasangan gagal

- `INSTALL_FAILED_VERIFICATION_FAILURE`

Paket tidak lolos verifikasi sistem. Baca pesan di ponsel, lalu dapatkan paket dari toko asal atau penerbit.

<a id="apk-install-confirmation-cancelled"></a>

#### Konfirmasi pemasangan dibatalkan

- `INSTALL_FAILED_ABORTED: User rejected permissions`

Permintaan pemasangan ditolak di ponsel. Buka kunci dan pasang ulang. Saat diminta, periksa nama aplikasi, lalu konfirmasikan.

- [Aturan pembaruan aplikasi Android](https://developer.android.com/google/play/app-updates)
- [Penjelasan versi sistem minimum aplikasi Android](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Pembatasan pemasangan aplikasi lama mulai Android 14](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Batasan pemasangan APK terpisah Android App Bundle](https://developer.android.com/guide/app-bundle#other_considerations)
- [Penjelasan Google Play Protect](https://support.google.com/googleplay/answer/2812853)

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

## Debug USB terputus


<a id="usb-authorization-missing"></a>

### Permintaan “Izinkan debug USB” tidak muncul

1. Buka kunci ponsel dan pastikan “Debug USB” aktif di “Opsi pengembang”. Komputer yang sudah diotorisasi mungkin tidak memicu permintaan otorisasi lagi. Jika Open Wireless Debugging di komputer menampilkan “Ready” (siap), lanjutkan.
2. Jika port USB ponsel terhubung ke flashdisk, keyboard, atau aksesori lain, cabut terlebih dahulu. Pada ponsel perusahaan atau sekolah dengan sakelar abu-abu, minta administrator memeriksa apakah transfer data USB diizinkan.


<a id="usb-locked-charge-only"></a>

### Hanya dapat mengisi daya setelah layar terkunci

1. Buka kunci ponsel, lalu periksa apakah komputer dapat mendeteksinya.


<a id="usb-mode-disconnect"></a>

### Terputus setelah mengganti penggunaan USB

1. Buka kunci ponsel dan kembalikan penggunaan USB ke pengaturan sebelum koneksi terputus.
2. Saat permintaan otorisasi muncul, pastikan komputer milik Anda, lalu ketuk “Izinkan”. Jika tidak muncul, lihat [permintaan Izinkan debug USB tidak muncul](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Lihat [langkah pemecahan masalah pada tutorial TV](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Lihat [langkah pemecahan masalah pada tutorial komputer](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Lihat [langkah pemecahan masalah pada tutorial TV](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Lihat [langkah pemecahan masalah pada tutorial komputer](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Lihat [langkah pemecahan masalah pada tutorial komputer](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Lihat [langkah pemecahan masalah pada tutorial komputer](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Lihat [langkah pemecahan masalah pada tutorial komputer](open-wireless-debugging.md#chromebook-usb-debugging-port).
