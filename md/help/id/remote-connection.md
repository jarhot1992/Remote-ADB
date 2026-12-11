<a id="tutorial-remote-connection"></a>

# Menghubungkan ponsel atau tablet lain

Hubungkan ponsel atau tablet Android lain melalui Wi-Fi dengan adb toolbox. Saat pertama kali menghubungkan, lihat kode pemasangan dan port di perangkat tujuan. Jika pemasangan sebelumnya masih berlaku, Anda dapat langsung menghubungkan kembali.

[README](../../../README.md) · [Pusat bantuan](README.md) · [Pertanyaan umum](FAQ.md) · [Tutorial](tutorials.md) · [Languages](../README.md)

## Daftar bab

- [Sebelum memulai](#preparation-title)
- [Android 11 atau lebih baru: mengaktifkan Debug nirkabel](#section-1)
- [Mengisi informasi pemasangan dan menghubungkan](#section-2)
  - [Sudah dipasangkan, hanya perlu menghubungkan kembali](#already-paired)
- [Mengaktifkan debug nirkabel melalui komputer (Android 5.0 atau lebih baru)](#section-3)
- [Memastikan koneksi berhasil](#connection-check)

Aktifkan debug di ponsel atau tablet Android tujuan terlebih dahulu, lalu hubungkan melalui Wi-Fi menggunakan adb toolbox di ponsel Anda. Setelah perangkat lain berstatus “Terhubung”, ketuk roda gigi di sampingnya, lalu “Pilih perangkat ini”.

Jika perangkat lain menyediakan “Debug nirkabel”, gunakan [koneksi dengan kode pemasangan](#section-1). Jika tidak ditemukan atau Anda ingin memakai komputer, lihat [Mengaktifkan debug nirkabel melalui komputer](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Sebelum memulai

- Hubungkan kedua perangkat ke Wi-Fi yang sama. Wi-Fi tamu dapat memblokir komunikasi antarperangkat.
- Buka “Pengaturan → Tentang ponsel/Tentang tablet” di perangkat tujuan untuk memeriksa versi sistem dan ketersediaan “Debug nirkabel”.

Tampilan pengaturan dapat berbeda menurut versi sistem. Gunakan alamat IP, port, dan kode pemasangan yang ditampilkan pada perangkat tujuan.

<a id="section-1"></a>

## Android 11 atau lebih baru: mengaktifkan Debug nirkabel

1. Buka Pengaturan di ponsel atau tablet tujuan, lalu “Tentang ponsel” atau “Tentang tablet”.

   ![Buka “Tentang ponsel” pada ponsel tujuan.](../assets/tutorials/t1.webp)

   Buka “Tentang ponsel” pada ponsel tujuan.

2. Ketuk “Nomor build” atau nomor versi internal berulang kali hingga Opsi pengembang aktif.

   ![Ketuk Nomor build berulang kali.](../assets/tutorials/t2.webp)

   Ketuk Nomor build berulang kali.

3. Kembali ke Pengaturan dan buka “Opsi pengembang”. Jika tidak ditemukan, cari nama tersebut di Pengaturan.

   ![Buka Developer options (Opsi pengembang).](../assets/tutorials/t3.webp)

   Buka Developer options (Opsi pengembang).

4. Buka “Debug nirkabel”. Jika ponsel meminta Debug USB juga diaktifkan, aktifkan sakelar Debug USB.

   ![Debug USB dan Debug nirkabel ada di Opsi pengembang.](../assets/tutorials/t4.webp)

   Debug USB dan Debug nirkabel ada di Opsi pengembang.

5. Aktifkan Debug nirkabel, lalu catat alamat IP dan port koneksi di halaman utama.

   ![IP address & Port menampilkan alamat IP dan port koneksi. Gunakan keduanya untuk mengisi informasi koneksi.](../assets/tutorials/t5.webp)

   IP address & Port menampilkan alamat IP dan port koneksi. Gunakan keduanya untuk mengisi informasi koneksi.


<a id="section-2"></a>

## Mengisi informasi pemasangan dan menghubungkan


### Pemasangan pertama atau pemasangan sebelumnya sudah tidak berlaku

1. Pada ponsel atau tablet tujuan, ketuk “Pasangkan perangkat dengan kode pemasangan”. Catat port dan kode pemasangan, lalu biarkan jendela terbuka.

2. Buka adb toolbox di ponsel Anda, buka halaman “Perangkat”, lalu ketuk “Tambahkan perangkat baru”.

3. Pilih “Koneksi jarak jauh” dan “Metode universal”, lalu ketuk “Lanjutkan”.

4. Aktifkan “Kode pemasangan” dan matikan “Aktifkan TCP/IP 5555 (direkomendasikan)”. Gunakan port koneksi yang baru dicatat.

5. Di ponsel Anda, isi alamat IP, port koneksi, port pemasangan, dan kode enam digit. Dua kolom pertama berasal dari halaman utama “Debug nirkabel” perangkat tujuan; dua kolom terakhir dari jendela pemasangan. Biarkan jendela tersebut terbuka hingga selesai mengisi.

   ![Port koneksi berasal dari halaman utama Debug nirkabel, sedangkan port pemasangan berasal dari jendela kode pemasangan.](../assets/tutorials/t9.webp)

   Port koneksi berasal dari halaman utama Debug nirkabel, sedangkan port pemasangan berasal dari jendela kode pemasangan.

6. Di ponsel Anda, ketuk “Pasangkan”. Setelah muncul “Perangkat telah dipasangkan. Anda sekarang dapat terhubung.”, ketuk “Hubungkan” pada halaman yang sama.

   Jika pemasangan gagal, [buka kembali jendela pemasangan untuk mendapatkan kode baru](device-debugging-restrictions.md#pairing-code-fails).

7. Kembali ke halaman “Perangkat” dan pastikan perangkat lain berstatus “Terhubung”. Jika hanya dipasangkan, lihat [langkah pemeriksaan saat sudah dipasangkan tetapi tidak dapat terhubung](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### Sudah dipasangkan, hanya perlu menghubungkan kembali

1. Periksa alamat IP dan port koneksi saat ini di halaman utama “Debug nirkabel” ponsel atau tablet tujuan.

2. Di adb toolbox, pilih “Tambahkan perangkat baru → Koneksi jarak jauh → Metode universal → Lanjutkan”.

3. Biarkan “Kode pemasangan” aktif dan matikan “Aktifkan TCP/IP 5555 (direkomendasikan)”. Isi alamat IP dan port koneksi tanpa memasukkan kode pemasangan lagi.

4. Ketuk “Hubungkan”. Jika belum diotorisasi, lihat [penanganan ADB belum diotorisasi](FAQ.md#faq-unauthorized-device), lalu pasangkan ulang.


- Setelah berganti Wi-Fi atau perangkat tujuan dimulai ulang, hubungkan kembali memakai [alamat dan port yang sekarang ditampilkan](device-debugging-restrictions.md#adb-reconnect-after-network).
- Jika belum diotorisasi, ikuti [penanganan perangkat belum diotorisasi](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Mengaktifkan debug nirkabel melalui komputer (Android 5.0 atau lebih baru)

1. Metode komputer juga berlaku untuk ponsel Android 11 atau lebih baru yang mendukung ADB. Siapkan kabel USB, lalu ikuti [Mengaktifkan debug nirkabel](open-wireless-debugging.md) untuk mengunduh aplikasi komputer, memberikan otorisasi, dan mengaktifkan debug. Kembali ke adb toolbox untuk menghubungkan. Tidak perlu memasang ADB terpisah atau mengetik perintah.


[Tutorial](open-wireless-debugging.md)


<a id="connection-check"></a>

## Memastikan koneksi berhasil

1. Temukan ponsel atau tablet yang baru dihubungkan pada halaman “Perangkat” adb toolbox.
2. Ketuk roda gigi di sebelah kanan nama perangkat, lalu “Pilih perangkat ini”. Tunggu “Perangkat dipilih” sebelum membuka alat.
3. Buka “Terminal”, lalu ketuk kartu terminal dengan nama perangkat ini di “Daftar perangkat”. Jika terminalnya sudah terbuka, pindah ke tab tersebut. Masukkan `pwd` dan kirim. Munculnya jalur folder, termasuk `/` saja, berarti terminal perangkat merespons.
4. Jika perintah tidak menghasilkan apa pun, ikuti [langkah pemeriksaan saat terhubung tetapi tidak dapat menjalankan perintah](FAQ.md#faq-command-not-working).
5. Untuk video di perangkat lain, [temukan video di File perangkat dan putar langsung melalui browser](FAQ.md#faq-photos-and-videos) tanpa mengunduhnya terlebih dahulu.

### Jika koneksi gagal

#### Tidak dapat terhubung setelah Debug nirkabel diaktifkan ulang

1. Periksa kembali port koneksi di halaman utama Debug nirkabel karena port mungkin berubah.
2. Isi port koneksi saat ini di adb toolbox, lalu ketuk “Hubungkan”. Jika otorisasi pemasangan masih berlaku, tidak perlu memasangkan ulang.

#### Koneksi nirkabel yang diaktifkan melalui komputer berhenti berfungsi setelah ponsel dimulai ulang

1. Hubungkan kembali ponsel ke komputer dengan kabel USB.
2. Buka kembali [Open Wireless Debugging](open-wireless-debugging.md#run-tool) di komputer. Izinkan debug di ponsel, pilih ponsel tersebut di komputer, lalu klik “Enable wireless debugging”.
