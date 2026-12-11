<a id="tutorial-open-wireless-debugging"></a>

# Bilgisayarla kablosuz hata ayıklamayı açma (Android 5.0 ve üzeri)

Open Wireless Debugging ve USB veri kablosuyla ADB destekleyen Android 5.0 ve üzeri telefonlarda sabit port 5555’i açın. Ardından adb toolbox ile bağlanın.

[README](../../../README.md) · [Yardım merkezi](README.md) · [Sık sorulan sorular](FAQ.md) · [Kılavuzlar](tutorials.md) · [Languages](../README.md)

## Kılavuzun içeriği

- [Başlamadan önce](#preparation-title)
- [Uygulamayı indirip arşivden çıkarın](#download)
- [Telefonda USB hata ayıklamayı açın](#prepare-phone)
- [Bilgisayarda kablosuz hata ayıklamayı açın](#run-tool)
- [adb toolbox ile telefona bağlanın](#connect-in-adb-toolbox)
  - [Kendi telefonunuza bağlanma](#connect-own-phone)
  - [Başka bir telefona bağlanma](#connect-another-phone)
- [Bağlantıyı kontrol edin](#connection-check)
- [Sık sorulan sorular](#common-problems)
  - [Bilgisayar uygulamayı açamıyor veya telefonu algılamıyor](#computer-usb-problems)
  - [Kablosuz hata ayıklama açılamıyor](#enable-problems)
  - [Etkinleştirme başarılı ama bağlanmıyor veya bağlantı kopuyor](#connection-problems)
  - [Özel cihazlar](#device-debugging-restrictions)

Önce telefonu USB veri kablosuyla bilgisayara bağlayın. Open Wireless Debugging ile ADB portu `5555`'i açın. Kabloyu çıkardıktan sonra adb toolbox'tan telefona bağlanabilirsiniz. Telefon Android 5.0 veya üzerini kullanmalı, ADB'yi desteklemeli ve USB hata ayıklama açılabilmelidir.

1. [Bilgisayarınıza uygun sürümü seçin](#download), Open Wireless Debugging'i indirip arşivden çıkarın.

   [GitHub'dan v1.0.6 indir](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [GitHub projesini görüntüle](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Telefonu USB veri kablosuyla bağlayın, [USB hata ayıklamayı açıp bilgisayara izin verin](#prepare-phone).

3. «USB devices» listesinde «Ready» göründükten sonra telefonu işaretleyip «Enable wireless debugging»e tıklayın. Uygulama etkinleştirmenin başarılı olduğunu gösterince kabloyu çıkarın.

4. adb toolbox'ta [kendi telefonunuza bağlanma](#connect-own-phone) veya [başka bir telefona bağlanma](#connect-another-phone) adımlarını seçin. Port olarak `5555` girin.


adb toolbox, Android 7.0 veya üzerini gerektirir. Android 5 veya 6 kullanan bir telefona bağlanmak için adb toolbox'ı başka bir telefona yükleyip [uzaktan bağlantı adımlarını](#connect-another-phone) izleyin.

<a id="preparation-title"></a>

## Başlamadan önce

- Bir bilgisayar ve dosya aktarabilen bir USB veri kablosu hazırlayın.
- Telefonun kilidini açık tutun ve USB hata ayıklama izin penceresine dikkat edin.

<a id="download"></a>

## Uygulamayı indirip arşivden çıkarın

1. Windows için x64'ü seçin. Mac'te çipe göre Apple çipli veya Intel işlemcili sürümü, Linux'ta işlemciye göre x64 veya ARM64'ü seçin. İndirdikten sonra ZIP veya .tar.xz paketindeki tüm dosyaları aynı klasöre çıkarın.


[GitHub'dan v1.0.6 indir](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [GitHub projesini görüntüle](https://github.com/jarhot1992/adb-usb-to-wifi)

Resmî siteden v1.0.6 indir

- [Windows x64 indir](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Windows 10 veya 11 kullanan x64 bilgisayarlar için. Windows 11 ARM64’te x64 uyumluluk modunda çalıştırmayı deneyin. · 17.0 MiB

  Arşivden çıkardıktan sonra açın: `Open Wireless Debugging.exe`

- [macOS (Apple çipli) indir](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — macOS 12 veya üzerini kullanan Apple çipli Mac’ler için. · 13.6 MiB

  Arşivden çıkardıktan sonra açın: `Open Wireless Debugging.app`

- [macOS (Intel) indir](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — macOS 12 veya üzerini kullanan Intel Mac’ler için. · 14.8 MiB

  Arşivden çıkardıktan sonra açın: `Open Wireless Debugging.app`

- [Linux x64 indir](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Linux masaüstü ortamı, GTK 3 ve USB cihazlarına erişim izni gerekir. · 10.5 MiB

  Arşivden çıkardıktan sonra açın: `open-wireless-debugging`

- [Linux ARM64 indir](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Linux masaüstü ortamı, GTK 3 ve USB cihazlarına erişim izni gerekir. · 9.2 MiB

  Arşivden çıkardıktan sonra açın: `open-wireless-debugging`

<a id="prepare-phone"></a>

## Telefonda USB hata ayıklamayı açın

1. «Ayarlar → Telefon hakkında» bölümünde «Derleme numarası»nı (Build number) bulun. Bazı telefonlarda «Yapım numarası» olarak geçer. Samsung Galaxy'de genellikle «Telefon hakkında → Yazılım bilgileri → Yapım numarası» yolundadır. Bulamazsanız ayarlarda «Derleme numarası»nı arayın.

   ![«Derleme numarası» (Build number), Telefon hakkında sayfasının altındadır.](../assets/tutorials/t2.webp)

   «Derleme numarası» (Build number), Telefon hakkında sayfasının altındadır.

2. «Derleme numarası»na art arda yedi kez dokunun. İstendiğinde ekran kilidi PIN'ini veya şifresini girin. «Artık bir geliştiricisiniz» ya da benzer bir mesaj gördüğünüzde ayarlara dönebilirsiniz.

3. «Ayarlar»a dönüp «Geliştirici seçenekleri»ni (Developer options) açın. Genellikle «Sistem» bölümündedir; ayarlarda doğrudan da arayabilirsiniz.

   ![«Sistem» bölümünde «Geliştirici seçenekleri»ni (Developer options) açın.](../assets/tutorials/t3.webp)

   «Sistem» bölümünde «Geliştirici seçenekleri»ni (Developer options) açın.

4. Aşağı kaydırıp «Hata ayıklama» bölümünü bulun ve «USB hata ayıklama»yı (USB debugging) açın. Onay penceresi açıldığında «Tamam»a dokunun.

   ![Geliştirici seçeneklerindeki «USB hata ayıklama» (USB debugging) anahtarı açık.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Geliştirici seçeneklerindeki «USB hata ayıklama» (USB debugging) anahtarı açık.

5. Telefonun kilidini açıp veri aktarımını destekleyen USB kablosuyla bilgisayara bağlayın. Bilgisayarda arşivden çıkardığınız Open Wireless Debugging'i açın.

6. Telefonda bilgisayarın RSA anahtar parmak izini gösteren «USB hata ayıklamasına izin verilsin mi?» penceresi açıldığında bunun az önce bağladığınız bilgisayar olduğunu doğrulayıp «İzin ver»e dokunun.

   Bu bilgisayara daha önce izin verdiyseniz telefon tekrar sormayabilir. Telefon listede yoksa veya hâlâ izin isteniyorsa [bilgisayar telefonu algılamadığında yapılacak kontrolleri](#computer-usb-problems) izleyin.


- Henüz bağlanmadıysa [USB iznini ve bağlantı durumunu kontrol edebilirsiniz](usb-debugging.md#connection-check).
- USB hata ayıklama anahtarını bulamıyorsanız veya griyse [markaya göre hata ayıklama ayarlarını bulun](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Bilgisayarda kablosuz hata ayıklamayı açın

1. Arşivden çıkardığınız klasörde uygulamayı başlatın. Windows'ta `Open Wireless Debugging.exe`, macOS'ta `Open Wireless Debugging.app`, Linux'ta `open-wireless-debugging` dosyasını çalıştırın. Telefondaki izin adımları için [USB hata ayıklamayı açıp bilgisayara izin verme](#prepare-phone) bölümünü izleyin.

   ![Uygulama USB bağlantısını beklerken «Plug in your Android device» gösterir.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   Uygulama USB bağlantısını beklerken «Plug in your Android device» gösterir.

2. «USB devices» (USB cihazları) listesinde telefonu bulun. «Ready» (Hazır) görünmesini bekleyin, telefonu işaretleyip «Enable wireless debugging»e (Kablosuz hata ayıklamayı aç) tıklayın. Birden fazla telefon bağlıysa yalnızca kablosuz hata ayıklamayı açmak istediğiniz telefonları işaretleyin.

   Telefon «Ready» durumuna gelmiyorsa [bilgisayar telefonu algılamadığında yapılacak kontrolleri](#computer-usb-problems) izleyin.

   ![Telefonu işaretledikten sonra sağ alttaki «Enable wireless debugging»e tıklayın.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Telefonu işaretledikten sonra sağ alttaki «Enable wireless debugging»e tıklayın.

3. «Enabling…» görünürken veri kablosunu çıkarmayın. Bilgisayarda işlemin başarıyla tamamlandığını görene kadar bekleyin.

   ![«Enabling…», kablosuz hata ayıklamanın açılmakta olduğunu gösterir.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   «Enabling…», kablosuz hata ayıklamanın açılmakta olduğunu gösterir.

4. Telefonun yanında yeşil «Wireless debugging is on» mesajı göründüğünde veri kablosunu çıkarabilirsiniz. Bazı sürümlerde «Wireless debugging enabled» yazar.

   Ardından adb toolbox ile [kendi telefonunuza](#connect-own-phone) veya [başka bir telefona](#connect-another-phone) bağlanın.

   ![Telefonun IP adresi ve portu yeşil mesajın altında görünür.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   Telefonun IP adresi ve portu yeşil mesajın altında görünür.


<a id="connect-in-adb-toolbox"></a>

## adb toolbox ile telefona bağlanın


<a id="connect-own-phone"></a>

### Kendi telefonunuza bağlanma

1. Kablosuz hata ayıklamayı az önce açtığınız telefonda adb toolbox'ı açın. «Cihazlar» sayfasında «Yeni cihaz ekle»ye dokunup «Yerel bağlantı»yı seçin.

2. «Evrensel yöntem»i seçip «Devam et»e dokunun. «Yeni başlayanlar rehberi» açılırsa «Tamam»a dokunup sayfanın başına kaydırın. «Eşleştirme kodu» (Pairing code) anahtarını kapatın.

3. IP adresine `127.0.0.1`, bağlantı portuna `5555` yazıp «Bağlan»a dokunun. Kendi telefonunuza bağlanırken Wi-Fi'yi açmanız gerekmez.


<a id="connect-another-phone"></a>

### Başka bir telefona bağlanma

1. Önce iki telefonu aynı Wi-Fi ağına bağlayın.

2. Bilgisayar uygulamasından diğer telefonun IP adresini not edin. Görünmüyorsa o telefonun Wi-Fi ayarlarından IP adresine bakın.

3. Kendi telefonunuzda adb toolbox'ı açın. «Cihazlar» sayfasında «Yeni cihaz ekle»ye dokunup «Uzaktan bağlantı»yı seçin.

4. «Evrensel yöntem»i seçip «Devam et»e dokunun. «Yeni başlayanlar rehberi» açılırsa «Tamam»a dokunup sayfanın başına kaydırın. «Eşleştirme kodu» (Pairing code) anahtarını kapatın.

5. «IP adresi veya alan adı» (IP address or domain) alanına not ettiğiniz IP'yi, «Bağlantı portu»na (Connection port) `5555` girin. «Bağlan»a (Connect) dokunun. Görseldeki `192.0.2.10:5555` bir örnektir; bağlanmak istediğiniz telefonun gerçek IP adresini kullanın.

   ![Diğer telefonun IP adresini girin. Bağlantı portuna 5555 yazın.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Diğer telefonun IP adresini girin. Bağlantı portuna 5555 yazın.


<a id="connection-check"></a>

## Bağlantıyı kontrol edin

1. adb toolbox'ın «Cihazlar» sayfasına dönüp telefonun «Bağlandı» durumunda olduğunu doğrulayın.

2. Telefon adının sağındaki dişliye, ardından «Bu cihazı seç»e dokunun. «Cihaz seçildi» mesajından sonra terminali açın.

3. «Terminal»i açın. «Cihaz listesi»nde bu cihazın adını taşıyan terminal kartına dokunun. Cihazın terminali zaten açıksa ilgili sekmeye geçin. `pwd` yazıp gönderin. Tek başına `/` dâhil bir klasör yolu görünüyorsa bu cihazın terminali yanıt veriyordur.

   Komut sonuç vermiyorsa [bağlantı var ama komut çalışmıyor](FAQ.md#faq-command-not-working) adımlarını izleyin.


<a id="common-problems"></a>

## Sık sorulan sorular


<a id="computer-usb-problems"></a>

### Bilgisayar uygulamayı açamıyor veya telefonu algılamıyor

#### Mac, geliştiricinin doğrulanamadığını söylüyor

1. Önce uygulamayı açmayı deneyin. Ardından «Sistem Ayarları → Gizlilik ve Güvenlik» bölümünde «Yine de Aç»a tıklayıp onaylayın. Kurum tarafından yönetilen Mac için yöneticinize başvurabilirsiniz.

- [Apple'ın uygulama açma açıklaması](https://support.apple.com/102445)

#### Telefon listede yok veya USB hata ayıklamaya izin verilmesi isteniyor

1. Önce telefonun kilidini açın ve USB hata ayıklamanın açık olduğunu doğrulayın. «USB hata ayıklamasına izin ver» penceresi açılırsa «İzin ver»e dokunun.
2. Telefon hâlâ listede yoksa veri kablosunu çıkarıp takın. Dosya aktarabilen başka bir kablo veya başka bir USB girişi de deneyebilirsiniz.


#### Windows telefonu hâlâ algılamıyor veya Linux USB izni olmadığını söylüyor

1. Windows'ta [telefon üreticisinin USB sürücüsünü](https://developer.android.com/studio/run/oem-usb) yükleyin. ARM tabanlı Windows, ARM64 destekli bir sürücü gerektirir.
2. Linux'ta USB izni hatası alırsanız [Android'in USB hata ayıklama kurulum adımlarını](https://developer.android.com/studio/run/device#setting-up) izleyerek bilgisayardaki mevcut hesaba USB erişimi verin.
3. Sürücüyü yükledikten veya izinleri ayarladıktan sonra veri kablosunu çıkarıp takın ve uygulamayı yeniden açın.


#### Cihaz listesi sürekli yenileniyor veya telefon aniden listeden kayboluyor

1. Bilgisayarda başka telefon hata ayıklama araçları açıksa bunları kapatıp Open Wireless Debugging'i yeniden açın. Telefonun bağlantısı hâlâ tekrar tekrar kopuyorsa bilgisayardaki hata ayıklama araçlarının güncel olup olmadığını kontrol edin.


<a id="samsung-older-adb-detection"></a>

#### Bilgisayardaki eski ADB, Samsung telefonu algılamıyor

1. Bilgisayardaki hata ayıklama aracı ADB içeriyorsa önce aracı güncelleyip tekrar deneyin. Google Platform-Tools'u ayrıca yüklediyseniz 36.0.2 veya üzeri bir sürüme güncelleyin.

- [Google Platform-Tools sürüm notları](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Kablosuz hata ayıklama açılamıyor

#### Etkinleştirme düğmesine tıklanamıyor

1. «Enabling…» görünüyorsa işlemin tamamlanmasını bekleyin. Düğme hâlâ kullanılamıyorsa «Ready» durumundaki bir telefonu işaretlediğinizi doğrulayın.


#### Etkinleştirme düğmesine tıkladıktan sonra işlem başarısız oldu

1. Önce cihazın yanındaki hataya bakın. Yetkilendirme isteniyorsa telefonda «İzin ver»e dokunun. Bağlantının koptuğu belirtiliyorsa veri kablosunu çıkarıp takın.
2. Ardından cihazın yanındaki «Retry»a (Yeniden dene) tıklayın. Birden fazla telefonda işlem başarısızsa «Retry failed devices» (Başarısız cihazları yeniden dene) ile hepsini tekrar deneyin.
3. Android 11 veya üzeri telefonun ayarlarında «Kablosuz hata ayıklama» anahtarı varsa [doğrudan telefonda eşleştirme](local-connection.md) de yapabilirsiniz.


<a id="connection-problems"></a>

### Etkinleştirme başarılı ama bağlanmıyor veya bağlantı kopuyor

#### Bilgisayarda işlem başarılı görünüyor ama adb toolbox bağlanamıyor

1. Kendi telefonunuza bağlanıyorsanız [yerel bağlantı adımlarından](#connect-own-phone) adresi ve portu kontrol edin. «Eşleştirme kodu»nun kapalı olduğundan emin olun.
2. Başka bir telefona bağlanıyorsanız [uzaktan bağlantı adımlarından](#connect-another-phone) o telefonun IP adresini ve portunu kontrol edin. İki telefon aynı Wi-Fi ağına bağlı olmalıdır. Misafir Wi-Fi ağları bazen cihazlar arası bağlantıyı engeller.


<a id="after-restart"></a>

#### Telefon yeniden başlatıldı veya Wi-Fi ağı değişti

1. Telefon yeniden başlatıldığında genellikle USB veri kablosuyla tekrar bilgisayara bağlayıp aynı uygulamayla [kablosuz hata ayıklamayı yeniden açmanız](#run-tool) gerekir.
2. Yalnızca Wi-Fi ağı değiştiyse önce iki telefonu aynı ağa bağlayın. Ardından diğer telefonun yeni IP adresi ve önceki portla yeniden bağlanın. Sabit port hâlâ açıksa bilgisayarla tekrar açmanız gerekmez.


<a id="device-debugging-restrictions"></a>

### Özel cihazlar

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Chromebook güncellendikten sonra «Android uygulamaları geliştir» bulunamıyor

1. «Ayarlar → ChromeOS hakkında» bölümünde sistem güncellemelerini kontrol edin. Ardından Linux geliştirme ortamı ayarlarında «Android uygulamaları geliştir»i arayın.


<a id="managed-chromebook-adb"></a>

#### Okul veya şirket tarafından yönetilen Chromebook'ta ADB açılamıyor

1. Chromebook okul veya şirket tarafından yönetiliyorsa yöneticinize ADB hata ayıklamayı açıp açamayacağınızı sorun.

- [ChromeOS ADB hata ayıklama kısıtlamaları](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Başka bir bilgisayar Chromebook'u USB üzerinden bulamıyor

1. Destek listesinden Chromebook modelinizin USB hata ayıklamayı destekleyip desteklemediğine ve kablonun hangi girişe takılması gerektiğine bakın. Ağ bağlantısına geçmeniz gerekiyorsa ChromeOS ağ üzerinden hata ayıklama adımlarını izleyin.

- [Chromium USB hata ayıklama model ve giriş listesi](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [ChromeOS ağ üzerinden hata ayıklama adımları](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### Bilgisayar Waydroid'e bağlanıyor ama telefon bağlanmıyor

1. Waydroid'in varsayılan ağında telefon, gösterilen IP adresine doğrudan erişemez. Waydroid'in çalıştığı Linux bilgisayarda [Waydroid'in resmî adımlarını](https://docs.waydro.id/faq/using-adb-with-waydroid) izleyerek bağlanın.

- [Waydroid resmî ADB bağlantı adımları](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Hata ayıklama anahtarını bulamıyorsanız veya eşleştirme koduyla bağlanamıyorsanız modelinize göre [cihazların hata ayıklama kısıtlamalarını](device-debugging-restrictions.md) kontrol edin.
- Bağlantı kurulmuş ama komut çalıştırırken izin hatası alıyorsanız [Permission denied hatasını giderme](FAQ.md#faq-permission-denied) adımlarını izleyin.
