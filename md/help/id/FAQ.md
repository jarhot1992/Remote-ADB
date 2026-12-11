<a id="faq"></a>

# Pertanyaan umum

[README](../../../README.md) · [Pusat bantuan](README.md) · [Tutorial](tutorials.md) · [Languages](../README.md)

## Kategori pertanyaan umum

- [Koneksi dan pemasangan](#faq-group-connection-and-pairing)
- [Masalah koneksi](#faq-group-connection-troubleshooting)
- [Masalah aplikasi dan alat](#faq-group-app-and-tool-troubleshooting)
- [Masalah perintah dan izin](#faq-group-commands-and-permissions)
- [Pemulihan data](#faq-group-data-recovery)
- [Penggunaan fitur dan pembelajaran](#faq-group-features-and-learning)
- [Privasi dan keamanan](#faq-group-privacy-and-security)

[Batasan debug menurut perangkat](device-debugging-restrictions.md)

Cari langkah pemecahan masalah debug berdasarkan model perangkat Android atau pesan yang muncul, termasuk Debug USB atau Debug nirkabel yang tidak ditemukan, gagal terhubung setelah pemasangan, koneksi terputus, dan izin yang tidak memadai.

<a id="faq-group-connection-and-pairing"></a>

## Koneksi dan pemasangan

<a id="faq-connection-methods"></a>

### Perangkat mana yang ingin Anda hubungkan?

Di adb toolbox, buka “Perangkat → Tambahkan perangkat baru”. Pilih “Koneksi lokal” untuk menghubungkan ponsel yang menjalankan adb toolbox, atau “Koneksi jarak jauh” untuk perangkat lain. Jika mengaktifkan debug nirkabel melalui komputer, siapkan komputer dan kabel USB yang dapat mentransfer file.

#### Menghubungkan ponsel sendiri · Koneksi lokal

Buka adb toolbox, lalu pilih “Koneksi lokal” di “Tambahkan perangkat baru”.

[Menghubungkan ponsel sendiri](local-connection.md#section-1)

##### Shizuku · Disarankan

Untuk ponsel Android 11 atau lebih baru yang mendukung Debug nirkabel. Buka jendela kode pemasangan, tarik panel notifikasi ke bawah, lalu masukkan kodenya. Tidak memerlukan komputer.

[Tonton video pemasangan nirkabel di ponsel ini](https://youtube.com/shorts/5k7PbHxuu_8)

##### Metode universal

Masukkan alamat dan port ponsel ini. Untuk pemasangan manual, gunakan layar terbagi agar jendela kode pemasangan tetap terbuka.

[Tonton video koneksi lokal dengan metode universal](https://youtube.com/shorts/ePioznkFEVg)

##### Metode terminal

Jalankan perintah ADB di terminal adb toolbox untuk menghubungkan ponsel ini.

[Tonton video koneksi lokal melalui terminal](https://youtube.com/shorts/PPmwlESYqkw)

#### Menghubungkan perangkat lain · Koneksi jarak jauh

Untuk menghubungkan ponsel lain, tablet, atau Android TV, hubungkan kedua perangkat ke Wi-Fi yang sama terlebih dahulu. Untuk unit mobil yang mendukung debug melalui jaringan, ikuti tutorial mobil untuk menghubungkannya ke hotspot ponsel.

[Menghubungkan ponsel atau tablet lain](remote-connection.md#section-1)

[Menghubungkan Android TV atau TV box](android-tv.md#section-1)

[Menghubungkan unit Android di mobil](automotive.md#section-1)

##### Metode universal · Disarankan

Masukkan alamat dan port koneksi perangkat tujuan terlebih dahulu. Jika perlu memasangkan perangkat, masukkan juga port dan kode pemasangannya.

[Tonton video koneksi jarak jauh dengan metode universal](https://youtube.com/shorts/zF-EuqXL35c)

##### Metode terminal

Jalankan perintah ADB di terminal adb toolbox untuk menghubungkan perangkat lain.

[Tonton video koneksi jarak jauh melalui terminal](https://youtube.com/shorts/07cEMJ6YHII)

#### Mengaktifkan debug nirkabel melalui komputer

Jika ponsel mendukung ADB dan Debug USB dapat diaktifkan, Anda bisa memakai komputer untuk mengaktifkan debug nirkabel pada Android 5.0 atau lebih baru, termasuk Android 11 dan versi setelahnya. Aktifkan “Debug USB”, lalu hubungkan ponsel ke komputer dengan kabel USB yang dapat mentransfer file. Ketuk “Izinkan” saat permintaan otorisasi muncul. Setelah komputer menampilkan pesan berhasil, cabut kabel dan hubungkan melalui “Metode universal” di adb toolbox. Jika ponsel tujuan menggunakan Android 5 atau 6, jalankan adb toolbox di ponsel lain dengan Android 7.0 atau lebih baru.

[Lihat cara mengaktifkan debug nirkabel melalui komputer](open-wireless-debugging.md#download)

**Port pemasangan dan port koneksi:** Port dan kode pemasangan ada di jendela “Pasangkan perangkat dengan kode pemasangan”. Saat menggunakan Debug nirkabel bawaan sistem, alamat IP dan port koneksi ada di halaman utama “Debug nirkabel”. Isi informasi pemasangan dan koneksi di kolom masing-masing. Jangan masukkan port pemasangan ke kolom port koneksi.

**Debug nirkabel tidak ditemukan:** Cari sakelarnya di “Opsi pengembang”. Jika ponsel tidak memilikinya, Anda dapat mengaktifkannya melalui komputer. Untuk TV, periksa dukungan debug melalui jaringan dalam tutorial Android TV.

**Pemasangan berhasil tetapi tidak dapat terhubung:** Jika menggunakan Debug nirkabel bawaan sistem, pastikan fiturnya masih aktif dan periksa kembali port koneksi di halaman utama. Untuk perangkat lain, hubungkan keduanya ke Wi-Fi yang sama. Jika jaringan tamu memblokir komunikasi antarperangkat, coba Wi-Fi biasa.

<a id="faq-connection-setup"></a>

### Apa yang perlu disiapkan sebelum menghubungkan perangkat?

Cari sakelar “Debug nirkabel” di perangkat tujuan. Untuk ponsel lain, tablet, atau TV, hubungkan kedua perangkat ke Wi-Fi yang sama. Jika menghubungkan unit mobil melalui hotspot ponsel, ikuti tutorial mobil.

**Pemasangan tanpa komputer:** Ponsel harus menggunakan Android 11 atau lebih baru dan menyediakan “Debug nirkabel”. Hubungkan ke Wi-Fi, lalu aktifkan Debug nirkabel.

Untuk ponsel sendiri, lihat [cara mengaktifkan Debug nirkabel](local-connection.md#section-1).

Untuk ponsel atau tablet lain, lihat [pengaturan debug di perangkat tujuan](remote-connection.md#section-1).

**Mengaktifkan melalui komputer:** Siapkan komputer dan kabel USB yang mendukung transfer file. Cara ini dapat dicoba pada ponsel Android 5.0 atau lebih baru yang mendukung ADB.

Ikuti [langkah mengaktifkan Debug USB di ponsel](open-wireless-debugging.md#prepare-phone) untuk menghubungkan dan memberikan otorisasi, lalu aktifkan melalui aplikasi komputer. Setelah berhasil, ikuti [langkah koneksi di adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox) untuk mengisi alamat dan port.

**TV atau unit mobil:** Pastikan perangkat menyediakan debug ADB, lalu ikuti tutorial sesuai jenis perangkat. Adanya sakelar Debug USB saja tidak berarti perangkat sudah dapat dihubungkan secara nirkabel.

[Menghubungkan Android TV](android-tv.md#section-1)

[Menghubungkan perangkat Android di mobil](automotive.md)

<a id="faq-local-connection"></a>

### Bagaimana cara menghubungkan ponsel sendiri?

Pada ponsel Android 5.0 atau lebih baru yang mendukung ADB, komputer dapat mengaktifkan port tetap 5555 sehingga kode pemasangan tidak diperlukan saat menghubungkan. Cara ini juga berlaku pada Android 11 atau lebih baru. Jika pengaturan ponsel menyediakan “Debug nirkabel”, Anda juga dapat memasangkan langsung di ponsel.

#### Tanpa komputer: jika ponsel mendukung Debug nirkabel

1. Buka halaman “Perangkat” di adb toolbox, lalu ketuk “Tambahkan perangkat baru”.
2. Pilih “Koneksi lokal → Shizuku”, lalu ketuk “Lanjutkan”.

Langkah lengkap untuk mengaktifkan debug, memberikan izin, dan memasukkan kode pemasangan ada di [Menghubungkan ponsel sendiri](local-connection.md).

**Mengaktifkan melalui komputer:** Ikuti [langkah di komputer](open-wireless-debugging.md#download). Setelah berhasil, ponsel Android 7.0 atau lebih baru dapat mengikuti [langkah koneksi lokal](open-wireless-debugging.md#connect-own-phone). Ponsel Android 5 atau 6 perlu [dihubungkan dari ponsel lain](open-wireless-debugging.md#connect-another-phone).

Jika sudah dipasangkan tetapi tidak dapat terhubung, lihat “Mode pemasangan” atau “Mode nirkabel TCP/IP” di bawah nama ponsel pada halaman “Perangkat”, lalu ikuti [cara menghubungkan kembali ponsel ini](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Bagaimana cara menghubungkan ponsel sendiri tanpa komputer?

Ponsel Android 11 atau lebih baru yang mendukung “Debug nirkabel” dapat dihubungkan tanpa komputer.

1. Hubungkan ponsel ke Wi-Fi terlebih dahulu.
2. Ikuti [Menghubungkan ponsel sendiri](local-connection.md) untuk menyelesaikan pemasangan.

Jika menggunakan Android 10 atau lebih lama, atau tidak ada sakelar “Debug nirkabel”, pengaktifan pertama biasanya memerlukan komputer. Ikuti [cara mengaktifkan debug nirkabel melalui komputer](open-wireless-debugging.md#prepare-phone). Setelah muncul pesan berhasil, cabut kabel dan hubungkan melalui ponsel.

Jika port tetap 5555 masih aktif, Anda dapat langsung [menghubungkan perangkat melalui adb toolbox dengan mengisi alamat dan port](open-wireless-debugging.md#connect-own-phone). Setelah ponsel dimulai ulang, port tetap biasanya perlu diaktifkan kembali.

<a id="faq-wireless-pairing-code"></a>

### Di mana kode pemasangan nirkabel dan bagaimana cara memasukkannya?

Di perangkat tujuan, buka “Opsi pengembang → Debug nirkabel → Pasangkan perangkat dengan kode pemasangan” untuk melihat kode enam digit. Saat menggunakan “Shizuku” pada ponsel sendiri, tarik panel notifikasi ke bawah, luaskan notifikasi “Pemasangan nirkabel”, lalu ketuk “Masukkan kode pemasangan”. Untuk ponsel atau tablet lain, biarkan jendela pemasangan tetap terbuka dan isi informasinya di adb toolbox pada ponsel Anda.

Setelah komputer menampilkan pesan bahwa debug nirkabel sudah aktif, matikan “Kode pemasangan” di adb toolbox. Isi alamat dan port sesuai [langkah koneksi](open-wireless-debugging.md#connect-in-adb-toolbox).

[Memasukkan kode pemasangan melalui notifikasi](local-connection.md#section-2)

Untuk ponsel atau tablet lain: [isi informasi pemasangan secara manual](remote-connection.md#section-2).

Untuk menghubungkan ponsel sendiri secara manual, tampilkan Pengaturan dan adb toolbox dalam layar terbagi. Jika layar terbagi tidak didukung, gunakan pemasangan melalui notifikasi.

Untuk ponsel lain, biarkan ponsel tujuan terus menampilkan kode pemasangan. Isi informasinya di ponsel Anda; layar terbagi tidak diperlukan.

#### Menghubungkan ponsel sendiri dengan layar terbagi

1. Di adb toolbox, pilih “Koneksi lokal → Metode universal”, lalu ketuk “Lanjutkan”.
2. Aktifkan “Kode pemasangan” dan matikan “Aktifkan TCP/IP 5555 (direkomendasikan)”. Kali ini gunakan port koneksi yang ditampilkan pada halaman Debug nirkabel.
3. Tampilkan Pengaturan ponsel dan adb toolbox dalam layar terbagi agar kedua aplikasi tetap terlihat.
4. Catat alamat IP dan port koneksi dari halaman utama Debug nirkabel di ponsel.
5. Buka jendela kode pemasangan, catat port dan kode pemasangannya, lalu biarkan jendelanya tetap terbuka.
6. Di adb toolbox pada layar terbagi, isi alamat IP, port koneksi, port pemasangan, dan kode pemasangan. Biarkan jendela kode pemasangan di Pengaturan tetap terbuka.
7. Ketuk “Pasangkan”. Setelah muncul “Perangkat telah dipasangkan. Anda sekarang dapat terhubung.”, ketuk “Hubungkan”.

Kode dan port pemasangan dapat berubah saat jendelanya dibuka kembali. Gunakan nilai yang sedang ditampilkan di ponsel.

<a id="faq-wireless-pairing-port"></a>

### Port mana yang harus diisi saat pemasangan nirkabel?

Lihat port koneksi di halaman utama “Debug nirkabel” dan port pemasangan di jendela “Pasangkan perangkat dengan kode pemasangan”. Port adalah angka setelah tanda titik dua pada masing-masing alamat.

Port koneksi dapat berubah setelah “Debug nirkabel” dimatikan dan diaktifkan kembali. Saat menghubungkan kembali, isi port yang sekarang ditampilkan di halaman utama.

**Jika port tetap 5555 sudah berhasil diaktifkan:** Isi port koneksi dengan `5555`, matikan “Kode pemasangan”; port dan kode pemasangan tidak perlu diisi. Lihat [contoh pengisian alamat](open-wireless-debugging.md#connect-in-adb-toolbox).

Untuk ponsel atau tablet lain, lihat [contoh pengisian informasi pemasangan](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Masalah koneksi

<a id="faq-connection-troubleshooting"></a>

### Apa yang harus dilakukan jika pemasangan melalui Debug nirkabel berhasil tetapi tidak dapat terhubung, atau komputer tidak mendeteksi ponsel?

Jika pemasangan berhasil tetapi tidak dapat terhubung, buka halaman utama “Debug nirkabel” di perangkat tujuan dan periksa alamat IP serta port koneksi saat ini. Isi keduanya di adb toolbox, lalu ketuk “Hubungkan”. Jika pemasangan sebelumnya masih berlaku, tidak perlu memasangkan ulang.

**Jika komputer tidak mendeteksi ponsel:** Buka kunci ponsel, aktifkan “Debug USB”, dan ketuk “Izinkan” saat permintaan otorisasi muncul. Hubungkan kembali dengan kabel USB yang dapat mentransfer file. Jika ponsel masih tidak ada dalam daftar, ikuti [pemeriksaan kabel, driver, dan izin](open-wireless-debugging.md#computer-usb-problems).

#### Tetap tidak dapat terhubung

1. Saat menggunakan Debug nirkabel bawaan sistem, periksa apakah sakelarnya masih aktif. Jika sebelumnya menggunakan port tetap 5555, port tersebut biasanya perlu diaktifkan kembali setelah ponsel dimulai ulang.
2. Untuk ponsel lain, tablet, atau TV, hubungkan kedua perangkat ke Wi-Fi yang sama. Jika Wi-Fi tamu memblokir komunikasi antarperangkat, gunakan jaringan lain.
3. Jika menggunakan Debug nirkabel bawaan sistem, periksa alamat IP dan port koneksi di halaman utama “Debug nirkabel” perangkat tujuan. Jika menggunakan port tetap 5555, periksa alamat dan port sesuai [langkah koneksi port tetap](open-wireless-debugging.md#connect-in-adb-toolbox).

**Jika beralih ke komputer:** Ponsel Android 5.0 atau lebih baru yang mendukung ADB, termasuk Android 11 atau lebih baru, dapat mengikuti [Mengaktifkan debug nirkabel melalui komputer](open-wireless-debugging.md#prepare-phone).

**Jika komputer sudah menampilkan pesan berhasil:** Tidak perlu memasangkan lagi. Periksa jenis koneksi, alamat IP, dan port sesuai [langkah koneksi di adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Sakelar debug mati sendiri atau Debug USB terputus dalam mode hanya mengisi daya:** Periksa [pengaturan perangkat saat Debug USB terputus](device-debugging-restrictions.md#usb-debugging) sesuai model.

Jika perlu memasangkan ulang, pilih langkah berikut sesuai perangkat tujuan.

Ponsel sendiri: [langkah pemasangan melalui notifikasi](local-connection.md#section-2).

Ponsel atau tablet lain: [langkah pemasangan manual](remote-connection.md#section-2).

Ponsel ini sudah dipasangkan tetapi tetap tidak terhubung: [cara menghubungkan kembali](local-connection.md#connection-check).

#### Sudah terhubung, tetapi alat menampilkan kesalahan

1. Pada halaman “Perangkat” di adb toolbox, ketuk ikon roda gigi di sebelah kanan perangkat, lalu pilih “Putuskan sambungan”.
2. Hubungkan kembali perangkat, lalu pilih “Pilih perangkat ini” dari menu roda gigi di sebelah kanan.
3. Buka kembali alat yang tadi menampilkan kesalahan.

Jika kesalahan tetap muncul, periksa pembaruan di tempat Anda mengunduh aplikasi, lalu buka kembali aplikasi. Jika dipasang dari Google Play, periksa pembaruan di [halaman adb toolbox di Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

Menghapus aplikasi dapat menghapus data di dalamnya. Sebelum memasang ulang, simpan file dan konfigurasi, lalu pastikan aplikasi masih bisa diunduh dari tempat yang sama.

<a id="faq-unauthorized-device"></a>

### Apa yang harus dilakukan jika ADB menampilkan status belum diotorisasi (`unauthorized`)?

`unauthorized` atau `$ADB_VENDOR_KEYS` biasanya berarti ponsel tujuan belum mengizinkan debug. Untuk USB atau port tetap, buka kunci ponsel dan berikan otorisasi. Untuk koneksi dengan kode pemasangan, hapus pemasangan lama di ponsel tujuan, lalu pasangkan ulang.

1. Buka kunci ponsel tujuan. Untuk USB, buka Open Wireless Debugging di komputer. Untuk port tetap, ketuk “Hubungkan” di adb toolbox.
2. Ketuk “Izinkan” saat permintaan otorisasi debug muncul di ponsel. Setelah perangkat dengan port tetap diotorisasi, periksa apakah statusnya “Terhubung” di halaman “Perangkat” adb toolbox.

Jika tetap belum diotorisasi setelah pemasangan nirkabel, buka “Debug nirkabel” di ponsel tujuan, hapus catatan pemasangan adb toolbox, lalu pasangkan ulang.

Ponsel sendiri: [langkah pemasangan melalui notifikasi](local-connection.md#section-2).

Ponsel atau tablet lain: [langkah pemasangan manual](remote-connection.md#section-2).

Jika tetap belum diotorisasi, Anda dapat mereset kunci ADB di adb toolbox. Perangkat lain yang sebelumnya mengizinkan aplikasi ini mungkin perlu dipasangkan ulang atau memberikan izin kembali.

#### Mereset kunci

1. Ketuk “Setel ulang kunci ADB” di pengaturan adb toolbox.
2. Pasangkan ulang atau izinkan koneksi di ponsel.

<a id="faq-pairing-client-error"></a>

### Apa yang harus dilakukan jika klien pemasangan tidak dapat dimulai?

Buka “Debug nirkabel” di ponsel tujuan, tampilkan kode pemasangan, lalu biarkan jendela kode tersebut tetap terbuka.

1. Untuk ponsel lain, hubungkan kedua ponsel ke Wi-Fi yang sama terlebih dahulu.
2. Matikan lalu aktifkan “Debug nirkabel” di ponsel tujuan, kemudian ketuk “Pasangkan perangkat dengan kode pemasangan”.
3. Biarkan jendela tetap terbuka dan coba lagi dengan port serta kode pemasangan yang sedang ditampilkan.

#### Tidak ada notifikasi pemasangan saat menghubungkan ponsel sendiri

1. Izinkan adb toolbox mengirim notifikasi melalui pengaturan sistem.
2. Kembali ke halaman panduan, lalu ketuk “Hubungkan”.

Anda juga dapat memilih “Metode universal” dan [mengisi informasi pemasangan sendiri](#faq-wireless-pairing-code).

Jika pemasangan tetap gagal, periksa pembaruan di tempat Anda mengunduh aplikasi, lalu buka kembali aplikasi dan coba lagi. Jika dipasang dari Google Play, periksa [halaman adb toolbox di Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). [Panduan pemasangan nirkabel Android](https://developer.android.com/tools/adb#wireless)

Ponsel sendiri: [pemasangan lokal melalui notifikasi](local-connection.md#section-2).

Ponsel atau tablet lain: [pemasangan manual perangkat lain](remote-connection.md#section-2).

Jika pemasangan langsung gagal setelah kode dimasukkan atau terus mencari layanan pemasangan, lihat [pemeriksaan saat pemasangan nirkabel gagal](device-debugging-restrictions.md#wireless-pairing).

Jika tersedia komputer, Anda juga dapat [mengaktifkan debug nirkabel melalui komputer](open-wireless-debugging.md#prepare-phone) pada ponsel Android 5.0 atau lebih baru. Proses ini memakai USB. Setelah berhasil, kembali ke adb toolbox untuk menghubungkan tanpa berulang kali mencoba pemasangan nirkabel.

<a id="faq-adb-server"></a>

### Apa yang harus dilakukan jika layanan ADB tidak dapat dimulai atau tidak merespons?

1. Buka halaman “Perangkat” di adb toolbox, lalu ketuk “Mulai ulang” pada kartu “Layanan ADB”.
2. Tunggu hingga status layanan menjadi “Berjalan”, lalu hubungkan perangkat.
3. Ketuk ikon roda gigi di sebelah kanan perangkat, lalu pilih “Pilih perangkat ini”.
4. Ubah “Port layanan ADB” di pengaturan hanya jika pesan kesalahan secara jelas menyatakan port sedang digunakan.

“Port layanan ADB” digunakan oleh adb toolbox sendiri.

Saat menghubungkan ponsel atau TV, isi port koneksi yang ditampilkan oleh perangkat tersebut.

<a id="faq-unstable-connection"></a>

### Apa yang harus dilakukan jika koneksi ADB tidak stabil?

#### Saat menggunakan Debug nirkabel biasa

1. Periksa apakah ponsel terputus dari Wi-Fi dan apakah “Debug nirkabel” masih aktif.
2. Setelah berganti Wi-Fi atau mengaktifkan ulang Debug nirkabel, periksa kembali alamat IP dan port koneksi di halaman utama, lalu isi di adb toolbox.

**Jika port tetap 5555 sudah aktif:** Untuk ponsel sendiri, tetap gunakan `127.0.0.1:5555`. Untuk ponsel lain, periksa kembali alamat IP perangkat tujuan setelah berganti jaringan; port tetap `5555`.

#### Koneksi hanya terputus saat layar terkunci atau aplikasi berada di latar belakang

1. Ketuk “Abaikan pengoptimalan baterai” di pengaturan adb toolbox, lalu izinkan aplikasi berjalan di latar belakang.
2. Jika sistem memiliki pengaturan latar belakang tersendiri, izinkan adb toolbox berjalan di latar belakang, lalu hubungkan kembali.

Saat menghubungkan ponsel sendiri, Wi-Fi boleh dimatikan setelah TCP/IP 5555 berhasil diaktifkan. [Mengaktifkan port tetap pada koneksi lokal](local-connection.md#tcpip-on-pairing).

Port tetap biasanya perlu diaktifkan kembali setelah ponsel dimulai ulang. Jika diaktifkan melalui komputer, ikuti [cara mengaktifkan kembali setelah mulai ulang](open-wireless-debugging.md#after-restart). Jika melalui notifikasi pemasangan, ikuti [cara memulihkan koneksi setelah mulai ulang](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### Apa yang harus dilakukan jika perangkat tetap tidak terhubung atau perintah tak kunjung menampilkan hasil?

#### Terus menampilkan “Menghubungkan”

1. Untuk perangkat yang pernah dihubungkan dengan kode pemasangan, pastikan “Debug nirkabel” aktif dan periksa alamat IP serta port koneksi di halaman utamanya. Jika menggunakan port tetap, pastikan port masih aktif. Port tetap biasanya perlu diaktifkan kembali setelah ponsel dimulai ulang.
2. Untuk ponsel lain, pastikan kedua ponsel terhubung ke Wi-Fi yang sama, lalu hubungkan kembali.

#### Sudah terhubung, tetapi perintah tidak menghasilkan apa pun

1. Buka “Terminal” dan pilih jendela yang tidak sedang menjalankan perintah lain.
2. Masukkan `pwd` untuk melihat lokasi folder saat ini.

**Lokasi folder ditampilkan:** Koneksi berfungsi. Perintah sebelumnya mungkin masih memproses file atau data.

**Tidak ada hasil:** Hubungkan kembali sesuai [langkah saat terhubung tetapi tidak dapat menjalankan perintah](#faq-command-not-working), lalu coba lagi.

Perintah yang memindai banyak file atau menampilkan banyak output mungkin membutuhkan waktu. Perintah seperti log waktu nyata terus berjalan dan perlu dihentikan secara manual.

<a id="faq-multiple-devices"></a>

### Bagaimana memilih perangkat jika terdeteksi beberapa perangkat atau emulator?

Buka halaman “Perangkat”, lalu pilih “Pilih perangkat ini” di samping ponsel, TV, atau emulator tujuan. Setelah muncul “Perangkat dipilih”, kembali ke alat atau terminal untuk melanjutkan.

1. Buka halaman “Perangkat” di adb toolbox. Jika perangkat tujuan tidak ada, ketuk “Segarkan daftar perangkat”.
2. Temukan perangkat tujuan, ketuk ikon roda gigi di sebelah kanan, lalu pilih “Pilih perangkat ini”.
3. Setelah muncul “Perangkat dipilih”, kembali ke terminal dan masukkan perintah.

Jika memasukkan perintah ADB secara langsung, misalnya di terminal komputer, gunakan nomor seri untuk menentukan perangkat tujuan.

[Contoh perintah pemilihan perangkat](#r7-adb-设备选择命令) · [Dokumentasi Android ADB](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### Perintah pemilihan perangkat ADB

Jika hanya ingin mengaktifkan TCP/IP 5555, gunakan [Open Wireless Debugging](open-wireless-debugging.md). Buka aplikasi, pilih ponsel, lalu klik “Enable wireless debugging” tanpa perlu memasang ADB terpisah. Berikut contoh pemilihan perangkat secara manual.

Jalankan perintah berikut di komputer. Jika belum ada ADB, unduh paket sesuai sistem komputer dari [halaman resmi Platform-Tools](https://developer.android.com/tools/releases/platform-tools), lalu ekstrak.

Masuk ke folder `platform-tools` hasil ekstraksi dan buka terminal di folder tersebut.

Di Windows PowerShell, ganti `adb` di awal perintah dengan `.\adb`; di macOS/Linux, gunakan `./adb`. Biarkan parameter berikutnya tetap sama.

1. Masukkan perintah berikut untuk melihat daftar perangkat.

   ```sh
   adb devices
   ```

   Daftar berikut berisi satu ponsel, satu TV, dan satu emulator. Gunakan pengenal yang ditampilkan di komputer Anda sendiri.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Temukan perangkat tujuan dan salin pengenal di kolom pertama. `device` di kolom kedua berarti terhubung. Dalam contoh di atas:

   `R58N123ABCD`: Ponsel yang terhubung melalui kabel USB.

   `192.168.1.50:5555`: TV yang terhubung melalui Wi-Fi.

   `emulator-5554`: Emulator Android di komputer.

   Gunakan pengenal dan port yang ditampilkan dalam daftar perangkat Anda.

3. Berikut contoh untuk ponsel dan TV. Ganti pengenal contoh setelah `-s` dengan pengenal perangkat yang disalin, lalu jalankan perintah.

   Melihat versi Android ponsel

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Melihat versi Android TV

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Periksa nomor versi yang dihasilkan perintah.

   Contoh output (tidak perlu dimasukkan):

   ```text
   14
   ```

   Output `14` berarti perangkat yang dipilih menjalankan Android 14. Perangkat Anda mungkin menampilkan nomor versi lain.

`-s` hanya menentukan perangkat untuk satu perintah tersebut. Perintah selanjutnya tetap perlu menyertakan `-s DEVICE_ID`; ganti bagian pengenal dengan pengenal perangkat sebenarnya. Ganti DEVICE_ID dengan pengenal perangkat yang sebenarnya.

Jika daftar menampilkan `unauthorized`, perangkat belum diotorisasi. Lihat [penanganan perangkat belum diotorisasi](#faq-unauthorized-device).

Jika daftar menampilkan `offline`, koneksi bermasalah. Hubungkan kembali sesuai [pemeriksaan masalah koneksi](#faq-connection-troubleshooting).

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Masalah aplikasi dan alat

<a id="faq-app-not-working"></a>

### Apa yang harus dilakukan jika adb toolbox tidak dapat dibuka atau digunakan?

#### Aplikasi tidak dapat dibuka atau berhenti sendiri

1. Periksa pembaruan di tempat Anda mengunduh aplikasi. Jika dipasang dari Google Play, buka [halaman adb toolbox di Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Buka kembali aplikasi.

Jika tetap tidak dapat dibuka setelah diperbarui, coba pasang ulang. Menghapus aplikasi dapat menghapus datanya. Simpan file dan pengaturan yang diperlukan terlebih dahulu, dan pastikan aplikasi masih bisa diunduh dari sumber semula.

#### Aplikasi terbuka, tetapi alat tidak dapat digunakan

1. Buka halaman “Perangkat” dan pastikan perangkat tujuan berstatus “Terhubung”.
2. Jika belum terhubung, periksa pengaturan debug, alamat IP, dan port sesuai [persiapan koneksi](#faq-connection-setup).
3. Ketuk ikon roda gigi di sebelah kanan perangkat, lalu pilih “Pilih perangkat ini”.
4. Jika hanya satu alat yang mengalami kesalahan, ikuti [pemeriksaan kesalahan pada satu alat](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### Perangkat berstatus “Terhubung”, tetapi kotak alat tidak dapat dibuka. Apa yang harus dilakukan?

Pada halaman “Perangkat”, buka menu roda gigi di samping ponsel atau TV yang terhubung, lalu ketuk “Pilih perangkat ini”. Setelah muncul “Perangkat dipilih”, buka alat. Jika tetap gagal, hubungkan kembali dan coba lagi.

1. Pada halaman “Perangkat” di adb toolbox, ketuk ikon roda gigi di sebelah kanan perangkat, lalu pilih “Putuskan sambungan”.
2. Hubungkan kembali perangkat, lalu pilih “Pilih perangkat ini” dari menu roda gigi di sebelah kanan.
3. Buka kembali alat.

Jika terminal dapat menjalankan perintah dan hanya satu alat yang tidak terbuka, ikuti [cara menangani kesalahan pada satu alat](#faq-tool-errors).

Beberapa alat perlu membaca informasi perangkat atau mengakses fungsi sistem. Koneksi yang berhasil tidak berarti semua operasi telah diizinkan.

Jika muncul pembatasan izin ADB, lihat [penjelasan izin debug perangkat](device-debugging-restrictions.md#adb-permissions) dan temukan langkah yang sesuai dengan pesan kesalahan. Sistem tetap membatasi sebagian operasi.

<a id="faq-tool-errors"></a>

### Apa yang harus dilakukan jika alat menampilkan kesalahan?

1. Temukan perangkat tujuan pada halaman “Perangkat” di adb toolbox dan pastikan statusnya “Terhubung”.
2. Ketuk ikon roda gigi di sebelah kanan, lalu pilih “Pilih perangkat ini”.
3. Buka kembali alat yang bermasalah, ulangi operasinya, lalu catat atau ambil tangkapan layar pesan kesalahan lengkap.
4. Jika kesalahan tetap muncul, catat model ponsel, versi Android, versi aplikasi, dan tombol yang ditekan sebelum kesalahan. Sertakan pesan lengkap saat mengirim masukan.
5. Sebelum mengirim tangkapan layar, tutupi informasi pribadi seperti kode pemasangan.
6. Laporkan masalah melalui “Ide fitur · Umpan balik” di aplikasi atau email ke `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### Apa yang harus dilakukan jika aplikasi terus membuka halaman “Info aplikasi” Android?

Periksa pembaruan di tempat Anda mengunduh aplikasi, lalu buka kembali. Jika dipasang dari Google Play, periksa [halaman adb toolbox di Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### Dialihkan saat membuka file atau menyimpan tangkapan layar

1. Temukan adb toolbox di “Pengaturan → Aplikasi” ponsel, lalu periksa izin akses file.
2. Pada Android 11 atau lebih baru, cari “Akses semua file” di Pengaturan, temukan adb toolbox, lalu izinkan. Pada Android lama, izinkan akses penyimpanan.
3. Kembali ke adb toolbox, lalu buka file atau simpan tangkapan layar lagi.

Jika aplikasi selalu menampilkan “Info aplikasi” saat dibuka tanpa menjelaskan izin yang diperlukan, kirim masukan melalui aplikasi dan jelaskan tindakan sebelum masalah terjadi.

<a id="faq-libfs-error"></a>

### Apa yang harus dilakukan jika `lib/arm/libfs.so` tidak dapat diakses atau ditemukan?

Baca pesan lengkap setelah `lib/arm/libfs.so`. Kegagalan memuat komponen aplikasi berbeda penanganannya dengan file dalam perintah yang tidak ditemukan.

1. Periksa pembaruan di tempat Anda mengunduh aplikasi. Jika dipasang dari Google Play, buka [halaman adb toolbox di Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Setelah diperbarui, buka kembali aplikasi dan coba lagi.
2. Jika Anda memasukkan perintah sendiri, periksa apakah perintah memakai jalur file dari versi aplikasi lama dan apakah file masih ada di lokasi tersebut.
3. Jika kesalahan yang sama terus muncul, kirim pesan kesalahan lengkap, versi aplikasi, dan tindakan sebelumnya melalui fitur umpan balik di aplikasi.

<a id="faq-storage-permission"></a>

### Mengapa aplikasi membutuhkan akses file di ponsel?

adb toolbox memerlukan izin penyimpanan ponsel untuk melihat file, menyimpan file dari perangkat lain ke ponsel, atau menyimpan tangkapan layar.

Pada Android 11 atau lebih baru, sistem meminta “Akses semua file”. Android lama meminta izin penyimpanan.

Izin ini hanya berlaku untuk penyimpanan lokal. Saat menghubungkan ponsel lain, file yang dapat dibaca ditentukan oleh izin sistem ponsel tersebut. Folder pribadi aplikasi lain tetap dilindungi. [Izin penyimpanan bersama Android](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Mengapa aplikasi ini ada di ponsel saya?

1. Buka “Pengaturan → Aplikasi” ponsel, temukan adb toolbox, lalu buka “Info aplikasi”.
2. Periksa sumber pemasangan atau “Detail aplikasi”. Jika ada tautan toko, buka dan periksa nama aplikasi serta pengembangnya.

Aplikasi juga dapat terpasang melalui pemindahan data ponsel atau pemulihan cadangan. Nama aplikasi saja tidak dapat membuktikan siapa yang memasangnya. Jika tidak diperlukan, Anda dapat menghapusnya melalui pengaturan sistem.

<a id="faq-group-commands-and-permissions"></a>

## Masalah perintah dan izin

<a id="faq-command-not-working"></a>

### Apa yang harus dilakukan jika ADB terhubung tetapi tidak dapat menjalankan perintah?

#### Periksa koneksi terlebih dahulu

1. Buka halaman “Perangkat” di adb toolbox dan pastikan perangkat tujuan berstatus “Terhubung”.
2. Ketuk ikon roda gigi di sebelah kanan perangkat, lalu pilih “Pilih perangkat ini”.
3. Buka “Terminal”, lalu ketuk kartu terminal dengan nama perangkat di “Daftar perangkat”. Jika terminal perangkat sudah terbuka, gunakan tab tersebut. Jika daftar tidak terlihat, ketuk ikon rumah untuk kembali ke daftar. Masukkan `pwd` dan kirim.

**Lokasi folder ditampilkan:** Koneksi berfungsi. Periksa ejaan, jalur file, dan izin pada perintah semula.

#### Jika tidak ada hasil

1. Kembali ke halaman “Perangkat”, ketuk ikon roda gigi di sebelah kanan perangkat, lalu pilih “Putuskan sambungan”.
2. Buka menu roda gigi lagi, ketuk “Pilih perangkat ini”, dan tunggu pesan “Perangkat dipilih”.
3. Kembali ke terminal perangkat tersebut, lalu masukkan `pwd` lagi.

Jika perintah menyatakan izin ADB dibatasi, lihat [penjelasan izin debug perangkat](device-debugging-restrictions.md#adb-permissions). Jika file tidak ditemukan, pastikan file ada di perangkat yang sedang terhubung, lalu periksa jalurnya.

<a id="faq-command-errors"></a>

### Apa yang harus dilakukan jika perintah gagal atau hasilnya tidak sesuai?

1. Pastikan perangkat yang dipilih di halaman “Perangkat” sudah benar. Lokasi file, versi sistem, dan izin dapat berbeda antara ponsel sendiri dan perangkat lain.
2. Jika muncul “File tidak ditemukan”, pastikan file berada di perangkat yang sedang terhubung dan periksa nama serta jalur lengkapnya.
3. Jika izin ditolak, periksa apakah perintah mencoba membaca file pribadi aplikasi lain atau mengubah pengaturan sistem yang dilindungi.

Gunakan jalur lengkap file pada perangkat tersebut, misalnya `"/sdcard/Download/My File.txt"`. Ganti contoh dengan jalur sebenarnya. Jika nama file mengandung spasi, apit seluruh jalur dengan tanda kutip.

Beberapa perintah hanya berlaku untuk versi Android atau model tertentu. Pahami kegunaannya sebelum menjalankan perintah yang menghapus file atau mengubah pengaturan sistem.

<a id="faq-permission-denied"></a>

### Apa yang harus dilakukan jika muncul `Permission denied` saat menjalankan perintah?

`Permission denied` berarti Android pada perangkat yang terhubung memblokir perintah tersebut. Periksa tujuan perintah, lalu ikuti langkah penanganan untuk kondisi yang sesuai di bawah.

#### Saat membaca file pribadi aplikasi lain

1. File ini dilindungi sistem. Buka aplikasi asal pada perangkat tempat file disimpan dan periksa apakah ada fungsi “Ekspor” atau “Bagikan”.
2. Jika ada, simpan file yang diperlukan ke folder biasa seperti “Download”, lalu kembali ke adb toolbox.

**Saat menjalankan skrip:** Penyimpanan bersama Android `/sdcard` tidak mengizinkan eksekusi file secara langsung. Ikuti [cara menjalankan skrip di direktori sementara ADB](#faq-sdcard-execute-permission).

**Saat mengubah pengaturan sistem:** Beberapa operasi hanya dapat dijalankan oleh sistem atau aplikasi dengan izin khusus.

Jika kesalahan terkait pengaturan ADB tambahan di ponsel, periksa [pengaturan debug tambahan perangkat](device-debugging-restrictions.md#adb-permissions) sesuai model. Walaupun pengaturan tersebut diubah, file pribadi aplikasi lain dan fungsi sistem yang dilindungi tetap dibatasi.

<a id="faq-stdin-error"></a>

### Apa yang harus dilakukan jika `sh: <stdin>` menyatakan file tidak dapat diakses atau ditemukan?

1. Periksa ejaan perintah dan nama file.
2. Pastikan file ada di perangkat yang sedang terhubung.
3. Jika file tidak ditemukan saat Anda hanya memasukkan namanya, gunakan jalur lengkap, misalnya `/sdcard/Download/FILE_NAME`. Ganti FILE_NAME dengan nama file Anda dan sesuaikan jalurnya dengan lokasi file yang sebenarnya.
4. Jika file ada tetapi tidak dapat diakses, periksa apakah perintah memiliki izin membaca file tersebut.

`<stdin>` adalah input standar Shell, yang di sini berarti input terminal. Baca pesan berikutnya untuk memastikan apakah file tidak ditemukan atau izin baca ditolak.

<a id="faq-sdcard-execute-permission"></a>

### Mengapa skrip di `/sdcard` tidak dapat diberi izin eksekusi?

`/sdcard` adalah penyimpanan bersama ponsel. Android melarang eksekusi skrip atau program langsung dari sini. `chmod +x` tidak dapat mengubah batasan tersebut.

#### Menjalankan skrip Shell yang Anda percayai

1. Di adb toolbox, buka terminal perangkat yang menyimpan skrip. Contoh berikut menggunakan `example.sh` di folder “Download” perangkat tersebut.
2. Masukkan `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` untuk menyalin skrip ke direktori sementara ADB. Ganti dengan jalur skrip sebenarnya. Jika ada file bernama sama di direktori sementara, gunakan nama tujuan lain sebelum menyalin.
3. Setelah berhasil disalin, masukkan `sh "/data/local/tmp/example.sh"`. Jika Anda mengganti nama file tujuan pada langkah sebelumnya, ubah juga nama di sini.

Jika izin ditolak saat menyalin, pastikan skrip dapat dibaca dan perangkat mengizinkan ADB menulis ke direktori sementara. Jika kesalahan izin muncul setelah skrip berjalan, periksa perintah mana yang diblokir sistem.

<a id="faq-slow-commands"></a>

### Apa yang harus dilakukan jika perintah terlalu lambat?

1. Buka “Terminal” dan masukkan `pwd` di jendela yang tidak sedang menjalankan perintah lain untuk melihat lokasi folder saat ini.
2. Jika `pwd` juga lambat, putuskan lalu hubungkan kembali. Untuk ponsel lain atau TV, pastikan Wi-Fi kedua perangkat stabil.
3. Jika hanya satu perintah yang lambat, periksa apakah perintah memindai banyak file atau menampilkan banyak output.

Perintah seperti log waktu nyata terus berjalan dan biasanya harus dihentikan secara manual.

<a id="faq-group-data-recovery"></a>

## Pemulihan data

<a id="faq-deleted-files"></a>

### Bisakah file yang sudah dihapus dipulihkan?

adb toolbox tidak dapat memulihkan file yang sudah dihapus. “Tarik” hanya menyalin file yang masih dapat dibaca di perangkat.

Jika tidak sengaja menghapus file, periksa sampah dan cadangan lama terlebih dahulu. Jika tidak tahu lokasi cadangan, tanyakan kepada produsen ponsel.

#### Foto dan video

1. Buka “Baru dihapus” atau sampah di galeri ponsel. Di Google Foto, buka “Koleksi → Sampah”.
2. Pilih foto atau video, lalu ketuk “Pulihkan”. [Panduan pemulihan Google Foto](https://support.google.com/photos/answer/9343482)

#### Dokumen dan file unduhan

1. Buka aplikasi yang digunakan untuk menghapus file dan cari sampah. Di Files by Google, buka “Sampah” melalui menu kiri atas.
2. Pilih file, lalu ketuk “Pulihkan”. File yang dihapus melalui terminal biasanya tidak masuk ke sampah aplikasi tersebut. [Panduan pemulihan Files by Google](https://support.google.com/files/answer/10607740)

Jika file tidak ada di sampah, periksa salinan di cadangan cloud, komputer, atau kartu memori.

Reset pabrik menghapus data lokal yang ada dan tidak dapat memulihkan file yang terhapus secara tidak sengaja.

<a id="faq-sms-and-chat-recovery"></a>

### Bisakah SMS atau riwayat percakapan dipulihkan?

adb toolbox tidak dapat memulihkan SMS atau percakapan yang sudah dihapus. Data ini disimpan oleh sistem atau aplikasi percakapan; periksa cadangan aslinya untuk pemulihan.

#### SMS

1. Tanyakan kepada produsen ponsel tentang lokasi cadangan SMS dan cara memulihkannya pada model tersebut.
2. Jika pernah memakai pencadangan Google, cari “Cadangan” di pengaturan sistem dan periksa apakah SMS serta MMS disertakan.
3. Pastikan isi cadangan dan cara pemulihan sebelum melanjutkan. [Pencadangan dan pemulihan Android](https://support.google.com/android/answer/2819582)

Jika pemulihan SMS mengharuskan reset ponsel, reset akan menghapus data lokal. Jangan langsung mereset hanya untuk mencoba memulihkan.

#### Riwayat percakapan

1. Cari “Cadangan”, “Migrasi”, atau panduan pemulihan resmi di aplikasi percakapan asal.
2. Pastikan akun yang digunakan dan waktu cadangan dibuat.
3. Periksa apakah pemulihan menimpa riwayat yang ada, lalu simpan pesan penting terbaru terlebih dahulu.

<a id="faq-group-features-and-learning"></a>

## Penggunaan fitur dan pembelajaran

<a id="faq-capabilities"></a>

### Apa yang dapat dilakukan adb toolbox?

Setelah menghubungkan dan memilih ponsel, tablet, atau TV, Anda dapat memasukkan perintah, melihat log, mengelola aplikasi, dan mentransfer file. Alat lain mencakup tangkapan layar, remote TV, input teks, serta informasi CPU, memori, dan baterai.

Fitur yang tersedia bergantung pada versi Android, model perangkat, dan izin yang diberikan sistem.

<a id="faq-photos-and-videos"></a>

### Bisakah gambar dan video di perangkat lain dilihat?

Video dapat diputar langsung di browser tanpa diunduh terlebih dahulu.

1. Pada halaman “Perangkat”, hubungkan dan pilih perangkat yang menyimpan gambar atau video.
2. Buka “File Perangkat”, lalu masuk ke folder gambar atau video. Daftar menampilkan gambar mini untuk keduanya.
3. Ketuk nama file untuk membuka pratinjau. Untuk video, ketuk tombol putar di browser.

Jika pemutaran gagal, periksa apakah browser mendukung format video tersebut. Untuk menyimpan gambar atau video ke ponsel, gunakan “Ambil dari perangkat” sesuai langkah berikut.

#### Menyimpan gambar atau video ke ponsel

1. Buka “Pengaturan → File lokal → Folder pengambilan default”. Buka folder tujuan, lalu ketuk “Atur sebagai folder pengambilan default”.
2. Kembali ke “File Perangkat”, temukan file, ketuk tiga titik di sebelah kanan file, lalu ketuk “Ambil dari perangkat”.
3. Setelah muncul “Berhasil disimpan”, buka folder yang dipilih melalui pengelola file ponsel.

<a id="faq-scheduled-screenshots"></a>

### Bisakah mengambil tangkapan layar dengan jeda atau secara berulang?

Bisa. Pilih perangkat, lalu buka “Tangkapan layar”. Pilih “Tangkapan layar tertunda” untuk sekali pengambilan atau “Tangkapan layar berulang” untuk mengambil secara berkala. Gambar disimpan di folder tangkapan layar yang ditentukan.

#### Tangkapan layar tertunda

1. Pilih “Folder simpan tangkapan layar” di “Pengaturan” adb toolbox.
2. Pilih perangkat, buka “Tangkapan layar”, lalu ketuk “Tangkapan layar tertunda” di menu tindakan. Jika sistem meminta izin akses file, ketuk “Izinkan”.
3. Masukkan 1 hingga 60 detik, lalu ketuk tanda centang di kanan atas untuk memulai hitung mundur. Setelah selesai, cari gambar di folder yang dipilih.
4. Saat menghubungkan ponsel sendiri, Anda boleh beralih ke aplikasi yang ingin diambil gambarnya, tetapi jangan tutup alat tangkapan layar.

#### Tangkapan layar berulang

1. Di menu tindakan “Tangkapan layar”, ketuk “Tangkapan layar berulang”, isi interval 1 hingga 60 detik, lalu ketuk tanda centang di kanan atas. Setiap gambar disimpan di “Folder simpan tangkapan layar”.
2. Pertahankan koneksi perangkat. Untuk mengakhiri, ketuk ikon berhenti di kanan bawah alat tangkapan layar.

Jika diminta memilih direktori terlebih dahulu, pilih folder lalu ketuk lagi “Tangkapan layar tertunda” atau “Tangkapan layar berulang”. Pertahankan koneksi dan jangan berganti perangkat selama pengatur waktu berjalan. Pengatur waktu tetap berjalan saat Anda beralih halaman. Ketuk ikon berhenti atau tutup alat tangkapan layar untuk mengakhirinya.

<a id="faq-shell-profiles"></a>

### Bagaimana menggunakan riwayat perintah dan konfigurasi Shell?

#### Menjalankan kembali perintah sebelumnya

1. Ketuk ikon riwayat berbentuk jam pada bilah alat “Terminal” untuk menampilkan perintah sebelumnya.
2. Ketuk salah satu perintah dalam riwayat untuk memasukkannya ke kolom input. Perintah tidak langsung dijalankan.
3. Periksa perangkat yang dipilih serta jalur dan parameter perintah sebelum menjalankannya.

#### Menggunakan konfigurasi tersimpan

1. Simpan variabel yang sering digunakan, alias perintah, atau `PATH` di “Pengaturan → Variabel lingkungan” adb toolbox. `PATH` menentukan folder tempat perintah dicari.
2. Kembali ke terminal, luaskan bilah alat, lalu ketuk ikon konfigurasi berbentuk terminal untuk membuka “Terapkan variabel lingkungan”.
3. Pilih konfigurasi lokal atau jarak jauh yang diinginkan. Setelah muncul “Variabel lingkungan diterapkan”, masukkan perintah.

Setelah berganti perangkat, pastikan jalur file dalam perintah ada di perangkat tersebut.

<a id="faq-apk-backup-and-installation"></a>

### Di mana menyimpan atau memasang APK?

Untuk menyimpan paket aplikasi yang sudah terpasang, ketuk “Tarik aplikasi ini” di halaman detail aplikasi. Jika APK dapat dipasang secara mandiri, buka melalui pengelola file sistem.

Mengetuk APK pada alat file adb toolbox menampilkan pemberitahuan, lalu membuka menu tindakan file. [Penjelasan izin pemasangan Google Play](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Menyimpan paket pemasangan

1. Pada halaman “Perangkat”, pilih perangkat tempat aplikasi terpasang, lalu buka “Aplikasi” dan masuk ke halaman detailnya.
2. Ketuk “Tarik aplikasi ini”. Berikan izin akses file jika diminta. Jika direktori penyimpanan belum ditentukan, pilih folder sesuai petunjuk.
3. Setelah muncul “Berhasil disimpan”, buka jalur yang ditampilkan menggunakan pengelola file ponsel.

Paket pemasangan hanya berisi file untuk memasang aplikasi, tanpa percakapan, akun, atau pengaturan. Cadangkan data tersebut melalui aplikasi asal atau fitur cadangan Android. [Pencadangan dan pemulihan Android](https://support.google.com/android/answer/2819582)

Sebagian aplikasi terdiri atas beberapa APK; menyimpan satu file saja belum tentu cukup untuk memasang ulang. Gunakan toko aplikasi asal atau minta paket lengkap yang sesuai dengan perangkat Anda kepada penerbit. [Penjelasan paket aplikasi Android](https://developer.android.com/guide/app-bundle/)

#### Memasang APK mandiri

1. Pastikan paket berasal dari sumber tepercaya, lalu buka APK dengan pengelola file sistem di perangkat tujuan.
2. Selesaikan pemasangan melalui pemasang sistem. Jika tersedia di Google Play, Anda juga dapat memasangnya langsung dari toko.

<a id="faq-battery-simulation"></a>

### Untuk apa simulasi baterai digunakan?

Simulasi baterai mengubah sementara tingkat baterai atau status pengisian yang ditampilkan sistem. Misalnya, turunkan tingkat baterai untuk memeriksa munculnya peringatan baterai lemah. Simulasi tidak mengubah tingkat baterai yang sebenarnya dan tidak memulai atau menghentikan pengisian.

1. Pilih perangkat, buka “Baterai”, lalu ketuk “Mulai simulasi baterai”.
2. Atur tingkat baterai atau status pengisian yang ingin diuji, lalu amati pemberitahuan di ponsel.
3. Untuk mengakhiri, ketuk “Pulihkan status baterai nyata”. Halaman baterai kembali menampilkan tingkat baterai dan status pengisian yang sebenarnya.

<a id="faq-learn-adb"></a>

### Di mana saya dapat mempelajari ADB?

Mulailah dari [panduan ADB resmi Android](https://developer.android.com/tools/adb).

Panduan tersebut menjelaskan cara menghubungkan melalui Wi-Fi, melihat daftar perangkat, memilih perangkat, dan menjalankan perintah Shell.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Privasi dan keamanan

<a id="faq-suspicious-device"></a>

### Apa yang harus dilakukan jika ponsel diduga diretas, terinfeksi malware, atau dipantau?

1. Hubungi produsen ponsel terlebih dahulu, jelaskan model dan gejalanya, lalu minta bantuan pemeriksaan.
2. Jika tersedia Google Play, ketuk foto profil di toko, buka “Play Protect → Setelan”, lalu aktifkan pemindaian aplikasi. [Pemeriksaan keamanan Android](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Periksa pembaruan keamanan di pengaturan sistem.
4. Jika menemukan login yang tidak dikenali, gunakan perangkat tepercaya lain untuk memeriksa peristiwa keamanan dan perangkat yang login ke akun terkait. Untuk akun Google, lihat pengaturan keamanan akun.

Jika tidak dapat login, gunakan proses pemulihan resmi penyedia akun. [Panduan keamanan akun Google](https://support.google.com/accounts/answer/6294825)

Jika reset pabrik memang diperlukan, simpan data penting, pastikan cadangan dapat dibuka, dan pastikan Anda dapat login ke akun semula sebelum melanjutkan.

Reset menghapus data lokal di ponsel. [Persiapan sebelum reset pabrik](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### Bisakah adb toolbox membuka kunci layar jika saya lupa sandinya?

adb toolbox tidak dapat menemukan atau melewati PIN, pola, atau sandi layar. Sandi diverifikasi oleh sistem Android. “Buka kunci layar” di aplikasi juga tetap membutuhkan verifikasi.

Hubungi produsen ponsel untuk prosedur resmi sesuai model. [Panduan membuka kunci Android](https://support.google.com/android/answer/7663172)

Jika produsen menyarankan reset, lakukan pemeriksaan berikut terlebih dahulu. Reset menghapus data lokal dan mungkin meminta verifikasi akun semula sesudahnya.

#### Pemeriksaan sebelum reset

1. Periksa cadangan yang sudah ada. Sebagian cadangan juga memerlukan sandi layar semula untuk dipulihkan.
2. Di perangkat lain, pastikan Anda dapat login ke akun yang sebelumnya digunakan di ponsel.
3. Jika sandi akun Google baru saja diubah, Google menyarankan menunggu 24 jam sebelum mereset ponsel.
4. Setelah memastikan cadangan dan akun, putuskan apakah akan mengikuti prosedur reset produsen. [Persiapan sebelum reset pabrik](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### Data apa yang dikumpulkan adb toolbox?

Aplikasi mencatat informasi penggunaan seperti kunjungan halaman. Aplikasi juga mengumpulkan laporan saat mengalami crash atau tidak merespons untuk membantu kami menelusuri masalah.

Layanan terkait juga dapat memproses alamat IP, model perangkat, versi sistem dan aplikasi, atau menentukan perkiraan wilayah berdasarkan alamat IP.

Saat Anda mengirim masukan, isi dan lampirannya juga dikirimkan.

Untuk mengetahui data yang diproses oleh layanan iklan dan layanan pihak ketiga lainnya, tujuan penggunaannya, serta cara menghubungi kami, lihat [Kebijakan Privasi](https://nextaix.com/droidkit/privacy).

<a id="faq-tracking-components"></a>

### Mengapa alat pemindai menandai “komponen pelacak”?

Alat pemindai dapat menandai komponen iklan, analitik penggunaan, dan diagnostik sebagai “komponen pelacak”.

**Komponen iklan:** Memuat dan menampilkan iklan.

**Analitik penggunaan:** Memahami penggunaan halaman dan fitur.

**Diagnostik:** Membantu memeriksa crash, macet, dan aplikasi tidak merespons.

Untuk mengetahui data yang diproses, lihat [Kebijakan Privasi adb toolbox](https://nextaix.com/droidkit/privacy) · [Penjelasan crash dan ANR Firebase](https://firebase.google.com/docs/crashlytics/troubleshooting)

<a id="faq-malware-check"></a>

### Apakah adb toolbox merupakan malware?

adb toolbox adalah alat debug untuk mengelola perangkat Android yang telah diotorisasi. Jika meragukan versi di ponsel Anda, periksa sumber pemasangannya terlebih dahulu.

1. Buka “Pengaturan → Aplikasi” ponsel, temukan adb toolbox, masuk ke “Info aplikasi”, lalu periksa sumber pemasangan atau “Detail aplikasi”.
2. Cocokkan pengembang dan informasi aplikasi dengan halaman toko resmi. [Halaman toko resmi adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)

<a id="faq-phone-monitoring"></a>

### Bisakah adb toolbox memantau ponsel orang lain?

adb toolbox tidak memiliki fungsi pemantauan tersembunyi. Sebelum menghubungkan ponsel orang lain, dapatkan persetujuan pemilik, lalu aktifkan debug dan izinkan koneksi di ponsel tujuan.

<a id="faq-unauthorized-access"></a>

### Bisakah adb toolbox meretas perangkat orang lain?

adb toolbox tidak dapat melewati sandi layar atau verifikasi akun orang lain. Debug harus diizinkan di ponsel sebelum menghubungkan. Jika lupa sandi ponsel sendiri, tanyakan prosedur penanganannya kepada produsen.
