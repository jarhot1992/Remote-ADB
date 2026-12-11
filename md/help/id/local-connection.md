<a id="tutorial-local-connection"></a>

# Menghubungkan ponsel sendiri

Ponsel Android 11 atau lebih baru yang mendukung Debug nirkabel dapat dipasangkan langsung di ponsel itu sendiri. Pelajari cara memasukkan kode pemasangan melalui notifikasi, menghubungkan dan memilih perangkat, serta menghubungkan kembali setelah koneksi terputus.

[README](../../../README.md) · [Pusat bantuan](README.md) · [Pertanyaan umum](FAQ.md) · [Tutorial](tutorials.md) · [Languages](../README.md)

## Daftar bab

- [Sebelum memulai](#preparation-title)
- [Mengaktifkan Debug nirkabel](#section-1)
- [Memasukkan kode pemasangan](#section-2)
- [Opsional: menetapkan port koneksi saat pemasangan](#tcpip-on-pairing)
- [Opsional: menetapkan port untuk perangkat yang sudah terhubung](#tcpip-connected-device)
- [Memulihkan koneksi setelah mulai ulang](#tcpip-reconnect)
- [Memastikan koneksi berhasil](#connection-check)

Jika ponsel menggunakan Android 11 atau lebih baru dan menyediakan “Debug nirkabel”, Anda dapat memasangkan dan menghubungkannya langsung di ponsel. Setelah status “Terhubung” terlihat di halaman “Perangkat” adb toolbox, pilih ponsel untuk membuka alat atau menjalankan perintah.

Jika sakelar tidak tersedia atau Anda ingin memakai komputer, ikuti [Mengaktifkan debug nirkabel](open-wireless-debugging.md). Agar port koneksi tidak berubah, lihat pengaturan port tetap di bawah.

<a id="preparation-title"></a>

## Sebelum memulai

- Ponsel harus menggunakan Android 11 atau lebih baru dan menyediakan “Debug nirkabel”.
- Hubungkan ponsel ke Wi-Fi terlebih dahulu.
- Izinkan notifikasi adb toolbox karena kode pemasangan dimasukkan melalui panel notifikasi.

Tampilan pengaturan dapat berbeda menurut versi sistem. Gunakan alamat IP, port, dan kode pemasangan yang ditampilkan pada perangkat tujuan.

<a id="section-1"></a>

## Mengaktifkan Debug nirkabel

1. Buka Pengaturan ponsel, lalu “Tentang ponsel”.

   ![Temukan “Tentang ponsel” di Pengaturan.](../assets/tutorials/t1.webp)

   Temukan “Tentang ponsel” di Pengaturan.

2. Cari “Nomor build” atau nomor versi internal, lalu ketuk berulang kali hingga sistem menyatakan Opsi pengembang telah aktif.

   ![Ketuk Build number, yaitu “Nomor build” pada gambar, berulang kali.](../assets/tutorials/t2.webp)

   Ketuk Build number, yaitu “Nomor build” pada gambar, berulang kali.

3. Kembali ke Pengaturan dan buka “Sistem → Opsi pengembang”. Pada sebagian ponsel, menu ini tidak ada di “Sistem”; cari “Opsi pengembang” di Pengaturan.

   ![Buka Developer options (Opsi pengembang).](../assets/tutorials/t3.webp)

   Buka Developer options (Opsi pengembang).

4. Jika ponsel meminta “Debug USB” atau “Izinkan debug ADB dalam mode hanya mengisi daya”, aktifkan sesuai petunjuk. Kemudian lanjutkan untuk mengaktifkan “Debug nirkabel”.

   ![Sakelar Debug USB ada di bagian pengaturan debug.](../assets/tutorials/t4.webp)

   Sakelar Debug USB ada di bagian pengaturan debug.

5. Buka “Debug nirkabel”, lalu aktifkan sakelarnya.

   ![Aktifkan Wireless debugging (Debug nirkabel).](../assets/tutorials/t5.webp)

   Aktifkan Wireless debugging (Debug nirkabel).


<a id="section-2"></a>

## Memasukkan kode pemasangan

1. Buka halaman “Perangkat” di adb toolbox, lalu ketuk “Tambahkan perangkat baru”.

2. Pilih “Koneksi lokal” dan “Shizuku”, lalu ketuk “Lanjutkan”.

3. Ketuk “Hubungkan” pada halaman panduan. “Aktifkan TCP/IP 5555 (direkomendasikan)” aktif secara default. Setelah pemasangan dan koneksi berhasil, aplikasi mencoba menetapkan port koneksi ke 5555.

4. Jika muncul permintaan izin jaringan lokal, ketuk “Izinkan akses”, lalu izinkan pada dialog sistem. Proses berlanjut setelah kembali ke aplikasi; tidak perlu mengetuk “Hubungkan” lagi.

5. Jika adb toolbox meminta “Izinkan notifikasi”, ketuk “Baik”, lalu “Izinkan” pada dialog sistem. Kembali ke halaman panduan dan ketuk “Hubungkan” lagi.

6. Ketuk “Baik” pada petunjuk pemasangan untuk membuka pengaturan Debug nirkabel ponsel.

7. Ketuk “Pasangkan perangkat dengan kode pemasangan”, lalu biarkan jendelanya terbuka.

   ![Enam digit pada jendela tersebut adalah kode pemasangan yang harus dimasukkan.](../assets/tutorials/t6.webp)

   Enam digit pada jendela tersebut adalah kode pemasangan yang harus dimasukkan.

8. Tarik panel notifikasi ke bawah dan luaskan notifikasi “Pemasangan nirkabel” adb toolbox. Ketuk “Masukkan kode pemasangan”, isi enam digit yang tadi ditampilkan, lalu ketuk ikon kirim.

   Jika notifikasi tidak terlihat, ikuti petunjuk pada [kode pemasangan tersedia tetapi notifikasi tidak muncul](device-debugging-restrictions.md#pairing-notification-missing). Jika langsung gagal setelah kode dimasukkan, [dapatkan kode pemasangan baru](device-debugging-restrictions.md#pairing-code-fails).

   ![Masukkan kode pemasangan pada notifikasi, lalu ketuk ikon kirim.](../assets/tutorials/t7.webp)

   Masukkan kode pemasangan pada notifikasi, lalu ketuk ikon kirim.

9. Setelah muncul “Pemasangan berhasil”, kembali ke halaman “Perangkat” adb toolbox dan tunggu hingga ponsel berstatus “Terhubung”.

   Jika pemasangan berhasil tetapi belum terhubung, lihat bagian [Memastikan koneksi berhasil](#connection-check) dan hubungkan kembali sesuai mode yang ditampilkan pada halaman perangkat.

10. Ketuk roda gigi di sebelah kanan nama ponsel, lalu “Pilih perangkat ini”. Setelah muncul “Perangkat dipilih”, [coba jalankan perintah](#connection-check) untuk memastikan koneksi.


<a id="tcpip-on-pairing"></a>

## Opsional: menetapkan port koneksi saat pemasangan

1. Pada halaman “Perangkat”, ketuk “Tambahkan perangkat baru”, lalu pilih “Koneksi lokal → Shizuku → Lanjutkan”.

2. Pastikan “Aktifkan TCP/IP 5555 (direkomendasikan)” pada halaman panduan aktif. Opsi ini aktif secara default.

3. Ketuk “Hubungkan”, lalu ikuti [pemasangan melalui notifikasi](#section-2). Setelah koneksi berhasil, aplikasi mencoba beralih ke mode port tetap.


- Setelah port ditetapkan ke 5555, koneksi berikutnya dapat memakai port yang sama. Biasanya port perlu diaktifkan kembali setelah ponsel dimulai ulang. Opsi ini aktif secara default pada panduan pemasangan melalui notifikasi.

<a id="tcpip-connected-device"></a>

## Opsional: menetapkan port untuk perangkat yang sudah terhubung

1. Temukan perangkat pada halaman “Perangkat”, ketuk roda gigi di sebelah kanan, lalu pilih “Pilih perangkat ini”.

2. Buka lagi menu roda gigi perangkat, lalu ketuk “Aktifkan/reset port debugging TCP/IP”.

3. Isi port dengan `5555`, lalu konfirmasi.

4. Setelah konfirmasi, tunggu aplikasi menghubungkan kembali secara otomatis.

5. Setelah status “Terhubung” muncul, ketuk lagi “Pilih perangkat ini” dari menu roda gigi di sebelah kanan.


<a id="tcpip-reconnect"></a>

## Memulihkan koneksi setelah mulai ulang

1. Jika sebelumnya memakai port tetap 5555, port biasanya perlu diaktifkan kembali setelah mulai ulang. Ponsel yang mendukung Debug nirkabel dapat mengikuti [pemasangan melalui notifikasi](#section-2), atau dihubungkan ke komputer melalui USB untuk mengikuti [langkah di komputer](open-wireless-debugging.md#run-tool).

2. Jika gagal beralih ke port tetap, matikan “Aktifkan TCP/IP 5555 (direkomendasikan)” dalam panduan pemasangan, lalu ikuti [pemasangan melalui notifikasi](#section-2). Setelah itu, biarkan Wi-Fi dan Debug nirkabel tetap aktif dan gunakan port koneksi yang ditampilkan di halaman utama.

   ![Pada kolom IP address & Port, angka setelah titik dua adalah port koneksi.](../assets/tutorials/t21.webp)

   Pada kolom IP address & Port, angka setelah titik dua adalah port koneksi.


<a id="connection-check"></a>

## Memastikan koneksi berhasil

1. Buka “Terminal”, lalu ketuk kartu terminal dengan nama perangkat ini di “Daftar perangkat”. Jika terminalnya sudah terbuka, pindah ke tab tersebut. Masukkan `pwd` dan kirim. Munculnya jalur folder, termasuk `/` saja, berarti terminal perangkat merespons.
2. Jika perintah tidak menghasilkan apa pun, ikuti [langkah pemeriksaan saat terhubung tetapi tidak dapat menjalankan perintah](FAQ.md#faq-command-not-working).

### Jika koneksi gagal

#### Jika halaman perangkat menampilkan “Mode pemasangan”

1. Biarkan Wi-Fi dan Debug nirkabel tetap aktif, lalu catat alamat IP serta port koneksi pada halaman utama Debug nirkabel ponsel.
2. Di adb toolbox, pilih “Tambahkan perangkat baru → Koneksi lokal → Metode universal → Lanjutkan”.
3. Biarkan “Kode pemasangan” aktif dan matikan “Aktifkan TCP/IP 5555 (direkomendasikan)”. Otorisasi pemasangan yang ada tetap digunakan; Anda tidak perlu memasukkan kode lagi.
4. Isi alamat IP dan port koneksi yang dicatat, lalu ketuk “Hubungkan”. Tidak perlu mengetuk “Pasangkan” lagi.
5. Jika belum diotorisasi, lihat [penanganan ADB belum diotorisasi](FAQ.md#faq-unauthorized-device), lalu [masukkan kode pemasangan](#section-2) lagi.

#### Jika halaman perangkat menampilkan “Mode nirkabel TCP/IP” dengan port 5555

1. Pada halaman “Perangkat” adb toolbox, ketuk “Tambahkan perangkat baru”, lalu pilih “Koneksi lokal → Metode universal → Lanjutkan”.
2. Matikan “Kode pemasangan”.
3. Isi alamat IP dengan `127.0.0.1` dan port koneksi dengan `5555`.
4. Ketuk “Hubungkan”.

#### Gagal beralih ke TCP/IP 5555

1. Kembali ke panduan Shizuku dan matikan “Aktifkan TCP/IP 5555 (direkomendasikan)”.
2. Biarkan Wi-Fi dan Debug nirkabel tetap aktif, lalu hubungkan ulang mengikuti [Memasukkan kode pemasangan](#section-2).

#### Koneksi ulang otomatis gagal setelah menetapkan port tetap pada perangkat yang sudah terhubung

1. Ketuk “Tambahkan perangkat baru”. Pilih “Koneksi lokal” untuk ponsel sendiri atau “Koneksi jarak jauh” untuk perangkat lain.
2. Pilih “Metode universal”, ketuk “Lanjutkan”, lalu matikan “Kode pemasangan”.
3. Untuk ponsel sendiri, isi alamat IP dengan `127.0.0.1`. Untuk perangkat lain, gunakan alamat IP yang ditampilkan di pengaturan Wi-Fi perangkat tersebut.
4. Isi port koneksi dengan `5555`, lalu ketuk “Hubungkan”.
