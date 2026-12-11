<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Cihazlara göre hata ayıklama kısıtlamaları

Android modeline veya görünen mesaja göre çözüm adımlarını bulun: USB ya da kablosuz hata ayıklama bulunamıyor, eşleştirme sonrası bağlanmıyor, bağlantı kopuyor veya izin hatası alınıyor.

[README](../../../README.md) · [Yardım merkezi](README.md) · [Sık sorulan sorular](FAQ.md) · [Kılavuzlar](tutorials.md) · [Languages](../README.md)

## Kılavuzun içeriği

- [Modele göre bulun](#device-brands)
  - [Marka seçin](#choose-debugging-brand)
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
  - [Sistem seçin](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Kablosuz eşleştirme başarısız oluyor](#wireless-pairing)
  - [«Kablosuz hata ayıklama» bulunamıyor](#wireless-setting-missing)
  - [Eşleştirme hizmeti araması bitmiyor](#pairing-service-search)
  - [Telefonda eşleştirme kodu var ama bildirim gelmiyor](#pairing-notification-missing)
  - [Eşleştirme kodu geçersiz veya girildikten hemen sonra işlem başarısız oluyor](#pairing-code-fails)
- [Kopan bağlantıyı yeniden kurma](#reconnect-adb)
  - [Ekran kilitlenince veya uygulama arka plana geçince bağlantı kopuyor](#adb-background-disconnect)
  - [Wi-Fi ağı değişti veya telefon yeniden başlatıldı](#adb-reconnect-after-network)
  - [Eşleştirilmiş görünüyor ama bağlanmıyor](#adb-paired-no-connection)
- [ADB izinleri kısıtlı](#adb-permissions)
  - [Hata ayıklama anahtarı gri veya açılmıyor](#debugging-switch-blocked)
  - [Bağlı olduğu hâlde işlemler izin hatası veriyor](#adb-operation-denied)
  - [Bazı dosyalar okunamıyor veya ekran görüntüsü siyah](#adb-files-and-screenshots)
  - [APK yüklenemiyor veya güncellenemiyor](#adb-apk-installation)
    - [İmzalar eşleşmiyor](#apk-signature-mismatch)
    - [Sistem sürümü uyumlu değil](#apk-android-version)
    - [Kurulum paketi eksik](#apk-missing-split)
    - [Eski sürüm mevcut sürümün üzerine yüklenemiyor](#apk-version-downgrade)
    - [Kurulum doğrulanamadı](#apk-verification-failed)
    - [Kurulum onayı iptal edildi](#apk-install-confirmation-cancelled)
- [USB hata ayıklama kesiliyor](#usb-debugging)
  - [«USB hata ayıklamasına izin ver» istemi görünmüyor](#usb-authorization-missing)
  - [Ekran kilitlenince yalnızca şarj oluyor](#usb-locked-charge-only)
  - [USB kullanımını değiştirince bağlantı kopuyor](#usb-mode-disconnect)

USB hata ayıklama veya kablosuz hata ayıklama anahtarını bulamıyorsanız telefon ya da tabletinizin [marka açıklamasına](#device-brands) bakın. Bağlanamıyorsanız [kablosuz eşleştirme sorunlarını giderme](#wireless-pairing) adımlarını izleyin. Bağlandıktan sonra [sık sık bağlantı kopuyorsa](#reconnect-adb) veya [izin hatası alıyorsanız](#adb-permissions) doğrudan ilgili çözüm adımlarına geçebilirsiniz.

<a id="device-brands"></a>

## Modele göre bulun


<a id="choose-debugging-brand"></a>

### Marka seçin

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### Fire tablette USB hata ayıklama açık ama bilgisayar tableti bulamıyor

Fire OS 7 kullanılıyor ve USB kullanımı «Kamera» (PTP) veya başka bir moda ayarlı.

1. Bildirim alanını aşağı çekin. USB bildirimine dokunup «Dosya aktarımı»nı seçin. Bildirim yoksa «Ayarlar → Cihaz seçenekleri → Geliştirici seçenekleri → USB bilgisayar bağlantısı»ndan değiştirin.
2. «USB hata ayıklamasına izin ver» penceresi açıldığında kendi bilgisayarınız olduğunu doğrulayıp izin verin.

- [Amazon Fire tablet ADB bağlantı açıklaması](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### Yandaki girişe aksesuar bağlayınca bilgisayar telefonu algılamıyor

İki USB-C girişi aynı anda kullanıldığında genellikle yandaki giriş önceliklidir. Alttaki girişin işlevleri kısıtlanabilir.

1. Önce yandaki USB-C aksesuarını çıkarın. Yalnızca alttan bilgisayara bağlı veri kablosu kalsın.
2. Bilgisayarın cihaz listesinde telefonun görünüp görünmediğine bakın.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [ASUS çift USB-C girişi açıklaması](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Derleme numarasına dokunmak işe yaramıyor, «Geliştirici seçenekleri» açılmıyor

Android 14, sistem sürümü 2.4.8.

1. Bigme uygulama mağazasında «Sistem → Ayarlar»ı bulun ve «Ayarlar» uygulamasını güncelleyin.
2. Güncellemeden sonra «Telefon hakkında»ya dönüp derleme numarasına tekrar dokunun. «Geliştirici seçenekleri»nin görünüp görünmediğine bakın.

- Bigme HiBreak Pro

- [HiBreak Pro sistem özellikleri](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### adb toolbox'tan çıkar çıkmaz eşleştirme araması duruyor

Android 14, donanım yazılımı 3.0.6 kullanılıyor ve ayarlarda «Arka planda uygulama yenileme» (Background App Refresh) bulunuyor.

1. «Ayarlar → Arka planda uygulama yenileme» bölümünde adb toolbox'ın arka planda çalışmasına izin verin. adb toolbox'ı açıp yeniden eşleştirin.

- Bigme HiBreak Pro Color

- [HiBreak Pro Color sistem özellikleri](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### Okuyucu uykuya geçince Wi-Fi bağlantısı kopuyor

Android 12.

1. «Ayarlar → Güç» bölümünde uykuya geçtikten sonra ağın kesilmesine kadar geçen süreyi uzatın. Hata ayıklama sırasında ekranı açık da tutabilirsiniz.
2. Okuyucuyu uyandırın. Wi-Fi'nin bağlı ve «Kablosuz hata ayıklama»nın açık olduğunu doğrulayıp adb toolbox ile bağlanın.

- Note Air3 C

- [BOOX güç ve uyku ayarları](https://help.boox.com/653d4/bf180/f6bee)
- [BOOX resmî sistem özellikleri](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### Ayarlardan dönünce adb toolbox yeniden başlıyor

Android 15, FP5.VT2P.C.089'dan eski sistem sürümü.

1. «Ayarlar → Sistem → Sistem güncellemesi»nden FP5.VT2P.C.089 veya üzeri sürümü yükleyin.
2. Telefon yeniden başlatıldıktan sonra adb toolbox'ta yeniden eşleştirin.

- Fairphone 5

- [Fairphone 5 sürüm notları](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Kablosuz hata ayıklama için 6 GHz Wi-Fi ağına bağlanılamıyor

Fairphone 5, üreticinin Android 15 sistemini kullanıyor ve sürümü FP5.VT31.C.114'ten eski. Bu sorun FP5.VT31.C.114 sürümünde düzeltilmiştir.

1. Önce iki cihazı aynı güvenilir 2,4 GHz veya 5 GHz Wi-Fi ağına bağlayın. Ardından yeniden eşleştirin.
2. 6 GHz gerekiyorsa «Ayarlar → Sistem → Sistem güncellemesi»nden FP5.VT31.C.114 veya üzeri sürümü yükleyin.

- [Fairphone 5 6 GHz Wi-Fi düzeltmesi](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### USB hata ayıklama açık ama telefon yalnızca şarj oluyor

/e/OS 4.2 kullanılıyor ve «Trust» bölümündeki «USB'yi kısıtla» ayarı USB bağlantılarını her zaman reddedecek şekilde ayarlı.

1. «Ayarlar → Güvenlik ve gizlilik → Diğer güvenlik ve gizlilik ayarları → Trust» bölümünde «USB'yi kısıtla»yı (Restrict USB) kontrol edin.
2. Kendi telefonunuzsa ayarı geçici olarak yalnızca kilit açıkken USB bağlantısına izin verecek şekilde değiştirebilirsiniz. Kilidi açtıktan sonra bilgisayarın telefonu algılayıp algılamadığına bakın. Hata ayıklama bittiğinde eski ayarı geri yükleyin.

- Fairphone 5

- [Fairphone 5 /e/OS sürüm desteği](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### «Dosya aktarımı» seçili ama USB hata ayıklama izin istemi gelmiyor

Android 15.

1. «Geliştirici seçenekleri → Varsayılan USB yapılandırması»nı açıp «Veri aktarımı yok»u seçin.
2. Telefonun kilidini açık tutun. «USB hata ayıklamasına izin ver» istemi görünce kendi bilgisayarınız olduğunu doğrulayıp izin verin.

- Fairphone 6（The Fairphone Gen. 6）

- [Fairphone 6 desteklenen Android sürümleri](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### Belleği temizledikten sonra eşleştirme bildirimi kayboldu

au sürümü, Android 16.

1. adb toolbox'ı yeniden açıp eşleştirmeyi başlatın.
2. Eşleştirme kodunu girmeden önce «メモリクリーナー»ya (bellek temizleyici) dokunmayın.

- arrows We2

- [arrows We2 kullanım kılavuzu](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### Ekran Fastboot mode'da kaldı, ADB telefonu bulamıyor

1. Ses tuşlarıyla «Start»ı seçip güç tuşuyla onaylayın.
2. Android açıldıktan sonra telefonun kilidini açın. Hata ayıklama anahtarlarını yeniden kontrol edip bağlanın.

- [Android Fastboot modu açıklaması](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### Ekstrem pil tasarrufu açıkken eşleştirme bildirimi gelmiyor

Ekstrem pil tasarrufunu destekleyen Pixel 3 veya üzeri modeller.

1. «Ayarlar → Pil → Pil tasarrufu → Ekstrem pil tasarrufu»nu açın.
2. Çalışmaya devam etmesine izin verilen uygulamalarda adb toolbox'ı seçip eşleştirmeyi başlatın.

- [Pixel ekstrem pil tasarrufu ayarları](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### Eşleştirme bildirimine dokununca klavye hemen kayboluyor

Telefon Android 14 kullanıyor ve Edge Gestures yüklü.

1. Önce Edge Gestures'ı duraklatın. Ardından adb toolbox'ın eşleştirme bildirimini genişletip giriş alanına dokunun ve altı haneli kodu girin.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### Wi-Fi 7'ye bağlıyken eşleştirme kodunu girince işlem başarısız oluyor

Android 15, Wi-Fi 7 aynı anda 5 GHz ve 6 GHz bantlarını kullanıyor.

1. Telefonu aynı yönlendiricinin güvenilir 2,4 GHz ağına bağlayın. Başka bir cihazla eşleştiriyorsanız onu da bu ağa bağlayın.
2. Telefonda yeni bir eşleştirme kodu penceresi açın. Yeni altı haneli kodla eşleştirin.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### Telefon eşleştirilmiş görünüyor ama bağlantı kurulamıyor

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. «Ayarlar → Telefon hakkında» bölümünden derleme numarasını doğrulayın.
2. Bu sürüm kullanılıyorsa önce mevcut sistem güncellemesini yükleyin, ardından yeniden eşleştirin.

- [Android 17 QPR1 Beta 4 sürüm notları](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Wi-Fi hızlı ayar düğmesine dokununca hata ayıklama bağlantısı kopuyor

Android 17 (CP3A.261005.005). Wi-Fi anahtarı açık olsa bile telefon önceki ağdan ayrılmış olabilir.

1. Ağ listesini açmak için Wi-Fi hızlı ayar düğmesini basılı tutun.
2. Daha önce hata ayıklama için kullandığınız güvenilir Wi-Fi ağına yeniden bağlanın. «Bağlandı» yazısını gördükten sonra adresi kontrol etmek için «Kablosuz hata ayıklama»ya dönün.

- Google Pixel 10a

- [Pixel Wi-Fi bağlantı ayarları](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Onarım moduna girince eski uygulamalar veya dosyalar bulunamıyor

Pixel onarım modunu destekliyor ve Android 14'ün Aralık 2023 güncellemesi veya daha yenisi yüklü.

1. Onarım bitince cihaz sahibi «Ayarlar → Sistem → Onarım modu»ndan çıkmalı ve istendiğinde kimliğini doğrulamalıdır.
2. Telefonun yeniden başlamasını bekleyin. Ardından adb toolbox'ı açıp eski uygulama veya dosyaları kontrol edin.

- [Pixel onarım modu açıklaması](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### 32 bit APK yüklenemiyor

Bu iki Pixel modeli, fabrikada yüklü Android 13'ten itibaren yalnızca 64 bit uygulamaları destekler. 32 bit APK yüklerken INSTALL_FAILED_NO_MATCHING_ABIS görebilirsiniz.

1. Uygulama yayıncısından 64 bit sürümü alıp yükleyin.

- Google Pixel 7
- Google Pixel 7 Pro

- [Android 64 bit uygulama uyumluluğu açıklaması](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### USB girişinde sıvı veya yabancı madde uyarısı var, bilgisayar telefonu bulamıyor

1. USB kablosunu çıkarın. Giriş ıslaksa telefonu kapatıp oda sıcaklığında kurumaya bırakın.
2. Sistem USB girişinin kullanılabileceğini belirttikten sonra bilgisayara yeniden bağlayın.

- [Pixel USB girişi uyarılarını giderme](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Ekran kilitliyken yeni USB bağlantısı kurulamıyor

Android 16 veya üzeri kullanılıyor ve Gelişmiş Koruma'da «USB koruması» açık.

1. Telefonun kilidini açıp kendi bilgisayarınıza bağlayın.

- [Pixel modelleri ve çıkış tarihleri](https://support.google.com/pixelphone/answer/15738422)
- [USB korumasını destekleyen Android sürümleri](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [USB koruması](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### «Telefon hakkında» bölümünde dokunulabilecek derleme numarası bulunamıyor

Hisense'in orijinal Android 11 sistemi.

1. «Ayarlar → Telefon hakkında» bölümünü açın. Geliştirici modu mesajı görünene kadar «Çekirdek sürümü»ne art arda dokunun.
2. Ayarlara dönüp «Geliştirici seçenekleri»nde hata ayıklama anahtarını arayın.

- Hisense A9（HLTE556N）


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### «Çocuğum kullanıyor» açıldıktan sonra geliştirici seçenekleri bulunamıyor

Magic UI 4–6 veya MagicOS 7–11 kullanılıyor. «Dijital Denge»nin telefon ya da tablet sürümünde çocuk modu açık.

1. Ayarlarda telefonun veya tabletin «Dijital Denge» bölümünü açıp çocuk modunun etkin olup olmadığına bakın.
2. Hata ayıklamaya izin verilip verilmediğini ebeveyne sorun. Bu korumanın açık kalması gerekiyorsa hata ayıklamaya izin verilen başka bir cihaz kullanın.

- [HONOR çocuk modunda ADB kısıtlamaları ve ilgili sistem sürümleri](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [HONOR Digital Balance cihaz kısıtlamaları](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### Geliştirici seçeneklerinde «Kablosuz hata ayıklama» yok

HONOR 50, Magic UI 5.0 veya HONOR X30, Magic UI 6.1 (Android 12) kullanıyor.

1. «Ayarlar → Telefon hakkında» bölümünden sistem sürümünü doğrulayın. HONOR 50'de «Sistem ve güncellemeler → Yazılım güncellemesi»nden MagicOS 7.0 veya daha yeni sürüm sunulup sunulmadığını kontrol edebilirsiniz.
2. Güncellemeden sonra da anahtar yoksa [bilgisayarla kablosuz hata ayıklamayı açabilirsiniz](open-wireless-debugging.md).

- HONOR 50 5G（荣耀 50）
- HONOR X30（荣耀 X30）


<a id="honor-70-wireless-auth-retry"></a>

##### Cihaz eşleştirildi ama ilk bağlantı yetkisiz görünüyor

Android 14 kullanılıyor ve otomatik bulunan adresle bağlanılıyor.

1. «Eşleştirilen cihazlar»da kaydın hâlâ bulunduğunu doğrulayın. «Kablosuz hata ayıklama»ya dönüp güncel IP adresini ve bağlantı portunu not edin.
2. Adresi ve portu adb toolbox'a elle girin. İlk denemede yetkilendirme hatası alırsanız aynı bilgilerle bir kez daha bağlanın.
3. Yine bağlanamıyorsanız [bilgisayarla kablosuz hata ayıklamayı açıp](open-wireless-debugging.md) sabit port üzerinden bağlanabilirsiniz.

- HONOR 70（荣耀 70，FNE-AN00）


<a id="honor-stay-connected-while-asleep"></a>

##### Ekran kapanınca bağlantı ve Wi-Fi kesiliyor

Magic UI 4–6 veya MagicOS 7–11 kullanılıyor ve sistemde «Uyku modundayken bağlı kal» seçeneği bulunuyor.

1. Ayarlarda «Uyku modundayken bağlı kal»ı arayıp açın. adb toolbox'a dönüp yeniden bağlanın.

- [HONOR Wi-Fi bağlantı kopması ayarları ve ilgili sistem sürümleri](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [HONOR uyku modunda ağ bağlantısı açıklaması](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### Ekran kapanınca veya uygulama arka plana geçince sistem uygulamayı kapatıyor

MagicOS'ta «Uygulama başlatma» bulunuyor ve adb toolbox hâlâ sistem tarafından otomatik yönetiliyor.

1. Ayarlarda «Uygulama başlatma»yı arayın. adb toolbox'ı bulup «Otomatik yönet»i kapatın.
2. «Arka planda çalıştır»ı açın. adb toolbox'ı yeniden açıp ekranı kilitleyerek tekrar deneyin.

- [HONOR uygulamaların arka planda çalışması açıklaması](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Yeniden başlatma sonrası kablosuz hata ayıklama açık görünüyor ama bağlanmıyor

MagicOS 11 (Android 17).

1. Telefonun kilidini açın. Daha önce hata ayıklama için kullandığınız güvenilir Wi-Fi ağına bağlanın.
2. «Geliştirici seçenekleri → Kablosuz hata ayıklama» bölümüne girip anahtarı kapatın ve yeniden açın. adb toolbox'a dönüp sayfadaki güncel adres ve portla yeniden bağlanın.

- HONOR Magic8 Pro（BKQ-N49）

- [HONOR Magic8 Pro model ve güncelleme açıklaması](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Onarım moduna girince eski veriler bulunamıyor

Onarım modunu destekleyen Magic UI veya MagicOS'ta cihaz sahibinin kişisel verileri onarım süresince gizlenir.

1. Onarım bitince cihaz sahibi «My HONOR → Hizmetler → Diğer → Cihaz onarımı → Onarım modu» yolunu açmalıdır.
2. Onarım sırasında oluşturulan yeni dosyaları saklamak istiyorsanız önce yedekleyin. Onarım modunu kapatıp ekran kilidi şifresini girin. Ardından adb toolbox'a dönüp bağlanın.

- [HONOR onarım modundan çıkış yolu ve ilgili sistem sürümleri](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [HONOR onarım modu kişisel verileri nasıl korur?](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB bağlı ama telefonda hata ayıklama izni istenmiyor

MagicOS 7.0 kullanılıyor ve USB kullanımı «Yalnızca şarj» olarak seçili.

1. «USB hata ayıklama»nın açık olduğunu doğrulayın. «Geliştirici seçenekleri → USB yapılandırmasını seç» bölümünde «Ses kaynağı» varsa geçici olarak bunu seçebilirsiniz.
2. Hata ayıklama izni istendiğinde kendi bilgisayarınız olduğunu doğrulayıp «İzin ver»e dokunun. Ardından cihaz listesine bakın. Hata ayıklama bittiğinde USB kullanımını önceki hâline döndürebilirsiniz.

- HONOR 80 GT（荣耀 80 GT，AGT-AN00）


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### Geliştirici seçeneklerinden çıkınca veya bir süre bekleyince USB hata ayıklama kapanıyor

1. «Geliştirici seçenekleri»ne dönüp «Yalnızca şarj modunda ADB hata ayıklamasına izin ver»i açın.
2. Ardından «USB hata ayıklama»yı açıp bilgisayarın telefonu algılayıp algılamadığını kontrol edin.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### Geliştirici seçeneklerinde «Kablosuz hata ayıklama» bulunmuyor

EMUI 10–13, EMUI 15.0 ve HarmonyOS 2–4'ün bazı sürümleri ile Mate X3'ün EMUI 14.2 sürümü.

1. «Ayarlar → Telefon hakkında» bölümünden tam sürüm numarasını not edip aşağıdaki HUAWEI açıklamasıyla karşılaştırın.
2. Bu sürümde kablosuz eşleştirme anahtarı yoksa HUAWEI, hata ayıklama için telefonu USB veri kablosuyla bilgisayara bağlamanızı önerir.

- [Kablosuz hata ayıklama anahtarı bulunmayan HUAWEI sistem sürümleri](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [HUAWEI Mate X3 EMUI 14.2 model açıklaması](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### Çocuk modunda geliştirici seçenekleri veya USB hata ayıklama açılamıyor

HUAWEI telefon veya tablette «Dijital Denge»nin çocuk modu açık.

1. Bu cihazda hata ayıklamaya izin verilip verilmediğini ebeveyne sorun.

- [HUAWEI USB hata ayıklama anahtarı sorunlarını giderme](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT'te Android kablosuz eşleştirme kodu bulunamıyor

adb toolbox, HarmonyOS NEXT kullanan telefonlara ADB üzerinden bağlanamaz. Bu telefonlar HDC hata ayıklamayı kullanır.

1. Önce «Ayarlar → Telefon hakkında» bölümünden sistem sürümünü doğrulayın.
2. «卓易通» içinde «Geliştirici seçenekleri»ne dokunmak işe yaramıyor ve altı haneli eşleştirme kodu bulunamıyorsa ADB destekleyen başka bir Android cihaz kullanın.

- [Model ve sistem sürümü](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Model ve ürün sürümü](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [ADB ve HDC'nin kullanıldığı sistemler](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [HDC hata ayıklama açıklaması](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [HUAWEI HarmonyOS uyumlu uygulamalar açıklaması](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### Ayarlara geçince eşleştirme araması duruyor

EMUI 9.0 ve üzeri kullanılıyor ve Telefon Yöneticisi'nde «Uygulama başlatma» bulunuyor.

1. «Telefon Yöneticisi → Uygulama başlatma» bölümünde adb toolbox'ı bulun.
2. Elle yönetime geçip arka planda çalışmasına izin verin. adb toolbox'a dönüp eşleştirin.

- [HUAWEI arka planda çalışma ayarları](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Wi-Fi sinyali zayıfken mobil veriye geçiliyor ve hata ayıklama bağlantısı kopuyor

Telefon ayarlarında «Wi-Fi+» bulunuyor.

1. «Ayarlar → Wi-Fi» bölümünde diğer seçenekleri açıp «Wi-Fi+»ı bulun.
2. «Wi-Fi+»ı geçici olarak kapatın. Daha önce hata ayıklama için kullandığınız güvenilir Wi-Fi ağına tekrar bağlanın. Yeniden bağlanmanız gerekiyorsa [Wi-Fi ağı değişti veya telefon yeniden başlatıldı](#adb-reconnect-after-network) adımlarını izleyin.

- [HUAWEI Wi-Fi+ açıklaması](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### Geliştirici seçenekleri çalışıyor ama uygulamalar ve dosyalar kayıp

HUAWEI telefon veya tablette «Bakım modu» kullanılıyor. EMUI 12–15 kullanan bazı telefonlarda bu ayar bulunur.

1. Onarım bitince cihaz sahibi bildirim alanındaki «Bakım modu» bildirimini açıp «Kapat»ı seçmelidir. «My HUAWEI → Hizmetler → Hızlı hizmetler → Diğer → Bakım modu»ndan da kapatılabilir.
2. İstendiğinde ekran kilidi şifresini girin. Moddan çıktıktan sonra yeniden bağlanın. Bakım sırasında oluşturulan dosyaları saklamak istiyorsanız çıkmadan önce yedekleyin.

- [HUAWEI bakım modunda uygulama ve dosya kısıtlamaları](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [HUAWEI bakım modunu destekleyen EMUI sürümleri](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite bağlanıyor ama bilgisayardaki ADB aracı telefonu bulamıyor

HiSuite'in HDB özelliğiyle bağlanmış ve «USB hata ayıklama»yı destekleyen telefonlar içindir.

1. HiSuite'in HDB özelliği ve telefonun «USB hata ayıklama»sı ayrı anahtarlardır. Telefonun «Geliştirici seçenekleri»nde «USB hata ayıklama»yı açın.
2. «USB hata ayıklamasına izin ver» istemi görünce bunun güvendiğiniz kendi bilgisayarınız olduğunu doğrulayıp «İzin ver»e dokunun.

- [HUAWEI HiSuite HDB ve ADB bağlantı açıklaması](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### Yalnızca şarj modunda ADB kullanılamıyor

Telefon, ADB destekleyen EMUI veya HarmonyOS 4.x kullanıyor. Önce «Geliştirici seçenekleri»nde yalnızca şarj modunda ADB hata ayıklamasına izin veren anahtarı arayın.

1. Geliştirici seçeneklerinde «Yalnızca şarj» modunda ADB hata ayıklamasına izin verin.
2. «USB hata ayıklama»nın açık olduğunu doğrulayın.

- [Model ve sistem sürümü](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [Yalnızca şarj modunda ADB hata ayıklama](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### ADB ile ilk APK yüklemesinde telefon «USB üzerinden yükle» diyor

XOS 16 (Android 16).

1. Uygulamanın yükleneceği telefondaki isteme bakın. Kurulumu az önce kendiniz başlattığınızı doğrulayın.
2. Kurulum paketi güvenilir bir kaynaktansa telefonda onaylayın. Ardından sonucu görmek için adb toolbox'a dönün.

- Infinix HOT 60 Pro+（X6886）

- [Infinix HOT 60 Pro+ XOS 16 güncelleme kapsamı](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB bağlı ama APK yüklemesi reddediliyor

X678B modeli, Android 14.

1. Önce uygulamanın mağazada bulunup bulunmadığına bakın.
2. Uygulama yalnızca APK olarak sunuluyorsa dosyanın uygulama yayıncısından geldiğini doğrulayın. Uygulamayı yükleyeceğiniz telefonda dosyayı dosya yöneticisiyle açın. Yine engelleniyorsa uyarıyı dikkatle okuyup uygun sürümü yayıncıya sorun.

- Infinix NOTE 30 Pro（X678B）


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### Ayarlara geçince uygulama eşleştirme hizmetini aramayı bırakıyor

Ayarlara geçince arama duruyorsa pil ayarlarında «Arka planda yüksek güç tüketimi» veya «Arka plan güç tüketimi yönetimi» bulunup bulunmadığına bakın. Bazı OriginOS 6 cihazlarda da bu ayar vardır.

1. «Ayarlar → Pil → Arka planda yüksek güç tüketimi» veya «Arka plan güç tüketimi yönetimi» bölümünde adb toolbox'ı bulun. Arka planda çalışmasına izin verip eşleştirmeyi yeniden başlatın.


<a id="iqoo-usb-simulated-touch"></a>

##### USB bağlı ama dokunma simülasyonu çalışmıyor

Bazı OriginOS veya Funtouch OS telefonların «Geliştirici seçenekleri»nde «USB ile dokunma simülasyonu» bulunur.

1. «Geliştirici seçenekleri»nde «USB ile dokunma simülasyonu»nu açıp tekrar dokunmayı deneyin.
2. Hata ayıklama bittiğinde anahtarı eski durumuna getirin.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Yönetilen telefonda geliştirici seçenekleri veya USB hata ayıklama açılamıyor

Telefonunuz Kyocera Device Control 6.0 ile yönetiliyorsa yönetici geliştirici seçeneklerini veya USB hata ayıklamayı kapatabilir. Android 13–15 kullanan DuraForce EX'te de bu durum görülebilir.

1. «Geliştirici seçenekleri»nin tamamı açılmıyorsa yöneticinizden Device Control'deki «Hata ayıklama işlevini devre dışı bırak» (デバッグ機能の無効化) ayarını kontrol etmesini isteyin.
2. Yalnızca USB hata ayıklama anahtarı açılmıyorsa yöneticinizden «USB kısıtlamaları» altındaki «USB hata ayıklamayı devre dışı bırak» (USB デバッグの無効化) ayarını kontrol etmesini isteyin.

- [Kyocera Device Control desteklenen cihaz ve sistemler](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Kyocera Device Control 6.0 hata ayıklama politikası](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### İki USB-C girişi birlikte kullanıldığında bilgisayar tableti algılamıyor

İki USB-C girişine de aksesuar veya kablo takılıysa tablet yandaki 10 Gbps girişine öncelik verir.

1. Önce diğer USB-C girişindeki aksesuarı çıkarın. Yalnızca bilgisayara bağlı kablo kalsın.
2. Bilgisayar alttaki girişe bağlıysa yandaki 10 Gbps girişine geçin. Ardından bilgisayarın tableti bulup bulamadığına bakın.

- Lenovo Legion Tab（TB320FC）

- [Lenovo Legion Tab USB-C giriş şeması ve öncelik sırası](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Flyme telefon bağlı ama işlemler izin hatası veriyor

Önce «Geliştirici seçenekleri»nde «Flyme ödeme koruması» bulunup bulunmadığına bakın.

1. İşlemi «Flyme ödeme koruması»nın engellediğini doğruladıysanız anahtarın durumunu not edip geçici olarak kapatın. Kapalı kaldığı sürece ödeme koruması duraklatılır.
2. Yeniden bağlanıp engellenen işlemi tekrarlayın. Hata ayıklama bittiğinde anahtarı eski durumuna getirin.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### Geliştirici modu açık ama USB hata ayıklama anahtarı bulunamıyor

Android 11, sistem sürümü MAS_EPD305_L81B804_T44_V09.

1. Okuyucunun kendi «Ayarlar → Uygulama yönetimi» bölümünde «USB hata ayıklama»yı açın.
2. Bilgisayarda cihazın görünüp görünmediğine bakın. Hâlâ bulunamıyorsa [USB hata ayıklama kesintileri](#usb-debugging) bölümüne bakın.

- Moaan InkPalm Plus（墨案迷你阅 Plus）


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### USB hata ayıklamadan sonra yeniden başlatınca kablosuz hata ayıklamada yalnızca IP görünüyor, port yok

Android 15 kullanılıyor; USB hata ayıklamadan sonra telefon yeniden başlatılmış.

1. Hedef telefonun «Geliştirici seçenekleri»nde «Kablosuz hata ayıklama»yı kapatıp açın.
2. Hem «IP adresi» hem «port» görünene kadar bekleyin. Ardından adb toolbox'a dönüp yeni portla bağlanın.

- motorola edge 40 neo

- [motorola edge 40 neo Android 15 kılavuzu](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### Güvenli klasördeki uygulamaya eşleştirme bildirimi gelmiyor

Android 13, 14 veya 16'da adb toolbox Moto Secure'un «Güvenli klasör»üne yüklüyse önce klasörün bildirimleri gizleyip gizlemediğine bakın.

1. Doğrudan güvenli klasör dışındaki adb toolbox ile eşleştirebilirsiniz.
2. Klasör içinde eşleştirmeniz gerekiyorsa önce güvenli klasörün kilidini açın. Menüde «Bildirim yöneticisi»ni açın. Yeni sürümlerde önce «Diğer ayarlar»a dokunmanız gerekir. Bildirimlerin gösterilmesine izin verip eşleştirin.

- [Moto Secure Android 13 bildirim açıklaması](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Moto Secure Android 14 bildirim açıklaması](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Moto Secure Android 16 bildirim açıklaması](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### Moto Unplugged açılınca bildirim alanında eşleştirme bildirimi görünmüyor

Android 14 ve 16'da Moto Unplugged, bildirim alanındaki bildirimleri gizler.

1. Hızlı ayarlardan veya ana ekran widget'ından Moto Unplugged'ı sonlandırın.
2. adb toolbox'ı yeniden açıp eşleştirin. Bildirim alanını aşağı çekerek eşleştirme bildirimini görebildiğinizi doğrulayın.

- [Moto Unplugged Android 14 kullanım kılavuzu](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Moto Unplugged Android 16 kullanım kılavuzu](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### Pil tasarrufu açılınca adb toolbox simgesi gri oluyor ve eşleştirme bildirimi kayboluyor

Android 16, «Maksimum pil tasarrufu» (Maximum battery saver) açık.

1. Hızlı ayarları aşağı çekip «Pil tasarrufu»nu basılı tutun. «Standart pil tasarrufu»na dönün veya pil tasarrufunu geçici olarak kapatın.
2. adb toolbox simgesi normale dönünce uygulamayı açıp eşleştirin.

- [Motorola Android 16 maksimum pil tasarrufu](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### Ekran açıkken bağlantı çalışıyor, ekran kapanınca kopuyor

Android 16.

1. «Ayarlar → Pil → Uygulama bekleme optimizasyonu»nu açıp adb toolbox'ı seçin.
2. Bu uygulamanın otomatik optimizasyonunu kapatın. «Beklemede uyku optimizasyonu»nu (Standby sleep optimization) «Optimize etme» olarak ayarlayın. Ekranı kapatıp tekrar deneyin.

- moto g35 5G

- [moto g35 5G bekleme optimizasyonu ayarları](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### Ekran paylaşırken eşleştirme bildirimi açılamıyor

CPH2451 modeli, OxygenOS 15.0.0.203.

1. Önce ekran paylaşımını bitirip yeniden eşleştirin. Bildirim yine görünmüyorsa [telefonda eşleştirme kodu var ama bildirim yok](#pairing-notification-missing) bölümüne bakın.

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### Ekran kilitlenince veya kilidi açılınca hata ayıklama bağlantısı kısa süreliğine kopuyor

Android 16, sabit port 5555 üzerinden bağlantı.

1. Cihazın tekrar çevrimiçi olmasını bekleyip yarım kalan işleme devam edin.
2. Cihaz hâlâ çevrimdışıysa adb toolbox'ta yeniden bağlanın.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### ADB izinleri kısıtlı

OnePlus Nord CE5 (OxygenOS 16.0.0) bağlı olduğu hâlde işlem izin hatası veriyorsa veya OnePlus 15'te (ColorOS 16.0.8.301(CN01B60P01)) «İzin izleme» bulunamıyorsa.

1. «Geliştirici seçenekleri»nde aşağıda belirtilen anahtarı bulun. Değiştirmeden önce açık mı kapalı mı olduğunu not edin.
2. «İzin izleme» ise kapatın. «İzin izlemeyi devre dışı bırak» veya «Sistem optimizasyonunu devre dışı bırak» (Disable system optimization) ise geçici olarak açın.
3. adb toolbox'ta yeniden bağlanıp engellenen işlemin çalışıp çalışmadığını kontrol edin. Hata ayıklama bitince anahtarı eski durumuna getirin.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### Dosya aktarılabiliyor ama bilgisayar USB hata ayıklama cihazını bulamıyor

Telefon OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)), bilgisayar Windows 10 kullanıyor.

1. Geliştirici seçeneklerinde «İzin izlemeyi devre dışı bırak» varsa geçici olarak açabilirsiniz. Ardından telefonu yeniden başlatıp USB kullanımını «Dosya aktarımı» olarak seçin.
2. Cihaz listesini kontrol edin. Telefon tekrar yetkilendirildiğinde «İzin izlemeyi devre dışı bırak»ı eski durumuna getirin ve bağlantının hâlâ çalıştığını doğrulayın.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### Telefon yöneticisiyle optimizasyondan sonra «Geliştirici seçenekleri» bulunamıyor

1. «Ayarlar → Cihaz hakkında → Sürüm»ü açıp «Derleme numarası»na art arda 7 kez dokunun.
2. «Geliştirici seçenekleri»ne dönüp «Kablosuz hata ayıklama»nın açık olduğunu kontrol edin.

- [OPPO geliştirici seçenekleri açıklaması](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### Telefon Wi-Fi'ye bağlı ama yalnızca adb toolbox başka cihaza bağlanamıyor

ColorOS 7 veya üzeri, sistem uygulamaların ağ izinlerini ayrı ayrı ayarlamaya izin veriyor.

1. «Ayarlar → Mobil ağ» veya «SIM kart ve mobil veri» bölümünde «Veri kullanımı → Ağ izinleri»ni açın.
2. adb toolbox'ı bulup Wi-Fi kullanmasına izin verin. Cihaz hâlâ bulunamıyorsa [eşleştirme hizmeti araması bitmiyor](#pairing-service-search) bölümüne bakın.

- [OPPO ağ izinleri ayarları](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### Bağlantı kesilince veya ekran kapanınca TCP/IP çalışmayabilir

Bazı OPPO telefonlarda bağlantı kesilince veya ekran kapanınca TCP/IP bağlantı noktası çalışmayı durdurabilir. Yeniden bağlanamıyorsanız TCP/IP’yi tekrar açın.

1. Telefonu USB kablosuyla bilgisayara bağlayın. Ardından [Bilgisayarla kablosuz hata ayıklamayı açma](open-wireless-debugging.md) kılavuzundaki adımlarla TCP/IP’yi tekrar açın.
2. adb toolbox’a dönüp cihaza yeniden bağlanın.


<a id="oppo-adb-permissions"></a>

##### ADB izinleri kısıtlı

İşlem izin hatası veriyorsa önce «Geliştirici seçenekleri»nde «İzin izleme»yi arayın.

1. Anahtarın ilk durumunu not edin. Adı «İzin izleme» ise kapatın; «İzin izlemeyi devre dışı bırak» ise açın.
2. Yeniden bağlanıp engellenen işlemi tekrarlayın. Hata ayıklama bittiğinde anahtarı eski durumuna getirin.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### Telefon yöneticisiyle tarama yaptıktan sonra «Geliştirici seçenekleri» kayboldu

1. «Telefon hakkında»yı açıp OS veya MIUI sürümüne art arda dokunun.
2. «Ek ayarlar»a dönüp «Geliştirici seçenekleri»ni açın ve «USB hata ayıklama»yı kontrol edin.
3. Telefon yöneticisiyle tarama veya optimizasyonu hata ayıklama bittikten sonra yapın.

- [Telefon yöneticisiyle optimizasyondan sonra geliştirici seçenekleri bulunamıyor](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### Eşleştirme kodunu girer girmez işlem başarısız oluyor

Önce MIUI'nin «Bildirim yönetimi» bölümünde «Bildirim görüntüleme ayarları» bulunup bulunmadığına bakın.

1. «Bildirim yönetimi → Bildirim görüntüleme ayarları» bölümünü açıp «Android stili»ni seçin.
2. Eşleştirme kodu penceresini yeniden açın. Yeni altı haneli kodu eşleştirme bildirimine girin.
3. «Kablosuz hata ayıklama → Eşleştirilen cihazlar» bölümünde yeni kaydı gördükten sonra adb toolbox ile bağlanın.


<a id="poco-adb-permissions"></a>

##### Telefon bağlı ama işlem izin hatası veriyor

Önce «Geliştirici seçenekleri»nde «USB hata ayıklama (Güvenlik ayarları)» bulunup bulunmadığına bakın.

1. Geliştirici seçeneklerinde hem «USB hata ayıklama»yı hem de «USB hata ayıklama (Güvenlik ayarları)»nı açın.
2. Telefon hesap veya SIM kart doğrulaması isterse ekrandaki yönergeleri izleyin.
3. Yeniden bağlanıp izin hatası veren işlemi tekrar yapın. Diğer uygulamaların özel dosyaları yine okunamayabilir.


<a id="poco-miui-debugging-account"></a>

##### Hata ayıklama anahtarını açarken hesap girişi veya SIM kart isteniyor

Bazı MIUI veya HyperOS telefonlarda «USB hata ayıklama (Güvenlik ayarları)» ya da «USB üzerinden yükle» açılırken bu istem görünür.

1. Telefonu internete bağlı tutun. Ekrandaki yönergelere göre kendi Xiaomi hesabınıza giriş yapın veya telefonun kendi SIM kartınızı algıladığını doğrulayın.
2. «Geliştirici seçenekleri»ne dönüp tekrar açın. «Geçici olarak kısıtlandı» mesajı devam ediyorsa Xiaomi desteğine başvurun.

- [Xiaomi USB üzerinden yüklemede SIM kart kısıtlaması](https://privacy.mi.com/security-pad-global/en_US/)

##### Telefon bağlı ama tuş simülasyonu çalışmıyor

Android 12 kullanılıyor ve geliştirici seçeneklerinde «USB hata ayıklama (Güvenlik ayarları)» bulunuyor.

1. Geliştirici seçeneklerinde «USB hata ayıklama»yı ve «USB hata ayıklama (Güvenlik ayarları)»nı açın.
2. Sistem hesap veya SIM kart doğrulaması isterse önce telefondaki yönergelerle doğrulamayı tamamlayın.
3. Telefonu yeniden başlatın. adb toolbox'ta yeniden bağlanıp tuşların tepki verip vermediğini deneyin.

- POCO F3

- [Android resmî cihaz hata ayıklama ayarları](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### Kablosuz hata ayıklamayla bağlantı kuruldu ama işlemler hâlâ izin hatası veriyor

Android 13 (realme UI 4.0), geliştirici seçeneklerinde «İzin izlemeyi devre dışı bırak» bulunuyor.

1. «Geliştirici seçenekleri»nde aşağıdaki «Uygulamalar» bölümünü bulun. Bu grubun en altındaki «İzin izlemeyi devre dışı bırak»ı açın.
2. adb toolbox'a dönüp izin hatası veren işlemi tekrarlayın. Hata ayıklama bitince anahtarı eski durumuna getirin.

- realme GT 2 Pro

- [realme GT 2 Pro Android 13 sistem açıklaması](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Güncellemeden sonra USB yalnızca şarj ediyor, kullanım seçeneği açılmıyor

REDMAGICOS10.0.6MR1_EU, USB hata ayıklama açık ama cihaz yalnızca şarj oluyor.

1. Önce üzerinde çalıştığınız içeriği kaydedin. Telefonu tamamen kapatın, ardından güç tuşuyla açın.
2. Sorun tekrarlanıyorsa «Sistem güncellemesi»nde güncelleme olup olmadığına bakın.

- REDMAGIC 9S Pro（NX769J）

- [REDMAGIC 9S Pro resmî güncelleme notları](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### Ekran kapalıyken cihaz bulunamıyor, açılınca düzeliyor

HyperOS OS4.0.5 (Android 16).

1. Önce hedef telefonu uyandırın. «Kablosuz hata ayıklama» ana sayfasından güncel IP adresine ve bağlantı portuna bakın.
2. Eski eşleştirme kaydı duruyorsa adb toolbox'ta bu adres bilgileriyle yeniden bağlanın.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### Telefon zamanlanmış saatte kapanınca hata ayıklama da kesiliyor

Bağlantı her seferinde aynı saatte kopuyorsa önce telefonda zamanlanmış kapanma olup olmadığını kontrol edin.

1. «Ayarlar → Pil → Diğer özellikler → Zamanlanmış açma/kapatma» bölümünden kapanma saatine bakın.
2. Kapanma saatini hata ayıklama bittikten sonraya alın. Telefon zaten kapandıysa önce açıp kilidini açın. Ardından «Kablosuz hata ayıklama»yı kontrol edip yeniden bağlanın.

- REDMI Note 13 Pro 5G

- [REDMI Note 13 Pro 5G otomatik açma/kapatma sorunlarını giderme](https://www.mi.com/global/support/faq/details/KA-569519/)

##### Telefon bağlı ama tuş simülasyonu çalışmıyor

Android 12 kullanılıyor ve geliştirici seçeneklerinde «USB hata ayıklama (Güvenlik ayarları)» bulunuyor.

1. Geliştirici seçeneklerinde «USB hata ayıklama»yı ve «USB hata ayıklama (Güvenlik ayarları)»nı açın.
2. Sistem hesap veya SIM kart doğrulaması isterse önce telefondaki yönergelerle doğrulamayı tamamlayın.
3. Telefonu yeniden başlatın. adb toolbox'ta yeniden bağlanıp tuşların tepki verip vermediğini deneyin.

- Redmi K40

- [Android resmî cihaz hata ayıklama ayarları](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### Hata ayıklama anahtarını açarken hesap girişi veya SIM kart isteniyor

Bazı MIUI veya HyperOS telefonlarda «USB hata ayıklama (Güvenlik ayarları)» ya da «USB üzerinden yükle» açılırken bu istem görünür.

1. Telefonu internete bağlı tutun. Ekrandaki yönergelere göre kendi Xiaomi hesabınıza giriş yapın veya telefonun kendi SIM kartınızı algıladığını doğrulayın.
2. «Geliştirici seçenekleri»ne dönüp tekrar açın. «Geçici olarak kısıtlandı» mesajı devam ediyorsa Xiaomi desteğine başvurun.

- [Xiaomi USB üzerinden yüklemede SIM kart kısıtlaması](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### «Geliştirici seçenekleri»nin tamamı açılamıyor

Kurum tarafından yönetilen Samsung telefon, Android 11 veya üzeri.

1. Yöneticinizden Knox Guard'ın ADB'yi ve geliştirici modunu devre dışı bırakıp bırakmadığını kontrol etmesini isteyin.

- [Samsung Knox Guard hata ayıklama politikası](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### «Otomatik Engelleyici» açıkken hata ayıklama kullanılamıyor

One UI 6.0 veya üzeri. Galaxy S23 Ultra'da iki hata ayıklama anahtarı aynı anda griyse önce «Otomatik Engelleyici»yi de kontrol edebilirsiniz.

1. «Ayarlar → Güvenlik ve gizlilik → Otomatik Engelleyici»yi açıp etkin olup olmadığına bakın.
2. Cihazın size ait, çevredeki cihazların ve ağın güvenilir olduğunu doğruladıktan sonra «Otomatik Engelleyici»yi geçici olarak kapatın. «Geliştirici seçenekleri»ne dönüp gereken hata ayıklama anahtarlarını açın. İşiniz bitince korumayı tekrar açın.
3. Az önce çalışan hata ayıklama bir süre sonra yeniden engellenirse «Otomatik aç»ın etkin olup olmadığına bakın. One UI 8.5 veya üzerinde bu ayar açıksa «Otomatik Engelleyici» yaklaşık 30 dakika sonra kendiliğinden yeniden açılır.
4. Şirket veya okul tarafından yönetilen cihazda bu anahtar değiştirilemiyorsa yöneticinizden otomatik engelleme ayarlarını kontrol etmesini isteyin.

- [Model ve One UI sürümü](https://www.samsung.com/us/support/answer/ANS10001639/)
- [Model ve One UI güncelleme duyurusu](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Otomatik Engelleyici ve USB kısıtlamaları](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Samsung Otomatik Engelleyici 30 dakika sonra yeniden açılma kuralı](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Samsung kurumsal cihazlarda otomatik engelleme politikası](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### Telefonda eşleştirme kodu var ama bildirimde giriş alanı yok

1. «Ayarlar → Bildirimler → Gelişmiş ayarlar»da «Her uygulama için bildirim kategorilerini yönet»i açın.
2. «Ayarlar → Uygulamalar → adb toolbox → Bildirimler → Bildirim kategorileri» bölümünde «Kablosuz eşleştirme keşfi»ni açıp yeniden eşleştirin. Bildirim yine gelmiyorsa [telefonda eşleştirme kodu var ama bildirim yok](#pairing-notification-missing) bölümüne bakın.

- [Samsung uygulama bildirim kategorileri ayarları](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### Güvenli Klasör içindeki adb toolbox'a eşleştirme bildirimi gelmiyor

adb toolbox, Samsung «Güvenli Klasör» içine yüklü.

1. «Güvenli Klasör → Diğer seçenekler → Ayarlar → Bildirimler → Uygulama bildirimleri»ni açıp adb toolbox'a bildirim izni verildiğini doğrulayın.
2. Bildirim yalnızca Güvenli Klasör kilitliyken gelmiyorsa önce klasörün kilidini açın. İçindeki adb toolbox'ı açıp yeniden eşleştirin.

- [Samsung Güvenli Klasör bildirim sorunlarını giderme](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### Rahatsız etmeyin açılınca bildirim panelinde de eşleştirme bildirimi görünmüyor

«Rahatsız etmeyin»de «Tümünü gizle» veya «Bildirim panelinden gizle» seçili.

1. Hızlı ayarlarda «Rahatsız etmeyin»i basılı tutup «Rahatsız etmeyin sırasında izin verilenler → Uygulama bildirimleri»ni açın.
2. adb toolbox'ı bildirimlerine izin verilen uygulamalara ekleyip eşleştirmeyi başlatın.

- [Samsung Rahatsız etmeyin bildirim ayarları](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### Ayarlara geçince adb toolbox aramayı durduruyor

1. «Ayarlar → Pil → Arka plan kullanım sınırları → Derin uyku uygulamaları»nı açın.
2. Listede adb toolbox varsa çıkarıp uygulamayı açın ve eşleştirin. Cihaz hâlâ bulunamıyorsa [eşleştirme hizmeti araması bitmiyor](#pairing-service-search) bölümüne bakın.

- [Samsung derin uyku uygulamaları ayarları](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### Telefon boştayken kendiliğinden yeniden başlıyor ve hata ayıklama bağlantısı kopuyor

Telefon kendiliğinden yeniden başlıyorsa önce «Cihaz bakımı»nda «Gerektiğinde yeniden başlat» veya «Zamanlamaya göre yeniden başlat» açık mı diye bakın.

1. «Ayarlar → Cihaz bakımı → Otomatik optimizasyon → Otomatik yeniden başlatma» ayarlarını kontrol edin.
2. Hata ayıklarken «Gerektiğinde yeniden başlat»ı geçici olarak kapatabilir veya zamanlanmış yeniden başlatmayı erteleyebilirsiniz.
3. Telefon zaten yeniden başladıysa önce kilidini açın. Ardından «Kablosuz hata ayıklama»yı kontrol edip yeniden bağlanın.

- [Samsung otomatik optimizasyon ve yeniden başlatma açıklaması](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### Ekran kilidi PIN'ini girince hata ayıklama bağlantısı kopuyor

Android 16, Wi-Fi üzerinden sabit port veya USB bağlantısı.

1. Telefonun kilidini açın. Ana ekran göründükten sonra adb toolbox ile bağlanın.
2. Cihaz çevrimiçi olduğunda yarım kalan işleme devam edin.

- Samsung Galaxy S21 FE 5G（SM-G990B）

- [Samsung Galaxy S21 FE model ve Android 16 kılavuzu](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### Bakım moduna girince eski uygulamalar veya dosyalar bulunamıyor

One UI 5 veya üzeri.

1. Onarım bitince cihaz sahibi «Ayarlar → Cihaz bakımı → Bakım modu»ndan çıkışı ve yeniden başlatmayı seçmeli, istendiğinde kimliğini doğrulamalıdır.
2. Yeniden başladıktan sonra kendi hesabınıza dönün. adb toolbox'ı açıp eski uygulama veya dosyaları kontrol edin.

- [Samsung bakım modu açıklaması](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### Çift mesajlaşma uygulamasının kaydettiği dosyalar adb toolbox'ta bulunamıyor

Galaxy Note10+, Android 11 kullanırken «Çift Mesajlaşma» (Dual Messenger) ile indirilen dosyalar ayrı saklanır.

1. Telefonda «Dosyalarım → Dahili depolama → DualApp → DCIM» yolunu açın. Ardından ilgili mesajlaşma uygulamasının klasörüne girin.
2. «Dosyalarım» kopyalama veya paylaşmaya izin veriyorsa dosyayı cihaz sahibinin hesabındaki «Download» gibi normal bir klasöre kaydedin. Ardından adb toolbox'a dönüp görüntüleyin.

- Samsung Galaxy Note10+

- [Samsung Çift Mesajlaşma açıklaması](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### Şirket veya okul tarafından yönetilen Samsung cihazda birçok uygulamanın ekran görüntüsü alınamıyor

Android 8 veya üzeri, cihaz Knox Manage kullanıyor ve yönetici «Ekran görüntüsü izni»ni kapatmış.

1. Telefonda veya iş profilinde birkaç normal sayfa açıp telefonun kendi ekran görüntüsü özelliğini deneyin.
2. Telefon, ekran görüntüsünün yönetici tarafından kısıtlandığını söylüyorsa yöneticinizden Knox Manage ekran görüntüsü iznini kontrol etmesini isteyin.

- [Samsung Knox Manage ekran görüntüsü izni](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### Bilgisayara bağlarken veya USB kullanımını değiştirirken bağlantı kopuyor

Galaxy S20 (One UI 5.1, Android 13) bilgisayara bağlandığında veya Galaxy S23'te (One UI 9, Android 17) USB kullanımı «Dosya aktarımı»na geçirildiğinde bağlantı kopuyor.

1. Telefonun cihaz listesinde yeniden görünmesini bekleyin.
2. Yeniden bağlandıktan sonra yarım kalan işleme devam edin.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Samsung One UI 9 sistem sürümü açıklaması](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### Telefon DeX Station üzerindeyken bilgisayara hata ayıklama için bağlanınca DeX kapanıyor

Telefon DeX Station bağlantı istasyonu üzerinden DeX çalıştırıyor.

1. DeX kullanmaya devam etmek istiyorsanız telefonu ve hata ayıklama için kullandığınız cihazı aynı güvenilir ağa bağlayın.
2. Telefon kablosuz hata ayıklamayı destekliyorsa kablosuz bağlantıyla devam edebilirsiniz.

- [Samsung DeX Station hata ayıklama açıklaması](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### Bir saat kilitli kaldıktan sonra bilgisayara bağlanan telefon yalnızca şarj oluyor

One UI 7, «Kilitliyken USB bağlantılarını engelle» açık. Ekran bir saat kilitli kaldığında yeni bağlanan USB cihazları kısıtlanır.

1. Sistem kilidi açıp yeniden bağlamanızı istediğinde önce telefonun kilidini açın.
2. Bilgisayara yeniden bağlayıp USB hata ayıklamanın düzelip düzelmediğini kontrol edin.

- [Samsung One UI 7 kilitli ekran USB kısıtlamaları](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### Güç tasarrufu açılınca eşleştirme hizmeti bulunamıyor

«長エネスイッチ» açık.

1. «長エネスイッチ»i geçici olarak kapatın. Aynı Wi-Fi ağına bağlı kalın.
2. adb toolbox'a dönüp yeniden eşleştirin.

- AQUOS sense8

- [AQUOS sense8 güç tasarrufu ayarları](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### Telefon şarj yuvasından ayrıldıktan bir süre sonra kendiliğinden kapanıyor

Android 14, «USB güç tasarrufu» güç kesildikten sonra otomatik kapanacak şekilde ayarlı.

1. Telefonu açıp kilidini açın. «Ayarlar → Pil» bölümünde «USB güç tasarrufu»nu (USB Power Saving) bulun.
2. «Güç kesildikten sonra» otomatik kapanma ayarını (Automatic power OFF) kontrol edin. Ayarı kendiniz yaptıysanız bekleme süresini uzatabilir veya kapatabilirsiniz. Ardından adb toolbox'a dönüp bağlanın.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Sonim XP Pro USB güç tasarrufu açıklaması](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Sonim XP Pro Thermal USB güç tasarrufu açıklaması](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### STAMINA açıkken ayarlara geçince eşleştirme hizmeti bulunamıyor

Önce STAMINA'nın açık olduğunu ve sistemin uygulamaların arka plan pil kullanımını ayrı ayarlamaya izin verdiğini doğrulayın.

1. «Ayarlar → Uygulamalar → adb toolbox → Uygulama pil kullanımı»nı açın.
2. «Arka planda kullanıma izin ver»i açıp «Kısıtlanmamış»ı seçin. adb toolbox'a dönüp eşleştirin.

- [Sony STAMINA ayarları açıklaması](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Sony uygulama pil kullanımı ayarları](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### USB bağlantısından sonra kullanım seçme penceresi açılıyor

1. Mevcut kullanımı değiştirmeden pencereyi kapatın.
2. «USB hata ayıklamasına izin ver» de açılırsa önce kendi bilgisayarınız olduğunu doğrulayıp izin verin.
3. Bilgisayara dönüp telefonun cihaz listesinde hâlâ bulunup bulunmadığına bakın.

- [Xperia USB bağlantı açıklaması](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Derleme numarası bulunamıyor, onay tuşuna basmak geliştirici seçeneklerini açmıyor

Android 11, «Yazılım bilgileri»nde «SVN» bulunuyor.

1. Telefonda «Ayarlar → Telefon hakkında → Yazılım bilgileri»ni açıp imleci «SVN» üzerine getirin.
2. Geliştirici modunun açıldığını belirten mesaj görünene kadar ekranın altındaki sol seçim tuşuna art arda basın. Ayarlara dönüp «Geliştirici seçenekleri»nin görünüp görünmediğini kontrol edin.

- TCL FLIP Go（4058W）

- [TCL FLIP Go resmî model ve destek bilgileri](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### Ekran kapanınca eşleştirme araması duruyor

Jelly 2 (Android 11) ve Jelly Star (Android 13). Pil optimizasyonunu değiştirmenize rağmen ekran kapanınca arama duruyorsa aşağıdaki iki ayarı da kontrol edin.

1. «Ayarlar → DuraSpeed» bölümünden adb toolbox'ın arka planda çalışmasına izin verin.
2. «Ayarlar → Akıllı yardım → App blocker» bölümünde adb toolbox'ın engellenmediğini doğrulayın. Ardından yeniden eşleştirin.

- [Android 11 arka planda çalışma açıklaması](https://www.unihertz.com/products/jelly-2)
- [Android 13 arka planda çalışma açıklaması](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### Ayarlara geçince veya ekran kapanınca arama duruyor

OriginOS'un pil ayarlarında «Arka plan güç tüketimi yönetimi» bulunuyor.

1. Yalnızca adb toolbox aramayı durduruyorsa «Ayarlar → Pil → Arka plan güç tüketimi yönetimi»nde adb toolbox'ı seçip «Arka planda yüksek güç tüketimine izin ver»i açın.
2. «Uyku modu» açılınca Wi-Fi de kesiliyorsa «Ayarlar → Pil»den bu modu geçici olarak kapatın. Wi-Fi'ye yeniden bağlandıktan sonra adb toolbox ile bağlantıyı kurun.

- [vivo arka plan güç tüketimi ayarları ve ağ açıklaması](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [vivo uyku modunda kablosuz bağlantı kopmasını giderme](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### Hata ayıklama bağlantısı kopunca telefon mobil veriye geçmiş oluyor

OriginOS'ta «Ağ asistanı» var ve «Veri ağını otomatik değiştir» açık.

1. «Ayarlar → WLAN → Ağ asistanı»nda «Veri ağını otomatik değiştir»i geçici olarak kapatın. Önceki Wi-Fi ağına bağlanıp adb toolbox'ı açın ve yeniden bağlanın.

- [vivo otomatik veri ağı değiştirme sorunlarını giderme](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### Şifre giriş sayfasının ekran görüntüsü siyah

OriginOS 4 (Android 14), «Güvenli giriş» veya ekran görüntüsü/kaydı koruması açık.

1. Şifreyi telefonda girin. Şifre sayfasından çıktıktan sonra ekran görüntüsü alın.

- vivo S18

- [vivo S18 sistem özellikleri](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### USB bağlı ama dokunma simülasyonu çalışmıyor

Bazı OriginOS veya Funtouch OS telefonların «Geliştirici seçenekleri»nde «USB ile dokunma simülasyonu» bulunur.

1. «Geliştirici seçenekleri»nde «USB ile dokunma simülasyonu»nu açıp tekrar dokunmayı deneyin.
2. Hata ayıklama bittiğinde anahtarı eski durumuna getirin.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### Telefon yöneticisiyle tarama yaptıktan sonra «Geliştirici seçenekleri» kayboldu

1. «Telefon hakkında»yı açıp OS veya MIUI sürümüne art arda dokunun.
2. «Ek ayarlar»a dönüp «Geliştirici seçenekleri»ni açın ve «USB hata ayıklama»yı kontrol edin.
3. Telefon yöneticisiyle tarama veya optimizasyonu hata ayıklama bittikten sonra yapın.

- [Model ve sistem sürümü](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Telefon yöneticisi özellikleri açıklaması](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Optimizasyondan sonra geliştirici seçeneklerinin gizlenmesi](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Geliştirici seçeneklerini bulma açıklaması](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### Eşleştirme kodunu girer girmez işlem başarısız oluyor

Önce MIUI'nin «Bildirim yönetimi» bölümünde «Bildirim görüntüleme ayarları» bulunup bulunmadığına bakın.

1. «Bildirim yönetimi → Bildirim görüntüleme ayarları» bölümünü açıp «Android stili»ni seçin.
2. Eşleştirme kodu penceresini yeniden açın. Yeni altı haneli kodu eşleştirme bildirimine girin.
3. «Kablosuz hata ayıklama → Eşleştirilen cihazlar» bölümünde yeni kaydı gördükten sonra adb toolbox ile bağlanın.


<a id="xiaomi-network-switching"></a>

##### Telefon otomatik ağ değiştirince hata ayıklama bağlantısı kopuyor

Bağlantı koptuğunda telefon ağ değiştirmişse ayarlarda «Ağ değiştirme» bulunup bulunmadığına bakın.

1. «Ayarlar → Wi-Fi → Ağ hızlandırma» bölümünde «Ağ değiştirme»yi bulun.
2. «Ağ değiştirme»yi geçici olarak kapatın. Hata ayıklama için kullandığınız güvenilir Wi-Fi ağına dönün. Hata ayıklama bağlantısı hâlâ kurulamıyorsa [Wi-Fi ağı değişti veya telefon yeniden başlatıldı](#adb-reconnect-after-network) adımlarını izleyin.

- [Xiaomi ağ değiştirme açıklaması](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### Telefon bağlı ama tuş simülasyonu çalışmıyor

Android 12 kullanılıyor ve geliştirici seçeneklerinde «USB hata ayıklama (Güvenlik ayarları)» bulunuyor.

1. Geliştirici seçeneklerinde «USB hata ayıklama»yı ve «USB hata ayıklama (Güvenlik ayarları)»nı açın.
2. Sistem hesap veya SIM kart doğrulaması isterse önce telefondaki yönergelerle doğrulamayı tamamlayın.
3. Telefonu yeniden başlatın. adb toolbox'ta yeniden bağlanıp tuşların tepki verip vermediğini deneyin.

- Mi 11X

- [Android resmî cihaz hata ayıklama ayarları](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### Telefon bağlı ama işlem izin hatası veriyor

Önce «Geliştirici seçenekleri»nde «USB hata ayıklama (Güvenlik ayarları)» bulunup bulunmadığına bakın.

1. Geliştirici seçeneklerinde hem «USB hata ayıklama»yı hem de «USB hata ayıklama (Güvenlik ayarları)»nı açın.
2. Telefon hesap veya SIM kart doğrulaması isterse ekrandaki yönergeleri izleyin.
3. Yeniden bağlanıp izin hatası veren işlemi tekrar yapın. Diğer uygulamaların özel dosyaları yine okunamayabilir.
4. Tuş simülasyonu hâlâ çalışmıyorsa telefonu yeniden başlatın. Yeniden bağlandıktan sonra tuşların çalışıp çalışmadığına bakın.


<a id="miui-debugging-sim-account"></a>

##### Hata ayıklama anahtarını açarken hesap girişi veya SIM kart isteniyor

Bazı MIUI veya HyperOS telefonlarda «USB hata ayıklama (Güvenlik ayarları)» ya da «USB üzerinden yükle» açılırken bu istem görünür.

1. Telefonu internete bağlı tutun. Ekrandaki yönergelere göre kendi Xiaomi hesabınıza giriş yapın veya telefonun kendi SIM kartınızı algıladığını doğrulayın.
2. «Geliştirici seçenekleri»ne dönüp tekrar açın. «Geçici olarak kısıtlandı» mesajı devam ediyorsa Xiaomi desteğine başvurun.

- [Xiaomi USB üzerinden yüklemede SIM kart kısıtlaması](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Klon uygulamayı açmak isterken asıl uygulama açılıyor

Telefon MIUI veya HyperOS kullanıyor ve «Çift uygulamalar» açık.

1. Hedef telefonun ana ekranında çift uygulama işaretli simgeye dokunun.
2. Klon uygulamadaki hesabı gördükten sonra işleme devam edin.

- [Xiaomi çift uygulamalar açıklaması](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Android kullanıcıya göre uygulama başlatma açıklaması](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB bağlı ama USB üzerinden APK yükleme engelleniyor

MIUI'nin «Geliştirici seçenekleri»nde ayrı bir «USB üzerinden yükle» anahtarı var ve kurulum INSTALL_FAILED_USER_RESTRICTED hatası veriyor.

1. Önce paketin güvenilir bir kaynaktan geldiğini doğrulayın. Telefonun kilidini açıp onay bekleyen bir kurulum istemi olup olmadığına bakın.
2. «USB üzerinden yükle» kapalıysa açıp APK'yı yeniden yükleyin. Asıl uygulama mağazasından doğrudan da yükleyebilirsiniz.
3. «USB üzerinden yükle»yi açarken hesap girişi veya SIM kart doğrulaması isteniyorsa [telefon hesap girişi veya SIM kart istiyor](#miui-debugging-sim-account) bölümüne bakın.

- [Xiaomi USB üzerinden yükleme kısıtlamaları](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Sistem seçin

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### Güvenlik duvarı kablosuz bağlantıyı engelliyor

«Güvenlik duvarı»nda (Firewall) adb toolbox'ın Wi-Fi veya arka plan ağ kullanımını kısıtladıysanız bu ayarı kontrol edin.

1. CalyxOS güvenlik duvarını açın. adb toolbox'ın mevcut ağı kullanmasına izin verip yeniden eşleştirin.

- [CalyxOS güvenlik duvarında uygulamaya ağ izni verme](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### Ekran kilitliyken USB hata ayıklama başlatılamıyor

Varsayılan USB ayarlarında ekran kilitliyken yeni USB cihazları kısıtlanır. Fairphone 5 kilitliyken hâlâ yeni USB cihazları bağlanabiliyorsa CalyxOS 6.4.1 veya üzerine güncelleyebilirsiniz.

1. Önce telefonun kilidini açın, ardından kendi bilgisayarınıza yeniden bağlayın.
2. Kilit açıldıktan sonra da yalnızca şarj oluyorsa «Ayarlar → Güvenlik ve gizlilik → USB'yi kısıtla» bölümünde her zaman reddet seçili mi diye bakın. Bağlantıya izin verildiği hâlde istem açılmıyorsa [USB hata ayıklama izni istenmiyor](#usb-authorization-missing) bölümüne bakın.

- [CalyxOS varsayılan USB kısıtlamaları](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Fairphone 5 USB bağlantı kısıtlamaları açıklaması](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### Hızlı ayarlardaki «Kablosuz hata ayıklama» düğmesi kayboldu

Eski sürümden Android 17'ye yükselttikten sonra hızlı ayar düğmesi kaybolabilir.

1. «Ayarlar → Sistem → Geliştirici seçenekleri»nden «Kablosuz hata ayıklama»yı açın.

- [Android kablosuz hata ayıklama ayarları](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### Uygulamanın «Ağ» izni kapatılınca cihaz bulunamıyor

adb toolbox'ın «Ağ» iznini kapatırsanız uygulama yerel adres üzerinden bu telefona da bağlanamaz.

1. adb toolbox'ın uygulama bilgilerinden «Ağ» iznini açıp yeniden eşleştirin. Cihaz hâlâ bulunamıyorsa [eşleştirme hizmeti araması bitmiyor](#pairing-service-search) bölümüne bakın.

- [GrapheneOS ağ izni açıklaması](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### Kilit açıldıktan sonra da yalnızca şarj oluyor

«USB-C girişi»nin «Yalnızca şarj»a ayarlı olup olmadığını kontrol edin.

1. «Ayarlar → Güvenlik → Güvenlik açığı koruması → USB-C girişi» bölümünden giriş moduna bakın.
2. USB hata ayıklama için varsayılan «Kilitliyken yalnızca şarj»ı seçin. Telefonun kilidini açıp kendi bilgisayarınıza bağlayın. İzin penceresi açılmıyorsa [USB hata ayıklama izni istenmiyor](#usb-authorization-missing) bölümüne bakın.

- [GrapheneOS USB-C girişi ayarları](https://grapheneos.org/faq#file-transfer)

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

## Kablosuz eşleştirme başarısız oluyor


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### «Kablosuz hata ayıklama» bulunamıyor

1. Eşleştirme koduyla bağlanmak için Android 11 veya üzeri gerekir. «Ayarlar → Telefon hakkında» bölümünde sürümü kontrol edin, ardından «Geliştirici seçenekleri»nde «Kablosuz hata ayıklama»yı arayın.
2. Telefonda yalnızca erişim noktası açıksa veya yalnızca Ethernet kablosu bağlıysa önce güvenilir bir Wi-Fi ağına bağlanın. Anahtar görünüyor ama kullanılamıyorsa [hata ayıklama anahtarı gri veya açılmıyor](#debugging-switch-blocked) bölümüne bakın.
3. Telefonda bu anahtar yoksa [bilgisayarla kablosuz hata ayıklamayı açabilirsiniz](open-wireless-debugging.md).

- [Android kablosuz hata ayıklama açıklaması](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### Eşleştirme hizmeti araması bitmiyor

1. Önce bağlanılacak cihazda «Eşleştirme koduyla cihaz eşleştir»i açın ve pencereyi açık tutun. Telefon ayarlarında adb toolbox'ı bulup arka planda çalışmasına izin verin. Telefon Android 17 veya üzerini kullanıyorsa yerel ağ izni istendiğinde «İzin ver»e dokunun. Daha önce reddettiyseniz adb toolbox'ın uygulama «İzinler» bölümünden yerel ağ iznini açın.
2. Başka bir cihaza bağlanırken iki cihazı aynı güvenilir Wi-Fi ağına bağlayın. Misafir Wi-Fi cihazlar arası bağlantıyı engelliyorsa başka bir ağ kullanın.
3. Telefonda zaten bir eşleştirme kaydı varsa [eşleştirilmiş görünüyor ama bağlanmıyor](#adb-paired-no-connection) bölümüne bakın.

- [Android kablosuz hata ayıklama açıklaması](https://developer.android.com/tools/adb#wireless)
- [Android yerel ağ izni açıklaması](https://developer.android.com/privacy-and-security/local-network-permission)
- [Yönlendirici istemci yalıtımı açıklaması](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### Telefonda eşleştirme kodu var ama bildirim gelmiyor

1. Önce telefonun kilidini açın. Bildirim alanını aşağı çekip adb toolbox eşleştirme bildirimini arayın. «Bildirim bekleme süresi» açıksa bildirim yalnızca bildirim alanında görünebilir.
2. Android 13 veya üzerinde «Ayarlar → Uygulamalar → adb toolbox → Bildirimler» bölümünden bildirimlere izin verip yeniden eşleştirin.
3. adb toolbox'ı az önce durdurduysanız yeniden açın. Uygulama özel alana veya iş profiline yüklüyse önce alanın kilidini açın ya da iş profilini yeniden etkinleştirin, sonra uygulamayı açın. Ekran paylaşımı bildirim içeriğini gizliyorsa paylaşımı bitirip yeniden eşleştirin.

- [Android 13 bildirim izni açıklaması](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Android 15 ekran paylaşımı açıklaması](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### Eşleştirme kodu geçersiz veya girildikten hemen sonra işlem başarısız oluyor

1. «Kablosuz hata ayıklama»ya dönüp eşleştirme kodu penceresini yeniden açın.
2. Eşleştirme kodu penceresini açık tutun. Bildirimle kendi telefonunuza bağlanıyorsanız yeni altı haneli kodu eşleştirme bildirimine girin. Bildirimi bulamıyorsanız [telefonda eşleştirme kodu var ama bildirim yok](#pairing-notification-missing) bölümüne bakın. Başka bir cihaza bağlanıyorsanız adb toolbox'ın eşleştirme formunda kodu ve eşleştirme portunu güncelleyin.
3. Ayarları kapattığınızda veya başka ekrana geçtiğinizde kod penceresi kaybolursa pencereyi yeniden açın. Durumunuza göre [aynı telefonda eşleştirme](local-connection.md#section-2) veya [uzaktan eşleştirme](remote-connection.md#section-2) adımlarını izleyin.

- [Android kablosuz eşleştirme açıklaması](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Kopan bağlantıyı yeniden kurma


<a id="adb-background-disconnect"></a>

### Ekran kilitlenince veya uygulama arka plana geçince bağlantı kopuyor

1. Telefonun kilidini açın. Wi-Fi'nin bağlı ve «Kablosuz hata ayıklama»nın açık olduğunu doğrulayıp yeniden bağlanın.
2. adb toolbox'tan çıkar çıkmaz bağlantı kopuyorsa uygulamanın pil ayarlarından arka planda çalışmasına izin verin.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Wi-Fi ağı değişti veya telefon yeniden başlatıldı

1. Sistemin kablosuz hata ayıklamasını kullanan cihazda önce kilidi açıp Wi-Fi'ye bağlanın. «Kablosuz hata ayıklama» sayfasını açın ve güncel IP adresiyle bağlantı portunu kullanarak yeniden bağlanın.
2. Sabit port 5555 ile başka bir cihaza bağlanırken Wi-Fi ağı değiştiyse o cihazın IP adresini kontrol edin. Yeniden başlatma sonrasında genellikle sabit portu tekrar açmak gerekir. Bildirimle eşleştirerek açtıysanız [aynı telefonda bağlantıyı yeniden kurma](local-connection.md#tcpip-reconnect) adımlarını, bilgisayarla açtıysanız [bilgisayarla açma](open-wireless-debugging.md#after-restart) adımlarını izleyin.

- [Android kablosuz hata ayıklama bağlantı sorunlarını giderme](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### Eşleştirilmiş görünüyor ama bağlanmıyor

1. Eşleştirme kaydı duruyorsa «Kablosuz hata ayıklama» sayfasındaki güncel IP adresini ve bağlantı portunu kullanın. Kendi telefonunuz için [yerel yeniden bağlanma](local-connection.md#connection-check), başka cihaz için [uzaktan yeniden bağlanma](remote-connection.md#already-paired) adımlarını izleyin.
2. Yalnızca VPN açıkken bağlanamıyorsanız VPN'in yerel ağa erişime izin verip vermediğini kontrol edin.
3. Yetkilendirme hatası alıyorsanız veya eski eşleştirme kaydı yoksa yeniden eşleştirin. adb toolbox'ın uygulama depolamasını az önce temizlediyseniz önce bağlanılacak telefondaki eski eşleştirme kaydını silin, ardından eşleştirin.

- [Android kablosuz hata ayıklama bağlantı sorunlarını giderme](https://developer.android.com/tools/adb#wireless)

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

## ADB izinleri kısıtlı


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### Hata ayıklama anahtarı gri veya açılmıyor

1. Telefonda misafir ya da başka bir kullanıcı hesabı açıksa önce cihaz sahibinin hesabına geçip «Geliştirici seçenekleri»ni açın.
2. Telefon ebeveyn, okul veya şirket tarafından yönetiliyorsa hata ayıklamanın açılıp açılamayacağını ebeveyne ya da yöneticiye sorun.

- [Android yönetim politikaları](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Family Link Android cihaz ayarları](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### Bağlı olduğu hâlde işlemler izin hatası veriyor

1. Yalnızca evrak çantası simgeli uygulamalarda işlem yapılamıyorsa iş profilinde hata ayıklamaya izin verilip verilmediğini yöneticinize sorun.
2. Sistem uygulaması devre dışı bırakılamıyor veya kaldırılamıyorsa telefonun «Ayarlar → Uygulamalar» bölümünde «Devre dışı bırak» veya «Kaldır» düğmesini arayın. Dosya ya da ekran görüntüsü sorunu varsa [bazı dosyalar okunamıyor veya ekran görüntüsü siyah](#adb-files-and-screenshots) bölümüne bakın.
3. Rakamları girebiliyor ancak Çince karakterleri veya emojileri giremiyorsanız adb toolbox'ta «Metin giriş modu (varsayılan)» seçeneğine dönüp aynı metni yeniden girin.

- [Android iş profili hata ayıklama politikası](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Bazı dosyalar okunamıyor veya ekran görüntüsü siyah

1. Telefon yeni başlatıldıysa paylaşılan depolamaya erişmeden önce kilidini bir kez açın. Dosya başka bir kullanıcıya veya iş profiline aitse o kullanıcıda ya da profilde asıl uygulamayı açıp sistemin izin verdiği paylaşma veya dışa aktarma özelliğini kullanın. Kullanıcı değiştirmek ADB'ye o kullanıcının dosyalarına otomatik erişim sağlamaz.
2. Android 11 ve üzerinde adb toolbox'ın «Yerel dosyalar» aracı diğer uygulamaların `Android/data` klasörlerini açamaz. Bu dosyalar gerekiyorsa asıl uygulamadan dışa aktarın.
3. Ekran görüntüsü siyahsa telefonun ana ekranına dönüp tekrar görüntü alın. Ana ekranın görüntüsü normal çıkıyorsa önceki uygulamaya dönüp ihtiyacınız olan içeriği paylaşma veya dışa aktarma seçeneği olup olmadığına bakın.

- [Android güvenli pencere ekran görüntüsü kısıtlamaları](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Android farklı kullanıcıların depolamasına erişim kısıtlamaları](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### APK yüklenemiyor veya güncellenemiyor

1. adb toolbox'ın gösterdiği hata kodunu aşağıda bulun. Telefonda kurulum istemi açıldığında önce uygulama adını ve paketin kaynağını doğrulayın.

<a id="apk-signature-mismatch"></a>

#### İmzalar eşleşmiyor

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

Yeni paketin imzası yüklü uygulamayla aynı değil. Asıl uygulama mağazasından güncelleyin veya yayıncıdan aynı imzaya sahip bir paket isteyin. Önce kaldırmak zorundaysanız uygulama verilerini yedekleyin.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Sistem sürümü uyumlu değil

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK, paketin daha yeni bir Android sürümü gerektirdiğini gösterir. Telefonun mevcut sistemini destekleyen bir sürüm kullanın. DEPRECATED_SDK_VERSION, sistemin eski Android sürümleri için geliştirilmiş uygulamayı engellediğini gösterir. Yayıncıdan yeni sürümü indirin.

<a id="apk-missing-split"></a>

#### Kurulum paketi eksik

- `INSTALL_FAILED_MISSING_SPLIT`

Bu uygulama birden fazla kurulum dosyasından oluşuyor ve bazı dosyalar eksik. Asıl uygulama mağazasından yükleyin veya yayıncıdan eksiksiz kurulum paketini isteyin.

<a id="apk-version-downgrade"></a>

#### Eski sürüm mevcut sürümün üzerine yüklenemiyor

- `INSTALL_FAILED_VERSION_DOWNGRADE`

Elinizdeki paket telefonda yüklü sürümden daha eski. Aynı sürüm veya daha yeni bir paket kullanın.

<a id="apk-verification-failed"></a>

#### Kurulum doğrulanamadı

- `INSTALL_FAILED_VERIFICATION_FAILURE`

Paket sistem doğrulamasından geçemedi. Önce telefondaki uyarıya bakın. Ardından paketi asıl uygulama mağazasından veya yayıncıdan alın.

<a id="apk-install-confirmation-cancelled"></a>

#### Kurulum onayı iptal edildi

- `INSTALL_FAILED_ABORTED: User rejected permissions`

Kurulum isteği telefonda reddedildi. Kilidi açıp yeniden yükleyin. İstem açıldığında uygulama adını kontrol edip onaylayın.

- [Android uygulama güncelleme kuralları](https://developer.android.com/google/play/app-updates)
- [Android uygulamalarında en düşük sistem sürümü açıklaması](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Android 14'ten itibaren eski uygulamaların yüklenmesine getirilen kısıtlamalar](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Android App Bundle bölünmüş paket kurulum kısıtlamaları](https://developer.android.com/guide/app-bundle#other_considerations)
- [Google Play Protect açıklaması](https://support.google.com/googleplay/answer/2812853)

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

## USB hata ayıklama kesiliyor


<a id="usb-authorization-missing"></a>

### «USB hata ayıklamasına izin ver» istemi görünmüyor

1. Telefonun kilidini açın ve «Geliştirici seçenekleri»nde «USB hata ayıklama»nın açık olduğunu doğrulayın. Daha önce izin verilen bilgisayar için tekrar istem açılmayabilir. Bilgisayardaki Open Wireless Debugging listesinde «Ready» (Hazır) görünüyorsa doğrudan devam edebilirsiniz.
2. Telefonun USB girişinde USB bellek veya klavye gibi bir aksesuar varsa önce çıkarın. Şirket ya da okul tarafından yönetilen telefonda anahtar griyse yöneticinizden USB üzerinden veri aktarımına izin verilip verilmediğini kontrol etmesini isteyin.


<a id="usb-locked-charge-only"></a>

### Ekran kilitlenince yalnızca şarj oluyor

1. Önce telefonun kilidini açın. Ardından bilgisayarın telefonu algılayıp algılamadığına bakın.


<a id="usb-mode-disconnect"></a>

### USB kullanımını değiştirince bağlantı kopuyor

1. Telefonun kilidini açıp USB kullanımını bağlantı kopmadan önceki ayara döndürün.
2. İzin istendiğinde kendi bilgisayarınız olduğunu doğrulayıp «İzin ver»e dokunun. İstem açılmıyorsa [USB hata ayıklama izni istenmiyor](#usb-authorization-missing) bölümüne bakın.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

[Televizyon bağlantısı kılavuzundaki sorun giderme adımlarını](android-tv.md#aurzen-boom-air-debugging-toggle-stale) izleyin.

<a id="samsung-older-adb-detection"></a>

[Bilgisayarla bağlantı kılavuzundaki sorun giderme adımlarını](open-wireless-debugging.md#samsung-older-adb-detection) izleyin.

<a id="tcl-google-tv-debug-port-unavailable"></a>

[Televizyon bağlantısı kılavuzundaki sorun giderme adımlarını](android-tv.md#tcl-google-tv-debug-port-unavailable) izleyin.

<a id="chromebook-144-develop-android-apps-missing"></a>

[Bilgisayarla bağlantı kılavuzundaki sorun giderme adımlarını](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing) izleyin.

<a id="managed-chromebook-adb"></a>

[Bilgisayarla bağlantı kılavuzundaki sorun giderme adımlarını](open-wireless-debugging.md#managed-chromebook-adb) izleyin.

<a id="waydroid-default-bridge-adb"></a>

[Bilgisayarla bağlantı kılavuzundaki sorun giderme adımlarını](open-wireless-debugging.md#waydroid-default-bridge-adb) izleyin.

<a id="chromebook-usb-debugging-port"></a>

[Bilgisayarla bağlantı kılavuzundaki sorun giderme adımlarını](open-wireless-debugging.md#chromebook-usb-debugging-port) izleyin.
