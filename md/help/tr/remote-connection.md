<a id="tutorial-remote-connection"></a>

# Başka bir telefon veya tablete bağlanma

adb toolbox ile başka bir Android telefon veya tablete Wi-Fi üzerinden bağlanın. İlk bağlantıda diğer cihazın eşleştirme kodunu ve portlarını kontrol edin. Önceki eşleştirme geçerliyse doğrudan yeniden bağlanabilirsiniz.

[README](../../../README.md) · [Yardım merkezi](README.md) · [Sık sorulan sorular](FAQ.md) · [Kılavuzlar](tutorials.md) · [Languages](../README.md)

## Kılavuzun içeriği

- [Başlamadan önce](#preparation-title)
- [Android 11 ve üzeri: Kablosuz hata ayıklamayı açın](#section-1)
- [Eşleştirme bilgilerini girip bağlanın](#section-2)
  - [Cihaz zaten eşleştirildiyse ve yalnızca yeniden bağlanacaksanız](#already-paired)
- [Bilgisayarla kablosuz hata ayıklamayı açma (Android 5.0 ve üzeri)](#section-3)
- [Bağlantıyı kontrol edin](#connection-check)

Önce bağlanmak istediğiniz diğer Android telefon veya tablette hata ayıklamayı açın. Ardından kendi telefonunuzdaki adb toolbox ile Wi-Fi üzerinden bağlanın. Diğer cihaz «Bağlandı» göründüğünde yanındaki dişliye, ardından «Bu cihazı seç»e dokunun.

Diğer cihazda «Kablosuz hata ayıklama» anahtarı varsa [eşleştirme koduyla bağlanabilirsiniz](#section-1). Anahtarı bulamıyorsanız veya bilgisayarla ayarlamak istiyorsanız [bilgisayarla kablosuz hata ayıklamayı açma](open-wireless-debugging.md) kılavuzunu izleyin.

<a id="preparation-title"></a>

## Başlamadan önce

- İki cihazı aynı Wi-Fi ağına bağlayın. Misafir Wi-Fi ağları cihazların birbirine bağlanmasına izin vermeyebilir.
- Diğer telefon veya tablette «Ayarlar → Telefon hakkında / Tablet hakkında» bölümünden sistem sürümüne bakın. «Kablosuz hata ayıklama» özelliğinin bulunup bulunmadığını kontrol edin.

Ayarlar ekranı sistem sürümüne göre değişebilir. IP adresini, portu ve eşleştirme kodunu girerken bağlanmak istediğiniz cihazda gösterilen bilgileri kullanın.

<a id="section-1"></a>

## Android 11 ve üzeri: Kablosuz hata ayıklamayı açın

1. Diğer telefon veya tablette ayarları açıp «Telefon hakkında» ya da «Tablet hakkında» bölümüne girin.

   ![Bağlanmak istediğiniz telefonda «Telefon hakkında»yı açın.](../assets/tutorials/t1.webp)

   Bağlanmak istediğiniz telefonda «Telefon hakkında»yı açın.

2. Geliştirici seçenekleri açılana kadar «Derleme numarası»na veya «Yapım numarası»na art arda dokunun.

   ![Derleme numarasına art arda dokunun.](../assets/tutorials/t2.webp)

   Derleme numarasına art arda dokunun.

3. Ayarlara dönüp «Geliştirici seçenekleri»ni açın. Bulamazsanız ayarlarda bu adı arayın.

   ![Developer options'a (Geliştirici seçenekleri) girin.](../assets/tutorials/t3.webp)

   Developer options'a (Geliştirici seçenekleri) girin.

4. «Kablosuz hata ayıklama»ya girin. Telefon USB hata ayıklamayı da açmanızı isterse USB hata ayıklama anahtarını açın.

   ![USB hata ayıklama ve kablosuz hata ayıklama, geliştirici seçeneklerindedir.](../assets/tutorials/t4.webp)

   USB hata ayıklama ve kablosuz hata ayıklama, geliştirici seçeneklerindedir.

5. Kablosuz hata ayıklamayı açın. Ana sayfadaki IP adresini ve bağlantı portunu not edin.

   ![IP address & Port, bağlantı bilgilerine gireceğiniz IP adresini ve bağlantı portunu gösterir.](../assets/tutorials/t5.webp)

   IP address & Port, bağlantı bilgilerine gireceğiniz IP adresini ve bağlantı portunu gösterir.


<a id="section-2"></a>

## Eşleştirme bilgilerini girip bağlanın


### İlk kez eşleştiriyorsanız veya eski eşleştirme geçersizse

1. Diğer telefon veya tablette «Eşleştirme koduyla cihaz eşleştir»e dokunun. Eşleştirme portunu ve kodunu not edin, pencereyi açık tutun.

2. Kendi telefonunuzda adb toolbox'ı açıp «Cihazlar» sayfasında «Yeni cihaz ekle»ye dokunun.

3. «Uzaktan bağlantı» ve «Evrensel yöntem»i seçip «Devam et»e dokunun.

4. «Eşleştirme kodu» anahtarını açın, «TCP/IP 5555'i etkinleştir (önerilen)»i kapatın. Bu kez az önce not ettiğiniz bağlantı portunu kullanın.

5. Kendi telefonunuza IP adresini, bağlantı portunu, eşleştirme portunu ve altı haneli kodu girin. İlk iki bilgi diğer cihazın «Kablosuz hata ayıklama» ana sayfasında, son ikisi eşleştirme penceresindedir. Bilgileri girmeyi bitirene kadar pencereyi açık tutun.

   ![Bağlantı portunu kablosuz hata ayıklama ana sayfasından, eşleştirme portunu eşleştirme kodu penceresinden alın.](../assets/tutorials/t9.webp)

   Bağlantı portunu kablosuz hata ayıklama ana sayfasından, eşleştirme portunu eşleştirme kodu penceresinden alın.

6. Kendi telefonunuzda «Eşleştir»e dokunun. «Cihaz eşlendi. Artık bağlanabilirsiniz.» mesajını görünce aynı sayfada «Bağlan»a dokunun.

   Eşleştirme başarısızsa önce [eşleştirme penceresini yeniden açıp yeni bir kod alın](device-debugging-restrictions.md#pairing-code-fails).

7. «Cihazlar» sayfasına dönüp diğer cihazın «Bağlandı» durumunda olduğunu kontrol edin. Yalnızca eşleştirildiği görünüyorsa [eşleştirildiği hâlde bağlanmayan cihaz](device-debugging-restrictions.md#adb-paired-no-connection) adımlarını izleyin.


<a id="already-paired"></a>

### Cihaz zaten eşleştirildiyse ve yalnızca yeniden bağlanacaksanız

1. Diğer telefon veya tabletin «Kablosuz hata ayıklama» ana sayfasından güncel IP adresine ve bağlantı portuna bakın.

2. adb toolbox'ta «Yeni cihaz ekle → Uzaktan bağlantı → Evrensel yöntem → Devam et» yolunu izleyin.

3. «Eşleştirme kodu» anahtarını açık tutun, «TCP/IP 5555'i etkinleştir (önerilen)»i kapatın. IP adresini ve bağlantı portunu girin. Eşleştirme kodunu tekrar girmeniz gerekmez.

4. «Bağlan»a dokunun. Yetkilendirme hatası alırsanız önce [ADB yetkilendirme adımlarını](FAQ.md#faq-unauthorized-device) kontrol edin, ardından yeniden eşleştirin.


- İki cihazın Wi-Fi ağı değiştiyse veya bağlanılacak cihaz yeniden başlatıldıysa [şu anda gösterilen adres ve portla](device-debugging-restrictions.md#adb-reconnect-after-network) yeniden bağlanın.
- Yetkilendirme hatası alırsanız [cihazı yetkilendirme adımlarını](FAQ.md#faq-unauthorized-device) izleyin.

<a id="section-3"></a>

## Bilgisayarla kablosuz hata ayıklamayı açma (Android 5.0 ve üzeri)

1. Bilgisayar yöntemi, ADB'yi destekleyen Android 11 ve üzeri telefonlarda da kullanılabilir. Bir USB veri kablosu hazırlayın. [Kablosuz hata ayıklamayı açma](open-wireless-debugging.md) kılavuzundaki adımlarla bilgisayar uygulamasını indirin, bağlantıya izin verin ve kablosuz hata ayıklamayı açın. Ardından adb toolbox'a dönüp bağlanın. Ayrıca ADB yüklemeniz veya komut girmeniz gerekmez.


[Kılavuzlar](open-wireless-debugging.md)


<a id="connection-check"></a>

## Bağlantıyı kontrol edin

1. adb toolbox'ın «Cihazlar» sayfasında az önce bağladığınız telefon veya tableti bulun.
2. Cihaz adının sağındaki dişliye, ardından «Bu cihazı seç»e dokunun. «Cihaz seçildi» mesajından sonra araçları açın.
3. «Terminal»i açın. «Cihaz listesi»nde bu cihazın adını taşıyan terminal kartına dokunun. Cihazın terminali zaten açıksa ilgili sekmeye geçin. `pwd` yazıp gönderin. Tek başına `/` dâhil bir klasör yolu görünüyorsa bu cihazın terminali yanıt veriyordur.
4. Komut sonuç vermiyorsa [bağlantı var ama komut çalışmıyor](FAQ.md#faq-command-not-working) adımlarını izleyin.
5. Diğer cihazdaki videoları izlemek için [cihaz dosyalarında videoyu bulup tarayıcıda çevrimiçi oynatabilirsiniz](FAQ.md#faq-photos-and-videos). Önceden indirmeniz gerekmez.

### Bağlantı kurulamıyorsa

#### Kablosuz hata ayıklamayı yeniden açtıktan sonra bağlantı kurulamıyor

1. Kablosuz hata ayıklama ana sayfasındaki bağlantı portunu tekrar kontrol edin; port değişmiş olabilir.
2. Güncel bağlantı portunu adb toolbox'a girip «Bağlan»a dokunun. Eşleştirme izni hâlâ geçerliyse yeniden eşleştirmeniz gerekmez.

#### Telefon yeniden başlatılınca bilgisayarla açılan kablosuz bağlantı çalışmıyor

1. Telefonu USB veri kablosuyla tekrar bilgisayara bağlayın.
2. Bilgisayarda [Open Wireless Debugging](open-wireless-debugging.md#run-tool) uygulamasını yeniden açın. Telefonda hata ayıklamaya izin verin. Bilgisayarda telefonu seçip «Enable wireless debugging»e tıklayın.
