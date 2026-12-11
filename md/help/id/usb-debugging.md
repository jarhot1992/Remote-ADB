<a id="tutorial-usb-debugging"></a>

# Mengaktifkan Debug USB di ponsel Android

Temukan Nomor build dan Opsi pengembang di ponsel Android, aktifkan Debug USB, lalu otorisasi komputer. Dilengkapi tangkapan layar lengkap serta langkah pemeriksaan jika perangkat belum diotorisasi atau komputer tidak mendeteksi ponsel.

[README](../../../README.md) · [Pusat bantuan](README.md) · [Pertanyaan umum](FAQ.md) · [Tutorial](tutorials.md) · [Languages](../README.md)

## Daftar bab

- [Sebelum memulai](#preparation-title)
- [Mengaktifkan Opsi pengembang](#enable-developer-options)
- [Mengaktifkan Debug USB](#turn-on-usb-debugging)
- [Menghubungkan dan mengotorisasi komputer](#authorize-computer)
- [Memastikan koneksi berhasil](#connection-check)
- [Memecahkan masalah Debug USB](#troubleshoot-usb-debugging)

Untuk mengoperasikan ponsel Android melalui ADB di komputer, aktifkan Debug USB di ponsel, lalu izinkan koneksi komputer.

<a id="preparation-title"></a>

## Sebelum memulai

- Kabel USB yang mendukung transfer data.
- Ponsel Android dan komputer yang Anda percayai.

<a id="enable-developer-options"></a>

## Mengaktifkan Opsi pengembang

1. Buka “Pengaturan → Tentang ponsel” dan cari “Nomor build” (Build number), yang juga dapat disebut nomor versi internal. Pada Samsung Galaxy, biasanya ada di “Tentang ponsel → Informasi perangkat lunak → Nomor versi”. Jika tidak ditemukan, cari “Nomor build” di Pengaturan.

   ![“Nomor build” (Build number) ada di bagian bawah halaman Tentang ponsel.](../assets/tutorials/t2.webp)

   “Nomor build” (Build number) ada di bagian bawah halaman Tentang ponsel.

2. Ketuk “Nomor build” tujuh kali berturut-turut, lalu masukkan PIN atau sandi layar jika diminta. Setelah muncul pesan bahwa mode pengembang aktif atau pesan serupa, kembali ke Pengaturan.


- [Penjelasan resmi Opsi pengembang Android](https://developer.android.com/studio/debug/dev-options) mencantumkan lokasi Nomor build untuk model lainnya.

<a id="turn-on-usb-debugging"></a>

## Mengaktifkan Debug USB

1. Kembali ke “Pengaturan”, lalu buka “Opsi pengembang” (Developer options). Biasanya ada di “Sistem”, atau cari langsung di Pengaturan.

   ![Buka “Opsi pengembang” (Developer options) di “Sistem”.](../assets/tutorials/t3.webp)

   Buka “Opsi pengembang” (Developer options) di “Sistem”.

2. Gulir ke bagian “Debugging”, lalu aktifkan “Debug USB” (USB debugging). Ketuk “Oke” saat konfirmasi muncul.

   ![Sakelar “Debug USB” (USB debugging) di Opsi pengembang sudah aktif.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Sakelar “Debug USB” (USB debugging) di Opsi pengembang sudah aktif.


<a id="authorize-computer"></a>

## Menghubungkan dan mengotorisasi komputer

1. Buka kunci ponsel dan hubungkan ke komputer dengan kabel USB yang mendukung transfer data. Buka Open Wireless Debugging di komputer. Jika ADB sudah terpasang, Anda juga dapat menjalankan `adb devices` di terminal.

2. Saat ponsel menampilkan “Izinkan debug USB?” beserta sidik jari kunci RSA komputer, pastikan komputer tersebut adalah yang baru dihubungkan, lalu ketuk “Izinkan”.


<a id="connection-check"></a>

## Memastikan koneksi berhasil

1. Temukan ponsel dalam daftar “USB devices” (perangkat USB) di Open Wireless Debugging. Status “Ready” (siap) berarti koneksi USB berfungsi. Selanjutnya, [aktifkan port tetap 5555 melalui komputer](open-wireless-debugging.md#run-tool).

2. Jika Android Platform Tools terpasang di komputer, jalankan `adb devices`. Jika perintah tidak ditemukan, buka terminal di folder Platform Tools. Windows PowerShell menggunakan `.\adb.exe devices`; macOS atau Linux menggunakan `./adb devices`. Status `device` di samping nomor seri berarti terhubung. [Dokumentasi resmi Android ADB](https://developer.android.com/tools/adb) menjelaskan status dalam daftar perangkat.


<a id="troubleshoot-usb-debugging"></a>

## Memecahkan masalah Debug USB


- **Sakelar tidak ditemukan atau berwarna abu-abu.** Pastikan Opsi pengembang aktif, lalu [cari pengaturan debug berdasarkan merek atau sistem](device-debugging-restrictions.md#device-brands).
- **Tidak ada permintaan otorisasi.** Buka kunci ponsel, buka aplikasi komputer, lalu cabut dan pasang kabel lagi. Jika status sudah “Ready” atau `device`, lanjutkan.
- **ADB menampilkan `unauthorized`.** Ketuk “Izinkan” pada permintaan otorisasi di ponsel. Jika tetap belum diotorisasi, ketuk “Cabut otorisasi debug USB” di Opsi pengembang. Ini menghapus otorisasi semua komputer. Hubungkan kembali, lalu ketuk “Izinkan” lagi.
- **Komputer tidak mendeteksi ponsel.** Ganti kabel dengan yang mendukung transfer data atau sambungkan langsung ke port USB komputer lainnya. Jika tetap tidak terdeteksi, [periksa driver dan izin USB](open-wireless-debugging.md#computer-usb-problems).
