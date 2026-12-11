<a id="tutorial-android-tv"></a>

# Android TV'ye bağlanma

Ağ üzerinden ADB hata ayıklamayı destekleyen Android TV veya TV kutusunda hata ayıklamayı açın. Telefona TV'nin eşleştirme kodunu veya adresini ve portunu girin. Bağlandıktan sonra telefonu kumanda olarak kullanabilirsiniz.

[README](../../../README.md) · [Yardım merkezi](README.md) · [Sık sorulan sorular](FAQ.md) · [Kılavuzlar](tutorials.md) · [Languages](../README.md)

## Kılavuzun içeriği

- [Başlamadan önce](#preparation-title)
- [Televizyonda hata ayıklamayı açın](#section-1)
- [Televizyon eşleştirme kodu veriyorsa](#section-2)
- [Televizyon yalnızca IP ve port veriyorsa](#section-3)
- [Bağlantıyı kontrol edin](#connection-check)

Bu kılavuz, ağ üzerinden ADB hata ayıklamayı destekleyen Android TV ve TV kutuları içindir. Televizyon eşleştirme kodu veriyorsa önce telefonla eşleştirin. Üretici doğrudan bağlantıyı destekliyorsa adb toolbox'a televizyonun adresini ve portunu girin. Bağlanıp televizyonu seçtikten sonra «TV kumandası»nı açarak televizyonda seçili öğeyi değiştirmeyi deneyebilirsiniz.

<a id="preparation-title"></a>

## Başlamadan önce

- Telefon ve televizyonu aynı Wi-Fi ağına bağlayın. Kumandayı hazır bulundurun.
- Android TV'nin standart altı haneli kodla eşleştirme yöntemi Android 13 veya üzerini gerektirir. Televizyonda «Eşleştirme koduyla cihaz eşleştir» varsa [TV eşleştirme adımlarını](#section-2) izleyin. [Android kablosuz hata ayıklama açıklaması](https://developer.android.com/tools/adb#wireless).
- Televizyonda ağ üzerinden hata ayıklama zaten açıksa ve yalnızca IP ile port gerekiyorsa [adres ve port girme adımlarını](#section-3) izleyin.
- Televizyonda yalnızca «USB hata ayıklama» anahtarı varsa bu modelin ağ üzerinden bağlantıyı destekleyip desteklemediğini önce üretici belgelerinden doğrulayın.
- Bağlandıktan sonra [terminalden TV bağlantısını kontrol edebilirsiniz](#connection-check).
- TCL televizyon yeniden başlatılınca adres ve portun kullanılamadığını gösteriyorsa [TCL televizyona yeniden bağlanma](#tcl-google-tv-debug-port-unavailable) adımlarına bakın.
- Fire TV'de 5555 göründüğü hâlde bağlanamıyor musunuz? Önce [Fire OS mu Vega OS mu kullanıldığını kontrol edin](#fire-tv-vega-os).

Ayarlar ekranı sistem sürümüne göre değişebilir. IP adresini, portu ve eşleştirme kodunu girerken bağlanmak istediğiniz cihazda gösterilen bilgileri kullanın.

<a id="section-1"></a>

## Televizyonda hata ayıklamayı açın

1. Kumandayla televizyon ayarlarını açın. «Cihaz tercihleri»ne (Device Preferences), ardından «Hakkında»ya (About) girin.

   ![About (Hakkında) bölümünden sürüm bilgileri sayfasına girin.](../assets/tutorials/t101.webp)

   About (Hakkında) bölümünden sürüm bilgileri sayfasına girin.

2. «Derleme numarası»nı seçin. Geliştirici seçeneklerinin açıldığını belirten mesajı görene kadar kumandanın onay tuşuna art arda basın.

   ![Android TV OS build'i (derleme numarası) seçip kumandanın onay tuşuna art arda basın.](../assets/tutorials/t102.webp)

   Android TV OS build'i (derleme numarası) seçip kumandanın onay tuşuna art arda basın.

3. Cihaz tercihlerine dönüp «Geliştirici seçenekleri»ni açın.

   ![Developer options'ı (Geliştirici seçenekleri) açın.](../assets/tutorials/t103.webp)

   Developer options'ı (Geliştirici seçenekleri) açın.

4. USB hata ayıklamayı veya televizyondaki ADB hata ayıklama seçeneğini açın.

   ![Geliştirici seçeneklerinde USB hata ayıklama veya ADB hata ayıklama anahtarını bulun.](../assets/tutorials/t104.webp)

   Geliştirici seçeneklerinde USB hata ayıklama veya ADB hata ayıklama anahtarını bulun.

5. «Kablosuz hata ayıklama» varsa girip açın.

   ![Kablosuz hata ayıklamayı açmak için Enabled'ı seçin.](../assets/tutorials/t105.webp)

   Kablosuz hata ayıklamayı açmak için Enabled'ı seçin.


<a id="sony-bravia-developer-options"></a>

### Sony BRAVIA'da derleme numarasına 7 kez bastım ama geliştirici seçeneklerini bulamıyorum

Sony BRAVIA BZ40P, BZ35P ve BZ30P serisi ticari ekranlar içindir.

1. Kumandanın «Seçenekler» tuşuna basın. «Ayarlar → Hakkında» bölümünde «Android TV OS derlemesi»ni seçin.
2. Onay tuşuna art arda 10 kez basın. Ardından «Ayarlar → Sistem → Geliştirici seçenekleri»nden kablosuz hata ayıklamayı açın.

- [Sony BRAVIA ticari ekran kılavuzu](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### SHIELD TV'de USB hata ayıklama açık ama bilgisayar cihazı bulamıyor

SHIELD TV'de iki USB-A girişi var ve Micro-USB hata ayıklama girişi yoksa bilgisayara bağlanmak için aşağıdaki adımları izleyebilirsiniz.

1. «Geliştirici seçenekleri → USB hata ayıklama»nın açık olduğunu doğrulayın. Ardından üretici kılavuzuna göre HDMI'dan en uzaktaki USB girişini kullanarak bilgisayara bağlayın.
2. Hata ayıklama bittikten sonra bu girişe USB bellek, klavye gibi çevre birimleri takacaksanız önce varsayılan USB moduna dönün.

- [NVIDIA SHIELD TV MTP ve ADB girişleri açıklaması](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TCL televizyonda IP ve port görünüyor ama eşleştirme kodu seçeneği yok

Bu sorun V8-0015T11-LF1V487 sürümünü kullanan TCL 85Q9M Pro ve 75Q9L Pro modellerinde görülebilir.

1. Televizyonun «Ayarlar → Hakkında» bölümünde modeli ve donanım yazılımı sürümünü doğrulayın.
2. ADB'yi açtığınızda yalnızca IP adresi ve port görünüyor, «Eşleştirme koduyla cihaz eşleştir» seçeneği bulunmuyorsa TCL desteğine TV modelinizi ve sürümünü bildirin. Bu televizyonda bağlantıya nasıl izin verilmesi gerektiğini sorun.


<a id="insignia-f30-developer-options-sign-in"></a>

### Insignia F30'da 7 kez bastım ama geliştirici seçeneklerini bulamıyorum

Insignia F30'unuz Fire OS kullanıyorsa ve Amazon hesabına henüz giriş yapmadıysanız önce giriş yapıp «Geliştirici seçenekleri»ni tekrar arayabilirsiniz.

1. Önce televizyonda Amazon hesabınıza giriş yapın.
2. «Ayarlar → Fire TV'm → Hakkında» bölümünü açın. TV adını seçip kumandanın onay tuşuna 7 kez basın. Ardından bir önceki ekrana dönüp «Geliştirici seçenekleri»ne bakın.

- [Home Assistant Insignia F30 cihaz hazırlama açıklaması](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Amazon Fire TV ADB hata ayıklamayı açma açıklaması](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV'de geliştirici seçenekleri var ama ADB bağlanmıyor

Fire TV Stick 4K Select (2025) gibi Vega OS kullanan Fire TV cihazları içindir.

1. «Ayarlar → Fire TV'm → Hakkında» bölümünden sistemi doğrulayın veya model numarasıyla Amazon'un cihaz tablosuna bakın.
2. Vega OS ise Amazon'un VDA hata ayıklama adımlarını izleyin. 5555 portunu görseniz bile buradaki ADB adımlarıyla bağlanamazsınız.

- [Amazon Fire TV model ve sistem tablosu](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Amazon Vega OS hata ayıklama açıklaması](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### Fire TV akıllı televizyonda USB girişi var ama bilgisayar ADB cihazı bulamıyor

Fire OS'un televizyona yerleşik olduğu modellerde Amazon, ADB bağlantısı için Wi-Fi kullanılmasını belirtir.

1. Televizyonun «Geliştirici seçenekleri»nde «ADB hata ayıklama»yı açın.
2. Televizyonu ve adb toolbox'ın çalıştığı cihazı aynı güvenilir Wi-Fi ağına bağlayın. Ardından [adres ve port girme adımlarını](#section-3) izleyin.

- [Amazon Fire TV akıllı televizyon hata ayıklama açıklaması](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Fire TV'de USB hata ayıklamayı açınca USB bellek veya klavye çalışmıyor

Bu durum Fire OS kullanan ve ayrı bir «USB hata ayıklama» anahtarı açılmış Fire TV cihazları içindir.

1. USB hata ayıklama işlemi bitince Fire TV'nin «Geliştirici seçenekleri»nde «USB hata ayıklama»yı kapatın.
2. USB belleği veya klavyeyi tekrar takıp çalıştığını kontrol edin.

- [Amazon Fire TV USB hata ayıklama açıklaması](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Televizyon eşleştirme kodu veriyorsa

1. Televizyonun kablosuz hata ayıklama ana sayfasındaki IP adresini ve bağlantı portunu not edin.

   ![Ana sayfadaki IP'yi adres alanına, portu «Bağlantı portu»na girin.](../assets/tutorials/t106.webp)

   Ana sayfadaki IP'yi adres alanına, portu «Bağlantı portu»na girin.

2. Televizyonda eşleştirme kodu penceresini açın. Eşleştirme portunu ve kodunu not edip pencereyi açık tutun.

3. Telefonda adb toolbox'ı açın. «Cihazlar» sayfasından «Yeni cihaz ekle → Uzaktan bağlantı → Evrensel yöntem → Devam et» yolunu izleyin.

4. «Eşleştirme kodu» anahtarını açın. «TCP/IP 5555'i etkinleştir (önerilen)»i kapatın.

5. Telefona TV'nin «Kablosuz hata ayıklama» ana sayfasındaki IP ve «Bağlantı portu»nu girin. Ardından TV'nin eşleştirme penceresindeki «Eşleştirme portu»nu ve altı haneli «Eşleştirme kodu»nu girin.

   ![Penceredeki portu «Eşleştirme portu»na, altı haneli sayıyı «Eşleştirme kodu»na girin.](../assets/tutorials/t107.webp)

   Penceredeki portu «Eşleştirme portu»na, altı haneli sayıyı «Eşleştirme kodu»na girin.

6. Telefonda «Eşleştir»e dokunun. «Cihaz eşlendi. Artık bağlanabilirsiniz.» mesajını bekleyin.

7. «Bağlan»a dokunun. Eşleştirildiği hâlde bağlanmıyorsa TV'nin «Kablosuz hata ayıklama» ana sayfasından IP adresini ve bağlantı portunu tekrar kontrol edin. Televizyonun Wi-Fi ağı değiştiyse telefonu da aynı ağa bağlayın.


### Chromecast Ethernet'e bağlıyken kablosuz hata ayıklama eşleştirmesi takılıyor

Android 14 kullanan Chromecast with Google TV Ethernet kablosuyla bağlıysa ve eşleştirme tamamlanmıyorsa Wi-Fi'ye geçmeyi deneyebilirsiniz.

1. Önce Ethernet kablosunu çıkarın. Chromecast ve telefonu aynı güvenilir Wi-Fi ağına bağlayın.
2. Chromecast'te «Kablosuz hata ayıklama»yı yeniden açıp yeni bir eşleştirme kodu alın.


<a id="section-3"></a>

## Televizyon yalnızca IP ve port veriyorsa

1. Televizyonda ağ üzerinden hata ayıklamanın açık olduğunu doğrulayın. Anahtarı bulamıyorsanız önce üreticiye bu modelin destekleyip desteklemediğini sorun.

2. Televizyon ayarlarından veya üretici belgelerinden IP adresini ve portu bulun. Yaygın port 5555'tir; televizyonun gerçekten kullandığı portu esas alın.

3. Telefonda adb toolbox'ı açıp «Yeni cihaz ekle → Uzaktan bağlantı → Evrensel yöntem»i seçin ve «Devam et»e dokunun.

4. «Eşleştirme kodu» anahtarını kapatın.

5. Televizyonun IP adresini ve bağlantı portunu girin.

   ![Televizyonun gerçek IP adresini ve portunu girin.](../assets/tutorials/t20.webp)

   Televizyonun gerçek IP adresini ve portunu girin.

6. «Bağlan»a dokunun.

7. Televizyonda hata ayıklama izni istendiğinde kumandayla onaylayın.


<a id="philips-tpm191e-network-adb"></a>

### Philips televizyonda eşleştirme kodu seçeneği yok ve ilk bağlantı yetkisiz görünüyor

Ethernet kablosuyla bağlı şu Philips modellerinde ilk bağlantı yetkisiz görünebilir: Android TV 12 (STT2.230526.001, 4215) kullanan 55OLED705/12, 43PUS7304/12 ve 55PUS7334/12.

1. Televizyonun «Geliştirici seçenekleri»nde «USB hata ayıklama»yı açın. Ardından ağ ayarlarından TV'nin IP adresine bakın.
2. Telefonu televizyonun bağlı olduğu ev ağına bağlayın. TV'nin IP adresi ve 5555 portuyla bağlanın. Televizyonda «USB hata ayıklamasına izin ver» penceresi açıldığında kumandayla onaylayıp tekrar bağlanın.


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant TCL televizyonu kontrol edebiliyor ama adb toolbox bağlanamıyor

TCL 55C61B (Google TV 12, donanım yazılımı V8-0008T01-LF1V548.002110) televizyonunuz Home Assistant'ın «Android Debug Bridge» entegrasyonuyla kontrol ediliyorsa önce bunu duraklatıp tekrar deneyebilirsiniz.

1. Home Assistant'ta bu televizyonun «Android Debug Bridge» entegrasyonunu duraklatın.
2. adb toolbox'a dönüp televizyona yeniden bağlanın.

- [Home Assistant ADB bağlantı sorunlarını giderme](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### USB hata ayıklamayı açınca TV kutusunun USB ağ adaptörü bağlantısı kopuyor

Xiaomi TV Box S 3. nesil (MiTV-AFMU0, Google TV 14), USB ağ adaptörüyle bağlıyken «USB hata ayıklama» açılır açılmaz ağ bağlantısı kesiliyorsa önce Wi-Fi'ye geçebilirsiniz.

1. Hata ayıklamaya devam edecekseniz önce TV kutusunu güvenilir bir Wi-Fi ağına bağlayın. Ardından ağ ayarlarında gösterilen güncel IP adresiyle bağlanın.
2. Hata ayıklama bitince «USB hata ayıklama»yı kapatıp USB ağ adaptörünün yeniden bağlandığını kontrol edin.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### Xiaomi veya REDMI televizyona yeniden başlatma sonrası bağlanılamıyor

Xiaomi veya REDMI MiTV-ASTP0 (mulan, Android 9) kullanıyorsanız yeniden başlatma sonrasında «ADB hata ayıklama»nın kapanıp kapanmadığını kontrol edin.

1. Televizyonun geliştirici seçeneklerine dönüp ADB hata ayıklamayı yeniden açın.
2. Ağ ayarlarından televizyonun güncel IP adresini doğrulayıp adb toolbox'ta yeniden bağlanın.


<a id="insignia-f30-screen-off-disconnect"></a>

### Insignia F30 ekranı kapanınca ADB bağlantısı kopuyor

Fire OS kullanan Insignia F30 serisi içindir. Aşağıdaki ayar için televizyonda «Ekran kapalıyken sesli komutları kullan» seçeneği bulunmalıdır.

1. Kumandayla televizyonu uyandırın, ardından adb toolbox'tan bağlanın.
2. Ekran kapalıyken bağlantının sürmesi gerekiyorsa «Ayarlar → Görüntü ve sesler → Güç denetimleri»ni açın. «Ekran kapalıyken sesli komutları kullan»ı etkinleştirin.
3. Ekranı kapatıp tekrar deneyin. Bu ayarı açmak bekleme modundaki güç tüketimini artırır.

- [Home Assistant Insignia F30 bağlantı kopması açıklaması](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Amazon Fire TV düşük güç modu açıklaması](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### Yeniden başlatma sonrası eşleştirme çalışıyor ama «IP adresi ve port» kullanılamıyor

Bu sorun TCL 65Q7D Pro (V8-T653T01-LF1V641) ve TCL 65T8C (V8-T653T01-LF1V643) modellerinde, Google TV (Android 14, UTT2.250416.001 AU02) sürümünde görülebilir.

1. Televizyonun Wi-Fi ağına bağlanmasını bekleyin. Ardından «Kablosuz hata ayıklama»yı kapatıp yeniden açın.
2. 65T8C'de hâlâ «Kullanılamıyor» yazıyorsa ve TV güncelleme yapmıyorsa önce televizyonu normal şekilde kapatın, sonra elektriğini kesip yeniden açın.
3. «IP adresi ve port» sayısal değer gösterdiğinde adb toolbox'ta yeni adres ve bağlantı portuyla bağlanın.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### Projektörde hata ayıklama açık görünüyor ama ağ bağlantısı reddediliyor

Aurzen BOOM air'da (Google TV, Android 11, sürüm RTMA.250416.043) daha önce komutla ADB'yi kapattıysanız ancak ayarlarda «USB hata ayıklama» hâlâ açık görünüyorsa bu anahtarı yeniden açmayı deneyebilirsiniz.

1. Projektörün «Geliştirici seçenekleri»nde «USB hata ayıklama»yı kapatıp açın. Ardından projektörü yeniden başlatın.
2. Telefonu ve projektörü aynı güvenilir Wi-Fi ağına bağlayın. Ardından [adres ve port girme adımlarını](#section-3) izleyin. Bu sürümde 5555 portunu deneyebilirsiniz.

- [BOOM air resmî yardım sayfası](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Bağlantıyı kontrol edin

1. adb toolbox'ın «Cihazlar» sayfasında televizyonun «Bağlandı» durumunda olduğunu kontrol edin.
2. Televizyonun sağındaki dişli simgesine dokunup «Bu cihazı seç»i seçin. «Cihaz seçildi» mesajını bekleyin.
3. «Terminal»i açın. «Cihaz listesi»nde bu cihazın adını taşıyan terminal kartına dokunun. Cihazın terminali zaten açıksa ilgili sekmeye geçin. `pwd` yazıp gönderin. Tek başına `/` dâhil bir klasör yolu görünüyorsa bu cihazın terminali yanıt veriyordur.
4. Komut sonuç vermiyorsa [bağlantı var ama komut çalışmıyor](FAQ.md#faq-command-not-working) adımlarını izleyin.
5. «TV kumandası»nı açın. Bir yön tuşuna basıp TV menüsünde seçili öğenin değişip değişmediğine bakın.
