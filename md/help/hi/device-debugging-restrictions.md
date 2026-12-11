<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# डिवाइस के अनुसार डीबगिंग की सीमाएँ

Android मॉडल या त्रुटि से समाधान खोजें: USB या वायरलेस डीबगिंग न मिलना, पेयरिंग के बाद कनेक्शन न होना, कनेक्शन टूटना और अनुमति की कमी।

[README](../../../README.md) · [सहायता केंद्र](README.md) · [अक्सर पूछे जाने वाले प्रश्न](FAQ.md) · [गाइड](tutorials.md) · [Languages](../README.md)

## गाइड के अनुभाग

- [मॉडल के अनुसार खोजें](#device-brands)
  - [ब्रांड चुनें](#choose-debugging-brand)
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
  - [सिस्टम चुनें](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [वायरलेस पेयरिंग विफल](#wireless-pairing)
  - [«वायरलेस डीबगिंग» नहीं मिलती](#wireless-setting-missing)
  - [पेयरिंग सेवा की खोज चलती रहती है](#pairing-service-search)
  - [फ़ोन पर कोड है पर सूचना नहीं आती](#pairing-notification-missing)
  - [कोड अमान्य है या भरते ही विफल होता है](#pairing-code-fails)
- [कनेक्शन टूटने के बाद बहाल करें](#reconnect-adb)
  - [स्क्रीन लॉक या बैकग्राउंड में कनेक्शन कटता है](#adb-background-disconnect)
  - [Wi-Fi बदला या फ़ोन रीस्टार्ट हुआ](#adb-reconnect-after-network)
  - [पेयर है पर कनेक्ट नहीं होता](#adb-paired-no-connection)
- [ADB अनुमति सीमित](#adb-permissions)
  - [डीबगिंग स्विच धूसर है या चालू नहीं होता](#debugging-switch-blocked)
  - [कनेक्ट है पर ऑपरेशन की अनुमति नहीं](#adb-operation-denied)
  - [कुछ फ़ाइलें खोली नहीं जा सकतीं या स्क्रीनशॉट काला आता है](#adb-files-and-screenshots)
  - [APK इंस्टॉल या अपडेट विफल](#adb-apk-installation)
    - [हस्ताक्षर मेल नहीं खाते](#apk-signature-mismatch)
    - [सिस्टम संस्करण असंगत है](#apk-android-version)
    - [पैकेज अधूरा है](#apk-missing-split)
    - [मौजूदा ऐप पर पुराना संस्करण इंस्टॉल नहीं किया जा सकता](#apk-version-downgrade)
    - [इंस्टॉल सत्यापन विफल](#apk-verification-failed)
    - [इंस्टॉल पुष्टि रद्द हुई](#apk-install-confirmation-cancelled)
- [USB डीबगिंग बाधित](#usb-debugging)
  - [«USB डीबगिंग की अनुमति» नहीं आती](#usb-authorization-missing)
  - [स्क्रीन लॉक होने पर केवल चार्जिंग होती है](#usb-locked-charge-only)
  - [USB उपयोग बदलने पर कनेक्शन कटता है](#usb-mode-disconnect)

USB या वायरलेस डीबगिंग न मिले तो [ब्रांड के निर्देश](#device-brands) देखें। न जुड़े तो [वायरलेस पेयरिंग](#wireless-pairing) जाँचें। कनेक्शन के बाद [बार-बार टूटने](#reconnect-adb) या [अनुमति की समस्या](#adb-permissions) के संबंधित चरण सीधे खोलें।

<a id="device-brands"></a>

## मॉडल के अनुसार खोजें


<a id="choose-debugging-brand"></a>

### ब्रांड चुनें

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### Fire टैबलेट पर USB डीबगिंग चालू है, लेकिन कंप्यूटर को टैबलेट नहीं मिलता

Fire OS 7, USB उपयोग «कैमरा» (PTP) या अन्य मोड में है।

1. सूचना पैनल नीचे खींचें, USB सूचना खोलें और «फ़ाइल ट्रांसफ़र» चुनें। सूचना न हो तो «सेटिंग → डिवाइस विकल्प → डेवलपर विकल्प → USB कंप्यूटर कनेक्शन» में जाकर बदलें।
2. USB डीबगिंग अनुमति आए तो अपना कंप्यूटर जाँचकर अनुमति दें।

- [Amazon Fire टैबलेट ADB कनेक्शन विवरण](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### साइड पोर्ट में उपकरण लगाने पर कंप्यूटर फ़ोन नहीं पहचानता

दोनों USB-C पोर्ट साथ इस्तेमाल होने पर साइड पोर्ट को सामान्यतः प्राथमिकता मिलती है और नीचे का पोर्ट सीमित हो सकता है।

1. साइड वाले USB-C पोर्ट का उपकरण पहले हटा दें। केवल नीचे वाले पोर्ट से कंप्यूटर को जोड़ने वाली डेटा केबल लगी रहने दें।
2. कंप्यूटर की डिवाइस सूची में फ़ोन देखें।

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [ASUS दोहरे USB-C पोर्ट विवरण](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### बिल्ड नंबर दबाने पर डेवलपर विकल्प नहीं खुलते

Android 14, सिस्टम संस्करण 2.4.8।

1. Bigme ऐप स्टोर में «सिस्टम → सेटिंग» खोजकर सेटिंग ऐप अपडेट करें।
2. अपडेट के बाद फ़ोन के बारे में जाकर बिल्ड नंबर दबाएँ और डेवलपर विकल्प देखें।

- Bigme HiBreak Pro

- [HiBreak Pro सिस्टम विवरण](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### adb toolbox छोड़ते ही पेयरिंग खोज रुक जाती है

Android 14, फ़र्मवेयर 3.0.6 और सेटिंग में «बैकग्राउंड ऐप रिफ़्रेश» (Background App Refresh) उपलब्ध है।

1. «सेटिंग → बैकग्राउंड ऐप रिफ़्रेश» (Background App Refresh) में adb toolbox को बैकग्राउंड में चलने दें। फिर adb toolbox खोलकर दोबारा पेयर करें।

- Bigme HiBreak Pro Color

- [HiBreak Pro Color सिस्टम विवरण](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### रीडर स्लीप होते ही Wi-Fi कटता है

Android 12।

1. «सेटिंग → पावर» खोलें और स्लीप होने के बाद नेटवर्क कटने से पहले का इंतज़ार बढ़ाएँ। डीबगिंग के दौरान स्क्रीन चालू भी रख सकते हैं।
2. रीडर जगाएँ। जाँचें कि वह Wi-Fi से जुड़ा है और «वायरलेस डीबगिंग» चालू है, फिर adb toolbox से कनेक्ट करें।

- Note Air3 C

- [BOOX पावर और स्लीप सेटिंग](https://help.boox.com/653d4/bf180/f6bee)
- [BOOX आधिकारिक सिस्टम विवरण](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### सेटिंग से लौटने पर adb toolbox फिर शुरू हो जाता है

Android 15, सिस्टम FP5.VT2P.C.089 से पुराना।

1. «सेटिंग → सिस्टम → सिस्टम अपडेट» खोलकर FP5.VT2P.C.089 या बाद का संस्करण इंस्टॉल करें।
2. फ़ोन रीस्टार्ट के बाद adb toolbox में फिर पेयर करें।

- Fairphone 5

- [Fairphone 5 संस्करण इतिहास](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### वायरलेस डीबगिंग वाला 6 GHz Wi-Fi नहीं जुड़ता

मूल Android 15 वाले Fairphone 5 पर FP5.VT31.C.114 से पुराने संस्करण में समस्या है। FP5.VT31.C.114 में समाधान है।

1. दोनों डिवाइस एक भरोसेमंद 2.4 GHz या 5 GHz Wi-Fi से जोड़कर फिर पेयर करें।
2. 6 GHz इस्तेमाल करना हो तो «सेटिंग → सिस्टम → सिस्टम अपडेट» में FP5.VT31.C.114 या बाद का संस्करण इंस्टॉल करें।

- [Fairphone 5 का 6 GHz Wi-Fi सुधार](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### USB डीबगिंग चालू है पर फ़ोन केवल चार्ज होता है

/e/OS 4.2 में «Trust» की «USB कनेक्शन सीमित करें» (Restrict USB) सेटिंग हमेशा USB कनेक्शन अस्वीकार करने पर है।

1. «सेटिंग → सुरक्षा और निजता → अतिरिक्त सुरक्षा और निजता सेटिंग → Trust» में «USB कनेक्शन सीमित करें» (Restrict USB) देखें।
2. अपना फ़ोन हो तो सेटिंग अस्थायी रूप से ऐसी कर सकते हैं कि USB कनेक्शन की अनुमति केवल फ़ोन अनलॉक होने पर मिले। अनलॉक करके देखें कि कंप्यूटर फ़ोन पहचान रहा है या नहीं। डीबगिंग के बाद मूल सेटिंग वापस कर दें।

- Fairphone 5

- [Fairphone 5 /e/OS संस्करण समर्थन](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### «फ़ाइल ट्रांसफ़र» चुना है, लेकिन USB डीबगिंग की अनुमति का संदेश नहीं आता

Android 15।

1. «डेवलपर विकल्प → डिफ़ॉल्ट USB कॉन्फ़िगरेशन» में «डेटा ट्रांसफ़र नहीं» चुनें।
2. फ़ोन अनलॉक रखें। USB अनुमति आए तो अपना कंप्यूटर जाँचकर अनुमति दें।

- Fairphone 6（The Fairphone Gen. 6）

- [Fairphone 6 Android समर्थन संस्करण](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### मेमोरी साफ़ करने पर पेयरिंग सूचना गायब होती है

au संस्करण, Android 16।

1. adb toolbox फिर खोलकर पेयरिंग शुरू करें।
2. कोड भरने से पहले «メモリクリーナー» (मेमोरी क्लीनर) न दबाएँ।

- arrows We2

- [arrows We2 उपयोगकर्ता मैन्युअल](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### स्क्रीन Fastboot mode पर अटकी है और ADB को फ़ोन नहीं मिलता

1. वॉल्यूम बटन से «Start» (शुरू करें) चुनें, फिर पावर बटन दबाकर पुष्टि करें।
2. Android खुलने और अनलॉक के बाद डीबगिंग स्विच जाँचकर फिर जोड़ें।

- [Android Fastboot मोड विवरण](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### अत्यधिक बैटरी बचत में पेयरिंग सूचना नहीं आती

अत्यधिक बैटरी बचत मोड (Extreme Battery Saver) का समर्थन करने वाले Pixel 3 या बाद के मॉडल के लिए।

1. «सेटिंग → बैटरी → बैटरी सेवर → अत्यधिक बैटरी बचत मोड» (Extreme Battery Saver) खोलें।
2. चलने की अनुमति वाले ऐप में adb toolbox चुनकर पेयरिंग शुरू करें।

- [Pixel के अत्यधिक बैटरी बचत मोड (Extreme Battery Saver) की सेटिंग](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### पेयरिंग सूचना दबाते ही कीबोर्ड गायब होता है

फ़ोन Android 14 पर है और Edge Gestures इंस्टॉल है।

1. पहले Edge Gestures रोकें। फिर adb toolbox की पेयरिंग सूचना को बड़ा करके देखें। इनपुट खाने पर टैप करके छह अंकों का पेयरिंग कोड भरें।

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### Wi-Fi 7 पर कोड भरने के बाद पेयरिंग विफल

Android 15, Wi-Fi 7 पर 5 GHz और 6 GHz साथ इस्तेमाल हो रहे हैं।

1. फ़ोन उसी राउटर के भरोसेमंद 2.4 GHz नेटवर्क से जोड़ें। दूसरा पेयरिंग डिवाइस भी उसी नेटवर्क पर रखें।
2. फ़ोन पर पेयरिंग कोड की नई विंडो खोलें और नए छह अंकों के कोड से पेयर करें।

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### फ़ोन पेयर दिखता है पर जुड़ता नहीं

Android 17 QPR1 Beta 1（CP31.260403.005.A1）।

1. «सेटिंग → फ़ोन के बारे में» में बिल्ड नंबर जाँचें।
2. यही संस्करण हो तो पहले उपलब्ध सिस्टम अपडेट इंस्टॉल करके फिर पेयर करें।

- [Android 17 QPR1 Beta 4 रिलीज़ विवरण](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Wi-Fi क्विक बटन दबाने पर डीबगिंग कटती है

Android 17 (CP3A.261005.005)। Wi-Fi का स्विच चालू दिखने पर भी हो सकता है कि फ़ोन पुराने नेटवर्क से पहले ही कट गया हो।

1. Wi-Fi क्विक बटन देर तक दबाकर नेटवर्क सूची खोलें।
2. डीबगिंग वाले पुराने भरोसेमंद Wi-Fi से फिर जुड़ें। कनेक्ट होने पर वायरलेस डीबगिंग में पता देखें।

- Google Pixel 10a

- [Pixel Wi-Fi कनेक्शन सेटिंग](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### मरम्मत मोड में पुराने ऐप या फ़ाइलें नहीं मिलतीं

मरम्मत मोड का समर्थन करने वाला Pixel, जिसमें Android 14 का दिसंबर 2023 अपडेट या बाद का अपडेट इंस्टॉल है।

1. मरम्मत के बाद मालिक «सेटिंग → सिस्टम → मरम्मत मोड» से बाहर आए और पहचान सत्यापित करे।
2. रीस्टार्ट के बाद adb toolbox में पुराने ऐप और फ़ाइलें देखें।

- [Pixel मरम्मत मोड विवरण](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### 32-बिट APK इंस्टॉल नहीं होता

इन दोनों Pixel मॉडलों पर फ़ैक्टरी से मिले Android 13 से ही केवल 64-बिट ऐप चलते हैं। 32-बिट APK इंस्टॉल करते समय INSTALL_FAILED_NO_MATCHING_ABIS दिख सकता है।

1. प्रकाशक से 64-बिट संस्करण लेकर इंस्टॉल करें।

- Google Pixel 7
- Google Pixel 7 Pro

- [Android 64-बिट ऐप संगतता विवरण](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### USB पोर्ट में तरल या किसी बाहरी चीज़ की चेतावनी आती है और कंप्यूटर को फ़ोन नहीं मिलता

1. USB केबल निकालें। पोर्ट गीला हो तो पहले फ़ोन बंद करें और उसे कमरे के तापमान पर सूखने दें।
2. सिस्टम USB पोर्ट इस्तेमाल करने योग्य बताए तभी कंप्यूटर जोड़ें।

- [Pixel USB पोर्ट चेतावनी जाँच](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### स्क्रीन लॉक होने पर नया USB कनेक्शन नहीं बनता

Android 16 या बाद का संस्करण, और उन्नत सुरक्षा (Advanced Protection) में «USB सुरक्षा» चालू है।

1. फ़ोन अनलॉक करके अपना कंप्यूटर जोड़ें।

- [Pixel मॉडल और रिलीज़ समय](https://support.google.com/pixelphone/answer/15738422)
- [USB सुरक्षा के लिए समर्थित Android संस्करण](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [USB सुरक्षा](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### «फ़ोन के बारे में» में बिल्ड नंबर पर टैप करने का विकल्प नहीं मिलता

Hisense का मूल Android 11 सिस्टम।

1. «सेटिंग → फ़ोन के बारे में» में «कर्नेल संस्करण» लगातार दबाएँ जब तक डेवलपर मोड संदेश न मिले।
2. सेटिंग में लौटकर डेवलपर विकल्प में डीबगिंग स्विच खोजें।

- Hisense A9（HLTE556N）


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### बच्चे वाला मोड चालू करने पर डेवलपर विकल्प नहीं मिलते

Magic UI 4–6 या MagicOS 7–11, और फ़ोन या टैबलेट के Digital Balance में नाबालिग मोड चालू है।

1. सेटिंग में फ़ोन या टैबलेट का Digital Balance खोलें और देखें कि नाबालिग मोड चालू है या नहीं।
2. अभिभावक से पुष्टि करवाएँ कि डीबगिंग की अनुमति है या नहीं। इस सुरक्षा को बनाए रखना हो, तो ऐसा दूसरा डिवाइस इस्तेमाल करें जिस पर डीबगिंग की अनुमति हो।

- [HONOR नाबालिग मोड की ADB सीमाएँ और सिस्टम दायरा](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [HONOR Digital Balance की डिवाइस संबंधी पाबंदियाँ](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### डेवलपर विकल्प में वायरलेस डीबगिंग नहीं है

HONOR 50 पर Magic UI 5.0 या HONOR X30 पर Magic UI 6.1 (Android 12)।

1. फ़ोन के बारे में सिस्टम संस्करण देखें। HONOR 50 में «सिस्टम और अपडेट → सॉफ़्टवेयर अपडेट» पर MagicOS 7.0 या बाद की उपलब्धता देखें।
2. अपडेट पर भी स्विच न मिले तो [कंप्यूटर से वायरलेस डीबगिंग चालू करें](open-wireless-debugging.md)।

- HONOR 50 5G（荣耀 50）
- HONOR X30（荣耀 X30）


<a id="honor-70-wireless-auth-retry"></a>

##### पेयर है पर पहले कनेक्शन में अनुमति नहीं मिलती

Android 14, अपने आप मिले पते से कनेक्ट करते समय।

1. पेयर किए डिवाइस में रिकॉर्ड जाँचें। वायरलेस डीबगिंग में मौजूदा IP और पोर्ट नोट करें।
2. adb toolbox में पता व पोर्ट खुद भरें। पहली बार अनुमति न मिले तो उन्हीं से फिर जुड़ें।
3. फिर भी कनेक्ट न हो तो [कंप्यूटर से वायरलेस डीबगिंग चालू करें](open-wireless-debugging.md) और स्थिर पोर्ट से कनेक्ट करें।

- HONOR 70（荣耀 70，FNE-AN00）


<a id="honor-stay-connected-while-asleep"></a>

##### स्क्रीन बंद होने पर कनेक्शन और Wi-Fi कटते हैं

Magic UI 4–6 या MagicOS 7–11 में «स्लीप में नेटवर्क हमेशा जुड़ा रखें» उपलब्ध है।

1. सेटिंग में «स्लीप में नेटवर्क हमेशा जुड़ा रखें» खोजकर चालू करें और adb toolbox से फिर जुड़ें।

- [HONOR Wi-Fi कटने की सेटिंग और सिस्टम दायरा](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [HONOR स्लीप नेटवर्क कनेक्शन विवरण](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### स्क्रीन बंद होने या ऐप बैकग्राउंड में जाने पर सिस्टम उसे बंद कर देता है

MagicOS में ऐप लॉन्च प्रबंधन है और adb toolbox स्वचालित प्रबंधन में है।

1. सेटिंग में ऐप लॉन्च प्रबंधन खोजें, adb toolbox का स्वचालित प्रबंधन बंद करें।
2. «बैकग्राउंड गतिविधि की अनुमति» चालू करें। ऐप फिर खोलकर स्क्रीन लॉक करके जाँचें।

- [HONOR ऐप बैकग्राउंड संचालन विवरण](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### रीस्टार्ट पर वायरलेस डीबगिंग चालू दिखती है पर जुड़ती नहीं

MagicOS 11（Android 17）।

1. फ़ोन अनलॉक करके पुराने भरोसेमंद डीबगिंग Wi-Fi से जुड़ें।
2. «डेवलपर विकल्प → वायरलेस डीबगिंग» खोलकर स्विच बंद करें और फिर चालू करें। adb toolbox में लौटें और वायरलेस डीबगिंग पेज पर अभी दिख रहे पते व पोर्ट से दोबारा कनेक्ट करें।

- HONOR Magic8 Pro（BKQ-N49）

- [HONOR Magic8 Pro मॉडल और अपडेट विवरण](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### मरम्मत मोड में मूल डेटा नहीं मिलता

मरम्मत मोड का समर्थन करने वाले Magic UI या MagicOS पर मरम्मत के दौरान मालिक का निजी डेटा छिपा रहता है।

1. मरम्मत के बाद मालिक «My HONOR → सेवाएँ → अधिक → डिवाइस मरम्मत → मरम्मत मोड» खोले।
2. मरम्मत में बनी नई फ़ाइलें रखनी हों तो बैकअप लें। मोड बंद करें, लॉक स्क्रीन पासवर्ड दें और adb toolbox से फिर जुड़ें।

- [HONOR मरम्मत मोड से बाहर आने का पथ और सिस्टम दायरा](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [HONOR मरम्मत मोड निजी डेटा कैसे बचाता है](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB जुड़ा है पर फ़ोन अनुमति नहीं माँगता

MagicOS 7.0, USB केवल चार्जिंग पर है।

1. जाँचें कि «USB डीबगिंग» चालू है। «डेवलपर विकल्प → USB कॉन्फ़िगरेशन चुनें» में «ऑडियो स्रोत» (Audio source) हो तो उसे अस्थायी रूप से चुन सकते हैं।
2. डीबगिंग की अनुमति का संदेश आए, तो पुष्टि करें कि यह आपका कंप्यूटर है। फिर «अनुमति दें» दबाएँ और डिवाइस सूची देखें। डीबगिंग पूरी होने के बाद USB का उपयोग पहले जैसा कर सकते हैं।

- HONOR 80 GT（荣耀 80 GT，AGT-AN00）


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### डेवलपर विकल्प छोड़ने या कुछ देर निष्क्रिय रहने पर USB डीबगिंग बंद होती है

1. डेवलपर विकल्प में «केवल चार्जिंग में ADB डीबगिंग की अनुमति» चालू करें।
2. «USB डीबगिंग» फिर चालू करें और देखें कि कंप्यूटर फ़ोन पहचान रहा है या नहीं।

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### डेवलपर विकल्प में वायरलेस डीबगिंग नहीं है

कुछ EMUI 10–13, EMUI 15.0 और HarmonyOS 2–4 संस्करण, तथा Mate X3 का EMUI 14.2।

1. «सेटिंग → फ़ोन के बारे में» से पूरा बिल्ड नंबर नोट करके नीचे Huawei निर्देश से मिलाएँ।
2. इस संस्करण में वायरलेस पेयरिंग का स्विच न हो तो Huawei फ़ोन को USB डेटा केबल से कंप्यूटर से जोड़कर डीबग करने की सलाह देता है।

- [Huawei सिस्टम संस्करण जिनमें वायरलेस डीबगिंग स्विच नहीं है](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Huawei Mate X3 EMUI 14.2 मॉडल विवरण](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### नाबालिग मोड में डेवलपर विकल्प या USB डीबगिंग नहीं खुलती

Huawei फ़ोन या टैबलेट के Digital Balance में नाबालिग मोड चालू है।

1. अभिभावक से इस डिवाइस की डीबगिंग अनुमति पूछें।

- [Huawei USB डीबगिंग स्विच जाँच](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT पर Android का वायरलेस पेयरिंग कोड नहीं मिलता

adb toolbox HarmonyOS NEXT फ़ोन से ADB द्वारा नहीं जुड़ सकता। ये HDC डीबगिंग इस्तेमाल करते हैं।

1. पहले «सेटिंग → फ़ोन के बारे में» में सिस्टम संस्करण जाँचें।
2. «卓易通» ऐप में «डेवलपर विकल्प» दबाने पर कुछ न हो और छह अंकों का पेयरिंग कोड भी न मिले, तो ADB का समर्थन करने वाला दूसरा Android डिवाइस लें।

- [मॉडल और सिस्टम संस्करण](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [मॉडल और उत्पाद संस्करण](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [ADB और HDC किन सिस्टम पर चलते हैं](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [HDC डीबगिंग विवरण](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Huawei HarmonyOS संगत ऐप विवरण](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### सेटिंग में जाने पर पेयरिंग खोज रुकती है

EMUI 9.0 या बाद, फ़ोन मैनेजर में ऐप लॉन्च प्रबंधन उपलब्ध हो।

1. «फ़ोन मैनेजर → ऐप लॉन्च प्रबंधन» में adb toolbox खोजें।
2. मैन्युअल प्रबंधन चुनें और बैकग्राउंड गतिविधि की अनुमति दें। फिर adb toolbox में लौटकर पेयर करें।

- [Huawei बैकग्राउंड संचालन सेटिंग](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Wi-Fi का सिग्नल कमज़ोर होने पर फ़ोन अपने आप मोबाइल डेटा पर चला जाता है और डीबगिंग कट जाती है

फ़ोन में Wi-Fi+ उपलब्ध है।

1. «सेटिंग → Wi-Fi» के अधिक विकल्प में Wi-Fi+ खोजें।
2. Wi-Fi+ अस्थायी रूप से बंद करके पुराने भरोसेमंद Wi-Fi से जुड़ें। ज़रूरत पर [Wi-Fi बदलने या रीस्टार्ट के चरण](#adb-reconnect-after-network) देखें।

- [Huawei Wi-Fi+ विवरण](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### डेवलपर विकल्प काम करते हैं पर ऐप और फ़ाइलें गायब हैं

Huawei फ़ोन या टैबलेट मरम्मत मोड में है। कुछ EMUI 12–15 फ़ोन में यह है।

1. मरम्मत के बाद मालिक सूचना पैनल में «मरम्मत मोड» की सूचना खोलकर «बंद करें» चुने। «My HUAWEI → सेवाएँ → क्विक सेवाएँ → अधिक → मरम्मत मोड» से भी इसे बंद कर सकते हैं।
2. लॉक स्क्रीन पासवर्ड देकर बाहर आएँ और फिर जुड़ें। मरम्मत में बनी नई फ़ाइलें रखनी हों तो बाहर आने से पहले बैकअप लें।

- [Huawei मरम्मत मोड की ऐप और फ़ाइल सीमाएँ](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Huawei के मरम्मत मोड का समर्थन करने वाले EMUI संस्करण](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite से कनेक्शन हो जाता है, लेकिन कंप्यूटर के ADB टूल को फ़ोन नहीं मिलता

HiSuite के HDB से जुड़े और USB डीबगिंग समर्थित फ़ोन के लिए।

1. HiSuite का HDB और USB डीबगिंग अलग स्विच हैं। फ़ोन के डेवलपर विकल्प में USB डीबगिंग चालू करें।
2. «USB डीबगिंग की अनुमति दें» का संदेश आए तो पुष्टि करें कि यह आपका भरोसेमंद कंप्यूटर है, फिर «अनुमति दें» दबाएँ।

- [Huawei HiSuite HDB और ADB कनेक्शन विवरण](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### केवल चार्जिंग में ADB नहीं चलता

फ़ोन पर ADB का समर्थन करने वाला EMUI या HarmonyOS 4.x है। पहले «डेवलपर विकल्प» में केवल चार्जिंग के दौरान ADB डीबगिंग की अनुमति देने वाला स्विच खोजें।

1. डेवलपर विकल्प में केवल चार्जिंग के दौरान ADB डीबगिंग की अनुमति चालू करें।
2. USB डीबगिंग चालू होने की पुष्टि करें।

- [मॉडल और सिस्टम संस्करण](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [केवल चार्जिंग में ADB डीबगिंग](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### पहली बार ADB से APK इंस्टॉल करते समय फ़ोन «USB से इंस्टॉल करें» का संदेश दिखाता है

XOS 16（Android 16）।

1. लक्ष्य फ़ोन पर संदेश देखकर पुष्टि करें कि इंस्टॉलेशन आपने ही शुरू किया था।
2. इंस्टॉलेशन पैकेज का स्रोत भरोसेमंद हो तो फ़ोन पर पुष्टि करें, फिर adb toolbox में लौटकर इंस्टॉलेशन का परिणाम देखें।

- Infinix HOT 60 Pro+（X6886）

- [Infinix HOT 60 Pro+ XOS 16 अपडेट दायरा](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB जुड़ा है पर APK इंस्टॉल अस्वीकार होता है

मॉडल X678B, Android 14।

1. पहले ऐप स्टोर में ऐप खोजें।
2. ऐप केवल APK देता हो तो पहले पुष्टि करें कि फ़ाइल ऐप के प्रकाशक से मिली है। फिर जिस फ़ोन पर इंस्टॉल करना है, उसके फ़ाइल मैनेजर में उसे खोलें। इंस्टॉलेशन फिर भी रुके तो संदेश ध्यान से पढ़ें और प्रकाशक से पूछें कि कौन-सा संस्करण आपके डिवाइस पर चलेगा।

- Infinix NOTE 30 Pro（X678B）


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### सेटिंग में जाने पर ऐप पेयरिंग सेवा खोजना बंद करता है

सेटिंग में जाते ही पेयरिंग सेवा की खोज रुक जाए तो बैटरी सेटिंग में «अधिक बैकग्राउंड खपत» या «बैकग्राउंड खपत प्रबंधन» देखें। कुछ OriginOS 6 डिवाइसों में भी यह सेटिंग है।

1. «सेटिंग → बैटरी → अधिक बैकग्राउंड खपत» या «बैकग्राउंड खपत प्रबंधन» में adb toolbox खोजें। उसे बैकग्राउंड में चलने की अनुमति दें और फिर पेयरिंग शुरू करें।


<a id="iqoo-usb-simulated-touch"></a>

##### USB कनेक्ट है, लेकिन टैप सिमुलेशन काम नहीं करता

कुछ OriginOS या Funtouch OS फ़ोन के «डेवलपर विकल्प» में «USB टैप सिमुलेशन» होता है।

1. «डेवलपर विकल्प» में «USB टैप सिमुलेशन» चालू करें और फिर टैप करके देखें।
2. डीबगिंग के बाद स्विच मूल स्थिति में लौटाएँ।


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### प्रबंधित फ़ोन पर डेवलपर विकल्प या USB डीबगिंग नहीं खुलती

फ़ोन Kyocera Device Control 6.0 के प्रबंधन में हो, तो व्यवस्थापक डेवलपर विकल्प या USB डीबगिंग बंद कर सकता है। Android 13 से 15 वाले DuraForce EX पर भी यह स्थिति हो सकती है।

1. पूरे डेवलपर विकल्प न खुलें तो व्यवस्थापक से Device Control का «デバッグ機能の無効化» (डीबगिंग अक्षम करें) जाँचने को कहें।
2. केवल USB डीबगिंग का स्विच न खुले तो व्यवस्थापक से «USB सीमाएँ» में «USB デバッグの無効化» (USB डीबगिंग अक्षम करें) जाँचने को कहें।

- [Kyocera Device Control समर्थित डिवाइस और सिस्टम](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Kyocera Device Control 6.0 डीबगिंग नीति](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### दो USB-C पोर्ट साथ इस्तेमाल करने पर कंप्यूटर टैबलेट नहीं पहचानता

दोनों पोर्ट पर उपकरण या केबल हों तो टैबलेट साइड के 10 Gbps पोर्ट को प्राथमिकता देता है।

1. दूसरे पोर्ट का उपकरण हटाएँ और केवल कंप्यूटर वाली केबल रखें।
2. कंप्यूटर की केबल नीचे वाले पोर्ट में लगी हो तो उसे साइड के 10 Gbps पोर्ट में लगाएँ। फिर देखें कि कंप्यूटर टैबलेट पहचान रहा है या नहीं।

- Lenovo Legion Tab（TB320FC）

- [Lenovo Legion Tab के USB-C पोर्ट का चित्र और प्राथमिकता क्रम](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Flyme फ़ोन जुड़ा है पर ऑपरेशन की अनुमति नहीं

डेवलपर विकल्प में Flyme भुगतान सुरक्षा देखें।

1. पक्का हो कि «Flyme भुगतान सुरक्षा» ही ऑपरेशन रोक रही है, तो पहले स्विच की स्थिति नोट करें और फिर उसे अस्थायी रूप से बंद करें। बंद रहने के दौरान भुगतान सुरक्षा काम नहीं करेगी।
2. फिर जुड़कर रुका काम करें। डीबगिंग के बाद स्विच मूल स्थिति में लौटाएँ।


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### डेवलपर मोड है पर USB डीबगिंग स्विच नहीं मिलता

Android 11, MAS_EPD305_L81B804_T44_V09।

1. रीडर की «सेटिंग → ऐप प्रबंधन» में USB डीबगिंग चालू करें।
2. कंप्यूटर पर डिवाइस देखें। न मिले तो [USB डीबगिंग बाधित](#usb-debugging) देखें।

- Moaan InkPalm Plus（墨案迷你阅 Plus）


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### USB डीबगिंग के बाद रीस्टार्ट पर वायरलेस पेज में केवल IP है, पोर्ट नहीं

Android 15, USB डीबगिंग के बाद रीस्टार्ट किया है।

1. लक्ष्य फ़ोन के डेवलपर विकल्प में वायरलेस डीबगिंग बंद करके चालू करें।
2. «IP पता और पोर्ट» दोनों दिखने के बाद adb toolbox में लौटें और नए पोर्ट से कनेक्ट करें।

- motorola edge 40 neo

- [motorola edge 40 neo Android 15 मैन्युअल](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### सुरक्षित फ़ोल्डर वाले ऐप को पेयरिंग सूचना नहीं आती

Android 13, 14 या 16 पर adb toolbox Moto Secure के सुरक्षित फ़ोल्डर में हो तो सूचना छिपाने की सेटिंग देखें।

1. सुरक्षित फ़ोल्डर के बाहर वाले adb toolbox से भी सीधे पेयर कर सकते हैं।
2. अंदर पेयर करना हो तो फ़ोल्डर अनलॉक करके मेन्यू में सूचना प्रबंधक खोलें। नए संस्करण में पहले अधिक सेटिंग दबाएँ। सूचना दिखाने दें, फिर पेयर करें।

- [Moto Secure Android 13 सूचना विवरण](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Moto Secure Android 14 सूचना विवरण](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Moto Secure Android 16 सूचना विवरण](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### Moto Unplugged चालू करने पर पेयरिंग सूचना गायब

Android 14 और 16 पर Moto Unplugged सूचना पैनल की सूचनाएँ छिपाता है।

1. क्विक सेटिंग या होम विजेट से Moto Unplugged समाप्त करें।
2. adb toolbox फिर खोलकर पेयर करें। सूचना पैनल नीचे खींचें और जाँचें कि पेयरिंग सूचना दिख रही है।

- [Moto Unplugged Android 14 मैन्युअल](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Moto Unplugged Android 16 मैन्युअल](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### बैटरी सेवर चालू होते ही adb toolbox का आइकन धूसर हो जाता है और पेयरिंग सूचना गायब हो जाती है

Android 16, और «अधिकतम बैटरी बचत» (Maximum battery saver) चालू है।

1. क्विक सेटिंग पैनल नीचे खींचें और «बैटरी सेवर» देर तक दबाएँ। «मानक बैटरी बचत» पर लौटें या बैटरी सेवर अस्थायी रूप से बंद करें।
2. adb toolbox का आइकन सामान्य होने पर ऐप खोलकर पेयर करें।

- [Motorola Android 16 अधिकतम बैटरी बचत](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### स्क्रीन चालू हो तो जुड़ा है, बंद होने पर कटता है

Android 16।

1. «सेटिंग → बैटरी → ऐप स्टैंडबाय ऑप्टिमाइज़ेशन» में adb toolbox चुनें।
2. इस ऐप का स्वचालित ऑप्टिमाइज़ेशन बंद करें। स्क्रीन बंद होने पर स्टैंडबाय ऑप्टिमाइज़ेशन (Standby sleep optimization) में «ऑप्टिमाइज़ न करें» चुनें, फिर स्क्रीन बंद करके दोबारा जाँचें।

- moto g35 5G

- [moto g35 5G स्टैंडबाय ऑप्टिमाइज़ेशन सेटिंग](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### स्क्रीन शेयर करते समय पेयरिंग सूचना नहीं खुलती

CPH2451, OxygenOS 15.0.0.203।

1. स्क्रीन शेयरिंग बंद करके फिर पेयर करें। सूचना न मिले तो [कोड है पर सूचना नहीं](#pairing-notification-missing) देखें।

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### स्क्रीन लॉक या अनलॉक पर डीबगिंग थोड़ी देर कटती है

Android 16, स्थिर पोर्ट 5555 से कनेक्ट करते समय।

1. डिवाइस ऑनलाइन लौटने पर अधूरा काम जारी रखें।
2. ऑफ़लाइन रहे तो adb toolbox से फिर कनेक्ट करें।

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### ADB अनुमति सीमित

OnePlus Nord CE5 (OxygenOS 16.0.0) कनेक्ट हो गया हो लेकिन किसी ऑपरेशन में अनुमति की कमी का संदेश आए, या OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)) पर «अनुमति निगरानी» न मिले।

1. डेवलपर विकल्प में नीचे का स्विच खोजें। बदलने से पहले मूल चालू या बंद स्थिति नोट करें।
2. स्विच का नाम «अनुमति निगरानी» हो तो उसे बंद करें। नाम «अनुमति निगरानी अक्षम करें» या «सिस्टम ऑप्टिमाइज़ेशन अक्षम करें» (Disable system optimization) हो तो उसे अस्थायी रूप से चालू करें।
3. adb toolbox से फिर जुड़कर रुका ऑपरेशन जाँचें। डीबगिंग के बाद स्विच पहले जैसा करें।


<a id="oneplus-12-file-transfer-no-adb"></a>

##### फ़ाइलें ट्रांसफ़र हो जाती हैं, लेकिन कंप्यूटर को USB डीबगिंग डिवाइस नहीं मिलता

OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)), Windows 10 कंप्यूटर।

1. डेवलपर विकल्प में «अनुमति निगरानी अक्षम करें» स्विच हो, तो उसे अस्थायी रूप से चालू कर सकते हैं। फिर फ़ोन रीस्टार्ट करें और USB का उपयोग «फ़ाइल ट्रांसफ़र» पर रखें।
2. डिवाइस सूची देखें। फ़ोन को अनुमति मिल जाने के बाद «अनुमति निगरानी अक्षम करें» को उसकी मूल स्थिति में लौटाएँ, फिर जाँचें कि कनेक्शन अब भी काम कर रहा है।

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### फ़ोन मैनेजर ऑप्टिमाइज़ेशन के बाद डेवलपर विकल्प गायब

1. «सेटिंग → डिवाइस के बारे में → संस्करण» में बिल्ड नंबर 7 बार दबाएँ।
2. डेवलपर विकल्प में वायरलेस डीबगिंग चालू जाँचें।

- [OPPO डेवलपर विकल्प विवरण](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### Wi-Fi जुड़ा है पर केवल adb toolbox दूसरे डिवाइस से नहीं जुड़ता

ColorOS 7 या बाद में ऐप की अलग नेटवर्क अनुमति उपलब्ध है।

1. «सेटिंग → मोबाइल नेटवर्क» या «SIM और मोबाइल डेटा» में «डेटा प्रबंधन → नेटवर्क अनुमति» खोलें।
2. adb toolbox खोजकर उसे Wi-Fi इस्तेमाल करने की अनुमति दें। डिवाइस फिर भी न मिले तो [पेयरिंग सेवा की खोज चलती रहती है](#pairing-service-search) देखें।

- [OPPO नेटवर्क अनुमति सेटिंग](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### कनेक्शन टूटने या स्क्रीन बंद होने पर TCP/IP काम करना बंद कर सकता है

कुछ OPPO फ़ोन में कनेक्शन टूटने या स्क्रीन बंद होने पर TCP/IP पोर्ट काम करना बंद कर सकता है। दोबारा कनेक्ट न हो पाए, तो TCP/IP फिर से चालू करें।

1. USB केबल से फ़ोन को कंप्यूटर से जोड़ें। फिर [कंप्यूटर से वायरलेस डीबगिंग चालू करें](open-wireless-debugging.md) गाइड की मदद से TCP/IP दोबारा चालू करें।
2. adb toolbox में वापस जाएँ और डिवाइस से फिर कनेक्ट करें।


<a id="oppo-adb-permissions"></a>

##### ADB अनुमति सीमित

किसी ऑपरेशन में अनुमति की कमी का संदेश आए तो पहले «डेवलपर विकल्प» में «अनुमति निगरानी» खोजें।

1. मूल स्थिति नोट करें। «अनुमति निगरानी» हो तो बंद करें; «अनुमति निगरानी अक्षम करें» हो तो चालू करें।
2. फिर जुड़कर रुका काम करें। डीबगिंग के बाद स्विच मूल स्थिति में लौटाएँ।


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### फ़ोन मैनेजर स्कैन के बाद डेवलपर विकल्प नहीं मिलते

1. फ़ोन के बारे में खोलकर OS या MIUI संस्करण लगातार दबाएँ।
2. «अतिरिक्त सेटिंग» में लौटकर डेवलपर विकल्प खोलें और USB डीबगिंग जाँचें।
3. डीबगिंग पूरी होने के बाद फ़ोन मैनेजर से स्कैन या ऑप्टिमाइज़ करें।

- [फ़ोन मैनेजर ऑप्टिमाइज़ेशन के बाद डेवलपर विकल्प नहीं मिलते](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### कोड भरते ही पेयरिंग विफल

MIUI के सूचना प्रबंधन में सूचना प्रदर्शन सेटिंग देखें।

1. «सूचना प्रबंधन → सूचना प्रदर्शन सेटिंग» खोलकर «नेटिव शैली» चुनें।
2. पेयरिंग विंडो फिर खोलकर सूचना में नया छह अंकों का कोड भरें।
3. «वायरलेस डीबगिंग → पेयर किए गए डिवाइस» में नया रिकॉर्ड दिखने पर adb toolbox से जुड़ें।


<a id="poco-adb-permissions"></a>

##### फ़ोन जुड़ा है पर ऑपरेशन की अनुमति नहीं

पहले «डेवलपर विकल्प» में देखें कि «USB डीबगिंग (सुरक्षा सेटिंग)» (USB debugging (Security settings)) उपलब्ध है या नहीं।

1. डेवलपर विकल्प में «USB डीबगिंग» और «USB डीबगिंग (सुरक्षा सेटिंग)» दोनों स्विच चालू करें।
2. खाता या SIM की पुष्टि माँगे तो स्क्रीन के निर्देश अपनाएँ।
3. दोबारा कनेक्ट करें और वही ऑपरेशन करें जिसमें अनुमति की कमी का संदेश आया था। हो सकता है कि दूसरे ऐप की निजी फ़ाइलें अब भी न पढ़ पाएँ।


<a id="poco-miui-debugging-account"></a>

##### डीबगिंग का स्विच चालू करते समय फ़ोन खाते में लॉगिन करने या SIM कार्ड लगाने को कहता है

कुछ MIUI या HyperOS फ़ोन पर «USB डीबगिंग (सुरक्षा सेटिंग)» या «USB से इंस्टॉल करें» चालू करते समय यह संदेश आता है।

1. फ़ोन ऑनलाइन रखें, निर्देश के अनुसार अपने Xiaomi खाते में लॉगिन करें या अपनी SIM पहचाने जाने की पुष्टि करें।
2. डेवलपर विकल्प में फिर चालू करें। अस्थायी प्रतिबंध बना रहे तो Xiaomi सहायता से संपर्क करें।

- [Xiaomi USB इंस्टॉल की SIM सीमा](https://privacy.mi.com/security-pad-global/en_US/)

##### फ़ोन कनेक्ट है, लेकिन बटन दबाने का सिमुलेशन काम नहीं करता

Android 12, और डेवलपर विकल्प में «USB डीबगिंग (सुरक्षा सेटिंग)» उपलब्ध है।

1. डेवलपर विकल्प में «USB डीबगिंग» और «USB डीबगिंग (सुरक्षा सेटिंग)» चालू करें।
2. खाता या SIM पुष्टि माँगे तो फ़ोन पर पूरी करें।
3. फ़ोन रीस्टार्ट करें और adb toolbox में दोबारा कनेक्ट करें। फिर बटन सिमुलेशन आज़माकर देखें कि प्रतिक्रिया मिलती है या नहीं।

- POCO F3

- [Android आधिकारिक डिवाइस डीबगिंग सेटिंग](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### वायरलेस डीबगिंग जुड़ी है पर ऑपरेशन की अनुमति नहीं

Android 13 (realme UI 4.0), और डेवलपर विकल्प में «अनुमति निगरानी अक्षम करें» उपलब्ध है।

1. «डेवलपर विकल्प» में नीचे «ऐप्स» समूह खोजें और इस समूह के सबसे नीचे वाला «अनुमति निगरानी अक्षम करें» स्विच चालू करें।
2. adb toolbox में लौटकर वही ऑपरेशन करें जिसमें अनुमति की कमी का संदेश आया था। डीबगिंग पूरी होने पर स्विच मूल स्थिति में लौटा दें।

- realme GT 2 Pro

- [realme GT 2 Pro Android 13 विवरण](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### अपडेट के बाद फ़ोन USB से केवल चार्ज होता है और USB का उपयोग चुनने का विकल्प भी नहीं आता

REDMAGICOS10.0.6MR1_EU, USB डीबगिंग चालू है पर केवल चार्जिंग होती है।

1. काम सहेजें। फ़ोन पूरी तरह बंद करके पावर बटन से चालू करें।
2. बार-बार हो तो सिस्टम अपडेट देखें।

- REDMAGIC 9S Pro（NX769J）

- [REDMAGIC 9S Pro आधिकारिक अपडेट इतिहास](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### स्क्रीन बंद पर डिवाइस नहीं मिलता, चालू पर मिल जाता है

HyperOS OS4.0.5（Android 16）।

1. लक्ष्य फ़ोन जगाकर वायरलेस डीबगिंग का मौजूदा IP और पोर्ट देखें।
2. पुराना पेयरिंग रिकॉर्ड अब भी मौजूद हो, तो adb toolbox में इसी IP पते और पोर्ट से दोबारा कनेक्ट करें।

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### तय समय पर फ़ोन बंद होने से डीबगिंग कटती है

हर बार एक समय पर कटे तो निर्धारित पावर ऑफ़ जाँचें।

1. «सेटिंग → बैटरी → अतिरिक्त सुविधाएँ → निर्धारित पावर ऑन/ऑफ़» खोलकर फ़ोन बंद होने का समय देखें।
2. बंद होने का समय डीबगिंग के बाद रखें। बंद हो गया हो तो चालू करके अनलॉक करें, वायरलेस डीबगिंग जाँचकर जुड़ें।

- REDMI Note 13 Pro 5G

- [REDMI Note 13 Pro 5G के अपने आप चालू या बंद होने की समस्या की जाँच](https://www.mi.com/global/support/faq/details/KA-569519/)

##### फ़ोन कनेक्ट है, लेकिन बटन दबाने का सिमुलेशन काम नहीं करता

Android 12, और डेवलपर विकल्प में «USB डीबगिंग (सुरक्षा सेटिंग)» उपलब्ध है।

1. डेवलपर विकल्प में «USB डीबगिंग» और «USB डीबगिंग (सुरक्षा सेटिंग)» चालू करें।
2. खाता या SIM पुष्टि माँगे तो फ़ोन पर पूरी करें।
3. फ़ोन रीस्टार्ट करें और adb toolbox में दोबारा कनेक्ट करें। फिर बटन सिमुलेशन आज़माकर देखें कि प्रतिक्रिया मिलती है या नहीं।

- Redmi K40

- [Android आधिकारिक डिवाइस डीबगिंग सेटिंग](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### डीबगिंग का स्विच चालू करते समय फ़ोन खाते में लॉगिन करने या SIM कार्ड लगाने को कहता है

कुछ MIUI या HyperOS फ़ोन पर «USB डीबगिंग (सुरक्षा सेटिंग)» या «USB से इंस्टॉल करें» चालू करते समय यह संदेश आता है।

1. फ़ोन ऑनलाइन रखें, निर्देश के अनुसार अपने Xiaomi खाते में लॉगिन करें या अपनी SIM पहचाने जाने की पुष्टि करें।
2. डेवलपर विकल्प में फिर चालू करें। अस्थायी प्रतिबंध बना रहे तो Xiaomi सहायता से संपर्क करें।

- [Xiaomi USB इंस्टॉल की SIM सीमा](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### पूरे डेवलपर विकल्प नहीं खुलते

संगठन द्वारा प्रबंधित Samsung फ़ोन, जिस पर Android 11 या बाद का संस्करण चल रहा है।

1. व्यवस्थापक से जाँचने को कहें कि Knox Guard ने ADB और डेवलपर मोड बंद किए हैं या नहीं।

- [Samsung Knox Guard डीबगिंग नीति](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### Auto Blocker चालू होने पर डीबगिंग नहीं चलती

One UI 6.0 या बाद का संस्करण। Galaxy S23 Ultra के दोनों डीबगिंग स्विच एक साथ धूसर हो जाएँ तो पहले Auto Blocker भी जाँच सकते हैं।

1. «सेटिंग → सुरक्षा और निजता → Auto Blocker» की स्थिति देखें।
2. पहले पक्का कर लें कि डिवाइस आपका है और आसपास के डिवाइस व नेटवर्क भरोसेमंद हैं। फिर Auto Blocker अस्थायी रूप से बंद करें। «डेवलपर विकल्प» में ज़रूरी डीबगिंग स्विच चालू करें। डीबगिंग पूरी होने पर सुरक्षा फिर चालू कर दें।
3. अभी डीबगिंग चल रही थी लेकिन थोड़ी देर बाद फिर रुक गई हो, तो देखें कि «अपने आप चालू करें» (Turn on automatically) चालू है या नहीं। One UI 8.5 या बाद के संस्करण पर यह सेटिंग चालू हो तो Auto Blocker लगभग 30 मिनट बाद अपने आप फिर चालू हो जाता है।
4. कंपनी या स्कूल द्वारा प्रबंधित डिवाइस पर यह स्विच न बदल सकें तो व्यवस्थापक से Auto Blocker की सेटिंग जाँचने को कहें।

- [मॉडल और One UI संस्करण](https://www.samsung.com/us/support/answer/ANS10001639/)
- [मॉडल और One UI अपडेट सूचना](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Auto Blocker और USB सीमाएँ](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Samsung Auto Blocker के 30 मिनट बाद दोबारा चालू होने का नियम](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [संगठन द्वारा प्रबंधित Samsung डिवाइसों पर Auto Blocker की नीति](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### फ़ोन पर पेयरिंग कोड है, लेकिन सूचना में उसे भरने का खाना नहीं मिलता

1. «सेटिंग → सूचनाएँ → उन्नत सेटिंग» में हर ऐप की सूचना श्रेणियों का प्रबंधन चालू करें।
2. «सेटिंग → ऐप्स → adb toolbox → सूचनाएँ → सूचना श्रेणियाँ» में «वायरलेस पेयरिंग खोज» चालू करें और फिर पेयर करें। सूचना फिर भी न मिले तो [फ़ोन पर कोड है पर सूचना नहीं आती](#pairing-notification-missing) देखें।

- [Samsung ऐप सूचना श्रेणी सेटिंग](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### सुरक्षित फ़ोल्डर में मौजूद adb toolbox को पेयरिंग की सूचना नहीं मिलती

adb toolbox Samsung सुरक्षित फ़ोल्डर में इंस्टॉल है।

1. «सुरक्षित फ़ोल्डर → अधिक विकल्प → सेटिंग → सूचनाएँ → ऐप सूचनाएँ» खोलें और जाँचें कि adb toolbox के लिए सूचनाओं की अनुमति है।
2. अगर सुरक्षित फ़ोल्डर लॉक होने के बाद ही सूचनाएँ नहीं मिलतीं, तो पहले उसे अनलॉक करें। फिर उसके अंदर मौजूद adb toolbox खोलकर दोबारा पेयर करें।

- [Samsung सुरक्षित फ़ोल्डर सूचना जाँच](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### परेशान न करें मोड चालू करने के बाद सूचना पैनल में भी पेयरिंग की सूचना नहीं दिखती

परेशान न करें में सब छिपाएँ या सूचना पैनल से छिपाएँ चुना है।

1. क्विक सेटिंग में परेशान न करें देर तक दबाएँ और «इस मोड में अनुमति → ऐप सूचनाएँ» खोलें।
2. adb toolbox को सूचनाएँ भेजने की अनुमति वाले ऐप्स में जोड़ें, फिर पेयरिंग शुरू करें।

- [Samsung परेशान न करें सूचना सेटिंग](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### सेटिंग में जाने पर adb toolbox खोज रोकता है

1. «सेटिंग → बैटरी → बैकग्राउंड उपयोग सीमाएँ → डीप स्लीप ऐप्स» खोलें।
2. सूची में adb toolbox हो, तो उसे हटाएँ। फिर ऐप खोलकर पेयर करें। इसके बाद भी पेयरिंग सेवा न मिले, तो [पेयरिंग सेवा की खोज जारी रहती है](#pairing-service-search) देखें।

- [Samsung डीप स्लीप ऐप सेटिंग](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### फ़ोन कुछ समय इस्तेमाल न होने पर अपने आप रीस्टार्ट हो जाता है और डीबगिंग कनेक्शन टूट जाता है

अगर फ़ोन अपने आप रीस्टार्ट होता है, तो पहले «डिवाइस केयर» में देखें कि «ज़रूरत पड़ने पर रीस्टार्ट करें» या «निर्धारित समय पर रीस्टार्ट करें» चालू है या नहीं।

1. «सेटिंग → डिवाइस केयर → स्वचालित ऑप्टिमाइज़ेशन → स्वचालित रीस्टार्ट» देखें।
2. डीबगिंग में ज़रूरत पर रीस्टार्ट अस्थायी रूप से बंद करें या निर्धारित समय बाद में रखें।
3. रीस्टार्ट हो गया हो तो अनलॉक करके वायरलेस डीबगिंग जाँचें और फिर जुड़ें।

- [Samsung स्वचालित ऑप्टिमाइज़ेशन और रीस्टार्ट विवरण](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### लॉक स्क्रीन PIN भरने पर डीबगिंग कटती है

Android 16, Wi-Fi स्थिर पोर्ट या USB कनेक्शन।

1. अनलॉक करके होम स्क्रीन आने दें, फिर adb toolbox से जुड़ें।
2. डिवाइस ऑनलाइन होने पर अधूरा काम जारी रखें।

- Samsung Galaxy S21 FE 5G（SM-G990B）

- [Samsung Galaxy S21 FE मॉडल और Android 16 मैन्युअल](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### मेंटेनेंस मोड में पुराने ऐप या फ़ाइलें नहीं मिलतीं

One UI 5 या बाद।

1. मरम्मत के बाद मालिक «सेटिंग → डिवाइस केयर → मेंटेनेंस मोड» से बाहर आकर रीस्टार्ट करे और पहचान सत्यापित करे।
2. रीस्टार्ट होने के बाद अपने खाते में लौटें। फिर adb toolbox खोलकर पहले वाले ऐप या फ़ाइलें देखें।

- [Samsung मेंटेनेंस मोड विवरण](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### क्लोन चैट ऐप की फ़ाइलें adb toolbox में नहीं मिलतीं

Android 11 वाले Galaxy Note10+ पर «Dual Messenger» से डाउनलोड की गई फ़ाइलें अलग रखी जाती हैं।

1. फ़ोन पर «My Files → आंतरिक स्टोरेज → DualApp → DCIM» में चैट ऐप का फ़ोल्डर खोलें।
2. अगर «My Files» में कॉपी या शेयर करने का विकल्प मिलता है, तो फ़ाइल को मालिक के खाते के «Download» जैसे सामान्य फ़ोल्डर में सहेजें। फिर adb toolbox में लौटकर देखें।

- Samsung Galaxy Note10+

- [Samsung Dual Messenger विवरण](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### कंपनी या स्कूल के प्रबंधन वाले Samsung डिवाइस पर कई ऐप्स में स्क्रीनशॉट नहीं लिया जा सकता

Android 8 या बाद, Knox Manage पर व्यवस्थापक ने स्क्रीनशॉट अनुमति बंद की है।

1. फ़ोन या वर्क प्रोफ़ाइल में कुछ सामान्य पेज खोलें और फ़ोन की अपनी स्क्रीनशॉट सुविधा से जाँचें।
2. व्यवस्थापक प्रतिबंध का संदेश हो तो Knox Manage की स्क्रीनशॉट अनुमति जाँचने को कहें।

- [Samsung Knox Manage स्क्रीनशॉट अनुमति](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### कंप्यूटर जोड़ने या USB उपयोग बदलने पर कनेक्शन कटता है

Galaxy S20 (One UI 5.1, Android 13) को कंप्यूटर से जोड़ने पर कनेक्शन टूट जाता है। Galaxy S23 (One UI 9, Android 17) पर USB का उपयोग «फ़ाइल ट्रांसफ़र» में बदलने पर भी कनेक्शन टूट जाता है।

1. फ़ोन के डिवाइस सूची में लौटने की प्रतीक्षा करें।
2. फिर कनेक्ट करके अधूरा काम जारी रखें।

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Samsung One UI 9 सिस्टम संस्करण विवरण](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### DeX Station पर रखे फ़ोन को डीबगिंग के लिए कंप्यूटर से जोड़ते ही DeX बंद हो जाता है

फ़ोन DeX Station डॉक से DeX चला रहा है।

1. DeX जारी रखना हो तो फ़ोन और डीबगिंग डिवाइस एक भरोसेमंद नेटवर्क से जोड़ें।
2. अगर फ़ोन वायरलेस डीबगिंग का समर्थन करता है, तो वायरलेस कनेक्शन से काम जारी रख सकते हैं।

- [Samsung DeX Station डीबगिंग विवरण](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### एक घंटे लॉक रहने पर कंप्यूटर से केवल चार्ज होता है

One UI 7 में «लॉक होने पर USB कनेक्शन रोकें» चालू है। फ़ोन एक घंटे से लॉक हो, तो नए जोड़े जाने वाले USB डिवाइसों पर पाबंदी लगती है।

1. अनलॉक करके फिर जोड़ने का संदेश मिले तो पहले अनलॉक करें।
2. कंप्यूटर फिर जोड़कर USB डीबगिंग बहाल होने की जाँच करें।

- [Samsung One UI 7 लॉक स्क्रीन USB सीमाएँ](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### बैटरी बचत में पेयरिंग सेवा नहीं मिलती

«長エネスイッチ» चालू है।

1. «長エネスイッチ» अस्थायी रूप से बंद करें और उसी Wi-Fi से जुड़े रहें।
2. adb toolbox में फिर पेयर करें।

- AQUOS sense8

- [AQUOS sense8 बैटरी बचत सेटिंग](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### चार्जिंग डॉक से हटने के कुछ देर बाद फ़ोन बंद होता है

Android 14 में «USB बिजली बचत (USB Power Saving)» इस तरह सेट है कि बिजली की आपूर्ति बंद होने पर फ़ोन अपने आप बंद हो जाता है।

1. फ़ोन चालू करके अनलॉक करें। «सेटिंग → बैटरी» में «USB बिजली बचत (USB Power Saving)» खोजें।
2. बिजली की आपूर्ति बंद होने के बाद अपने आप बंद होने की सेटिंग (Automatic power OFF) देखें। अगर यह सेटिंग आपने की थी, तो प्रतीक्षा का समय बढ़ा सकते हैं या इसे बंद कर सकते हैं। फिर adb toolbox में लौटकर कनेक्ट करें।

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Sonim XP Pro USB बिजली बचत विवरण](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Sonim XP Pro Thermal USB बिजली बचत विवरण](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### STAMINA में सेटिंग खोलते ही पेयरिंग सेवा नहीं मिलती

पहले जाँचें कि STAMINA चालू है और सिस्टम हर ऐप के लिए बैकग्राउंड में बैटरी के इस्तेमाल की अलग सेटिंग करने देता है।

1. «सेटिंग → ऐप्स → adb toolbox → ऐप बैटरी उपयोग» खोलें।
2. «बैकग्राउंड में इस्तेमाल की अनुमति दें» चालू करें और «बिना पाबंदी» चुनें। फिर adb toolbox में लौटकर पेयर करें।

- [Sony STAMINA सेटिंग विवरण](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Sony ऐप बैटरी उपयोग सेटिंग](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### USB जोड़ने पर उपयोग चुनने की विंडो आती है

1. मौजूदा उपयोग रखकर विंडो बंद करें।
2. USB डीबगिंग अनुमति भी आए तो अपना कंप्यूटर जाँचकर अनुमति दें।
3. कंप्यूटर पर लौटें और देखें कि डिवाइस सूची में यह फ़ोन अब भी है या नहीं।

- [Xperia USB कनेक्शन विवरण](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### बिल्ड नंबर नहीं मिलता और पुष्टि बटन से डेवलपर विकल्प नहीं आते

Android 11, सॉफ़्टवेयर जानकारी में SVN उपलब्ध है।

1. «सेटिंग → फ़ोन के बारे में → सॉफ़्टवेयर जानकारी» में कर्सर SVN पर रखें।
2. स्क्रीन के नीचे बायाँ सॉफ़्ट बटन बार-बार दबाएँ, जब तक डेवलपर मोड चालू होने का संदेश न मिले। फिर सेटिंग में लौटकर देखें कि «डेवलपर विकल्प» दिखाई देता है या नहीं।

- TCL FLIP Go（4058W）

- [TCL FLIP Go आधिकारिक मॉडल और समर्थन](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### स्क्रीन बंद होने पर पेयरिंग खोज रुकती है

Jelly 2 (Android 11) और Jelly Star (Android 13)। बैटरी ऑप्टिमाइज़ेशन बदलने के बाद भी स्क्रीन बंद होने पर खोज रुक जाती हो, तो नीचे दी गई दोनों सेटिंग जाँचें।

1. «सेटिंग → DuraSpeed» में adb toolbox को बैकग्राउंड में चलने दें।
2. «सेटिंग → स्मार्ट सहायता → App blocker» में adb toolbox अवरुद्ध न हो, जाँचकर फिर पेयर करें।

- [Android 11 बैकग्राउंड संचालन विवरण](https://www.unihertz.com/products/jelly-2)
- [Android 13 बैकग्राउंड संचालन विवरण](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### सेटिंग में जाने या स्क्रीन बंद होने पर खोज रुकती है

OriginOS बैटरी सेटिंग में बैकग्राउंड खपत प्रबंधन उपलब्ध है।

1. अगर केवल adb toolbox की खोज रुकती है, तो «सेटिंग → बैटरी → बैकग्राउंड खपत प्रबंधन» में adb toolbox चुनें और «बैकग्राउंड में अधिक बैटरी इस्तेमाल करने दें» चालू करें।
2. «स्लीप मोड» चालू करने के बाद Wi-Fi भी डिस्कनेक्ट हो जाए, तो «सेटिंग → बैटरी» में «स्लीप मोड» अस्थायी रूप से बंद करें। Wi-Fi से फिर जुड़ने के बाद adb toolbox में दोबारा कनेक्ट करें।

- [vivo बैकग्राउंड खपत और नेटवर्क विवरण](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [vivo स्लीप मोड वायरलेस कटने की जाँच](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### डीबगिंग कटते समय फ़ोन मोबाइल डेटा पर गया

OriginOS नेटवर्क सहायक में स्वचालित डेटा नेटवर्क बदलाव चालू है।

1. «सेटिंग → WLAN → नेटवर्क सहायक» में «डेटा नेटवर्क पर अपने आप स्विच करें» अस्थायी रूप से बंद करें। पहले वाले Wi-Fi से फिर जुड़ें, फिर adb toolbox खोलकर दोबारा कनेक्ट करें।

- [vivo स्वचालित डेटा नेटवर्क बदलाव जाँच](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### पासवर्ड पेज का स्क्रीनशॉट काला है

OriginOS 4 (Android 14), सुरक्षित इनपुट या स्क्रीनशॉट/रिकॉर्डिंग सुरक्षा चालू है।

1. पासवर्ड फ़ोन पर भरें। पासवर्ड पेज छोड़ने के बाद स्क्रीनशॉट लें।

- vivo S18

- [vivo S18 सिस्टम विवरण](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### USB कनेक्ट है, लेकिन टैप सिमुलेशन काम नहीं करता

कुछ OriginOS या Funtouch OS फ़ोन के «डेवलपर विकल्प» में «USB टैप सिमुलेशन» होता है।

1. «डेवलपर विकल्प» में «USB टैप सिमुलेशन» चालू करें और फिर टैप करके देखें।
2. डीबगिंग के बाद स्विच मूल स्थिति में लौटाएँ।


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### फ़ोन मैनेजर स्कैन के बाद डेवलपर विकल्प नहीं मिलते

1. फ़ोन के बारे में खोलकर OS या MIUI संस्करण लगातार दबाएँ।
2. «अतिरिक्त सेटिंग» में लौटकर डेवलपर विकल्प खोलें और USB डीबगिंग जाँचें।
3. डीबगिंग पूरी होने के बाद फ़ोन मैनेजर से स्कैन या ऑप्टिमाइज़ करें।

- [मॉडल और सिस्टम संस्करण](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [फ़ोन मैनेजर सुविधा विवरण](https://www.mi.com/global/support/faq/details/KA-507670/)
- [ऑप्टिमाइज़ेशन के बाद डेवलपर विकल्प छिपे हैं](https://www.mi.com/global/support/faq/details/KA-168765/)
- [डेवलपर विकल्प खोलने का तरीका](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### कोड भरते ही पेयरिंग विफल

MIUI के सूचना प्रबंधन में सूचना प्रदर्शन सेटिंग देखें।

1. «सूचना प्रबंधन → सूचना प्रदर्शन सेटिंग» खोलकर «नेटिव शैली» चुनें।
2. पेयरिंग विंडो फिर खोलकर सूचना में नया छह अंकों का कोड भरें।
3. «वायरलेस डीबगिंग → पेयर किए गए डिवाइस» में नया रिकॉर्ड दिखने पर adb toolbox से जुड़ें।


<a id="xiaomi-network-switching"></a>

##### स्वचालित नेटवर्क बदलाव पर डीबगिंग कटती है

अगर कनेक्शन टूटते समय फ़ोन का नेटवर्क बदल गया था, तो देखें कि सेटिंग में «नेटवर्क स्विचिंग» है या नहीं।

1. «सेटिंग → Wi-Fi → नेटवर्क एक्सेलेरेशन» में नेटवर्क स्विचिंग खोजें।
2. «नेटवर्क स्विचिंग» अस्थायी रूप से बंद करें और डीबगिंग के लिए इस्तेमाल किए जा रहे भरोसेमंद Wi-Fi से फिर जुड़ें। डीबगिंग कनेक्शन अब भी न बने, तो [Wi-Fi बदला या फ़ोन रीस्टार्ट हुआ](#adb-reconnect-after-network) देखें।

- [Xiaomi नेटवर्क स्विचिंग विवरण](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### फ़ोन कनेक्ट है, लेकिन बटन दबाने का सिमुलेशन काम नहीं करता

Android 12, और डेवलपर विकल्प में «USB डीबगिंग (सुरक्षा सेटिंग)» उपलब्ध है।

1. डेवलपर विकल्प में «USB डीबगिंग» और «USB डीबगिंग (सुरक्षा सेटिंग)» चालू करें।
2. खाता या SIM पुष्टि माँगे तो फ़ोन पर पूरी करें।
3. फ़ोन रीस्टार्ट करें और adb toolbox में दोबारा कनेक्ट करें। फिर बटन सिमुलेशन आज़माकर देखें कि प्रतिक्रिया मिलती है या नहीं।

- Mi 11X

- [Android आधिकारिक डिवाइस डीबगिंग सेटिंग](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### फ़ोन जुड़ा है पर ऑपरेशन की अनुमति नहीं

पहले «डेवलपर विकल्प» में देखें कि «USB डीबगिंग (सुरक्षा सेटिंग)» (USB debugging (Security settings)) उपलब्ध है या नहीं।

1. डेवलपर विकल्प में «USB डीबगिंग» और «USB डीबगिंग (सुरक्षा सेटिंग)» दोनों स्विच चालू करें।
2. खाता या SIM की पुष्टि माँगे तो स्क्रीन के निर्देश अपनाएँ।
3. दोबारा कनेक्ट करें और वही ऑपरेशन करें जिसमें अनुमति की कमी का संदेश आया था। हो सकता है कि दूसरे ऐप की निजी फ़ाइलें अब भी न पढ़ पाएँ।
4. बटन दबाने का सिमुलेशन अब भी काम न करे, तो फ़ोन रीस्टार्ट करें। दोबारा कनेक्ट करने के बाद जाँचें कि बटन काम करते हैं या नहीं।


<a id="miui-debugging-sim-account"></a>

##### डीबगिंग का स्विच चालू करते समय फ़ोन खाते में लॉगिन करने या SIM कार्ड लगाने को कहता है

कुछ MIUI या HyperOS फ़ोन पर «USB डीबगिंग (सुरक्षा सेटिंग)» या «USB से इंस्टॉल करें» चालू करते समय यह संदेश आता है।

1. फ़ोन ऑनलाइन रखें, निर्देश के अनुसार अपने Xiaomi खाते में लॉगिन करें या अपनी SIM पहचाने जाने की पुष्टि करें।
2. डेवलपर विकल्प में फिर चालू करें। अस्थायी प्रतिबंध बना रहे तो Xiaomi सहायता से संपर्क करें।

- [Xiaomi USB इंस्टॉल की SIM सीमा](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### क्लोन ऐप की जगह मूल ऐप खुलता है

MIUI या HyperOS में Dual apps चालू है।

1. लक्ष्य फ़ोन की होम स्क्रीन पर दोहरे ऐप के निशान वाला आइकन दबाएँ।
2. क्लोन का खाता दिखने पर आगे बढ़ें।

- [Xiaomi Dual apps विवरण](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Android में उपयोगकर्ता के अनुसार ऐप शुरू करना](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB जुड़ा है पर USB से APK इंस्टॉल रुकता है

MIUI के «डेवलपर विकल्प» में «USB से इंस्टॉल करें (Install via USB)» का अलग स्विच है और इंस्टॉल करते समय INSTALL_FAILED_USER_RESTRICTED संदेश दिखता है।

1. पहले पुष्टि करें कि इंस्टॉलेशन पैकेज का स्रोत भरोसेमंद है। फ़ोन अनलॉक करके देखें कि इंस्टॉलेशन का कोई संदेश आपकी पुष्टि की प्रतीक्षा तो नहीं कर रहा।
2. «USB से इंस्टॉल करें (Install via USB)» बंद हो, तो उसे चालू करके APK इंस्टॉल करें। आप पहले वाले ऐप स्टोर से सीधे इंस्टॉल भी कर सकते हैं।
3. «USB से इंस्टॉल करें» चालू करते समय खाते में लॉग इन करने या SIM कार्ड पहचाने जाने की ज़रूरत हो, तो [फ़ोन खाते में लॉग इन करने या SIM कार्ड डालने को कहता है](#miui-debugging-sim-account) देखें।

- [Xiaomi USB इंस्टॉल सीमाएँ](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### सिस्टम चुनें

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### फ़ायरवॉल वायरलेस कनेक्शन रोकता है

फ़ायरवॉल में adb toolbox का Wi-Fi या बैकग्राउंड नेटवर्क रोका हो तो जाँचें।

1. CalyxOS फ़ायरवॉल में adb toolbox को मौजूदा नेटवर्क की अनुमति देकर फिर पेयर करें।

- [CalyxOS फ़ायरवॉल में ऐप को नेटवर्क इस्तेमाल करने की अनुमति दें](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### लॉक स्क्रीन पर USB डीबगिंग शुरू नहीं होती

डिफ़ॉल्ट USB सेटिंग में लॉक पर नए USB डिवाइस सीमित हैं। Fairphone 5 पर लॉक में भी नए डिवाइस जुड़ें तो CalyxOS 6.4.1 या बाद पर अपडेट करें।

1. पहले फ़ोन अनलॉक करके अपना कंप्यूटर फिर जोड़ें।
2. अनलॉक करने के बाद भी फ़ोन केवल चार्ज हो रहा हो, तो «सेटिंग → सुरक्षा और निजता → USB पर पाबंदी (Restrict USB)» में देखें कि «हमेशा अस्वीकार करें» चुना है या नहीं। कनेक्शन की अनुमति देने के बाद भी पॉप-अप न आए, तो [«USB डीबगिंग की अनुमति दें» का संदेश नहीं आता](#usb-authorization-missing) देखें।

- [CalyxOS डिफ़ॉल्ट USB सीमाएँ](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Fairphone 5 USB कनेक्शन सीमाएँ](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### क्विक सेटिंग का वायरलेस डीबगिंग बटन गायब

पुराने संस्करण से Android 17 पर अपडेट के बाद बटन गायब हो सकता है।

1. «सेटिंग → सिस्टम → डेवलपर विकल्प» में «वायरलेस डीबगिंग» चालू करें।

- [Android वायरलेस डीबगिंग सेटिंग](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### ऐप की नेटवर्क अनुमति बंद करने पर डिवाइस नहीं मिलता

adb toolbox की नेटवर्क अनुमति बंद हो तो ऐप स्थानीय पते से इसी फ़ोन पर भी नहीं जुड़ सकता।

1. adb toolbox की ऐप जानकारी में «नेटवर्क» की अनुमति चालू करें और फिर पेयर करें। इसके बाद भी डिवाइस न मिले, तो [पेयरिंग सेवा की खोज चलती रहती है](#pairing-service-search) देखें।

- [GrapheneOS नेटवर्क अनुमति विवरण](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### अनलॉक होने पर भी केवल चार्ज होता है

USB-C पोर्ट केवल चार्जिंग पर है या नहीं जाँचें।

1. «सेटिंग → सुरक्षा → एक्सप्लॉइट सुरक्षा → USB-C पोर्ट» में मोड देखें।
2. USB डीबगिंग इस्तेमाल करने के लिए डिफ़ॉल्ट विकल्प «लॉक होने पर केवल चार्जिंग» चुनें। फ़ोन अनलॉक करने के बाद अपने कंप्यूटर से जोड़ें। अनुमति की विंडो न आए, तो [«USB डीबगिंग की अनुमति दें» का संदेश नहीं आता](#usb-authorization-missing) देखें।

- [GrapheneOS USB-C पोर्ट सेटिंग](https://grapheneos.org/faq#file-transfer)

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

## वायरलेस पेयरिंग विफल


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### «वायरलेस डीबगिंग» नहीं मिलती

1. कोड से कनेक्शन के लिए Android 11 या बाद चाहिए। «सेटिंग → फ़ोन के बारे में» में संस्करण और «डेवलपर विकल्प» में वायरलेस डीबगिंग देखें।
2. फ़ोन पर केवल हॉटस्पॉट चालू हो या सिर्फ़ Ethernet केबल लगी हो, तो पहले भरोसेमंद Wi-Fi से जुड़ें। स्विच दिखे, लेकिन दबाने पर चालू न हो, तो [डीबगिंग स्विच धूसर है या चालू नहीं होता](#debugging-switch-blocked) देखें।
3. स्विच न हो तो [कंप्यूटर से वायरलेस डीबगिंग चालू करें](open-wireless-debugging.md)।

- [Android वायरलेस डीबगिंग विवरण](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### पेयरिंग सेवा की खोज चलती रहती है

1. लक्ष्य डिवाइस पर «पेयरिंग कोड से डिवाइस जोड़ें» खोलकर खुला रखें। फ़ोन सेटिंग में adb toolbox को बैकग्राउंड में चलने दें। Android 17 या बाद पर स्थानीय नेटवर्क की अनुमति माँगे तो दें। पहले अस्वीकार किया हो तो ऐप की अनुमतियों में स्थानीय नेटवर्क चालू करें।
2. दूसरे डिवाइस के लिए दोनों को एक भरोसेमंद Wi-Fi पर रखें। गेस्ट नेटवर्क आपसी कनेक्शन रोकता हो तो नेटवर्क बदलें।
3. पुराना पेयरिंग रिकॉर्ड हो तो [पेयर है पर कनेक्ट नहीं](#adb-paired-no-connection) देखें।

- [Android वायरलेस डीबगिंग विवरण](https://developer.android.com/tools/adb#wireless)
- [Android स्थानीय नेटवर्क अनुमति विवरण](https://developer.android.com/privacy-and-security/local-network-permission)
- [राउटर क्लाइंट आइसोलेशन विवरण](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### फ़ोन पर कोड है पर सूचना नहीं आती

1. फ़ोन अनलॉक करके सूचना पैनल में adb toolbox की पेयरिंग सूचना खोजें। नोटिफ़िकेशन कूलडाउन चालू हो तो सूचना केवल पैनल में दिख सकती है।
2. Android 13 या बाद में «सेटिंग → ऐप्स → adb toolbox → सूचनाएँ» में अनुमति देकर फिर पेयर करें।
3. अगर आपने अभी adb toolbox रोका है, तो उसे दोबारा खोलें। ऐप निजी स्पेस या वर्क प्रोफ़ाइल में इंस्टॉल हो, तो पहले स्पेस अनलॉक करें या वर्क प्रोफ़ाइल फिर चालू करें, फिर ऐप खोलें। स्क्रीन शेयर करते समय सूचना की सामग्री छिप रही हो, तो शेयरिंग बंद करके दोबारा पेयर करें।

- [Android 13 सूचना अनुमति विवरण](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Android 15 स्क्रीन शेयरिंग विवरण](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### कोड अमान्य है या भरते ही विफल होता है

1. वायरलेस डीबगिंग में लौटकर पेयरिंग कोड विंडो फिर खोलें।
2. पेयरिंग कोड की विंडो खुली रखें। सूचना के ज़रिए अपना फ़ोन कनेक्ट करते समय पेयरिंग सूचना में नया छह अंकों का कोड भरें। सूचना न मिले, तो [फ़ोन पर कोड है पर सूचना नहीं आती](#pairing-notification-missing) देखें। दूसरे डिवाइस से कनेक्ट करते समय adb toolbox के पेयरिंग फ़ॉर्म में पेयरिंग कोड और पेयरिंग पोर्ट अपडेट करें।
3. सेटिंग बंद करने या उससे बाहर जाने पर पेयरिंग कोड की विंडो गायब हो जाए, तो उसे दोबारा खोलें। फिर [इसी फ़ोन पर पेयर करने के चरण](local-connection.md#section-2) या [दूसरे डिवाइस से पेयर करने के चरण](remote-connection.md#section-2) अपनाएँ।

- [Android वायरलेस पेयरिंग विवरण](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## कनेक्शन टूटने के बाद बहाल करें


<a id="adb-background-disconnect"></a>

### स्क्रीन लॉक या बैकग्राउंड में कनेक्शन कटता है

1. फ़ोन अनलॉक करें। जाँचें कि Wi-Fi से कनेक्शन है और «वायरलेस डीबगिंग» चालू है, फिर दोबारा कनेक्ट करें।
2. adb toolbox छोड़ते ही कनेक्शन कटे तो ऐप की बैटरी सेटिंग में बैकग्राउंड में चलने दें।


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Wi-Fi बदला या फ़ोन रीस्टार्ट हुआ

1. सिस्टम की वायरलेस डीबगिंग इस्तेमाल करने वाले डिवाइस को पहले अनलॉक करें और Wi-Fi से जोड़ें। फिर «वायरलेस डीबगिंग» पेज खोलकर उस पर अभी दिख रहे IP पते और कनेक्शन पोर्ट से दोबारा कनेक्ट करें।
2. स्थिर पोर्ट 5555 से दूसरे डिवाइस को कनेक्ट करते समय Wi-Fi बदल जाए, तो उस डिवाइस का IP जाँचें। रीस्टार्ट के बाद सामान्यतः स्थिर पोर्ट फिर चालू करना पड़ता है। सूचना से पेयर करके इसे चालू किया था, तो [अपने फ़ोन पर कनेक्शन बहाल करने के चरण](local-connection.md#tcpip-reconnect) अपनाएँ। कंप्यूटर से चालू किया था, तो [कंप्यूटर वाले चरण](open-wireless-debugging.md#after-restart) अपनाएँ।

- [Android वायरलेस कनेक्शन समस्या निवारण](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### पेयर है पर कनेक्ट नहीं होता

1. पेयरिंग रिकॉर्ड हो तो वायरलेस डीबगिंग का मौजूदा IP और पोर्ट लें। अपने फ़ोन के लिए [स्थानीय पुनः कनेक्शन](local-connection.md#connection-check), दूसरे के लिए [रिमोट पुनः कनेक्शन](remote-connection.md#already-paired) करें।
2. केवल VPN पर कनेक्शन न हो तो उसमें स्थानीय नेटवर्क ऐक्सेस की अनुमति जाँचें।
3. «अनधिकृत» का संदेश आए या पुराना रिकॉर्ड न मिले, तो दोबारा पेयर करें। अगर आपने अभी adb toolbox का ऐप स्टोरेज मिटाया है, तो पहले जिस फ़ोन से कनेक्ट करना है, उससे पुराना पेयरिंग रिकॉर्ड हटाएँ, फिर पेयर करें।

- [Android वायरलेस कनेक्शन समस्या निवारण](https://developer.android.com/tools/adb#wireless)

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

## ADB अनुमति सीमित


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### डीबगिंग स्विच धूसर है या चालू नहीं होता

1. गेस्ट या दूसरे उपयोगकर्ता में हों तो पहले मालिक के खाते में जाएँ, फिर डेवलपर विकल्प खोलें।
2. फ़ोन अभिभावक, स्कूल या कंपनी के प्रबंधन में हो, तो अभिभावक या व्यवस्थापक से पुष्टि करवाएँ कि डीबगिंग चालू कर सकते हैं या नहीं।

- [Android प्रबंधन नीति](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Family Link Android डिवाइस सेटिंग](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### कनेक्ट है पर ऑपरेशन की अनुमति नहीं

1. केवल ब्रीफ़केस आइकन वाले ऐप में समस्या हो तो व्यवस्थापक से वर्क प्रोफ़ाइल की डीबगिंग अनुमति पूछें।
2. सिस्टम ऐप निष्क्रिय या अनइंस्टॉल न कर पाएँ, तो फ़ोन की «सेटिंग → ऐप्स» में «निष्क्रिय करें» या «अनइंस्टॉल करें» बटन खोजें। फ़ाइल या स्क्रीनशॉट की समस्या हो, तो [कुछ फ़ाइलें खोली नहीं जा सकतीं या स्क्रीनशॉट काला आता है](#adb-files-and-screenshots) देखें।
3. अंक दर्ज हो रहे हों, लेकिन चीनी अक्षर या इमोजी दर्ज न हो रहे हों, तो adb toolbox में «टेक्स्ट इनपुट मोड (डिफ़ॉल्ट)» पर लौटें और वही टेक्स्ट फिर दर्ज करें।

- [Android वर्क प्रोफ़ाइल डीबगिंग नीति](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### कुछ फ़ाइलें खोली नहीं जा सकतीं या स्क्रीनशॉट काला आता है

1. फ़ोन अभी रीस्टार्ट हुआ हो, तो साझा स्टोरेज खोलने से पहले उसे एक बार अनलॉक करें। फ़ाइल दूसरे उपयोगकर्ता या वर्क प्रोफ़ाइल में हो, तो उसी उपयोगकर्ता या प्रोफ़ाइल में मूल ऐप खोलें और सिस्टम की अनुमति वाले शेयर या एक्सपोर्ट विकल्प इस्तेमाल करें। उपयोगकर्ता बदलने से ADB को उस उपयोगकर्ता की फ़ाइलों तक पहुँच की अनुमति अपने आप नहीं मिलती।
2. Android 11 या बाद के संस्करणों पर adb toolbox का «स्थानीय फ़ाइलें» अनुभाग दूसरे ऐप्स के `Android/data` फ़ोल्डर नहीं खोल सकता। इन फ़ाइलों की ज़रूरत हो, तो मूल ऐप से एक्सपोर्ट करें।
3. स्क्रीनशॉट काला हो तो होम स्क्रीन का लें। वह ठीक हो तो पिछले ऐप में ज़रूरी सामग्री शेयर या एक्सपोर्ट करने का विकल्प देखें।

- [Android सुरक्षित विंडो स्क्रीनशॉट सीमाएँ](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Android में दूसरे उपयोगकर्ता के स्टोरेज की सीमाएँ](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### APK इंस्टॉल या अपडेट विफल

1. नीचे adb toolbox का त्रुटि कोड खोजें। फ़ोन पर इंस्टॉल संदेश आए तो ऐप नाम और पैकेज स्रोत जाँचें।

<a id="apk-signature-mismatch"></a>

#### हस्ताक्षर मेल नहीं खाते

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

नए इंस्टॉलेशन पैकेज के हस्ताक्षर पहले से इंस्टॉल ऐप से मेल नहीं खाते। पहले वाले ऐप स्टोर से अपडेट कर सकते हैं या प्रकाशक से मेल खाते हस्ताक्षरों वाला पैकेज माँग सकते हैं। मौजूदा ऐप अनइंस्टॉल करना ज़रूरी हो, तो उससे पहले ऐप के डेटा का बैकअप लें।

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### सिस्टम संस्करण असंगत है

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK दिखने का मतलब है कि पैकेज को Android का नया संस्करण चाहिए। फ़ोन के मौजूदा सिस्टम का समर्थन करने वाला संस्करण इस्तेमाल करें। DEPRECATED_SDK_VERSION दिखने का मतलब है कि सिस्टम ने पुराने Android के लिए बनाए गए ऐप को रोक दिया है। ऐप के प्रकाशक से नया संस्करण डाउनलोड करें।

<a id="apk-missing-split"></a>

#### पैकेज अधूरा है

- `INSTALL_FAILED_MISSING_SPLIT`

ऐप कई इंस्टॉल फ़ाइलों से बना है और कुछ गायब हैं। मूल स्टोर से इंस्टॉल करें या प्रकाशक से पूरा पैकेज लें।

<a id="apk-version-downgrade"></a>

#### मौजूदा ऐप पर पुराना संस्करण इंस्टॉल नहीं किया जा सकता

- `INSTALL_FAILED_VERSION_DOWNGRADE`

पैकेज फ़ोन के इंस्टॉल संस्करण से पुराना है। समान या नया संस्करण लें।

<a id="apk-verification-failed"></a>

#### इंस्टॉल सत्यापन विफल

- `INSTALL_FAILED_VERIFICATION_FAILURE`

पैकेज सिस्टम सत्यापन में विफल हुआ। फ़ोन का संदेश पढ़ें और मूल स्टोर या प्रकाशक से पैकेज लें।

<a id="apk-install-confirmation-cancelled"></a>

#### इंस्टॉल पुष्टि रद्द हुई

- `INSTALL_FAILED_ABORTED: User rejected permissions`

फ़ोन पर इंस्टॉल अनुरोध अस्वीकार हुआ। अनलॉक करके फिर इंस्टॉल करें, नाम जाँचकर पुष्टि करें।

- [Android ऐप अपडेट नियम](https://developer.android.com/google/play/app-updates)
- [Android ऐप का न्यूनतम सिस्टम संस्करण](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Android 14 से पुराने ऐप इंस्टॉल करने पर सीमाएँ](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Android App Bundle स्प्लिट इंस्टॉल सीमाएँ](https://developer.android.com/guide/app-bundle#other_considerations)
- [Google Play Protect विवरण](https://support.google.com/googleplay/answer/2812853)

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

## USB डीबगिंग बाधित


<a id="usb-authorization-missing"></a>

### «USB डीबगिंग की अनुमति» नहीं आती

1. फ़ोन अनलॉक करें और जाँचें कि «डेवलपर विकल्प» में «USB डीबगिंग» चालू है। जिस कंप्यूटर को पहले अनुमति दी जा चुकी है, उससे जोड़ने पर यह संदेश दोबारा न भी आए। कंप्यूटर पर Open Wireless Debugging की सूची में «Ready» (तैयार) दिखे, तो सीधे आगे बढ़ सकते हैं।
2. फ़ोन के USB पोर्ट में USB ड्राइव, कीबोर्ड या कोई दूसरा उपकरण लगा हो, तो पहले उसे हटा दें। कंपनी या स्कूल द्वारा प्रबंधित फ़ोन पर स्विच धूसर हो, तो व्यवस्थापक से जाँचने को कहें कि USB से डेटा ट्रांसफ़र की अनुमति है या नहीं।


<a id="usb-locked-charge-only"></a>

### स्क्रीन लॉक होने पर केवल चार्जिंग होती है

1. पहले फ़ोन अनलॉक करें, फिर देखें कि कंप्यूटर फ़ोन को पहचान पा रहा है या नहीं।


<a id="usb-mode-disconnect"></a>

### USB उपयोग बदलने पर कनेक्शन कटता है

1. फ़ोन अनलॉक करके USB उपयोग को पहले की सेटिंग पर लौटाएँ।
2. अनुमति आए तो अपना कंप्यूटर जाँचकर अनुमति दें। विंडो न आए तो [USB अनुमति संदेश नहीं आता](#usb-authorization-missing) देखें।


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

[TV कनेक्शन गाइड के समस्या निवारण चरण](android-tv.md#aurzen-boom-air-debugging-toggle-stale) देखें।

<a id="samsung-older-adb-detection"></a>

[कंप्यूटर कनेक्शन गाइड के समस्या निवारण चरण](open-wireless-debugging.md#samsung-older-adb-detection) देखें।

<a id="tcl-google-tv-debug-port-unavailable"></a>

[TV कनेक्शन गाइड के समस्या निवारण चरण](android-tv.md#tcl-google-tv-debug-port-unavailable) देखें।

<a id="chromebook-144-develop-android-apps-missing"></a>

[कंप्यूटर कनेक्शन गाइड के समस्या निवारण चरण](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing) देखें।

<a id="managed-chromebook-adb"></a>

[कंप्यूटर कनेक्शन गाइड के समस्या निवारण चरण](open-wireless-debugging.md#managed-chromebook-adb) देखें।

<a id="waydroid-default-bridge-adb"></a>

[कंप्यूटर कनेक्शन गाइड के समस्या निवारण चरण](open-wireless-debugging.md#waydroid-default-bridge-adb) देखें।

<a id="chromebook-usb-debugging-port"></a>

[कंप्यूटर कनेक्शन गाइड के समस्या निवारण चरण](open-wireless-debugging.md#chromebook-usb-debugging-port) देखें।
