<a id="tutorial-usb-debugging"></a>

# Android telefonda USB hata ayıklamayı açma

Android telefonda derleme numarasını ve geliştirici seçeneklerini bulun. USB hata ayıklamayı açıp bilgisayara izin verin. Tam ekran görüntülerine ve yetkilendirme yapılmadığında ya da bilgisayar telefonu algılamadığında izlenecek adımlara bakın.

[README](../../../README.md) · [Yardım merkezi](README.md) · [Sık sorulan sorular](FAQ.md) · [Kılavuzlar](tutorials.md) · [Languages](../README.md)

## Kılavuzun içeriği

- [Başlamadan önce](#preparation-title)
- [Geliştirici seçeneklerini açın](#enable-developer-options)
- [USB hata ayıklama anahtarını açın](#turn-on-usb-debugging)
- [Telefonu bilgisayara bağlayıp bağlantıya izin verin](#authorize-computer)
- [Bağlantıyı kontrol edin](#connection-check)
- [USB hata ayıklama sorunlarını giderme](#troubleshoot-usb-debugging)

Bilgisayardan ADB ile Android telefonunuzda işlem yapmak için önce telefonda USB hata ayıklamayı açın, ardından bilgisayarın bağlanmasına izin verin.

<a id="preparation-title"></a>

## Başlamadan önce

- Veri aktarımını destekleyen bir USB kablosu.
- Bir Android telefon ve güvendiğiniz bir bilgisayar.

<a id="enable-developer-options"></a>

## Geliştirici seçeneklerini açın

1. «Ayarlar → Telefon hakkında» bölümünde «Derleme numarası»nı (Build number) bulun. Bazı telefonlarda «Yapım numarası» olarak geçer. Samsung Galaxy'de genellikle «Telefon hakkında → Yazılım bilgileri → Yapım numarası» yolundadır. Bulamazsanız ayarlarda «Derleme numarası»nı arayın.

   ![«Derleme numarası» (Build number), Telefon hakkında sayfasının altındadır.](../assets/tutorials/t2.webp)

   «Derleme numarası» (Build number), Telefon hakkında sayfasının altındadır.

2. «Derleme numarası»na art arda yedi kez dokunun. İstendiğinde ekran kilidi PIN'ini veya şifresini girin. «Artık bir geliştiricisiniz» ya da benzer bir mesaj gördüğünüzde ayarlara dönebilirsiniz.


- [Android'in resmî geliştirici seçenekleri açıklamasında](https://developer.android.com/studio/debug/dev-options) daha fazla modelde derleme numarasının nerede bulunduğu anlatılır.

<a id="turn-on-usb-debugging"></a>

## USB hata ayıklama anahtarını açın

1. «Ayarlar»a dönüp «Geliştirici seçenekleri»ni (Developer options) açın. Genellikle «Sistem» bölümündedir; ayarlarda doğrudan da arayabilirsiniz.

   ![«Sistem» bölümünde «Geliştirici seçenekleri»ni (Developer options) açın.](../assets/tutorials/t3.webp)

   «Sistem» bölümünde «Geliştirici seçenekleri»ni (Developer options) açın.

2. Aşağı kaydırıp «Hata ayıklama» bölümünü bulun ve «USB hata ayıklama»yı (USB debugging) açın. Onay penceresi açıldığında «Tamam»a dokunun.

   ![Geliştirici seçeneklerindeki «USB hata ayıklama» (USB debugging) anahtarı açık.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Geliştirici seçeneklerindeki «USB hata ayıklama» (USB debugging) anahtarı açık.


<a id="authorize-computer"></a>

## Telefonu bilgisayara bağlayıp bağlantıya izin verin

1. Telefonun kilidini açıp veri aktarımını destekleyen bir USB kablosuyla bilgisayara bağlayın. Bilgisayarda Open Wireless Debugging'i açın. ADB zaten yüklüyse terminalde `adb devices` da çalıştırabilirsiniz.

2. Telefonda bilgisayarın RSA anahtar parmak izini gösteren «USB hata ayıklamasına izin verilsin mi?» penceresi açıldığında bunun az önce bağladığınız bilgisayar olduğunu doğrulayıp «İzin ver»e dokunun.


<a id="connection-check"></a>

## Bağlantıyı kontrol edin

1. Open Wireless Debugging'in «USB devices» (USB cihazları) listesinde telefonunuzu bulun. «Ready» (Hazır) görünüyorsa USB bağlantısı çalışıyordur. Ardından [bilgisayarla sabit port 5555'i açabilirsiniz](open-wireless-debugging.md#run-tool).

2. Android Platform Tools yüklü bilgisayarda `adb devices` çalıştırabilirsiniz. Komut bulunamıyorsa Platform Tools klasöründe bir terminal açın. Windows PowerShell'de `.\adb.exe devices`, macOS veya Linux'ta `./adb devices` kullanın. Telefonun seri numarasının yanında `device` görünüyorsa bağlantı kurulmuştur. [Android'in resmî ADB belgelerinde](https://developer.android.com/tools/adb) cihaz listesindeki durumlar açıklanır.


<a id="troubleshoot-usb-debugging"></a>

## USB hata ayıklama sorunlarını giderme


- **Anahtar bulunamıyor veya gri görünüyor.** Önce geliştirici seçeneklerinin açık olduğunu kontrol edin, ardından [marka veya sisteme göre hata ayıklama ayarlarını bulun](device-debugging-restrictions.md#device-brands).
- **İzin penceresi açılmıyor.** Telefonun kilidini açın, bilgisayardaki uygulamayı başlatın ve veri kablosunu çıkarıp yeniden takın. «Ready» veya `device` görünüyorsa devam edebilirsiniz.
- **ADB, `unauthorized` gösteriyor.** Telefondaki izin penceresinde «İzin ver»e dokunun. Hâlâ yetkisiz görünüyorsa geliştirici seçeneklerinde «USB hata ayıklama yetkilerini iptal et»e dokunun. Bu işlem tüm bilgisayarların izin kayıtlarını siler. Yeniden bağlayıp tekrar «İzin ver»e dokunun.
- **Bilgisayar telefonu algılamıyor.** Veri aktarımını destekleyen başka bir USB kablosu deneyin veya kabloyu doğrudan bilgisayarın başka bir USB girişine takın. Cihaz yine bulunamıyorsa [USB sürücülerini ve izinleri kontrol edin](open-wireless-debugging.md#computer-usb-problems).
