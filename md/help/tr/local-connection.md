<a id="tutorial-local-connection"></a>

# Kendi telefonunuza bağlanma

Kablosuz hata ayıklamayı destekleyen Android 11 ve üzeri telefonlarda doğrudan aynı telefonda eşleştirme yapın. Bildirimden kod girme, bağlanıp cihazı seçme ve bağlantı koptuğunda yeniden bağlanma adımlarını izleyin.

[README](../../../README.md) · [Yardım merkezi](README.md) · [Sık sorulan sorular](FAQ.md) · [Kılavuzlar](tutorials.md) · [Languages](../README.md)

## Kılavuzun içeriği

- [Başlamadan önce](#preparation-title)
- [Kablosuz hata ayıklamayı açın](#section-1)
- [Eşleştirme kodunu girin](#section-2)
- [İsteğe bağlı: Eşleştirme sırasında bağlantı portunu sabitleyin](#tcpip-on-pairing)
- [İsteğe bağlı: Bağlı bir cihazın portunu sabitleyin](#tcpip-connected-device)
- [Yeniden başlatma sonrası bağlantıyı kurma](#tcpip-reconnect)
- [Bağlantıyı kontrol edin](#connection-check)

Telefonunuz Android 11 veya üzerini kullanıyorsa ve ayarlarında «Kablosuz hata ayıklama» anahtarı varsa aynı telefonda doğrudan eşleştirip bağlanabilirsiniz. adb toolbox'ın «Cihazlar» sayfasında telefon «Bağlandı» göründüğünde onu seçerek araçları açabilir veya komut çalıştırabilirsiniz.

Bu anahtar yoksa veya bilgisayar kullanmak istiyorsanız [kablosuz hata ayıklamayı açma](open-wireless-debugging.md) adımlarını izleyin. Bağlantı portunun değişmemesini istiyorsanız aşağıdaki sabit port ayarına bakın.

<a id="preparation-title"></a>

## Başlamadan önce

- Telefon Android 11 veya üzerini kullanmalı ve «Kablosuz hata ayıklama» özelliğine sahip olmalıdır.
- Önce telefonu Wi-Fi ağına bağlayın.
- adb toolbox'ın bildirim göndermesine izin verin. Eşleştirme sırasında kodu bildirim alanına gireceksiniz.

Ayarlar ekranı sistem sürümüne göre değişebilir. IP adresini, portu ve eşleştirme kodunu girerken bağlanmak istediğiniz cihazda gösterilen bilgileri kullanın.

<a id="section-1"></a>

## Kablosuz hata ayıklamayı açın

1. Telefon ayarlarında «Telefon hakkında» bölümünü açın.

   ![Ayarlarda «Telefon hakkında»yı bulun.](../assets/tutorials/t1.webp)

   Ayarlarda «Telefon hakkında»yı bulun.

2. «Derleme numarası»nı veya «Yapım numarası»nı bulun. Geliştirici seçeneklerinin açıldığını belirten mesajı görene kadar art arda dokunun.

   ![Görseldeki Build number'a, yani «Derleme numarası»na art arda dokunun.](../assets/tutorials/t2.webp)

   Görseldeki Build number'a, yani «Derleme numarası»na art arda dokunun.

3. Ayarlara dönüp «Sistem → Geliştirici seçenekleri»ni açın. Bazı telefonlarda bu seçenek «Sistem» bölümünde değildir; ayarlarda «Geliştirici seçenekleri»ni arayabilirsiniz.

   ![Developer options'ı (Geliştirici seçenekleri) açın.](../assets/tutorials/t3.webp)

   Developer options'ı (Geliştirici seçenekleri) açın.

4. Telefon «USB hata ayıklama»yı veya «Yalnızca şarj modunda ADB hata ayıklamasına izin ver»i açmanızı isterse önce bunu açın. Sonraki adımda «Kablosuz hata ayıklama»yı açın.

   ![USB hata ayıklama anahtarı, hata ayıklama ayarları bölümündedir.](../assets/tutorials/t4.webp)

   USB hata ayıklama anahtarı, hata ayıklama ayarları bölümündedir.

5. «Kablosuz hata ayıklama»ya girip anahtarı açın.

   ![Wireless debugging'i (Kablosuz hata ayıklama) açın.](../assets/tutorials/t5.webp)

   Wireless debugging'i (Kablosuz hata ayıklama) açın.


<a id="section-2"></a>

## Eşleştirme kodunu girin

1. adb toolbox'ın «Cihazlar» sayfasında «Yeni cihaz ekle»ye dokunun.

2. «Yerel bağlantı» ve «Shizuku»yu seçip «Devam et»e dokunun.

3. Kurulum sayfasında «Bağlan»a dokunun. «TCP/IP 5555'i etkinleştir (önerilen)» varsayılan olarak açıktır. Eşleştirme ve bağlantı başarılı olduğunda uygulama bağlantı portunu 5555 olarak sabitlemeyi dener.

4. Yerel ağ izni istenirse «Erişime izin ver»e dokunup sistem penceresinde izin verin. Uygulamaya dönünce işlem devam eder; «Bağlan»a tekrar dokunmanız gerekmez.

5. adb toolbox «Bildirimlere izin ver» penceresini açarsa «Tamam»a, ardından sistem penceresinde «İzin ver»e dokunun. Kurulum sayfasına dönüp «Bağlan»a tekrar dokunun.

6. Eşleştirme açıklamasında «Tamam»a dokunarak telefonun kablosuz hata ayıklama ayarlarına gidin.

7. «Eşleştirme koduyla cihaz eşleştir»e dokunun ve pencereyi açık tutun.

   ![Penceredeki altı haneli sayı, girmeniz gereken eşleştirme kodudur.](../assets/tutorials/t6.webp)

   Penceredeki altı haneli sayı, girmeniz gereken eşleştirme kodudur.

8. Bildirim alanını aşağı çekip adb toolbox'ın «Kablosuz eşleştirme» bildirimini genişletin. «Eşleştirme kodunu girin»e dokunun, az önce gördüğünüz altı haneyi yazıp gönder simgesine dokunun.

   Bildirim görünmüyorsa [telefonda eşleştirme kodu var ama bildirim yok](device-debugging-restrictions.md#pairing-notification-missing) adımlarını izleyin. Kodu girdikten hemen sonra işlem başarısız olursa önce [yeni bir eşleştirme kodu alın](device-debugging-restrictions.md#pairing-code-fails).

   ![Eşleştirme kodunu bildirime girip gönder simgesine dokunun.](../assets/tutorials/t7.webp)

   Eşleştirme kodunu bildirime girip gönder simgesine dokunun.

9. «Eşleştirme başarılı» mesajını gördükten sonra adb toolbox'ın «Cihazlar» sayfasına dönün. Telefonun «Bağlandı» durumuna gelmesini bekleyin.

   Eşleştirme başarılı olduğu hâlde bağlantı kurulmadıysa [Bağlantıyı kontrol edin](#connection-check) bölümünde cihaz sayfasındaki moda uygun yeniden bağlanma adımlarını izleyin.

10. Telefon adının sağındaki dişliye, ardından «Bu cihazı seç»e dokunun. «Cihaz seçildi» mesajından sonra bağlantıyı kontrol etmek için [bir komut çalıştırmayı deneyebilirsiniz](#connection-check).


<a id="tcpip-on-pairing"></a>

## İsteğe bağlı: Eşleştirme sırasında bağlantı portunu sabitleyin

1. «Cihazlar» sayfasında «Yeni cihaz ekle»ye dokunup «Yerel bağlantı → Shizuku → Devam et» yolunu izleyin.

2. Kurulum sayfasında «TCP/IP 5555'i etkinleştir (önerilen)» anahtarının açık olduğundan emin olun. Bu seçenek varsayılan olarak açıktır.

3. «Bağlan»a dokunup [bildirimle eşleştirme adımlarını](#section-2) izleyin. Bağlantı kurulduktan sonra uygulama sabit port moduna geçmeyi dener.


- Port 5555 olarak sabitlendiğinde sonraki bağlantıda aynı portu kullanabilirsiniz. Telefon yeniden başlatıldığında genellikle tekrar açmanız gerekir. Bu seçenek bildirimle eşleştirme kurulumunda varsayılan olarak açıktır.

<a id="tcpip-connected-device"></a>

## İsteğe bağlı: Bağlı bir cihazın portunu sabitleyin

1. «Cihazlar» sayfasında ayarlamak istediğiniz cihazı bulun. Sağdaki dişli simgesine dokunup «Bu cihazı seç»i seçin.

2. Cihazın sağındaki dişli menüsünü tekrar açıp «TCP/IP hata ayıklama portunu etkinleştir veya sıfırla»ya dokunun.

3. Port olarak `5555` girip onaylayın.

4. Onayladıktan sonra uygulamanın otomatik olarak yeniden bağlanmasını bekleyin.

5. Cihaz «Bağlandı» durumuna gelince sağdaki dişli menüsünden tekrar «Bu cihazı seç»e dokunun.


<a id="tcpip-reconnect"></a>

## Yeniden başlatma sonrası bağlantıyı kurma

1. Sabit port 5555'i kullanıyorsanız telefon yeniden başlatıldığında genellikle tekrar açmanız gerekir. Kablosuz hata ayıklamayı destekleyen telefonlarda [bildirimle eşleştirme adımlarını](#section-2) izleyerek yeniden bağlanabilirsiniz. USB veri kablosuyla bilgisayara bağlayıp [bilgisayarla açma adımlarını](open-wireless-debugging.md#run-tool) da izleyebilirsiniz.

2. Sabit porta geçilemiyorsa eşleştirme kurulumunda «TCP/IP 5555'i etkinleştir (önerilen)»i kapatıp [bildirimle eşleştirme adımlarıyla](#section-2) bağlanın. Sonrasında Wi-Fi ve kablosuz hata ayıklamayı açık tutun. Ana sayfada o anda gösterilen bağlantı portunu kullanın.

   ![IP address & Port alanında iki noktanın sağındaki sayı bağlantı portudur.](../assets/tutorials/t21.webp)

   IP address & Port alanında iki noktanın sağındaki sayı bağlantı portudur.


<a id="connection-check"></a>

## Bağlantıyı kontrol edin

1. «Terminal»i açın. «Cihaz listesi»nde bu cihazın adını taşıyan terminal kartına dokunun. Cihazın terminali zaten açıksa ilgili sekmeye geçin. `pwd` yazıp gönderin. Tek başına `/` dâhil bir klasör yolu görünüyorsa bu cihazın terminali yanıt veriyordur.
2. Komut sonuç vermiyorsa [bağlantı var ama komut çalışmıyor](FAQ.md#faq-command-not-working) adımlarını izleyin.

### Bağlantı kurulamıyorsa

#### Cihaz sayfasında «Eşleme modu» görünüyorsa

1. Wi-Fi ve kablosuz hata ayıklamayı açık tutun. Telefonun kablosuz hata ayıklama ana sayfasındaki IP adresini ve bağlantı portunu not edin.
2. adb toolbox'ta «Yeni cihaz ekle → Yerel bağlantı → Evrensel yöntem → Devam et» yolunu izleyin.
3. «Eşleştirme kodu» anahtarını açık tutun. «TCP/IP 5555'i etkinleştir (önerilen)»i kapatın. Mevcut eşleştirme izni kullanılacağı için tekrar eşleştirme kodu girmeniz gerekmez.
4. Not ettiğiniz IP adresini ve bağlantı portunu girip «Bağlan»a dokunun. «Eşleştir»e tekrar dokunmanız gerekmez.
5. Yetkilendirme hatası alırsanız önce [ADB yetkilendirme adımlarını](FAQ.md#faq-unauthorized-device) kontrol edin, ardından [eşleştirme kodunu yeniden girin](#section-2).

#### Cihaz sayfasında «TCP/IP kablosuz mod» ve port 5555 görünüyorsa

1. adb toolbox'ın «Cihazlar» sayfasında «Yeni cihaz ekle»ye dokunup «Yerel bağlantı → Evrensel yöntem → Devam et» yolunu izleyin.
2. «Eşleştirme kodu» anahtarını kapatın.
3. IP adresine `127.0.0.1`, bağlantı portuna `5555` yazın.
4. «Bağlan»a dokunun.

#### TCP/IP 5555'e geçilemiyor

1. Shizuku kurulum sayfasına dönüp «TCP/IP 5555'i etkinleştir (önerilen)»i kapatın.
2. Wi-Fi ve kablosuz hata ayıklamayı açık tutun. [Eşleştirme kodunu girme](#section-2) adımlarını izleyerek yeniden bağlanın.

#### Bağlı cihazın portu sabitlendikten sonra otomatik yeniden bağlantı başarısız oluyor

1. «Yeni cihaz ekle»ye dokunun. Kendi telefonunuz için «Yerel bağlantı»yı, başka bir cihaz için «Uzaktan bağlantı»yı seçin.
2. «Evrensel yöntem»i seçip «Devam et»e dokunun. «Eşleştirme kodu» anahtarını kapatın.
3. Kendi telefonunuza bağlanırken IP adresine `127.0.0.1` yazın. Başka bir cihaza bağlanırken o cihazın Wi-Fi ayarlarında gösterilen IP adresini girin.
4. Bağlantı portuna `5555` yazıp «Bağlan»a dokunun.
