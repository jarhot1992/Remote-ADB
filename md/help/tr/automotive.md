<a id="tutorial-automotive"></a>

# Android araç sistemine bağlanma

Ağ üzerinden ADB hata ayıklamayı destekleyen Android araç sistemini telefonun erişim noktasına bağlayın. adb toolbox’a bağlantı bilgilerini girin, araç sistemini seçin ve terminalden bağlantıyı kontrol edin.

[README](../../../README.md) · [Yardım merkezi](README.md) · [Sık sorulan sorular](FAQ.md) · [Kılavuzlar](tutorials.md) · [Languages](../README.md)

## Kılavuzun içeriği

- [Başlamadan önce](#preparation-title)
- [Araç sistemini telefonun erişim noktasına bağlayın](#section-1)
- [Hata ayıklamayı açıp bağlanın](#section-2)
- [Bağlantıyı kontrol edin](#connection-check)

İşlemleri araç park hâlindeyken yapın. Araç multimedya sistemi ağ üzerinden hata ayıklamayı destekliyorsa telefonun erişim noktasına bağlayın. Ardından adb toolbox ile sisteme bağlanıp onu seçin. «Terminal»de araç sisteminden dönen klasör yolunu görüyorsanız bağlantı çalışıyordur.

<a id="preparation-title"></a>

## Başlamadan önce

- Önce üretici belgelerinden araç sisteminin ağ üzerinden hata ayıklamayı desteklediğini doğrulayın. Yalnızca «USB hata ayıklama» anahtarı varsa ağ üzerinden bağlanıp bağlanamayacağınızı araç üreticisine sorun.
- Araç sistemi erişim noktasına bağlandıktan sonra sistemde hata ayıklama anahtarını da açmanız gerekir.
- Araç sistemi eşleştirme kodu veriyorsa adres, port ve kodu sistemden alın. Telefonda [elle eşleştirme adımlarını](remote-connection.md#section-2) izleyerek girin. Üretici doğrudan IP ve portla bağlanılabileceğini belirtiyorsa aşağıdaki adımları izleyin.

Ayarlar ekranı sistem sürümüne göre değişebilir. IP adresini, portu ve eşleştirme kodunu girerken bağlanmak istediğiniz cihazda gösterilen bilgileri kullanın.

<a id="section-1"></a>

## Araç sistemini telefonun erişim noktasına bağlayın

1. Telefonda Wi-Fi erişim noktasını açın.

2. Araç sisteminin ağ ayarlarından telefonun erişim noktasını seçin. Şifreyi girip bağlanın.


<a id="section-2"></a>

## Hata ayıklamayı açıp bağlanın

1. Üretici yönergelerini izleyerek araç sisteminde doğrudan bağlantıyı destekleyen ağ hata ayıklamasını açın.

2. Araç sistemi telefonun erişim noktasına bağlandıktan sonra sistemin ağ ayarlarından IP adresine bakın. Bağlantı portunu araç ayarlarından veya üretici belgelerinden alın; yaygın değer 5555'tir.

3. adb toolbox'ın «Cihazlar» sayfasında «Yeni cihaz ekle»ye dokunun. «Uzaktan bağlantı» ve «Evrensel yöntem»i seçip «Devam et»e dokunun.

4. adb toolbox'ta «Eşleştirme kodu» anahtarını kapatın.

5. Araç sisteminin IP adresini ve bağlantı portunu girin.

   ![Araç sisteminin IP adresi ve bağlantı portu alanlarını doldurun.](../assets/tutorials/t20.webp)

   Araç sisteminin IP adresi ve bağlantı portu alanlarını doldurun.

6. «Bağlan»a dokunun.

7. Araç sisteminde hata ayıklama izni istendiğinde sistem ekranından izin verin.

   Yine bağlanamıyorsanız önce araç sisteminin telefonun erişim noktasına hâlâ bağlı olduğunu kontrol edin. Ardından güncel IP adresini ve üreticinin verdiği portu doğrulayın. İzin yetersiz uyarısı varsa bu modelde hata ayıklamaya izin verilip verilmediğini üreticiye veya yöneticiye sorun.


### Derleme numarasına art arda dokunmama rağmen araç sisteminde geliştirici seçenekleri açılmıyor

Bazı Android Automotive OS sistemlerinde «Geliştirici seçenekleri»ni açmak için araç üreticisinin izni gerekir.

1. Üretici belgelerinden bu araç modelinde geliştirici seçeneklerinin veya ADB'nin kısıtlanıp kısıtlanmadığını kontrol edin.
2. Bu araç sistemi yalnızca yetkili kişilerin hata ayıklamasına izin veriyorsa araç üreticisine veya yetkili servise nasıl yardım alabileceğinizi sorun.

- [Android Automotive üretici izniyle hata ayıklama açıklaması](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Bağlantıyı kontrol edin

1. adb toolbox'ın «Cihazlar» sayfasına dönüp araç sisteminin «Bağlandı» durumunda olduğunu kontrol edin.
2. Araç sisteminin sağındaki dişli simgesine dokunup «Bu cihazı seç»i seçin. «Cihaz seçildi» mesajını bekleyin.
3. «Terminal»i açın. «Cihaz listesi»nde bu cihazın adını taşıyan terminal kartına dokunun. Cihazın terminali zaten açıksa ilgili sekmeye geçin. `pwd` yazıp gönderin. Tek başına `/` dâhil bir klasör yolu görünüyorsa bu cihazın terminali yanıt veriyordur.
4. Komut sonuç vermiyorsa [bağlantı var ama komut çalışmıyor](FAQ.md#faq-command-not-working) adımlarını izleyin.
