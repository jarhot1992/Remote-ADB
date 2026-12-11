<a id="faq"></a>

# Sık sorulan sorular

[README](../../../README.md) · [Yardım merkezi](README.md) · [Kılavuzlar](tutorials.md) · [Languages](../README.md)

## Soru kategorileri

- [Bağlantı ve eşleştirme](#faq-group-connection-and-pairing)
- [Bağlantı sorunları](#faq-group-connection-troubleshooting)
- [Uygulama ve araç sorunları](#faq-group-app-and-tool-troubleshooting)
- [Komut ve izin sorunları](#faq-group-commands-and-permissions)
- [Veri kurtarma](#faq-group-data-recovery)
- [Özellikleri kullanma ve öğrenme](#faq-group-features-and-learning)
- [Gizlilik ve güvenlik](#faq-group-privacy-and-security)

[Cihazlara göre hata ayıklama kısıtlamaları](device-debugging-restrictions.md)

Android modeline veya görünen mesaja göre çözüm adımlarını bulun: USB ya da kablosuz hata ayıklama bulunamıyor, eşleştirme sonrası bağlanmıyor, bağlantı kopuyor veya izin hatası alınıyor.

<a id="faq-group-connection-and-pairing"></a>

## Bağlantı ve eşleştirme

<a id="faq-connection-methods"></a>

### Hangi cihazı bağlamak istiyorsunuz?

adb toolbox'ta «Cihazlar → Yeni cihaz ekle» yolunu açın. Uygulamanın çalıştığı bu telefona bağlanmak için «Yerel bağlantı», başka bir cihaz için «Uzaktan bağlantı» seçin. Kablosuz hata ayıklamayı bilgisayardan etkinleştirecekseniz bir bilgisayar ve veri aktarabilen USB kablosu hazırlayın.

#### Kendi telefonunuza bağlanın · Yerel bağlantı

adb toolbox'ı açın. «Yeni cihaz ekle» altında «Yerel bağlantı» seçeneğini seçin.

[Kendi telefonunuza bağlanın](local-connection.md#section-1)

##### Shizuku · Önerilen

Kablosuz hata ayıklamayı destekleyen Android 11 ve üzeri telefonlar içindir. Eşleştirme penceresini açın, bildirim panelini aşağı çekip kodu girin. Bilgisayar gerekmez.

[Bu telefonda kablosuz eşleştirme videosu](https://youtube.com/shorts/5k7PbHxuu_8)

##### Evrensel yöntem

Bu telefonun adresini ve portunu girin. Elle eşleştirirken bölünmüş ekranı kullanarak eşleştirme kodu penceresini açık tutun.

[Bu telefonda evrensel yöntemle bağlantı videosu](https://youtube.com/shorts/ePioznkFEVg)

##### Terminal yöntemi

Bu telefona bağlanmak için adb toolbox terminalinde ADB komutunu çalıştırın.

[Bu telefona terminalden bağlanma videosu](https://youtube.com/shorts/PPmwlESYqkw)

#### Başka bir cihaza bağlanın · Uzaktan bağlantı

Başka bir telefon, tablet veya Android TV için önce iki cihazı aynı Wi-Fi ağına bağlayın. Ağ üzerinden hata ayıklamayı destekleyen araç içi Android cihazı için ilgili kılavuzu izleyerek telefonun erişim noktasına bağlanın.

[Başka bir telefona veya tablete bağlanın](remote-connection.md#section-1)

[Android TV'ye veya TV kutusuna bağlanın](android-tv.md#section-1)

[Araç içi Android cihaza bağlanın](automotive.md#section-1)

##### Evrensel yöntem · Önerilen

Önce diğer cihazın adresini ve bağlantı portunu girin. Eşleştirme gerekiyorsa eşleştirme portunu ve kodunu da girin.

[Uzaktan bağlantı için evrensel yöntem videosu](https://youtube.com/shorts/zF-EuqXL35c)

##### Terminal yöntemi

Başka bir cihaza bağlanmak için adb toolbox terminalinde ADB komutunu çalıştırın.

[Terminalden uzaktan bağlantı videosu](https://youtube.com/shorts/07cEMJ6YHII)

#### Bilgisayarla kablosuz hata ayıklamayı açma

ADB'yi destekleyen ve USB hata ayıklaması açılabilen Android 5.0 ve üzeri telefonlarda kablosuz hata ayıklamayı bilgisayardan etkinleştirebilirsiniz. Android 11 ve sonraki sürümler de buna dahildir. Önce «USB hata ayıklama» seçeneğini açın, ardından veri aktarabilen USB kablosuyla bilgisayara bağlayın. Telefonda izin istendiğinde «İzin ver» seçeneğine dokunun. Bilgisayarda işlemin tamamlandığını gördükten sonra kabloyu çıkarın ve adb toolbox'ta «Evrensel yöntem» ile bağlanın. Hedef telefon Android 5 veya 6 kullanıyorsa adb toolbox'ı Android 7.0 veya sonraki bir sürümü kullanan başka bir telefonda çalıştırın.

[Kablosuz hata ayıklamayı bilgisayardan etkinleştirme adımları](open-wireless-debugging.md#download)

**Eşleştirme portu ve bağlantı portu:** Eşleştirme portu ve kodu, «Eşleştirme koduyla cihaz eşleştir» penceresindedir. Android'in kablosuz hata ayıklamasını kullanırken IP adresi ve bağlantı portu ana «Kablosuz hata ayıklama» ekranında görünür. Eşleştirme ve bağlantı bilgilerini ayrı alanlara girin. Eşleştirme portunu bağlantı portu alanına yazmayın.

**Kablosuz hata ayıklama görünmüyor:** Önce «Geliştirici seçenekleri» altında arayın. Telefonda bu seçenek yoksa bilgisayardan etkinleştirebilirsiniz. Televizyonun ağ üzerinden hata ayıklamayı destekleyip desteklemediğini Android TV kılavuzundan kontrol edin.

**Eşleştirme tamamlandı ama bağlantı kurulamıyor:** Android'in kablosuz hata ayıklaması hâlâ açık mı kontrol edin ve ana ekrandaki güncel bağlantı portuna bakın. Başka bir cihaza bağlanırken ikisini de aynı Wi-Fi ağına bağlayın. Misafir ağı cihazlar arası iletişimi engelliyorsa normal Wi-Fi ağıyla tekrar deneyin.

<a id="faq-connection-setup"></a>

### Cihazı bağlamadan önce ne hazırlamalıyım?

Önce hedef cihazda «Kablosuz hata ayıklama» seçeneğini arayın. Başka bir telefon, tablet veya televizyonu bağlarken iki cihazı aynı Wi-Fi ağına bağlayın. Araç içi cihazı telefonun erişim noktasına bağlamak için araç kılavuzunu izleyin.

**Bilgisayarsız eşleştirme:** Telefon Android 11 veya sonraki bir sürümü kullanmalı ve «Kablosuz hata ayıklama» sunmalıdır. Önce Wi-Fi ağına bağlanın, ardından kablosuz hata ayıklamayı açın.

Kendi telefonunuz için [kablosuz hata ayıklamayı açma adımlarını](local-connection.md#section-1) izleyin.

Başka bir telefon veya tablet için [hedef cihazdaki hata ayıklama ayarlarına](remote-connection.md#section-1) bakın.

**Bilgisayardan etkinleştirme:** Bir bilgisayar ve veri aktarabilen USB kablosu hazırlayın. Bu yöntemi ADB destekleyen Android 5.0 ve üzeri telefonlarda deneyebilirsiniz.

Önce [telefonda USB hata ayıklamayı açma adımlarını](open-wireless-debugging.md#prepare-phone) izleyerek telefonu bağlayıp bilgisayara izin verin. Ardından bilgisayar uygulamasından kablosuz hata ayıklamayı açın. İşlem tamamlanınca [adb toolbox bağlantı adımlarına](open-wireless-debugging.md#connect-in-adb-toolbox) göre adres ve portu girin.

**Televizyon veya araç içi cihaz:** Önce cihazın ADB hata ayıklaması sunduğunu doğrulayın ve cihaz türüne uygun kılavuzu izleyin. USB hata ayıklama seçeneğinin bulunması, kablosuz bağlantının hazır olduğu anlamına gelmez.

[Android TV'ye bağlanın](android-tv.md#section-1)

[Araç içi Android cihaza bağlanın](automotive.md)

<a id="faq-local-connection"></a>

### Kendi telefonuma nasıl bağlanırım?

ADB destekleyen Android 5.0 ve üzeri telefonlarda bilgisayarla sabit port 5555'i açabilir, eşleştirme kodu girmeden bağlanabilirsiniz. Bu yöntem Android 11 ve üzeri telefonlarda da kullanılabilir. Ayarlarda «Kablosuz hata ayıklama» varsa doğrudan telefonda eşleştirme de yapabilirsiniz.

#### Bilgisayarsız: telefon kablosuz hata ayıklamayı destekliyorsa

1. adb toolbox'ta «Cihazlar» sayfasını açıp «Yeni cihaz ekle» seçeneğine dokunun.
2. «Yerel bağlantı → Shizuku» seçin ve «Devam et» seçeneğine dokunun.

Hata ayıklamayı açma, izin verme ve eşleştirme kodunu girme adımları için [kendi telefonunuza bağlanma kılavuzunu](local-connection.md) izleyin.

**Bilgisayardan etkinleştirme:** Önce [bilgisayardaki kurulum adımlarını](open-wireless-debugging.md#download) izleyin. İşlem tamamlanınca Android 7.0 veya sonraki sürümlerde [yerel bağlantı adımlarıyla](open-wireless-debugging.md#connect-own-phone) bağlanın. Android 5 veya 6 kullanan telefona başka bir telefondan [uzaktan bağlanmanız](open-wireless-debugging.md#connect-another-phone) gerekir.

Telefon eşleştirilmiş olduğu hâlde bağlanamıyorsanız «Cihazlar» sayfasında adının altındaki «Eşleme modu» veya «TCP/IP kablosuz mod» bilgisine bakın. Ardından [bu telefona yeniden bağlanma adımlarını](local-connection.md#connection-check) izleyin.

<a id="faq-local-connection-without-computer"></a>

### Bilgisayar olmadan kendi telefonuma nasıl bağlanırım?

Android 11 veya sonraki bir sürümü kullanan ve «Kablosuz hata ayıklama» sunan telefona bilgisayarsız bağlanabilirsiniz.

1. Önce telefonu Wi-Fi ağına bağlayın.
2. [Kendi telefonunuza bağlanma adımlarını](local-connection.md) izleyerek eşleştirmeyi tamamlayın.

Android 10 veya daha eski bir sürümde ya da «Kablosuz hata ayıklama» seçeneği olmayan telefonda ilk etkinleştirme için genellikle bilgisayar gerekir. [Kablosuz hata ayıklamayı bilgisayardan etkinleştirme adımlarını](open-wireless-debugging.md#prepare-phone) izleyin. İşlemin tamamlandığını gördüğünüzde kabloyu çıkarıp telefondan bağlanabilirsiniz.

Sabit port 5555 hâlâ açıksa [adb toolbox'ta adres ve portu girerek](open-wireless-debugging.md#connect-own-phone) doğrudan bağlanabilirsiniz. Telefon yeniden başlatıldığında sabit portu genellikle tekrar açmanız gerekir.

<a id="faq-wireless-pairing-code"></a>

### Kablosuz eşleştirme kodu nerede, nasıl girilir?

Hedef cihazda «Geliştirici seçenekleri → Kablosuz hata ayıklama → Eşleştirme koduyla cihaz eşleştir» yolunu açın. Altı haneli kod burada görünür. «Shizuku» ile bu telefonu eşleştirirken bildirim panelini aşağı kaydırın, «Kablosuz eşleştirme» bildirimini genişletin ve «Eşleştirme kodunu girin» seçeneğine dokunun. Başka bir telefon veya tablet için kod penceresini açık bırakın ve kendi telefonunuzdaki adb toolbox'a girin.

Bilgisayar kablosuz hata ayıklamanın açıldığını gösterdiğinde adb toolbox'ta «Eşleştirme kodu» seçeneğini kapatın. Adres ve portu [bağlantı adımlarına](open-wireless-debugging.md#connect-in-adb-toolbox) göre girin.

[Eşleştirme kodunu bildirim panelinden girin](local-connection.md#section-2)

Başka bir telefon veya tablet için [eşleştirme bilgilerini elle girin](remote-connection.md#section-2).

Bu telefonu elle bağlarken Ayarlar ve adb toolbox'ı bölünmüş ekranda açık tutmanız gerekir. Bölünmüş ekran desteklenmiyorsa bildirimden eşleştirin.

Başka bir telefona bağlanırken kodu o telefonda açık bırakın ve bilgileri kendi telefonunuzda girin. Bölünmüş ekran gerekmez.

#### Bu telefona bölünmüş ekranla bağlanma

1. adb toolbox'ta «Yerel bağlantı → Evrensel yöntem» seçin ve «Devam et» seçeneğine dokunun.
2. «Eşleştirme kodu» seçeneğini açın, «TCP/IP 5555'i etkinleştir (önerilen)» seçeneğini kapatın. Bu kez kablosuz hata ayıklama ekranındaki bağlantı portunu kullanın.
3. Ayarlar ve adb toolbox'ı bölünmüş ekranda açın; ikisi de ekranda kalsın.
4. Telefonun ana kablosuz hata ayıklama ekranındaki IP adresini ve bağlantı portunu not edin.
5. Kod penceresini açıp eşleştirme portunu ve kodunu not edin. Pencereyi açık bırakın.
6. Bölünmüş ekrandaki adb toolbox'a IP adresini, bağlantı portunu, eşleştirme portunu ve kodunu girin. Ayarlar'daki kod penceresini açık tutun.
7. «Eşleştir» seçeneğine dokunun. «Cihaz eşlendi. Artık bağlanabilirsiniz.» mesajını gördükten sonra «Bağlan» seçeneğine dokunun.

Kod penceresini yeniden açınca kod ve port değişebilir. Telefonda o anda gösterilen değerleri girin.

<a id="faq-wireless-pairing-port"></a>

### Kablosuz eşleştirmede hangi portu girmeliyim?

Bağlantı portunu ana «Kablosuz hata ayıklama» ekranından, eşleştirme portunu «Eşleştirme koduyla cihaz eşleştir» penceresinden alın. Her port, ilgili adreste iki noktadan sonraki sayıdır.

Kablosuz hata ayıklamayı kapatıp açınca bağlantı portu değişebilir. Yeniden bağlanırken ana ekranda o anda görünen portu girin.

**Sabit port 5555 başarıyla açıldıysa:** Bağlantı portuna `5555` yazın ve «Eşleştirme kodu» seçeneğini kapatın. Eşleştirme portu ve kodunu girmeniz gerekmez. [Adres örneğine](open-wireless-debugging.md#connect-in-adb-toolbox) bakabilirsiniz.

Başka bir telefon veya tablet için [eşleştirme bilgileri örneğine](remote-connection.md#section-2) bakın.

<a id="faq-group-connection-troubleshooting"></a>

## Bağlantı sorunları

<a id="faq-connection-troubleshooting"></a>

### Kablosuz hata ayıklamada eşleştirme başarılı olduğu hâlde bağlantı kurulamıyorsa veya bilgisayar telefonu algılamıyorsa ne yapmalıyım?

Eşleştirme tamamlandığı hâlde bağlanamıyorsanız hedef cihazın ana «Kablosuz hata ayıklama» ekranını açın. Güncel IP adresini ve bağlantı portunu adb toolbox'a girip «Bağlan» seçeneğine dokunun. Önceki eşleştirme hâlâ geçerliyse yeniden eşleştirmeniz gerekmez.

**Bilgisayar telefonu algılamıyorsa:** Telefonun kilidini açın, «USB hata ayıklama» seçeneğini etkinleştirin ve izin istendiğinde «İzin ver» seçeneğine dokunun. Veri aktarabilen USB kablosuyla bilgisayara yeniden bağlayın. Telefon hâlâ listede yoksa [kablo, sürücü ve izinleri kontrol edin](open-wireless-debugging.md#computer-usb-problems).

#### Cihaza bir türlü bağlanamıyorum

1. Android'in kablosuz hata ayıklamasını kullanıyorsanız seçeneğin hâlâ açık olduğunu kontrol edin. Sabit port 5555 kullanıyorsanız telefonu yeniden başlattıktan sonra genellikle portu tekrar açmanız gerekir.
2. Başka bir telefon, tablet veya televizyona bağlanırken iki cihazı aynı Wi-Fi ağına bağlayın. Misafir ağı cihazlar arası iletişimi engelliyorsa başka bir ağ kullanın.
3. Android'in kablosuz hata ayıklamasında hedef cihazın ana «Kablosuz hata ayıklama» ekranındaki IP adresini ve bağlantı portunu kontrol edin. Sabit port 5555 kullanırken [sabit port bağlantı adımlarıyla](open-wireless-debugging.md#connect-in-adb-toolbox) adres ve portu karşılaştırın.

**Bilgisayardan etkinleştirmeye geçmek için:** Android 11 ve sonrası dâhil, ADB destekli Android 5.0 ve üzeri telefonlarda [kablosuz hata ayıklamayı bilgisayardan etkinleştirme adımlarını](open-wireless-debugging.md#prepare-phone) izleyebilirsiniz.

**Bilgisayar işlemin tamamlandığını gösteriyorsa:** Yeniden eşleştirmeniz gerekmez. [adb toolbox bağlantı adımlarını](open-wireless-debugging.md#connect-in-adb-toolbox) izleyerek bağlantı türünü, IP adresini ve portu kontrol edin.

**Hata ayıklama kendiliğinden kapanıyor veya yalnızca şarj modunda USB hata ayıklama kesiliyorsa:** [Modelinize uygun USB hata ayıklama ayarlarına](device-debugging-restrictions.md#usb-debugging) bakın.

Yeniden eşleştirmeniz gerekiyorsa aşağıdan bağlanacağınız cihaza uygun adımları seçin.

Kendi telefonunuz: [bildirimden eşleştirme adımları](local-connection.md#section-2).

Başka bir telefon veya tablet: [elle eşleştirme adımları](remote-connection.md#section-2).

Eşleştirilmiş bu telefona hâlâ bağlanamıyorsanız [yeniden bağlanma adımlarını](local-connection.md#connection-check) izleyin.

#### Cihaz bağlı, ancak araç hata veriyor

1. adb toolbox'ın «Cihazlar» sayfasında cihazın sağındaki dişliye dokunup «Bağlantıyı kes» seçeneğini seçin.
2. Yeniden bağlanın ve sağdaki dişli menüsünden «Bu cihazı seç» seçeneğine dokunun.
3. Hata veren aracı yeniden açın.

Hata sürüyorsa uygulamayı indirdiğiniz yerde güncelleme arayın ve uygulamayı yeniden açın. Google Play'den yüklediyseniz [adb toolbox'ın Google Play sayfasında](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox) güncelleme olup olmadığını kontrol edin.

Uygulamayı kaldırmak, uygulamadaki verileri silebilir. Yeniden yüklemeden önce dosyalarınızı ve ayarlarınızı kaydedin. Uygulamayı ilk indirdiğiniz kaynaktan tekrar indirebildiğinizden de emin olun.

<a id="faq-unauthorized-device"></a>

### ADB yetkisiz (`unauthorized`) görünüyorsa ne yapmalıyım?

`unauthorized` veya `$ADB_VENDOR_KEYS` görüyorsanız bağlanmak istediğiniz telefon genellikle hata ayıklamaya henüz izin vermemiştir. USB veya sabit port üzerinden bağlanırken o telefonun kilidini açıp bağlantıya izin verin. Eşleştirme koduyla bağlanıyorsanız o telefondaki eski eşleştirmeyi silip yeniden eşleştirin.

1. Önce bağlanmak istediğiniz telefonun kilidini açın. USB kullanıyorsanız bilgisayarda Open Wireless Debugging'i açın. Sabit port kullanıyorsanız adb toolbox'ta «Bağlan»a dokunun.
2. Telefonda hata ayıklama izni istendiğinde «İzin ver»e dokunun. Sabit portla bağlandığınız cihaza izin verdikten sonra adb toolbox'ın «Cihazlar» sayfasında «Bağlandı» yazdığını kontrol edin.

Kablosuz eşleştirmeden sonra hâlâ yetkilendirme isteniyorsa bağlanmak istediğiniz telefonda «Kablosuz hata ayıklama»yı açın. adb toolbox eşleştirmesini silip yeniden eşleştirin.

Kendi telefonunuz: [bildirimden eşleştirme adımları](local-connection.md#section-2).

Başka bir telefon veya tablet: [elle eşleştirme adımları](remote-connection.md#section-2).

Yetkilendirme sorunu devam ederse adb toolbox'ın ADB anahtarını sıfırlayabilirsiniz. Bu uygulamaya daha önce izin verdiğiniz diğer cihazları da yeniden eşleştirmeniz veya bu cihazlarda bağlantıya tekrar izin vermeniz gerekebilir.

#### Anahtarları sıfırla

1. adb toolbox ayarlarında «ADB anahtarını sıfırla»ya dokunun.
2. Yeniden eşleştirin veya telefonda bağlantıya izin verin.

<a id="faq-pairing-client-error"></a>

### Eşleştirme istemcisi başlatılamıyorsa ne yapmalıyım?

Bu uyarıyı gördüğünüzde bağlanmak istediğiniz telefonda «Kablosuz hata ayıklama»yı açın. Eşleştirme kodunu görüntüleyin ve kod penceresini açık tutun.

1. Başka bir telefona bağlanıyorsanız önce iki telefonu da aynı Wi-Fi ağına bağlayın.
2. Bağlanmak istediğiniz telefonda «Kablosuz hata ayıklama»yı kapatıp açın, ardından «Eşleştirme koduyla cihaz eşleştir»e dokunun.
3. Pencereyi açık tutun ve şu anda gösterilen eşleştirme portu ile kodunu kullanarak tekrar deneyin.

#### Kendi telefonunuza bağlanırken eşleştirme bildirimi gelmiyorsa

1. Sistem ayarlarında adb toolbox'ın bildirim göndermesine izin verin.
2. Kurulum sayfasına dönüp «Bağlan»a dokunun.

«Evrensel yöntem»i seçip [eşleştirme bilgilerini kendiniz de girebilirsiniz](#faq-wireless-pairing-code).

Eşleştirme yine başarısız olursa uygulamayı indirdiğiniz kaynaktan güncelleme olup olmadığını kontrol edin. Uygulamayı yeniden açıp tekrar deneyin. Google Play'den yüklediyseniz [adb toolbox'ın Google Play sayfasından](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox) güncellemeleri kontrol edin. [Android kablosuz eşleştirme kılavuzu](https://developer.android.com/tools/adb#wireless)

Kendi telefonunuz: [aynı telefonda bildirimle eşleştirme](local-connection.md#section-2).

Başka bir telefon veya tablet: [başka bir telefonu ya da tableti elle eşleştirme](remote-connection.md#section-2).

Kodu girdikten hemen sonra eşleştirme başarısız oluyorsa veya eşleştirme hizmeti aranmaya devam ediyorsa [kablosuz eşleştirme sorunlarını giderme adımlarını](device-debugging-restrictions.md#wireless-pairing) izleyin.

Bilgisayarınız varsa Android 5.0 ve üzeri telefonlarda [bilgisayarla kablosuz hata ayıklamayı açma](open-wireless-debugging.md#prepare-phone) yöntemini de kullanabilirsiniz. Bu yöntem USB üzerinden etkinleştirilir. İşlem tamamlandıktan sonra adb toolbox'a dönüp bağlanın; kablosuz eşleştirmeyi tekrar tekrar denemeniz gerekmez.

<a id="faq-adb-server"></a>

### ADB hizmeti başlamıyorsa veya yanıt vermiyorsa ne yapmalıyım?

1. adb toolbox'ın «Cihazlar» sayfasını açın. «ADB hizmeti» kartında «Yeniden başlat»a dokunun.
2. Hizmet «Çalışıyor» durumuna gelince cihaza bağlanın.
3. Cihazın sağındaki dişli simgesine dokunup «Bu cihazı seç»i seçin.
4. Yalnızca hata mesajı portun kullanımda olduğunu açıkça söylüyorsa ayarlardaki «ADB hizmet portu»nu değiştirin.

«ADB hizmet portu», araç kutusunun kendi kullandığı porttur.

Telefon veya televizyona bağlanırken o cihazda gösterilen bağlantı portunu girin.

<a id="faq-unstable-connection"></a>

### ADB bağlantısı kararsızsa ne yapmalıyım?

#### Normal kablosuz hata ayıklama kullanırken

1. Önce telefonun Wi-Fi bağlantısının kopmadığını, ardından «Kablosuz hata ayıklama»nın açık olduğunu kontrol edin.
2. Wi-Fi ağını değiştirdiğinizde veya kablosuz hata ayıklamayı yeniden açtığınızda ana sayfadaki IP adresini ve bağlantı portunu tekrar kontrol edip adb toolbox'a girin.

**Sabit port 5555 açıksa**: Kendi telefonunuza bağlanırken yine `127.0.0.1:5555` kullanın. Başka bir telefona bağlanırken ağ değiştikten sonra o telefonun IP adresini tekrar kontrol edin; port yine `5555` olmalıdır.

#### Bağlantı yalnızca ekran kilitlenince veya uygulama arka plana geçince kopuyorsa

1. adb toolbox ayarlarında «Pil optimizasyonunu yoksay»a dokunun ve uygulamanın arka planda çalışmasına izin verin.
2. Sistemde ayrıca arka plan yönetimi ayarı varsa adb toolbox'ın arka planda çalışmasına izin verin, ardından yeniden bağlanın.

Kendi telefonunuza bağlanırken TCP/IP 5555'i başarıyla açtıktan sonra Wi-Fi'yi kapatabilirsiniz. [Aynı telefona bağlanırken sabit portu açma](local-connection.md#tcpip-on-pairing).

Telefon yeniden başlatıldığında genellikle sabit portu tekrar açmanız gerekir. Bilgisayarla açtıysanız [yeniden başlatma sonrası tekrar açma](open-wireless-debugging.md#after-restart) adımlarını; bildirimle eşleştirerek açtıysanız [yeniden başlatma sonrası bağlantıyı kurma](local-connection.md#tcpip-reconnect) adımlarını izleyin.

<a id="faq-slow-connection"></a>

### Bağlantı kurulamıyorsa veya komut uzun süre sonuç vermiyorsa ne yapmalıyım?

#### «Bağlanıyor» yazısı kaybolmuyorsa

1. Eşleştirme koduyla bağlandığınız bir cihazda «Kablosuz hata ayıklama»nın açık olduğunu kontrol edin. Ana sayfadaki IP adresini ve bağlantı portunu da doğrulayın. Sabit port kullanıyorsanız hâlâ açık olduğundan emin olun. Telefon yeniden başlatıldığında genellikle sabit portu tekrar açmanız gerekir.
2. Başka bir telefona bağlanıyorsanız iki telefonun aynı Wi-Fi ağına bağlı olduğundan emin olup yeniden bağlanın.

#### Bağlandı, ancak komut sonuç vermiyor

1. «Terminal»i açın ve başka bir komutun çalışmadığı bir pencere bulun.
2. Geçerli klasörün konumunu görmek için `pwd` yazın.

**Klasörün konumu görünüyorsa** bağlantı çalışıyordur. İlk komut hâlâ dosya veya veri işliyor olabilir.

**Sonuç görünmüyorsa** [bağlantı var ama komut çalışmıyor](#faq-command-not-working) adımlarını izleyerek yeniden bağlanıp tekrar deneyin.

Çok sayıda dosya tarayan veya çok fazla çıktı veren komutlar biraz zaman alabilir. Canlı günlükler gibi komutlar ise çalışmaya devam eder; bunları elle durdurmanız gerekir.

<a id="faq-multiple-devices"></a>

### Birden fazla cihaz veya emülatör algılandığında nasıl seçim yaparım?

«Cihazlar» sayfasını açın. İşlem yapmak istediğiniz telefon, televizyon veya emülatörün yanında «Bu cihazı seç»e dokunun. «Cihaz seçildi» yazısını gördükten sonra araca veya terminale dönüp devam edin.

1. adb toolbox'ın «Cihazlar» sayfasını açın. Bağlanmak istediğiniz cihaz listede yoksa «Cihaz listesini yenile»ye dokunun.
2. İşlem yapmak istediğiniz cihazı bulun. Sağındaki dişli simgesine dokunup «Bu cihazı seç»i seçin.
3. «Cihaz seçildi» yazısını gördükten sonra terminale dönüp komutu girin.

ADB komutlarını doğrudan, örneğin bilgisayar terminalinden çalıştırıyorsanız hangi cihazda işlem yapılacağını cihazın seri numarasıyla belirtin.

[Cihaz seçme komutu örnekleri](#r7-adb-设备选择命令) · [Android ADB belgeleri](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### ADB cihaz seçme komutları

Yalnızca TCP/IP 5555'i açmak istiyorsanız [Open Wireless Debugging](open-wireless-debugging.md) kullanabilirsiniz. Uygulamayı açın, telefonu seçin ve «Enable wireless debugging»e tıklayın. Ayrıca ADB yüklemeniz gerekmez. Aşağıda elle cihaz seçme örnekleri yer alır.

Aşağıdaki komutları bilgisayarda çalıştırın. ADB henüz yüklü değilse [resmî Platform-Tools indirme sayfasından](https://developer.android.com/tools/releases/platform-tools) bilgisayarınızın sistemine uygun paketi indirip arşivden çıkarın.

Çıkardığınız `platform-tools` klasörüne girin ve bu klasörde bir terminal açın.

Windows PowerShell'de komutun başındaki `adb` yerine `.\adb`; macOS/Linux'ta `./adb` yazın. Sonraki parametreleri değiştirmeyin.

1. Cihaz listesini görmek için aşağıdaki komutu girin.

   ```sh
   adb devices
   ```

   Aşağıdaki listede bir telefon, bir televizyon ve bir emülatör var. İşlem yaparken kendi bilgisayarınızda görünen kimlikleri kullanın.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. İşlem yapmak istediğiniz cihazı bulun ve ilk sütundaki kimliği kopyalayın. İkinci sütundaki `device`, cihazın bağlı olduğunu gösterir. Yukarıdaki örnekte:

   `R58N123ABCD`: USB kablosuyla bağlı telefon.

   `192.168.1.50:5555`: Wi-Fi üzerinden bağlı televizyon.

   `emulator-5554`: Bilgisayardaki Android emülatörü.

   Kendi cihaz listenizde görünen kimlik ve portları kullanın.

3. Aşağıda telefon ve televizyon için ayrı örnekler verilmiştir. `-s` sonrasındaki örnek kimliği az önce kopyaladığınız cihaz kimliğiyle değiştirip komutu çalıştırın.

   Telefonun Android sürümünü görüntüleme

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Televizyonun Android sürümünü görüntüleme

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Komutun döndürdüğü sürüm numarasına bakın.

   Örnek çıktı (bunu girmeniz gerekmez):

   ```text
   14
   ```

   `14` çıktısı, seçili cihazda Android 14 çalıştığını gösterir. Cihazınız farklı bir sürüm numarası gösterebilir.

`-s` yalnızca o komutun hangi cihazda çalışacağını belirtir. Sonraki komutlarda da `-s cihaz_kimliği` kullanmanız gerekir.

Listede `unauthorized` görünüyorsa henüz izin verilmemiştir. Önce [cihazı yetkilendirme adımlarını](#faq-unauthorized-device) izleyin.

Listede `offline` görünüyorsa bağlantıda sorun vardır. [Bağlantı sorunlarını giderme](#faq-connection-troubleshooting) adımlarını izleyerek yeniden bağlanın.

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Uygulama ve araç sorunları

<a id="faq-app-not-working"></a>

### adb toolbox açılmıyorsa veya çalışmıyorsa ne yapmalıyım?

#### Uygulama açılmıyor veya çöküyor

1. Uygulamayı indirdiğiniz kaynaktan güncellemeleri kontrol edin. Google Play'den yüklediyseniz [adb toolbox'ın Google Play sayfasını](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox) açın.
2. Uygulamayı yeniden açın.

Güncelledikten sonra da açılmıyorsa yeniden yüklemeyi deneyebilirsiniz. Uygulamayı kaldırmak, uygulamadaki verileri silebilir. Önce ihtiyacınız olan dosya ve ayarları kaydedin. Uygulamayı ilk indirdiğiniz kaynaktan tekrar indirebildiğinizden de emin olun.

#### Uygulama açılıyor, ancak araçlar çalışmıyor

1. «Cihazlar» sayfasını açın ve işlem yapmak istediğiniz cihazın «Bağlandı» durumunda olduğunu kontrol edin.
2. Cihaz bağlı değilse [bağlanmadan önce yapılacak kontrolleri](#faq-connection-setup) izleyerek hata ayıklama ayarlarını, IP adresini ve portu kontrol edin.
3. Cihazın sağındaki dişli simgesine dokunup «Bu cihazı seç»i seçin.
4. Yalnızca bir araç hata veriyorsa [tek bir araçtaki hatayı giderme adımlarını](#faq-tool-errors) izleyin.

<a id="faq-toolbox-initialization"></a>

### Cihaz «Bağlandı» görünüyor ama araç kutusu açılmıyorsa ne yapmalıyım?

«Cihazlar» sayfasında bağlı telefon veya televizyonun yanındaki dişli menüsünü açıp «Bu cihazı seç»e dokunun. «Cihaz seçildi» yazısını gördükten sonra aracı açın. Yine açılmıyorsa yeniden bağlanıp tekrar deneyin.

1. adb toolbox'ın «Cihazlar» sayfasında cihazın sağındaki dişliye dokunup «Bağlantıyı kes» seçeneğini seçin.
2. Cihaza yeniden bağlanın ve sağdaki dişli menüsünden «Bu cihazı seç»i seçin.
3. Aracı yeniden açın.

Terminal komutları çalıştırabiliyor ama yalnızca bir araç açılmıyorsa [tek bir araçtaki hatayı giderme adımlarını](#faq-tool-errors) izleyin.

Bazı araçlar cihaz bilgilerini okumaya veya sistem işlevlerine erişmeye ihtiyaç duyar. Cihaza bağlanabilmeniz her işlem için yetkiniz olduğu anlamına gelmez.

ADB izinlerinin kısıtlandığı uyarısını görüyorsanız [cihazın hata ayıklama izinlerini](device-debugging-restrictions.md#adb-permissions) kontrol edip hataya uygun adımları bulun. Sistem bazı işlemleri kısıtlamaya devam eder.

<a id="faq-tool-errors"></a>

### Bir aracı kullanırken hata alırsam ne yapmalıyım?

1. adb toolbox'ın «Cihazlar» sayfasında işlem yapmak istediğiniz cihazı bulun ve «Bağlandı» yazdığını kontrol edin.
2. Sağdaki dişli simgesine dokunup «Bu cihazı seç»i seçin.
3. Hata veren aracı yeniden açıp işlemi tekrar deneyin. Hata mesajının tamamını not edin veya ekran görüntüsünü alın.
4. Hata devam ederse telefon modelini, Android sürümünü ve uygulama sürümünü not edin. Hatadan önce hangi düğmelere dokunduğunuzu açıklayın ve geri bildirime hata mesajının tamamını ekleyin.
5. Ekran görüntüsünü göndermeden önce eşleştirme kodu gibi özel bilgileri gizleyin.
6. Sorunu uygulamadaki «Öneriler ve geri bildirim» bölümünden bildirin veya `support@nextaix.com` adresine e-posta gönderin.

<a id="faq-app-info-redirect"></a>

### Uygulama sürekli Android'in «Uygulama bilgileri» sayfasını açıyorsa ne yapmalıyım?

Uygulamayı indirdiğiniz kaynaktan güncellemeleri kontrol edip uygulamayı yeniden açın. Google Play'den yüklediyseniz [adb toolbox'ın Google Play sayfasını](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox) kontrol edin.

#### Dosya açarken veya ekran görüntüsü kaydederken bu sayfaya yönlendiriliyorsanız

1. Telefonda «Ayarlar → Uygulamalar» yolundan adb toolbox'ı bulun ve dosya erişim izinlerini kontrol edin.
2. Android 11 ve üzerindeyseniz ayarlarda «Tüm dosyalara erişim»i arayın, adb toolbox'ı bulup izin verin. Daha eski Android sürümlerinde depolama iznini verin.
3. adb toolbox'a dönüp dosyayı yeniden açın veya ekran görüntüsünü tekrar kaydedin.

Her açılışta «Uygulama bilgileri» sayfasına yönlendiriliyor ancak hangi izni vermeniz gerektiği açıklanmıyorsa sorun çıkmadan önce yaptığınız işlemleri uygulama içi geri bildirimle bildirin.

<a id="faq-libfs-error"></a>

### `lib/arm/libfs.so` dosyasına erişilemiyor veya dosya bulunamıyorsa ne yapmalıyım?

Önce `lib/arm/libfs.so` ifadesinden sonraki hata mesajının tamamını okuyun. Uygulama bileşeninin yüklenememesiyle komutta belirtilen dosyanın bulunamaması farklı çözümler gerektirir.

1. Uygulamayı indirdiğiniz kaynaktan güncellemeleri kontrol edin. Google Play'den yüklediyseniz [adb toolbox'ın Google Play sayfasını](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox) açın. Güncelledikten sonra uygulamayı yeniden açıp tekrar deneyin.
2. Komutu kendiniz yazdıysanız eski uygulama sürümüne ait bir dosya yolu içerip içermediğini ve dosyanın hâlâ o konumda olup olmadığını kontrol edin.
3. Aynı hata devam ederse uygulama içi geri bildirimden hata mesajının tamamını, uygulama sürümünü ve hatadan önceki işlemleri gönderin.

<a id="faq-storage-permission"></a>

### Telefonumdaki dosyalara neden erişim gerekiyor?

Telefondaki dosyaları görüntülemek, başka bir cihazdaki dosyaları telefona kaydetmek veya ekran görüntüsü kaydetmek için adb toolbox'ın telefon depolamasına erişmesine izin vermeniz gerekir.

Android 11 ve üzeri sürümlerde sistem «Tüm dosyalara erişim» izni ister. Eski Android sürümlerinde depolama izni istenir.

Bu izin yalnızca uygulamanın çalıştığı telefonun depolaması içindir. Başka bir telefona bağlandığınızda hangi dosyaları okuyabileceğiniz o telefonun sistem izinlerine bağlıdır. Diğer uygulamaların özel klasörleri korunmaya devam eder. [Android paylaşılan depolama izinleri](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Bu uygulama telefonumda neden var?

1. Telefonda «Ayarlar → Uygulamalar» yolunu açın, adb toolbox'ı bulun ve «Uygulama bilgileri»ne girin.
2. Yükleme kaynağını veya «Uygulama ayrıntıları»nı kontrol edin. Mağaza bağlantısı varsa açıp uygulama adını ve geliştiriciyi doğrulayın.

Uygulama, telefonlar arasında veri aktarımı veya yedekten geri yükleme sırasında da yüklenmiş olabilir. Yalnızca uygulama adına bakarak kimin yüklediğini belirleyemezsiniz. Artık ihtiyacınız olmadığından eminseniz sistem ayarlarından kaldırabilirsiniz.

<a id="faq-group-commands-and-permissions"></a>

## Komut ve izin sorunları

<a id="faq-command-not-working"></a>

### ADB bağlı olduğu hâlde komutlar çalışmıyorsa ne yapmalıyım?

#### Önce bağlantıyı kontrol edin

1. adb toolbox'ın «Cihazlar» sayfasını açıp işlem yapmak istediğiniz cihazın «Bağlandı» durumunda olduğunu kontrol edin.
2. Cihazın sağındaki dişli simgesine dokunup «Bu cihazı seç»i seçin.
3. «Terminal»i açın. «Cihaz listesi»nde cihaz adını gösteren terminal kartına dokunun. Bu cihazın terminali zaten açıksa mevcut sekmeyi kullanın. Listeyi bulamıyorsanız ev simgesine dokunarak listeye dönün. `pwd` yazıp gönderin.

**Klasörün konumu görünüyorsa** bağlantı çalışıyordur. Asıl komutun yazımını, dosya yolunu ve izinlerini kontrol edin.

#### Sonuç görünmüyorsa

1. «Cihazlar» sayfasına dönün. Cihazın sağındaki dişli simgesine dokunup «Bağlantıyı kes»i seçin.
2. Dişli menüsünü tekrar açın, «Bu cihazı seç»e dokunun ve «Cihaz seçildi» mesajını bekleyin.
3. Bu cihazın terminaline dönüp tekrar `pwd` yazın.

Komut ADB izinlerinin kısıtlandığını söylüyorsa [cihazın hata ayıklama izinlerini](device-debugging-restrictions.md#adb-permissions) kontrol edin. Dosyanın bulunamadığını söylüyorsa önce dosyanın şu anda bağlı olduğunuz cihazda bulunduğundan emin olun, ardından dosya yolunu kontrol edin.

<a id="faq-command-errors"></a>

### Komut başarısız oluyorsa veya yanlış sonuç veriyorsa ne yapmalıyım?

1. Önce «Cihazlar» sayfasında hangi cihazın seçili olduğunu kontrol edin. Kendi telefonunuzla başka bir cihazın dosya konumları, sistem sürümleri ve izinleri farklı olabilir.
2. «Dosya bulunamadı» hatası alırsanız dosyanın bağlı olduğunuz cihazda bulunduğundan emin olun. Ardından dosya adını ve tam yolunu doğru yazdığınızı kontrol edin.
3. İzin hatası alırsanız komutun başka uygulamaların özel dosyalarını okumaya veya korunan sistem ayarlarını değiştirmeye çalışıp çalışmadığını kontrol edin.

Dosyanın bu cihazdaki tam yolunu kullanın; örneğin `"/sdcard/Download/My File.txt"`. Örneği gerçek dosya yoluyla değiştirin. Dosya adında boşluk varsa yolun tamamını tırnak içine alın.

Bazı komutlar yalnızca belirli Android sürümlerinde veya modellerde çalışır. Dosya silen ya da sistem ayarlarını değiştiren komutları çalıştırmadan önce ne yaptıklarını öğrenin.

<a id="faq-permission-denied"></a>

### Komut çalıştırırken `Permission denied` görürsem ne yapmalıyım?

`Permission denied`, komutun bağlı cihazın Android sistemi tarafından engellendiği anlamına gelir. Önce komutun ne yapmak istediğine bakın, ardından aşağıdaki uygun adımları izleyin.

#### Başka bir uygulamanın özel dosyalarını okurken

1. Bu dosyalar sistem tarafından korunur. Önce dosyanın bulunduğu cihazda asıl uygulamayı açıp «Dışa aktar» veya «Paylaş» seçeneği olup olmadığına bakın.
2. Varsa ihtiyacınız olan dosyaları «İndirilenler» gibi normal bir klasöre kaydedin, ardından adb toolbox'a dönüp işlemi yapın.

**Betik çalıştırırken**: Android, paylaşılan depolama alanı `/sdcard` üzerinden dosya çalıştırmayı engeller. [ADB geçici dizininde betik çalıştırma](#faq-sdcard-execute-permission) adımlarını izleyin.

**Sistem ayarlarını değiştirirken**: Bazı işlemler yalnızca sistem veya belirli izinlere sahip uygulamalar tarafından yapılabilir.

Hata telefonun ek ADB ayarlarıyla ilgiliyse modelinize göre [cihazın ek hata ayıklama ayarlarını](device-debugging-restrictions.md#adb-permissions) kontrol edin. Bu ayarları değiştirseniz de diğer uygulamaların özel dosyalarına ve korunan sistem işlevlerine erişim kısıtlı kalır.

<a id="faq-stdin-error"></a>

### `sh: <stdin>` hatasında erişim sağlanamıyor veya dosya bulunamıyorsa ne yapmalıyım?

1. Komutun ve dosya adının doğru yazıldığını kontrol edin.
2. Dosyanın şu anda bağlı olduğunuz cihazda bulunduğundan emin olun.
3. Yalnızca dosya adıyla bulunamıyorsa `/sdcard/Download/dosya_adı` gibi tam yolu kullanın. Bu örneği dosyanın gerçek konumuyla değiştirin.
4. Dosya mevcut olduğu hâlde erişilemiyorsa komutun bu dosyayı okuma izni olup olmadığını kontrol edin.

`<stdin>`, Shell'in standart girdisidir; burada terminale yazdığınız girdiyi ifade eder. Dosyanın mı bulunamadığını yoksa okuma izninin mi olmadığını anlamak için hata mesajının devamını okuyun.

<a id="faq-sdcard-execute-permission"></a>

### `/sdcard` içindeki bir betiğe neden çalıştırma izni veremiyorum?

`/sdcard`, telefonun paylaşılan depolama alanıdır. Android buradan doğrudan betik veya program çalıştırmayı engeller. `chmod +x` bu kısıtlamayı kaldıramaz.

#### Güvendiğiniz bir Shell betiğini çalıştırma

1. adb toolbox'ta betiğin bulunduğu cihazın terminalini açın. Aşağıdaki örnekte o cihazın «İndirilenler» klasöründeki `example.sh` kullanılır.
2. Betiği ADB geçici dizinine kopyalamak için `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` yazın. Kaynak yolu betiğin gerçek yoluyla değiştirin. Geçici dizinde aynı adlı dosya olduğu belirtilirse farklı bir hedef dosya adı seçip yeniden kopyalayın.
3. Kopyalama tamamlandıktan sonra `sh "/data/local/tmp/example.sh"` yazın. Önceki adımda hedef dosya adını değiştirdiyseniz burada da aynı adı kullanın.

Kopyalarken izin hatası alırsanız betiği okuyabildiğinizi ve cihazın ADB'nin geçici dizine yazmasına izin verdiğini kontrol edin. İzin hatası betik çalıştıktan sonra çıkıyorsa hangi komutun sistem tarafından engellendiğine bakın.

<a id="faq-slow-commands"></a>

### Komut çok yavaş çalışıyorsa ne yapmalıyım?

1. «Terminal»i açın. Başka komutun çalışmadığı bir pencerede `pwd` yazarak geçerli klasörün konumunu kontrol edin.
2. `pwd` de yavaşsa bağlantıyı kesip yeniden bağlanın. Başka bir telefon veya televizyona bağlanıyorsanız iki cihazın da Wi-Fi bağlantısının kararlı olduğundan emin olun.
3. Yalnızca belirli bir komut yavaşsa çok sayıda dosya tarayıp taramadığını veya fazla çıktı üretip üretmediğini kontrol edin.

Canlı günlükler gibi komutlar çalışmaya devam eder ve genellikle elle durdurulmaları gerekir.

<a id="faq-group-data-recovery"></a>

## Veri kurtarma

<a id="faq-deleted-files"></a>

### Silinen dosyaları kurtarabilir miyim?

adb toolbox silinen dosyaları geri getiremez. «Çek» yalnızca cihazda hâlâ okunabilen dosyaları kopyalar.

Yanlışlıkla sildiyseniz önce çöp kutusuna ve eski yedeklere bakın. Yedeklerin nerede olduğunu bilmiyorsanız telefon üreticisine sorabilirsiniz.

#### Fotoğraflar ve videolar

1. Telefonun galerisinde «Son silinenler»i veya çöp kutusunu açın. Google Fotoğraflar kullanıyorsanız «Koleksiyonlar → Çöp kutusu»na gidin.
2. Geri getirmek istediğiniz fotoğraf veya videoları seçip «Geri yükle»ye dokunun. [Google Fotoğraflar kurtarma kılavuzu](https://support.google.com/photos/answer/9343482)

#### Belgeler ve indirilen dosyalar

1. Dosyayı sildiğiniz uygulamayı açıp çöp kutusuna bakın. Files by Google'da sol üstteki menüden «Çöp kutusu»nu açabilirsiniz.
2. Dosyaları seçip «Geri yükle»ye dokunun. Terminalden silinen dosyalar genellikle bu uygulamaların çöp kutusuna gitmez. [Files by Google kurtarma kılavuzu](https://support.google.com/files/answer/10607740)

Çöp kutusunda bulamazsanız bulut yedeklerinde, bilgisayarda veya hafıza kartında bir kopya olup olmadığını kontrol edin.

Fabrika ayarlarına sıfırlama mevcut yerel verileri siler; yanlışlıkla silinen dosyaları geri getirmez.

<a id="faq-sms-and-chat-recovery"></a>

### SMS veya sohbet geçmişini kurtarabilir miyim?

adb toolbox silinen SMS'leri veya sohbet geçmişini kurtaramaz. Bu kayıtlar sistem veya mesajlaşma uygulaması tarafından saklanır. Kurtarmak için mevcut yedeklerini kontrol etmeniz gerekir.

#### SMS

1. Önce telefon üreticisine bu modelin SMS yedeklerinin nerede olduğunu ve nasıl geri yüklendiğini sorun.
2. Google yedeklemeyi kullandıysanız sistem ayarlarında «Yedekleme»yi arayıp SMS ve MMS mesajlarının yedekte bulunup bulunmadığına bakın.
3. Geri yüklemeden önce yedeğin içeriğini ve geri yükleme yöntemini doğrulayın. [Android yedekleme ve geri yükleme](https://support.google.com/android/answer/2819582)

SMS'leri geri yüklemek için telefonu sıfırlamak gerekiyorsa bunun yerel verileri sileceğini unutmayın. Yalnızca kurtarmayı denemek için telefonu doğrudan sıfırlamayın.

#### Sohbet geçmişi

1. Asıl mesajlaşma uygulamasında «Yedekleme», «Aktarma» seçeneklerini veya resmî kurtarma kılavuzunu arayın.
2. Yedekte kullanılan hesabı ve yedekleme tarihini doğrulayın.
3. Geri yüklemenin mevcut kayıtların üzerine yazıp yazmayacağını kontrol edin. Önce son dönemdeki önemli mesajları kaydedin.

<a id="faq-group-features-and-learning"></a>

## Özellikleri kullanma ve öğrenme

<a id="faq-capabilities"></a>

### adb toolbox ile neler yapabilirim?

Telefon, tablet veya televizyona bağlanıp cihazı seçtikten sonra komut çalıştırabilir, günlükleri görüntüleyebilir, uygulamaları yönetebilir ve dosya aktarabilirsiniz. Sık kullanılan diğer araçlar arasında ekran görüntüsü, TV kumandası, metin girişi ve CPU, bellek ve pil durumunu görüntüleme bulunur.

Kullanabileceğiniz özellikler cihazın Android sürümüne, modeline ve sistemin verdiği izinlere de bağlıdır.

<a id="faq-photos-and-videos"></a>

### Başka bir cihazdaki fotoğraf ve videoları görüntüleyebilir miyim?

Videoları önceden indirmeden doğrudan tarayıcıda oynatabilirsiniz.

1. «Cihazlar» sayfasında fotoğraf veya videoların bulunduğu cihaza bağlanıp cihazı seçin.
2. «Cihaz dosyaları»nı açıp fotoğraf veya videoların bulunduğu klasöre gidin. Listede fotoğraf ve video küçük resimleri görünür.
3. Önizlemeyi açmak için dosya adına dokunun. Video izlemek için tarayıcıdaki oynat düğmesine dokunun.

Video oynatılmıyorsa önce tarayıcının bu video biçimini destekleyip desteklemediğini kontrol edin. Fotoğraf veya videoyu telefonunuza kaydetmek için aşağıdaki «Cihazdan çek» adımlarını izleyebilirsiniz.

#### Fotoğraf veya videoyu telefona kaydetme

1. «Ayarlar → Yerel dosyalar → Varsayılan çekme klasörü»nü açın. Kaydetmek istediğiniz klasöre girip «Varsayılan çekme dizini olarak ayarla»ya dokunun.
2. «Cihaz dosyaları»na dönüp kaydetmek istediğiniz dosyayı bulun. Dosyanın sağındaki üç noktaya, ardından «Cihazdan çek»e dokunun.
3. «Başarıyla kaydedildi» mesajını gördükten sonra telefonun dosya yöneticisiyle seçtiğiniz klasörü açın.

<a id="faq-scheduled-screenshots"></a>

### Gecikmeli veya tekrarlanan ekran görüntüsü alabilir miyim?

Evet. Önce cihazı seçip «Ekran görüntüsü»nü açın. Tek görüntü için «Gecikmeli ekran görüntüsü»nü, belirli aralıklarla görüntü almak için «Tekrarlanan ekran görüntüsü»nü seçin. Görüntüler ayarladığınız ekran görüntüsü klasörüne kaydedilir.

#### Gecikmeli ekran görüntüsü

1. adb toolbox'ın «Ayarlar» bölümünde «Ekran görüntüsü kayıt klasörü»nü seçin.
2. Ekran görüntüsünü almak istediğiniz cihazı seçip «Ekran görüntüsü»nü açın. İşlem menüsünde «Gecikmeli ekran görüntüsü»ne dokunun. Sistem dosya erişimi isterse «İzin ver»e dokunun.
3. 1 ile 60 saniye arasında bir süre girin. Geri sayımı başlatmak için sağ üstteki onay işaretine dokunun. Süre dolduğunda seçtiğiniz klasörde ekran görüntüsünü bulabilirsiniz.
4. Kendi telefonunuza bağlıyken görüntüsünü almak istediğiniz uygulamaya geçebilirsiniz; ekran görüntüsü aracını kapatmayın.

#### Tekrarlanan ekran görüntüsü

1. «Ekran görüntüsü»nün işlem menüsünde «Tekrarlanan ekran görüntüsü»ne dokunun. 1 ile 60 saniye arasında bir aralık girip sağ üstteki onay işaretine dokunun. Her görüntü «Ekran görüntüsü kayıt klasörü»ne kaydedilir.
2. Cihazın bağlantısını açık tutun. Bitirmek için ekran görüntüsü aracının sağ altındaki durdur simgesine dokunun.

Araç önce bir dizin seçmenizi isterse dizini seçtikten sonra «Gecikmeli ekran görüntüsü»ne veya «Tekrarlanan ekran görüntüsü»ne tekrar dokunun. Görüntü alınana kadar bağlantıyı açık tutun ve sayaç çalışırken seçili cihazı değiştirmeyin. Başka sayfaya geçtiğinizde sayaç devam eder. Durdur simgesine dokunarak veya ekran görüntüsü aracını kapatarak sayacı sonlandırabilirsiniz.

<a id="faq-shell-profiles"></a>

### Komut geçmişini ve Shell yapılandırmalarını nasıl kullanırım?

#### Önceki bir komutu yeniden çalıştırma

1. «Terminal» araç çubuğundaki saat biçimli geçmiş simgesine dokunarak önceki komutları görüntüleyin.
2. Giriş alanına eklemek için bir geçmiş komutuna dokunun. Komut bu aşamada hemen çalışmaz.
3. Seçili cihazı ve komuttaki yol ile parametreleri kontrol ettikten sonra çalıştırın.

#### Kayıtlı yapılandırmayı kullanma

1. Sık kullandığınız değişkenleri, komut takma adlarını veya `PATH` değerini adb toolbox'ın «Ayarlar → Ortam değişkenleri» bölümüne kaydedin. `PATH`, komutların hangi klasörlerde aranacağını belirler.
2. Terminale dönün, araç çubuğunu genişletin ve terminal biçimli yapılandırma simgesine dokunarak «Ortam değişkenlerini uygula»yı açın.
3. Kullanmak istediğiniz yerel veya uzak yapılandırmayı seçin. «Ortam değişkenleri uygulandı» mesajından sonra komutunuzu girin.

Cihaz değiştirdiğinizde komuttaki dosya yollarının o cihazda da mevcut olduğunu kontrol edin.

<a id="faq-apk-backup-and-installation"></a>

### APK dosyalarını nereden kaydedebilir veya yükleyebilirim?

Yüklü bir uygulamanın kurulum paketini kaydetmek için uygulama ayrıntılarında «Bu uygulamayı çek»e dokunabilirsiniz. Elde ettiğiniz APK tek başına kurulabiliyorsa sistem dosya yöneticisiyle açabilirsiniz.

adb toolbox'ın dosya aracında bir APK'ya dokunduğunuzda önce bir uyarı, ardından dosya işlem menüsü açılır. [Google Play yükleme izinleri açıklaması](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Kurulum paketini kaydetme

1. «Cihazlar» sayfasında uygulamanın yüklü olduğu cihazı seçin. «Uygulamalar»ı açıp ilgili uygulamanın ayrıntılarına girin.
2. «Bu uygulamayı çek»e dokunun. Telefon dosya erişimi isterse izin verin. Kayıt dizini henüz ayarlanmadıysa istendiğinde bir klasör seçin.
3. «Başarıyla kaydedildi» mesajından sonra telefonun dosya yöneticisiyle mesajda gösterilen yolu açın.

Kurulum paketi yalnızca uygulamayı yüklemek için gerekli dosyaları içerir; sohbet geçmişi, hesaplar ve ayarlar dâhil değildir. Bu verileri asıl uygulama veya Android yedekleme özelliğiyle ayrıca kaydedin. [Android yedekleme ve geri yükleme](https://support.google.com/android/answer/2819582)

Bazı uygulamalar birden fazla APK'dan oluşur. Bunlardan yalnızca birini kaydetmek yeniden yüklemek için yeterli olmayabilir. Bu durumda asıl uygulama mağazasından yükleyin veya yayıncıdan cihazınıza uygun eksiksiz kurulum paketini isteyin. [Android uygulama paketleri açıklaması](https://developer.android.com/guide/app-bundle/)

#### Tek başına kurulabilen APK'yı yükleme

1. Önce paketin güvenilir bir kaynaktan geldiğinden emin olun. Ardından uygulamayı yüklemek istediğiniz cihazda APK'yı sistem dosya yöneticisiyle açın.
2. Sistem yükleyicisiyle kurulumu tamamlayın. Uygulama Google Play'de varsa doğrudan mağazadan da yükleyebilirsiniz.

<a id="faq-battery-simulation"></a>

### Pil simülasyonu ne işe yarar?

Pil simülasyonu, sistemin gösterdiği pil seviyesini veya şarj durumunu geçici olarak değiştirir. Örneğin pil seviyesini düşürerek sistemin düşük pil uyarısı verip vermediğini görebilirsiniz. Simülasyon gerçek pil seviyesini değiştirmez, şarjı başlatmaz veya durdurmaz.

1. Önce işlem yapmak istediğiniz cihazı seçin. «Pil»i açıp «Pil simülasyonunu başlat»a dokunun.
2. Pil seviyesini görmek istediğiniz değere getirin veya şarj durumunu değiştirin. Ardından telefondaki uyarıları kontrol edin.
3. Simülasyonu bitirmek için «Gerçek pil durumunu geri yükle»ye dokunun. Pil sayfası yeniden gerçek pil seviyesini ve şarj durumunu gösterir.

<a id="faq-learn-adb"></a>

### ADB'yi nereden öğrenebilirim?

[Android'in resmî ADB kılavuzuyla](https://developer.android.com/tools/adb) başlayabilirsiniz.

Kılavuzda Wi-Fi üzerinden bağlanma, cihaz listesini görüntüleme, cihaz seçme ve Shell komutlarını çalıştırma anlatılır.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Gizlilik ve güvenlik

<a id="faq-suspicious-device"></a>

### Telefonumun ele geçirildiğinden, kötü amaçlı yazılım yüklendiğinden veya izlendiğimden şüpheleniyorsam ne yapmalıyım?

1. Önce telefon üreticisiyle iletişime geçin. Modeli ve gördüğünüz olağan dışı durumu açıklayıp kontrol için yardım isteyin.
2. Telefonda Google Play varsa mağazadaki profil resminize dokunun. «Play Protect → Ayarlar»ı açıp uygulama taramasını etkinleştirin. [Android güvenlik sorunlarını giderme](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Sistem ayarlarından güvenlik güncellemelerini kontrol edin.
4. Tanımadığınız bir oturum görürseniz güvendiğiniz başka bir cihazdan ilgili hesabın güvenlik olaylarını ve oturum açılmış cihazlarını kontrol edin. Google hesabında bunları hesabın güvenlik ayarlarından görebilirsiniz.

Oturum açamıyorsanız hesap sağlayıcısının resmî kurtarma işlemini kullanın. [Google hesabı güvenlik kılavuzu](https://support.google.com/accounts/answer/6294825)

Fabrika ayarlarına sıfırlama gerçekten gerekiyorsa önce önemli verileri kaydedin. Yedeklerin açılabildiğini ve eski hesabınıza giriş yapabildiğinizi doğruladıktan sonra sıfırlayın.

Sıfırlama telefondaki yerel verileri siler. [Fabrika ayarlarına sıfırlamadan önce yapılacaklar](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### Ekran kilidi şifremi unuttum. adb toolbox ile kilidi açabilir miyim?

adb toolbox ekran kilidi PIN'ini, desenini veya şifresini bulamaz ya da atlayamaz. Ekran kilidini Android sistemi doğrular. Uygulamadaki «Ekran kilidini aç» da bu doğrulamayı gerektirir.

Önce telefon üreticisine başvurup modelinize uygun resmî çözümü öğrenin. [Android kilit açma kılavuzu](https://support.google.com/android/answer/7663172)

Üretici sıfırlamayı öneriyorsa önce aşağıdaki kontrolleri yapın. Sıfırlama yerel verileri siler ve sonrasında eski hesabınızı doğrulamanız da istenebilir.

#### Sıfırlamadan önce kontrol edin

1. Önceden alınmış yedek olup olmadığını kontrol edin. Bazı yedekleri geri yüklemek için eski ekran kilidi şifresi de gerekir.
2. Başka bir cihazda telefonun eski hesabına giriş yapabildiğinizi doğrulayın.
3. Google hesabınızın şifresini yakın zamanda değiştirdiyseniz Google, telefonu sıfırlamadan önce 24 saat beklemenizi önerir.
4. Yedekleri ve hesabı kontrol ettikten sonra üreticinin adımlarıyla sıfırlama yapıp yapmayacağınıza karar verin. [Fabrika ayarlarına sıfırlamadan önce yapılacaklar](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### adb toolbox hangi verileri toplar?

Uygulama, sayfa ziyaretleri gibi kullanım bilgilerini ve çökme ya da yanıt vermeme raporlarını kaydeder. Bu bilgiler sorunları gidermemize yardımcı olur.

İlgili hizmetler IP adresi, cihaz modeli, sistem ve uygulama sürümü gibi bilgileri de işleyebilir veya IP adresinden yaklaşık bölgenizi belirleyebilir.

Kendi isteğinizle geri bildirim gönderdiğinizde yazdığınız içerik ve eklediğiniz dosyalar da gönderilir.

Reklamların ve diğer üçüncü taraf hizmetlerin hangi verileri ne amaçla işlediği ve bize nasıl ulaşabileceğiniz hakkında bilgi için [gizlilik politikasını](https://nextaix.com/droidkit/privacy) okuyun.

<a id="faq-tracking-components"></a>

### Denetim araçları neden «izleyici» gösteriyor?

Denetim araçları reklam, kullanım istatistikleri ve hata tanılama bileşenlerini «izleyici» olarak işaretleyebilir.

**Reklam bileşenleri**: Reklamları yükler ve gösterir.

**Kullanım istatistikleri**: Sayfaların ve özelliklerin nasıl kullanıldığını anlamamızı sağlar.

**Hata tanılama**: Çökme, takılma ve yanıt vermeme sorunlarını gidermek için kullanılır.

Hangi verilerin işlendiğini öğrenmek için [adb toolbox gizlilik politikasına](https://nextaix.com/droidkit/privacy) · [Firebase çökme ve ANR açıklamasına](https://firebase.google.com/docs/crashlytics/troubleshooting) bakın.

<a id="faq-malware-check"></a>

### adb toolbox kötü amaçlı yazılım mı?

adb toolbox, bağlantıya izin verilmiş Android cihazları yönetmek için kullanılan bir hata ayıklama aracıdır. Telefonunuzdaki sürümden emin değilseniz önce yükleme kaynağını kontrol edebilirsiniz.

1. Telefonda «Ayarlar → Uygulamalar» yolundan adb toolbox'ı bulun. «Uygulama bilgileri»ni açıp yükleme kaynağına veya «Uygulama ayrıntıları»na bakın.
2. Geliştirici ve uygulama bilgilerini resmî mağaza sayfasıyla karşılaştırın. [adb toolbox resmî mağaza sayfası](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)

<a id="faq-phone-monitoring"></a>

### adb toolbox başkasının telefonunu izleyebilir mi?

Araç kutusunda gizli izleme özelliği yoktur. Başkasının telefonuna bağlanmadan önce sahibinin onayını almanız, ardından bağlanılacak telefonda hata ayıklamayı açıp bağlantıya izin vermeniz gerekir.

<a id="faq-unauthorized-access"></a>

### adb toolbox başkasının cihazına izinsiz girebilir mi?

adb toolbox başkasının ekran kilidi şifresini veya hesap doğrulamasını atlayamaz. Telefona bağlanmadan önce telefonda hata ayıklamaya izin verilmelidir. Kendi telefonunuzun şifresini unuttuysanız çözüm için telefon üreticisine başvurun.
