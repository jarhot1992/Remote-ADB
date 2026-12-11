<a id="tutorial-open-wireless-debugging"></a>

# Mengaktifkan debug nirkabel melalui komputer (Android 5.0 atau lebih baru)

Gunakan Open Wireless Debugging dan kabel USB untuk mengaktifkan port tetap 5555 pada ponsel Android 5.0 atau lebih baru yang mendukung ADB, lalu hubungkan melalui adb toolbox.

[README](../../../README.md) · [Pusat bantuan](README.md) · [Pertanyaan umum](FAQ.md) · [Tutorial](tutorials.md) · [Languages](../README.md)

## Daftar bab

- [Sebelum memulai](#preparation-title)
- [Mengunduh dan mengekstrak aplikasi](#download)
- [Mengaktifkan Debug USB di ponsel](#prepare-phone)
- [Mengaktifkan debug nirkabel melalui komputer](#run-tool)
- [Menghubungkan ponsel melalui adb toolbox](#connect-in-adb-toolbox)
  - [Menghubungkan ponsel sendiri](#connect-own-phone)
  - [Menghubungkan ponsel lain](#connect-another-phone)
- [Memastikan koneksi berhasil](#connection-check)
- [Pertanyaan umum](#common-problems)
  - [Aplikasi komputer tidak terbuka atau ponsel tidak terdeteksi](#computer-usb-problems)
  - [Gagal mengaktifkan debug nirkabel](#enable-problems)
  - [Tidak dapat terhubung atau koneksi terputus setelah pengaktifan berhasil](#connection-problems)
  - [Perangkat khusus](#device-debugging-restrictions)

Hubungkan ponsel ke komputer melalui USB, lalu aktifkan port ADB `5555` menggunakan Open Wireless Debugging. Setelah kabel dicabut, hubungkan ponsel melalui adb toolbox. Ponsel harus memakai Android 5.0 atau lebih baru, mendukung ADB, dan dapat mengaktifkan Debug USB.

1. [Pilih versi untuk komputer Anda](#download), unduh, lalu ekstrak Open Wireless Debugging.

   [Unduh v1.0.6 dari GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Lihat proyek di GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Hubungkan ponsel melalui USB, lalu [aktifkan Debug USB dan otorisasi komputer](#prepare-phone).

3. Setelah “Ready” muncul di “USB devices”, centang ponsel dan klik “Enable wireless debugging”. Tunggu aplikasi menampilkan pesan berhasil sebelum mencabut kabel.

4. Di adb toolbox, pilih [menghubungkan ponsel sendiri](#connect-own-phone) atau [ponsel lain](#connect-another-phone), lalu isi port `5555`.


adb toolbox memerlukan Android 7.0 atau lebih baru. Untuk ponsel Android 5 atau 6, pasang adb toolbox di ponsel lain dan ikuti [langkah koneksi jarak jauh](#connect-another-phone).

<a id="preparation-title"></a>

## Sebelum memulai

- Siapkan komputer dan kabel USB yang dapat mentransfer file.
- Biarkan ponsel tetap tidak terkunci dan perhatikan permintaan otorisasi Debug USB.

<a id="download"></a>

## Mengunduh dan mengekstrak aplikasi

1. Untuk Windows, pilih x64. Untuk Mac, pilih versi chip Apple atau Intel sesuai chip. Untuk Linux, pilih x64 atau ARM64 sesuai prosesor. Ekstrak semua file dalam ZIP atau .tar.xz ke satu folder yang sama.


[Unduh v1.0.6 dari GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Lihat proyek di GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

Unduh v1.0.6 dari situs resmi

- [Unduh untuk Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Untuk komputer x64 dengan Windows 10 atau 11. Pada Windows 11 ARM64, coba mode kompatibilitas x64. · 17.0 MiB

  Setelah diekstrak, buka `Open Wireless Debugging.exe`

- [Unduh untuk macOS (chip Apple)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Untuk Mac dengan chip Apple dan macOS 12 atau lebih baru. · 13.6 MiB

  Setelah diekstrak, buka `Open Wireless Debugging.app`

- [Unduh untuk macOS (Intel)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Untuk Mac Intel dengan macOS 12 atau lebih baru. · 14.8 MiB

  Setelah diekstrak, buka `Open Wireless Debugging.app`

- [Unduh untuk Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Memerlukan desktop grafis Linux, GTK 3, dan izin akses perangkat USB. · 10.5 MiB

  Setelah diekstrak, buka `open-wireless-debugging`

- [Unduh untuk Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Memerlukan desktop grafis Linux, GTK 3, dan izin akses perangkat USB. · 9.2 MiB

  Setelah diekstrak, buka `open-wireless-debugging`

<a id="prepare-phone"></a>

## Mengaktifkan Debug USB di ponsel

1. Buka “Pengaturan → Tentang ponsel” dan cari “Nomor build” (Build number), yang juga dapat disebut nomor versi internal. Pada Samsung Galaxy, biasanya ada di “Tentang ponsel → Informasi perangkat lunak → Nomor versi”. Jika tidak ditemukan, cari “Nomor build” di Pengaturan.

   ![“Nomor build” (Build number) ada di bagian bawah halaman Tentang ponsel.](../assets/tutorials/t2.webp)

   “Nomor build” (Build number) ada di bagian bawah halaman Tentang ponsel.

2. Ketuk “Nomor build” tujuh kali berturut-turut, lalu masukkan PIN atau sandi layar jika diminta. Setelah muncul pesan bahwa mode pengembang aktif atau pesan serupa, kembali ke Pengaturan.

3. Kembali ke “Pengaturan”, lalu buka “Opsi pengembang” (Developer options). Biasanya ada di “Sistem”, atau cari langsung di Pengaturan.

   ![Buka “Opsi pengembang” (Developer options) di “Sistem”.](../assets/tutorials/t3.webp)

   Buka “Opsi pengembang” (Developer options) di “Sistem”.

4. Gulir ke bagian “Debugging”, lalu aktifkan “Debug USB” (USB debugging). Ketuk “Oke” saat konfirmasi muncul.

   ![Sakelar “Debug USB” (USB debugging) di Opsi pengembang sudah aktif.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Sakelar “Debug USB” (USB debugging) di Opsi pengembang sudah aktif.

5. Buka kunci ponsel, hubungkan ke komputer dengan kabel USB yang mendukung transfer data, lalu buka Open Wireless Debugging yang baru diekstrak di komputer.

6. Saat ponsel menampilkan “Izinkan debug USB?” beserta sidik jari kunci RSA komputer, pastikan komputer tersebut adalah yang baru dihubungkan, lalu ketuk “Izinkan”.

   Jika komputer pernah diizinkan, ponsel mungkin tidak bertanya lagi. Jika ponsel tidak ada di daftar atau otorisasi masih diperlukan, lihat [langkah pemeriksaan jika komputer tidak mendeteksi ponsel](#computer-usb-problems).


- Jika belum terhubung, [periksa otorisasi USB dan status koneksi](usb-debugging.md#connection-check).
- Jika sakelar Debug USB tidak ditemukan atau abu-abu, [cari pengaturan debug berdasarkan merek](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Mengaktifkan debug nirkabel melalui komputer

1. Jalankan aplikasi dari folder hasil ekstraksi. Di Windows, buka `Open Wireless Debugging.exe`; di macOS, buka `Open Wireless Debugging.app`; di Linux, jalankan `open-wireless-debugging`. Untuk otorisasi di ponsel, lihat [Mengaktifkan Debug USB dan mengotorisasi komputer](#prepare-phone).

   ![Saat menunggu koneksi USB, aplikasi menampilkan “Plug in your Android device”.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   Saat menunggu koneksi USB, aplikasi menampilkan “Plug in your Android device”.

2. Temukan ponsel di “USB devices” (perangkat USB). Tunggu status “Ready” (siap), centang ponsel, lalu klik “Enable wireless debugging” (aktifkan debug nirkabel). Jika beberapa ponsel terhubung, centang hanya ponsel yang dituju.

   Jika status “Ready” tidak muncul, lihat [langkah pemeriksaan jika komputer tidak mendeteksi ponsel](#computer-usb-problems).

   ![Centang ponsel, lalu klik “Enable wireless debugging” di kanan bawah.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Centang ponsel, lalu klik “Enable wireless debugging” di kanan bawah.

3. Saat “Enabling…” muncul, jangan cabut kabel; tunggu komputer menampilkan pesan bahwa debug nirkabel sudah aktif.

   ![“Enabling…” berarti debug nirkabel sedang diaktifkan.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   “Enabling…” berarti debug nirkabel sedang diaktifkan.

4. Setelah “Wireless debugging is on” berwarna hijau muncul di samping ponsel, kabel boleh dicabut. Sebagian versi menampilkan “Wireless debugging enabled”.

   Selanjutnya, gunakan adb toolbox untuk [menghubungkan ponsel sendiri](#connect-own-phone) atau [ponsel lain](#connect-another-phone).

   ![Alamat IP dan port ponsel ditampilkan di bawah pesan hijau.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   Alamat IP dan port ponsel ditampilkan di bawah pesan hijau.


<a id="connect-in-adb-toolbox"></a>

## Menghubungkan ponsel melalui adb toolbox


<a id="connect-own-phone"></a>

### Menghubungkan ponsel sendiri

1. Buka adb toolbox di ponsel yang baru diaktifkan debug nirkabelnya. Pada halaman “Perangkat”, ketuk “Tambahkan perangkat baru”, lalu pilih “Koneksi lokal”.

2. Pilih “Metode universal”, lalu ketuk “Lanjutkan”. Jika “Panduan pemula” muncul, ketuk “Baik” dan gulir ke bagian atas halaman. Matikan “Kode pemasangan” (Pairing code).

3. Isi alamat IP dengan `127.0.0.1` dan port koneksi dengan `5555`, lalu ketuk “Hubungkan”. Wi-Fi tidak perlu aktif untuk menghubungkan ponsel sendiri.


<a id="connect-another-phone"></a>

### Menghubungkan ponsel lain

1. Hubungkan kedua ponsel ke Wi-Fi yang sama terlebih dahulu.

2. Catat alamat IP ponsel tujuan di aplikasi komputer. Jika tidak ditampilkan, periksa alamat IP di pengaturan Wi-Fi ponsel tersebut.

3. Buka adb toolbox di ponsel Anda. Pada halaman “Perangkat”, ketuk “Tambahkan perangkat baru”, lalu pilih “Koneksi jarak jauh”.

4. Pilih “Metode universal”, lalu ketuk “Lanjutkan”. Jika “Panduan pemula” muncul, ketuk “Baik” dan gulir ke bagian atas halaman. Matikan “Kode pemasangan” (Pairing code).

5. Isi alamat IP yang dicatat pada “Alamat IP atau domain” (IP address or domain), isi `5555` pada “Port koneksi” (Connection port), lalu ketuk “Hubungkan” (Connect). `192.0.2.10:5555` pada gambar hanya contoh; gunakan alamat IP ponsel tujuan yang sebenarnya.

   ![Isi alamat IP ponsel tujuan dan port koneksi 5555.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Isi alamat IP ponsel tujuan dan port koneksi 5555.


<a id="connection-check"></a>

## Memastikan koneksi berhasil

1. Kembali ke halaman “Perangkat” adb toolbox dan pastikan ponsel berstatus “Terhubung”.

2. Ketuk roda gigi di sebelah kanan nama ponsel, lalu “Pilih perangkat ini”. Setelah “Perangkat dipilih” muncul, buka terminal.

3. Buka “Terminal”, lalu ketuk kartu terminal dengan nama perangkat ini di “Daftar perangkat”. Jika terminalnya sudah terbuka, pindah ke tab tersebut. Masukkan `pwd` dan kirim. Munculnya jalur folder, termasuk `/` saja, berarti terminal perangkat merespons.

   Jika perintah tidak menghasilkan apa pun, ikuti [langkah pemeriksaan saat terhubung tetapi tidak dapat menjalankan perintah](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Pertanyaan umum


<a id="computer-usb-problems"></a>

### Aplikasi komputer tidak terbuka atau ponsel tidak terdeteksi

#### Mac tidak dapat memverifikasi pengembang

1. Coba buka aplikasi terlebih dahulu, lalu buka “Pengaturan Sistem → Privasi & Keamanan”, klik “Tetap Buka”, dan konfirmasikan. Untuk Mac yang dikelola organisasi, hubungi administrator.

- [Petunjuk Apple untuk membuka aplikasi](https://support.apple.com/102445)

#### Ponsel tidak ada di daftar atau izin Debug USB diminta

1. Buka kunci ponsel dan pastikan Debug USB aktif. Ketuk “Izinkan” jika “Izinkan debug USB” muncul.
2. Jika ponsel tetap tidak ada di daftar, cabut dan pasang kabel kembali. Coba kabel lain yang dapat mentransfer file atau port USB lainnya.


#### Windows tetap tidak mendeteksi ponsel atau Linux tidak memiliki izin USB

1. Di Windows, pasang [driver USB dari produsen ponsel](https://developer.android.com/studio/run/oem-usb). Windows ARM membutuhkan driver yang mendukung ARM64.
2. Jika Linux menyatakan izin USB tidak tersedia, ikuti [pengaturan Debug USB Android](https://developer.android.com/studio/run/device#setting-up) untuk memberikan akses USB kepada akun komputer saat ini.
3. Setelah driver dipasang atau izin diatur, cabut dan pasang kabel kembali, lalu buka aplikasi.


#### Daftar perangkat terus diperbarui atau ponsel tiba-tiba menghilang

1. Jika masih ada alat lain untuk debug ponsel yang berjalan di komputer, tutup alat tersebut, lalu buka kembali Open Wireless Debugging. Jika ponsel terus terputus, periksa pembaruan alat debug komputer.


<a id="samsung-older-adb-detection"></a>

#### ADB komputer versi lama tidak mendeteksi ponsel Samsung

1. Jika alat debug menyertakan ADB, perbarui alat tersebut, lalu coba lagi. Jika Google Platform-Tools dipasang terpisah, perbarui ke versi 36.0.2 atau lebih baru.

- [Catatan rilis Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Gagal mengaktifkan debug nirkabel

#### Tombol pengaktifan tidak dapat diklik

1. Jika “Enabling…” terlihat, tunggu hingga selesai. Jika tombol tetap tidak dapat diklik, pastikan satu ponsel berstatus “Ready” telah dicentang.


#### Proses gagal setelah tombol pengaktifan diklik

1. Baca kesalahan di samping perangkat. Jika belum diotorisasi, ketuk “Izinkan” di ponsel. Jika koneksi terputus, cabut dan pasang kabel kembali.
2. Klik “Retry” (coba lagi) di samping perangkat. Jika beberapa ponsel gagal, klik “Retry failed devices” (coba lagi perangkat yang gagal) untuk mencoba semuanya.
3. Pada ponsel Android 11 atau lebih baru yang menyediakan “Debug nirkabel”, Anda juga dapat [memasangkan langsung di ponsel](local-connection.md).


<a id="connection-problems"></a>

### Tidak dapat terhubung atau koneksi terputus setelah pengaktifan berhasil

#### Komputer menampilkan pesan berhasil, tetapi adb toolbox tidak dapat terhubung

1. Untuk ponsel sendiri, periksa alamat dan port sesuai [langkah koneksi lokal](#connect-own-phone) dan pastikan “Kode pemasangan” mati.
2. Untuk ponsel lain, periksa alamat IP dan port perangkat tujuan sesuai [langkah koneksi jarak jauh](#connect-another-phone). Kedua ponsel harus memakai Wi-Fi yang sama. Wi-Fi tamu terkadang memblokir komunikasi antarperangkat.


<a id="after-restart"></a>

#### Ponsel dimulai ulang atau berganti Wi-Fi

1. Setelah ponsel dimulai ulang, biasanya Anda perlu menghubungkannya kembali ke komputer melalui USB dan [mengaktifkan debug nirkabel lagi](#run-tool) dengan aplikasi yang sama.
2. Jika hanya berganti Wi-Fi, hubungkan kedua ponsel ke jaringan yang sama, lalu hubungkan kembali menggunakan alamat IP baru ponsel tujuan dan port sebelumnya. Jika port tetap masih aktif, tidak perlu mengaktifkannya lagi melalui komputer.


<a id="device-debugging-restrictions"></a>

### Perangkat khusus

<a id="chromebook-144-develop-android-apps-missing"></a>

#### “Kembangkan aplikasi Android” (Develop Android apps) tidak ditemukan setelah Chromebook diperbarui

1. Periksa pembaruan sistem di “Pengaturan → Tentang ChromeOS”, lalu cari “Kembangkan aplikasi Android” (Develop Android apps) pada pengaturan lingkungan pengembangan Linux.


<a id="managed-chromebook-adb"></a>

#### Chromebook sekolah atau perusahaan tidak dapat mengaktifkan ADB

1. Jika Chromebook dikelola sekolah atau perusahaan, tanyakan kepada administrator apakah debug ADB dapat diaktifkan.

- [Batasan debug ADB ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Komputer lain tidak menemukan Chromebook melalui USB

1. Cari model Chromebook pada daftar dukungan untuk memastikan dukungan Debug USB dan port kabel yang harus digunakan. Jika harus memakai jaringan, ikuti langkah debug jaringan ChromeOS.

- [Daftar model dan port Debug USB Chromium](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [Langkah debug jaringan ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### Komputer dapat terhubung ke Waydroid, tetapi ponsel tidak

1. Dengan jaringan default Waydroid, ponsel tidak dapat langsung mengakses alamat IP yang ditampilkan. Ikuti [langkah resmi Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid) pada komputer Linux yang menjalankan Waydroid.

- [Langkah resmi koneksi ADB Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Jika sakelar debug tidak ditemukan atau koneksi dengan kode pemasangan gagal, lihat [batasan debug menurut perangkat](device-debugging-restrictions.md).
- Jika sudah terhubung tetapi perintah ditolak karena izin, lihat [penanganan Permission denied](FAQ.md#faq-permission-denied).
