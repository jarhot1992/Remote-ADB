<a id="tutorial-automotive"></a>

# Menghubungkan perangkat Android di mobil

Hubungkan unit Android mobil yang mendukung debug jaringan ADB ke hotspot ponsel. Isi informasi koneksi di adb toolbox, pilih perangkat, lalu pastikan koneksi melalui terminal.

[README](../../../README.md) · [Pusat bantuan](README.md) · [Pertanyaan umum](FAQ.md) · [Tutorial](tutorials.md) · [Languages](../README.md)

## Daftar bab

- [Sebelum memulai](#preparation-title)
- [Menghubungkan perangkat mobil ke hotspot ponsel](#section-1)
- [Mengaktifkan debug dan menghubungkan](#section-2)
- [Memastikan koneksi berhasil](#connection-check)

Lakukan saat kendaraan sudah diparkir. Jika unit mobil mendukung debug jaringan, hubungkan ke hotspot ponsel, lalu hubungkan dan pilih di adb toolbox. Jalur folder yang dikembalikan unit mobil di “Terminal” menunjukkan koneksi berfungsi.

<a id="preparation-title"></a>

## Sebelum memulai

- Pastikan dukungan debug jaringan melalui petunjuk produsen. Jika hanya ada “Debug USB”, tanyakan kepada produsen mobil apakah koneksi jaringan didukung.
- Setelah unit mobil terhubung ke hotspot, aktifkan juga sakelar debug pada unit tersebut.
- Jika unit mobil menyediakan kode pemasangan, lihat alamat, port, dan kode di unit mobil, lalu isi di ponsel sesuai [langkah pemasangan manual](remote-connection.md#section-2). Jika produsen menyatakan alamat IP dan port dapat langsung digunakan, ikuti langkah di bawah.

Tampilan pengaturan dapat berbeda menurut versi sistem. Gunakan alamat IP, port, dan kode pemasangan yang ditampilkan pada perangkat tujuan.

<a id="section-1"></a>

## Menghubungkan perangkat mobil ke hotspot ponsel

1. Aktifkan hotspot Wi-Fi di ponsel.

2. Pilih hotspot ponsel di pengaturan jaringan unit mobil, masukkan sandi, lalu hubungkan.


<a id="section-2"></a>

## Mengaktifkan debug dan menghubungkan

1. Ikuti petunjuk produsen untuk mengaktifkan debug jaringan yang mendukung koneksi langsung pada unit mobil.

2. Setelah unit mobil terhubung ke hotspot ponsel, lihat alamat IP di pengaturan jaringan unit tersebut. Gunakan port dari pengaturan atau petunjuk produsen; nilai yang umum adalah 5555.

3. Pada halaman “Perangkat” adb toolbox, ketuk “Tambahkan perangkat baru”, pilih “Koneksi jarak jauh” dan “Metode universal”, lalu “Lanjutkan”.

4. Matikan “Kode pemasangan” di adb toolbox.

5. Isi alamat IP dan port koneksi unit mobil.

   ![Isi alamat IP dan port koneksi perangkat mobil.](../assets/tutorials/t20.webp)

   Isi alamat IP dan port koneksi perangkat mobil.

6. Ketuk “Hubungkan”.

7. Saat unit mobil meminta otorisasi debug, pilih izinkan pada unit tersebut.

   Jika tetap tidak terhubung, pastikan unit mobil masih terhubung ke hotspot ponsel dan periksa alamat IP saat ini serta port dari produsen. Jika izin tidak cukup, tanyakan kepada produsen atau administrator apakah model ini mengizinkan debug.


### Nomor build sudah diketuk berulang kali, tetapi Opsi pengembang unit mobil tidak terbuka

Sebagian unit Android Automotive OS memerlukan otorisasi produsen mobil untuk membuka “Opsi pengembang”.

1. Periksa petunjuk produsen mobil untuk mengetahui apakah model tersebut membatasi Opsi pengembang atau ADB.
2. Jika debug unit ini hanya diizinkan bagi personel berwenang, tanyakan bantuan kepada produsen mobil atau penyedia layanan resmi.

- [Penjelasan otorisasi debug produsen Android Automotive](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Memastikan koneksi berhasil

1. Kembali ke halaman “Perangkat” adb toolbox dan pastikan unit mobil berstatus “Terhubung”.
2. Ketuk roda gigi di sebelah kanan unit mobil, pilih “Pilih perangkat ini”, lalu tunggu “Perangkat dipilih”.
3. Buka “Terminal”, lalu ketuk kartu terminal dengan nama perangkat ini di “Daftar perangkat”. Jika terminalnya sudah terbuka, pindah ke tab tersebut. Masukkan `pwd` dan kirim. Munculnya jalur folder, termasuk `/` saja, berarti terminal perangkat merespons.
4. Jika perintah tidak menghasilkan apa pun, ikuti [langkah pemeriksaan saat terhubung tetapi tidak dapat menjalankan perintah](FAQ.md#faq-command-not-working).
