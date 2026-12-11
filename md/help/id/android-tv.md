<a id="tutorial-android-tv"></a>

# Menghubungkan Android TV

Aktifkan debug pada Android TV atau TV box yang mendukung ADB melalui jaringan. Masukkan kode pemasangan atau alamat dan port TV di ponsel, lalu gunakan ponsel sebagai remote.

[README](../../../README.md) · [Pusat bantuan](README.md) · [Pertanyaan umum](FAQ.md) · [Tutorial](tutorials.md) · [Languages](../README.md)

## Daftar bab

- [Sebelum memulai](#preparation-title)
- [Mengaktifkan debug di TV](#section-1)
- [Jika TV menyediakan kode pemasangan](#section-2)
- [Jika TV hanya menyediakan alamat IP dan port](#section-3)
- [Memastikan koneksi berhasil](#connection-check)

Tutorial ini untuk Android TV dan TV box yang mendukung debug ADB melalui jaringan. Jika TV menyediakan kode pemasangan, pasangkan melalui ponsel terlebih dahulu. Jika produsen mendukung koneksi langsung, isi alamat dan port TV di adb toolbox. Setelah terhubung dan dipilih, buka “Remote TV” dan coba pindahkan pilihan di layar TV.

<a id="preparation-title"></a>

## Sebelum memulai

- Hubungkan ponsel dan TV ke Wi-Fi yang sama, lalu siapkan remote.
- Pemasangan standar Android TV dengan kode enam digit memerlukan Android 13 atau lebih baru. Jika TV menyediakan “Pasangkan perangkat dengan kode pemasangan”, ikuti [langkah pemasangan TV](#section-2). Lihat [penjelasan Debug nirkabel Android](https://developer.android.com/tools/adb#wireless).
- Jika debug jaringan TV sudah aktif dan hanya membutuhkan alamat IP serta port, ikuti [langkah pengisian alamat dan port](#section-3).
- Jika TV hanya menyediakan “Debug USB”, periksa petunjuk produsen untuk memastikan model ini mendukung koneksi jaringan.
- Setelah terhubung, [pastikan koneksi TV melalui terminal](#connection-check).
- Jika alamat dan port TV TCL tidak tersedia setelah mulai ulang, lihat [cara menghubungkan kembali TV TCL](#tcl-google-tv-debug-port-unavailable).
- Fire TV menampilkan 5555 tetapi tidak terhubung? [Pastikan sistemnya Fire OS atau Vega OS](#fire-tv-vega-os).

Tampilan pengaturan dapat berbeda menurut versi sistem. Gunakan alamat IP, port, dan kode pemasangan yang ditampilkan pada perangkat tujuan.

<a id="section-1"></a>

## Mengaktifkan debug di TV

1. Gunakan remote untuk membuka Pengaturan TV, lalu “Preferensi Perangkat” (Device Preferences) dan “Tentang” (About).

   ![Buka halaman informasi versi melalui About (Tentang).](../assets/tutorials/t101.webp)

   Buka halaman informasi versi melalui About (Tentang).

2. Pilih “Nomor build”, lalu tekan tombol konfirmasi remote berulang kali hingga Opsi pengembang dinyatakan aktif.

   ![Pilih Android TV OS build (Nomor build), lalu tekan tombol konfirmasi remote berulang kali.](../assets/tutorials/t102.webp)

   Pilih Android TV OS build (Nomor build), lalu tekan tombol konfirmasi remote berulang kali.

3. Kembali ke Preferensi Perangkat dan buka “Opsi pengembang”.

   ![Buka Developer options (Opsi pengembang).](../assets/tutorials/t103.webp)

   Buka Developer options (Opsi pengembang).

4. Aktifkan Debug USB atau debug ADB yang disediakan TV.

   ![Temukan sakelar Debug USB atau debug ADB di Opsi pengembang.](../assets/tutorials/t104.webp)

   Temukan sakelar Debug USB atau debug ADB di Opsi pengembang.

5. Jika tersedia “Debug nirkabel”, buka dan aktifkan.

   ![Pilih Enabled untuk mengaktifkan Debug nirkabel.](../assets/tutorials/t105.webp)

   Pilih Enabled untuk mengaktifkan Debug nirkabel.


<a id="sony-bravia-developer-options"></a>

### Opsi pengembang Sony BRAVIA tidak ditemukan setelah Nomor build ditekan 7 kali

Berlaku untuk layar komersial Sony BRAVIA seri BZ40P, BZ35P, dan BZ30P.

1. Tekan tombol “Opsi” pada remote, buka “Pengaturan → Tentang”, lalu pilih “Nomor build OS Android TV”.
2. Tekan tombol konfirmasi 10 kali berturut-turut, lalu aktifkan Debug nirkabel di “Pengaturan → Sistem → Opsi pengembang”.

- [Panduan layar komersial Sony BRAVIA](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### SHIELD TV tidak terdeteksi komputer meskipun Debug USB aktif

Jika SHIELD TV memiliki dua port USB-A tanpa port debug Micro-USB, gunakan langkah berikut untuk menghubungkan SHIELD TV ke komputer.

1. Pastikan “Opsi pengembang → Debug USB” aktif, lalu gunakan port USB paling jauh dari HDMI untuk menghubungkan perangkat ke komputer sesuai panduan produsen.
2. Setelah debug selesai, pulihkan mode USB default sebelum memakai port tersebut untuk flashdisk, keyboard, atau periferal lainnya.

- [Penjelasan port MTP dan ADB NVIDIA SHIELD TV](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TV TCL menampilkan alamat IP dan port, tetapi opsi kode pemasangan tidak ditemukan

Masalah ini dapat terjadi pada TCL 85Q9M Pro dan 75Q9L Pro dengan versi TV V8-0015T11-LF1V487.

1. Periksa model dan versi firmware di “Pengaturan → Tentang” TV.
2. Jika setelah ADB aktif hanya ada alamat IP dan port tanpa “Pasangkan perangkat dengan kode pemasangan”, hubungi dukungan TCL. Berikan model serta versi TV dan tanyakan cara mengotorisasi koneksi pada model tersebut.


<a id="insignia-f30-developer-options-sign-in"></a>

### Opsi pengembang Insignia F30 tidak ditemukan setelah ditekan 7 kali

Jika Insignia F30 memakai Fire OS dan belum login ke akun Amazon, login terlebih dahulu sebelum mencari “Opsi pengembang”.

1. Login ke akun Amazon di TV terlebih dahulu.
2. Buka “Pengaturan → My Fire TV → Tentang”, pilih nama TV, tekan tombol konfirmasi remote 7 kali, lalu kembali satu tingkat untuk melihat “Opsi pengembang”.

- [Petunjuk persiapan Insignia F30 dari Home Assistant](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Petunjuk mengaktifkan debug ADB Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV memiliki Opsi pengembang, tetapi ADB tidak dapat terhubung

Berlaku untuk Fire TV dengan Vega OS, misalnya Fire TV Stick 4K Select (2025).

1. Periksa sistem di “Pengaturan → My Fire TV → Tentang”, atau cari model dalam tabel perangkat Amazon.
2. Jika menggunakan Vega OS, ikuti petunjuk debug VDA Amazon. Meskipun port 5555 terlihat, perangkat tidak dapat dihubungkan dengan langkah ADB di sini.

- [Tabel model dan sistem Amazon Fire TV](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Petunjuk debug Amazon Vega OS](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### Smart TV Fire TV memiliki port USB, tetapi komputer tidak menemukan perangkat ADB

Untuk TV dengan Fire OS bawaan, Amazon menetapkan koneksi ADB melalui Wi-Fi.

1. Aktifkan “Debug ADB” di “Opsi pengembang” TV.
2. Hubungkan TV dan perangkat yang menjalankan adb toolbox ke Wi-Fi tepercaya yang sama, lalu ikuti [langkah pengisian alamat dan port](#section-3).

- [Petunjuk debug smart TV Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Flashdisk atau keyboard tidak berfungsi setelah Debug USB Fire TV diaktifkan

Fire TV menjalankan Fire OS dan sakelar “Debug USB” tersendiri diaktifkan.

1. Setelah debug USB selesai, matikan “Debug USB” di “Opsi pengembang” Fire TV.
2. Hubungkan kembali flashdisk atau keyboard dan pastikan berfungsi.

- [Petunjuk Debug USB Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Jika TV menyediakan kode pemasangan

1. Catat alamat IP dan port koneksi dari halaman utama Debug nirkabel TV.

   ![Isi alamat IP dari halaman utama ke kolom alamat dan portnya ke “Port koneksi”.](../assets/tutorials/t106.webp)

   Isi alamat IP dari halaman utama ke kolom alamat dan portnya ke “Port koneksi”.

2. Buka jendela kode pemasangan di TV, catat port serta kode pemasangan, lalu biarkan jendela terbuka.

3. Buka adb toolbox di ponsel, masuk ke halaman “Perangkat”, lalu ketuk “Tambahkan perangkat baru → Koneksi jarak jauh → Metode universal → Lanjutkan”.

4. Aktifkan “Kode pemasangan” dan matikan “Aktifkan TCP/IP 5555 (direkomendasikan)”.

5. Di ponsel, isi alamat IP dan “Port koneksi” TV dari halaman utama “Debug nirkabel”, lalu “Port pemasangan” dan “Kode pemasangan” enam digit dari jendela pemasangan TV.

   ![Isi port pada jendela ke “Port pemasangan” dan enam digit ke “Kode pemasangan”.](../assets/tutorials/t107.webp)

   Isi port pada jendela ke “Port pemasangan” dan enam digit ke “Kode pemasangan”.

6. Ketuk “Pasangkan” di ponsel, lalu tunggu pesan “Perangkat telah dipasangkan. Anda sekarang dapat terhubung.”

7. Ketuk “Hubungkan”. Jika sudah dipasangkan tetapi belum terhubung, periksa kembali alamat IP dan port koneksi di halaman utama “Debug nirkabel” TV. Jika TV berganti Wi-Fi, hubungkan ponsel ke jaringan yang sama.


### Pemasangan melalui Debug nirkabel di Chromecast macet saat memakai Ethernet

Jika Chromecast with Google TV dengan Android 14 terhubung melalui Ethernet dan pemasangan tidak selesai, coba beralih ke Wi-Fi.

1. Cabut kabel Ethernet, lalu hubungkan Chromecast dan ponsel ke Wi-Fi tepercaya yang sama.
2. Aktifkan kembali “Debug nirkabel” di Chromecast dan dapatkan kode pemasangan baru.


<a id="section-3"></a>

## Jika TV hanya menyediakan alamat IP dan port

1. Pastikan debug jaringan TV aktif. Jika sakelar tidak ditemukan, tanyakan kepada produsen apakah model tersebut mendukungnya.

2. Cari alamat IP dan port di pengaturan TV atau petunjuk produsen. Port yang umum adalah 5555, tetapi gunakan port yang benar-benar dipakai TV.

3. Di adb toolbox pada ponsel, pilih “Tambahkan perangkat baru → Koneksi jarak jauh → Metode universal”, lalu ketuk “Lanjutkan”.

4. Matikan “Kode pemasangan”.

5. Isi alamat IP dan port koneksi TV.

   ![Isi alamat IP dan port TV yang sebenarnya.](../assets/tutorials/t20.webp)

   Isi alamat IP dan port TV yang sebenarnya.

6. Ketuk “Hubungkan”.

7. Saat permintaan otorisasi debug muncul di TV, konfirmasikan dengan remote.


<a id="philips-tpm191e-network-adb"></a>

### TV Philips tidak memiliki opsi kode pemasangan, dan koneksi pertama menampilkan pesan belum diotorisasi

Koneksi pertama melalui Ethernet dapat menampilkan pesan belum diotorisasi pada Philips 55OLED705/12, 43PUS7304/12, dan 55PUS7334/12 dengan Android TV 12 (STT2.230526.001, 4215).

1. Aktifkan “Debug USB” di “Opsi pengembang” TV, lalu periksa alamat IP TV di pengaturan jaringan.
2. Hubungkan ponsel ke jaringan rumah yang sama dengan TV, lalu hubungkan menggunakan alamat IP TV dan port 5555. Saat TV meminta “Izinkan debug USB”, konfirmasikan dengan remote, lalu hubungkan lagi.


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant dapat mengontrol TV TCL, tetapi adb toolbox tidak terhubung

Jika TCL 55C61B (Google TV 12, firmware V8-0008T01-LF1V548.002110) sedang dikontrol melalui “Android Debug Bridge” di Home Assistant, coba jeda integrasi tersebut terlebih dahulu, lalu coba hubungkan lagi.

1. Jeda integrasi “Android Debug Bridge” TV ini di Home Assistant.
2. Kembali ke adb toolbox dan hubungkan TV lagi.

- [Pemecahan masalah koneksi ADB Home Assistant](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### Adaptor jaringan USB TV box terputus setelah Debug USB aktif

Jika Xiaomi TV Box S generasi ke-3 (MiTV-AFMU0, Google TV 14) memakai adaptor jaringan USB dan kehilangan jaringan saat “Debug USB” aktif, beralih ke Wi-Fi terlebih dahulu.

1. Jika debug masih diperlukan, hubungkan TV box ke Wi-Fi tepercaya, lalu gunakan alamat IP saat ini dari pengaturan jaringan.
2. Matikan “Debug USB” setelah selesai dan pastikan adaptor jaringan USB terhubung kembali.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### TV Xiaomi atau REDMI tidak dapat terhubung setelah mulai ulang

Jika menggunakan Xiaomi atau REDMI MiTV-ASTP0 (mulan, Android 9), periksa apakah “Debug ADB” mati setelah mulai ulang.

1. Kembali ke Opsi pengembang TV dan aktifkan debug ADB lagi.
2. Pastikan alamat IP TV saat ini di pengaturan jaringan, lalu hubungkan kembali di adb toolbox.


<a id="insignia-f30-screen-off-disconnect"></a>

### Koneksi ADB Insignia F30 terputus saat layar mati

Berlaku untuk Insignia F30 dengan Fire OS. Pengaturan berikut memerlukan opsi “Gunakan perintah suara saat layar mati” pada TV.

1. Bangunkan TV menggunakan remote, lalu hubungkan melalui adb toolbox.
2. Untuk mempertahankan koneksi saat layar mati, buka “Pengaturan → Tampilan dan Suara → Kontrol Daya”, lalu aktifkan “Gunakan perintah suara saat layar mati”.
3. Coba lagi setelah layar dimatikan. Pengaturan ini meningkatkan konsumsi daya siaga.

- [Penjelasan koneksi terputus Insignia F30 dari Home Assistant](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Penjelasan mode daya rendah Amazon Fire TV](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### Masih dapat dipasangkan setelah mulai ulang, tetapi “Alamat IP dan port” tidak tersedia

Masalah ini dapat muncul pada TCL 65Q7D Pro (V8-T653T01-LF1V641) dan TCL 65T8C (V8-T653T01-LF1V643) dengan Google TV (Android 14, UTT2.250416.001 AU02).

1. Tunggu Wi-Fi TV terhubung, lalu matikan dan aktifkan “Debug nirkabel”.
2. Jika 65T8C tetap menampilkan “Tidak tersedia” dan TV tidak sedang memperbarui sistem, matikan TV secara normal, lalu cabut dan sambungkan daya untuk menyalakannya kembali.
3. Setelah “Alamat IP dan port” menampilkan nilai, hubungkan melalui adb toolbox dengan alamat dan port koneksi baru.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### Proyektor menunjukkan bahwa debug sudah aktif, tetapi koneksi jaringan tetap ditolak

Jika ADB pada Aurzen BOOM air (Google TV, Android 11, versi RTMA.250416.043) sebelumnya dimatikan melalui perintah, tetapi Pengaturan masih menunjukkan “Debug USB” aktif, coba aktifkan ulang sakelarnya.

1. Matikan lalu aktifkan “Debug USB” di “Opsi pengembang” proyektor, kemudian mulai ulang proyektor.
2. Hubungkan ponsel dan proyektor ke Wi-Fi tepercaya yang sama, lalu ikuti [langkah pengisian alamat dan port](#section-3). Pada versi ini, port 5555 dapat dicoba.

- [Bantuan resmi BOOM air](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Memastikan koneksi berhasil

1. Pastikan TV berstatus “Terhubung” pada halaman “Perangkat” adb toolbox.
2. Ketuk roda gigi di sebelah kanan TV, pilih “Pilih perangkat ini”, lalu tunggu pesan “Perangkat dipilih”.
3. Buka “Terminal”, lalu ketuk kartu terminal dengan nama perangkat ini di “Daftar perangkat”. Jika terminalnya sudah terbuka, pindah ke tab tersebut. Masukkan `pwd` dan kirim. Munculnya jalur folder, termasuk `/` saja, berarti terminal perangkat merespons.
4. Jika perintah tidak menghasilkan apa pun, ikuti [langkah pemeriksaan saat terhubung tetapi tidak dapat menjalankan perintah](FAQ.md#faq-command-not-working).
5. Buka “Remote TV” dan tekan tombol arah sekali untuk melihat apakah pilihan pada menu TV berpindah.
