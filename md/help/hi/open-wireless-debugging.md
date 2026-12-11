<a id="tutorial-open-wireless-debugging"></a>

# कंप्यूटर से वायरलेस डीबगिंग चालू करें (Android 5.0 या बाद)

Open Wireless Debugging और USB डेटा केबल से ADB समर्थित Android 5.0 या बाद के फ़ोन पर स्थिर पोर्ट 5555 चालू करें, फिर adb toolbox से जुड़ें।

[README](../../../README.md) · [सहायता केंद्र](README.md) · [अक्सर पूछे जाने वाले प्रश्न](FAQ.md) · [गाइड](tutorials.md) · [Languages](../README.md)

## गाइड के अनुभाग

- [शुरू करने से पहले](#preparation-title)
- [ऐप डाउनलोड करें और पैकेज की फ़ाइलें निकालें](#download)
- [फ़ोन पर USB डीबगिंग चालू करें](#prepare-phone)
- [कंप्यूटर से वायरलेस डीबगिंग चालू करें](#run-tool)
- [adb toolbox से फ़ोन जोड़ें](#connect-in-adb-toolbox)
  - [अपना फ़ोन कनेक्ट करें](#connect-own-phone)
  - [दूसरा फ़ोन कनेक्ट करें](#connect-another-phone)
- [सफल कनेक्शन की पुष्टि करें](#connection-check)
- [अक्सर पूछे जाने वाले प्रश्न](#common-problems)
  - [कंप्यूटर पर ऐप नहीं खुलता या फ़ोन पहचाना नहीं जाता](#computer-usb-problems)
  - [वायरलेस डीबगिंग चालू नहीं हुई](#enable-problems)
  - [चालू होने के बाद कनेक्शन नहीं होता या टूटता है](#connection-problems)
  - [विशेष डिवाइस](#device-debugging-restrictions)

USB डेटा केबल से फ़ोन कंप्यूटर से जोड़ें और Open Wireless Debugging से ADB पोर्ट `5555` चालू करें। केबल हटाकर adb toolbox से फ़ोन जोड़ सकते हैं। फ़ोन Android 5.0 या बाद का हो, ADB और USB डीबगिंग का समर्थन करता हो।

1. [कंप्यूटर का संस्करण चुनें](#download), फिर Open Wireless Debugging डाउनलोड करें और पैकेज की फ़ाइलें निकालें।

   [GitHub से v1.0.6 डाउनलोड करें](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [GitHub प्रोजेक्ट खोलें](https://github.com/jarhot1992/adb-usb-to-wifi)

2. USB डेटा केबल से फ़ोन कनेक्ट करें और [USB डीबगिंग चालू करके कंप्यूटर को अनुमति दें](#prepare-phone)।

3. «USB devices» (USB डिवाइस) में «Ready» (तैयार) दिखने पर फ़ोन के सामने चेकबॉक्स चुनें और «Enable wireless debugging» (वायरलेस डीबगिंग चालू करें) दबाएँ। ऐप पर सफलता का संदेश आने के बाद ही केबल हटाएँ।

4. adb toolbox में [अपना फ़ोन कनेक्ट करने](#connect-own-phone) या [दूसरा फ़ोन कनेक्ट करने](#connect-another-phone) का तरीका चुनें और पोर्ट में `5555` भरें।


adb toolbox चलाने के लिए Android 7.0 या बाद का संस्करण चाहिए। Android 5 या 6 वाले फ़ोन को जोड़ने के लिए किसी दूसरे फ़ोन पर adb toolbox इंस्टॉल करें और [रिमोट कनेक्शन के चरण](#connect-another-phone) अपनाएँ।

<a id="preparation-title"></a>

## शुरू करने से पहले

- कंप्यूटर और फ़ाइल ट्रांसफ़र वाली USB डेटा केबल तैयार रखें।
- फ़ोन अनलॉक रखें और USB डीबगिंग अनुमति पर ध्यान दें।

<a id="download"></a>

## ऐप डाउनलोड करें और पैकेज की फ़ाइलें निकालें

1. Windows के लिए x64, Mac में चिप के अनुसार Apple silicon या Intel, Linux में प्रोसेसर के अनुसार x64 या ARM64 चुनें। ZIP या .tar.xz की सभी फ़ाइलें एक फ़ोल्डर में निकालें।


[GitHub से v1.0.6 डाउनलोड करें](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [GitHub प्रोजेक्ट खोलें](https://github.com/jarhot1992/adb-usb-to-wifi)

आधिकारिक वेबसाइट से v1.0.6 डाउनलोड करें

- [Windows x64 के लिए डाउनलोड करें](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Windows 10 या 11 वाले x64 कंप्यूटर के लिए। Windows 11 ARM64 पर x64 संगतता मोड में चलाकर देखें। · 17.0 MiB

  फ़ाइलें निकालने के बाद खोलें `Open Wireless Debugging.exe`

- [macOS (Apple silicon) के लिए डाउनलोड करें](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — macOS 12 या बाद वाले Apple silicon Mac के लिए। · 13.6 MiB

  फ़ाइलें निकालने के बाद खोलें `Open Wireless Debugging.app`

- [macOS (Intel) के लिए डाउनलोड करें](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — macOS 12 या बाद वाले Intel Mac के लिए। · 14.8 MiB

  फ़ाइलें निकालने के बाद खोलें `Open Wireless Debugging.app`

- [Linux x64 के लिए डाउनलोड करें](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Linux का ग्राफ़िकल डेस्कटॉप, GTK 3 और USB डिवाइस ऐक्सेस की अनुमति चाहिए। · 10.5 MiB

  फ़ाइलें निकालने के बाद खोलें `open-wireless-debugging`

- [Linux ARM64 के लिए डाउनलोड करें](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Linux का ग्राफ़िकल डेस्कटॉप, GTK 3 और USB डिवाइस ऐक्सेस की अनुमति चाहिए। · 9.2 MiB

  फ़ाइलें निकालने के बाद खोलें `open-wireless-debugging`

<a id="prepare-phone"></a>

## फ़ोन पर USB डीबगिंग चालू करें

1. «सेटिंग → फ़ोन के बारे में» में «बिल्ड नंबर» (Build number) खोजें। कुछ फ़ोन में इसे आंतरिक बिल्ड नंबर कहते हैं। Samsung Galaxy में सामान्यतः «फ़ोन के बारे में → सॉफ़्टवेयर जानकारी → बिल्ड नंबर» में है। न मिले तो सेटिंग में खोजें।

   ![फ़ोन के बारे में पेज के नीचे «बिल्ड नंबर» (Build number) है।](../assets/tutorials/t2.webp)

   फ़ोन के बारे में पेज के नीचे «बिल्ड नंबर» (Build number) है।

2. «बिल्ड नंबर» लगातार सात बार दबाएँ और माँगा गया लॉक स्क्रीन PIN या पासवर्ड दें। डेवलपर मोड चालू होने का संदेश मिलने पर सेटिंग में लौटें।

3. «सेटिंग» में लौटकर «डेवलपर विकल्प» (Developer options) खोलें। यह सामान्यतः «सिस्टम» में है; सेटिंग में खोज भी सकते हैं।

   ![«सिस्टम» में «डेवलपर विकल्प» (Developer options) खोलें।](../assets/tutorials/t3.webp)

   «सिस्टम» में «डेवलपर विकल्प» (Developer options) खोलें।

4. नीचे «डीबगिंग» में «USB डीबगिंग» (USB debugging) चालू करें। पुष्टि माँगे तो «ठीक है» दबाएँ।

   ![डेवलपर विकल्प में «USB डीबगिंग» (USB debugging) चालू है।](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   डेवलपर विकल्प में «USB डीबगिंग» (USB debugging) चालू है।

5. फ़ोन अनलॉक करें और डेटा ट्रांसफ़र करने वाली USB केबल से कंप्यूटर से जोड़ें। कंप्यूटर पर अभी निकाला गया Open Wireless Debugging खोलें।

6. फ़ोन पर «USB डीबगिंग की अनुमति दें?» और कंप्यूटर की RSA कुंजी का फ़िंगरप्रिंट आए तो पुष्टि करें कि यही अभी जोड़ा कंप्यूटर है, फिर «अनुमति दें» दबाएँ।

   इस कंप्यूटर को पहले अनुमति दी हो तो हो सकता है कि फ़ोन दोबारा अनुमति न माँगे। सूची में फ़ोन न दिखे या अब भी अनुमति देने को कहे तो [कंप्यूटर फ़ोन नहीं पहचानता वाली समस्या के चरण](#computer-usb-problems) देखें।


- अभी न जुड़ा हो तो [USB अनुमति और कनेक्शन स्थिति जाँचें](usb-debugging.md#connection-check)।
- USB डीबगिंग न मिले या धूसर हो तो [ब्रांड की डीबगिंग सेटिंग](device-debugging-restrictions.md#device-brands) देखें।

<a id="run-tool"></a>

## कंप्यूटर से वायरलेस डीबगिंग चालू करें

1. पैकेज से निकाली गई फ़ाइलों के फ़ोल्डर में ऐप शुरू करें। Windows पर `Open Wireless Debugging.exe`, macOS पर `Open Wireless Debugging.app` और Linux पर `open-wireless-debugging` चलाएँ। फ़ोन पर अनुमति देने के चरण [USB डीबगिंग चालू करके कंप्यूटर को अनुमति दें](#prepare-phone) में देखें।

   ![ऐप USB कनेक्शन की प्रतीक्षा करते समय «Plug in your Android device» (अपना Android डिवाइस जोड़ें) दिखाता है।](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   ऐप USB कनेक्शन की प्रतीक्षा करते समय «Plug in your Android device» (अपना Android डिवाइस जोड़ें) दिखाता है।

2. «USB devices» (USB डिवाइस) सूची में फ़ोन खोजें। उसकी स्थिति «Ready» (तैयार) होने तक प्रतीक्षा करें। फिर इस फ़ोन के सामने चेकबॉक्स चुनें और «Enable wireless debugging» (वायरलेस डीबगिंग चालू करें) दबाएँ। कई फ़ोन जुड़े हों, तो केवल उस फ़ोन को चुनें जिस पर वायरलेस डीबगिंग चालू करनी है।

   फ़ोन की स्थिति «Ready» (तैयार) न हो रही हो, तो [कंप्यूटर फ़ोन नहीं पहचानता वाली समस्या के चरण](#computer-usb-problems) देखें।

   ![फ़ोन के सामने चेकबॉक्स चुनें, फिर नीचे दाईं ओर «Enable wireless debugging» (वायरलेस डीबगिंग चालू करें) दबाएँ।](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   फ़ोन के सामने चेकबॉक्स चुनें, फिर नीचे दाईं ओर «Enable wireless debugging» (वायरलेस डीबगिंग चालू करें) दबाएँ।

3. «Enabling…» (चालू किया जा रहा है…) दिखे, तो डेटा केबल अभी न हटाएँ। कंप्यूटर पर सफलता का संदेश आने तक प्रतीक्षा करें।

   ![«Enabling…» का अर्थ वायरलेस डीबगिंग चालू हो रही है।](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   «Enabling…» का अर्थ वायरलेस डीबगिंग चालू हो रही है।

4. सूची में फ़ोन के पास हरे रंग में «Wireless debugging is on» (वायरलेस डीबगिंग चालू है) दिखने पर डेटा केबल हटा सकते हैं। कुछ संस्करणों में «Wireless debugging enabled» (वायरलेस डीबगिंग चालू कर दी गई है) दिखता है।

   फिर adb toolbox से [अपना फ़ोन](#connect-own-phone) या [दूसरा फ़ोन](#connect-another-phone) जोड़ें।

   ![हरे संदेश के नीचे फ़ोन का IP और पोर्ट हैं।](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   हरे संदेश के नीचे फ़ोन का IP और पोर्ट हैं।


<a id="connect-in-adb-toolbox"></a>

## adb toolbox से फ़ोन जोड़ें


<a id="connect-own-phone"></a>

### अपना फ़ोन कनेक्ट करें

1. जिस फ़ोन पर डीबगिंग चालू की, उसी पर adb toolbox में «डिवाइस → नया डिवाइस जोड़ें → स्थानीय कनेक्शन» चुनें।

2. «सामान्य तरीका → जारी रखें» चुनें। शुरुआती गाइड आए तो «ठीक है» दबाकर पेज के ऊपर जाएँ। «पेयरिंग कोड» (Pairing code) बंद करें।

3. IP `127.0.0.1`, कनेक्शन पोर्ट `5555` भरकर «कनेक्ट करें» दबाएँ। अपने फ़ोन के लिए Wi-Fi चालू रखना ज़रूरी नहीं है।


<a id="connect-another-phone"></a>

### दूसरा फ़ोन कनेक्ट करें

1. पहले दोनों फ़ोन एक ही Wi-Fi से जोड़ें।

2. कंप्यूटर ऐप में दूसरे फ़ोन का IP नोट करें। न दिखे तो उस फ़ोन की Wi-Fi सेटिंग में देखें।

3. अपने फ़ोन के adb toolbox में «डिवाइस → नया डिवाइस जोड़ें → रिमोट कनेक्शन» चुनें।

4. «सामान्य तरीका → जारी रखें» चुनें। शुरुआती गाइड आए तो «ठीक है» दबाकर पेज के ऊपर जाएँ। «पेयरिंग कोड» (Pairing code) बंद करें।

5. «IP पता या डोमेन» (IP address or domain) में अभी नोट किया IP भरें। «कनेक्शन पोर्ट» (Connection port) में `5555` भरकर «कनेक्ट करें» (Connect) दबाएँ। चित्र का `192.0.2.10:5555` केवल उदाहरण है; जिस फ़ोन को जोड़ना है उसका वास्तविक IP दें।

   ![दूसरे फ़ोन का IP और कनेक्शन पोर्ट 5555 भरें।](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   दूसरे फ़ोन का IP और कनेक्शन पोर्ट 5555 भरें।


<a id="connection-check"></a>

## सफल कनेक्शन की पुष्टि करें

1. adb toolbox के «डिवाइस» पेज पर फ़ोन की «कनेक्ट है» स्थिति जाँचें।

2. फ़ोन के नाम के दाईं ओर गियर आइकन दबाएँ, फिर «यह डिवाइस चुनें» पर टैप करें। «डिवाइस चुना गया» संदेश आने के बाद टर्मिनल खोलें।

3. «टर्मिनल» खोलें। «डिवाइस सूची» में इस डिवाइस के नाम वाला टर्मिनल कार्ड दबाएँ। इस डिवाइस का टर्मिनल पहले से खुला हो तो उसके टैब पर जाएँ। `pwd` दर्ज करके भेजें। फ़ोल्डर का पथ दिखे (सिर्फ `/` भी हो सकता है), तो इसका मतलब इस डिवाइस का टर्मिनल जवाब दे रहा है।

   कमांड का परिणाम न मिले तो [कनेक्ट है पर कमांड नहीं चलता](FAQ.md#faq-command-not-working) देखें।


<a id="common-problems"></a>

## अक्सर पूछे जाने वाले प्रश्न


<a id="computer-usb-problems"></a>

### कंप्यूटर पर ऐप नहीं खुलता या फ़ोन पहचाना नहीं जाता

#### Mac डेवलपर सत्यापित नहीं कर पाता

1. पहले ऐप खोलने की कोशिश करें। फिर «सिस्टम सेटिंग → निजता और सुरक्षा» में «फिर भी खोलें» दबाकर पुष्टि करें। प्रबंधित Mac पर व्यवस्थापक से संपर्क करें।

- [Apple के ऐप खोलने के निर्देश](https://support.apple.com/102445)

#### सूची में फ़ोन नहीं है या USB डीबगिंग अनुमति चाहिए

1. पहले फ़ोन अनलॉक करें और जाँचें कि USB डीबगिंग चालू है। «USB डीबगिंग की अनुमति दें» का संदेश आए, तो «अनुमति दें» दबाएँ।
2. सूची में फिर भी न हो तो केबल निकालकर लगाएँ। दूसरी डेटा केबल या USB पोर्ट भी आज़माएँ।


#### Windows फ़ोन नहीं पहचानता या Linux पर USB अनुमति नहीं है

1. Windows पर [निर्माता का USB ड्राइवर](https://developer.android.com/studio/run/oem-usb) इंस्टॉल करें। ARM Windows के लिए ARM64 ड्राइवर चाहिए।
2. Linux पर USB अनुमति न हो तो [Android USB डीबगिंग सेटअप](https://developer.android.com/studio/run/device#setting-up) के अनुसार मौजूदा कंप्यूटर खाते को USB ऐक्सेस दें।
3. ड्राइवर या अनुमति तैयार होने पर केबल फिर लगाएँ और ऐप खोलें।


#### डिवाइस सूची लगातार रीफ़्रेश होती है या फ़ोन गायब हो जाता है

1. कंप्यूटर पर अन्य फ़ोन डीबगिंग टूल बंद करके Open Wireless Debugging फिर खोलें। फ़ोन बार-बार डिस्कनेक्ट हो तो कंप्यूटर के डीबगिंग टूल अपडेट जाँचें।


<a id="samsung-older-adb-detection"></a>

#### कंप्यूटर पर ADB का पुराना संस्करण Samsung फ़ोन नहीं पहचानता

1. कंप्यूटर के डीबगिंग टूल में ADB शामिल हो तो पहले टूल अपडेट करके दोबारा कोशिश करें। Google के Platform-Tools अलग से इंस्टॉल किए हों तो उन्हें 36.0.2 या बाद के संस्करण पर अपडेट करें।

- [Google Platform-Tools संस्करण विवरण](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### वायरलेस डीबगिंग चालू नहीं हुई

#### चालू करने का बटन नहीं दबता

1. «Enabling…» (चालू किया जा रहा है…) दिखे, तो पहले प्रक्रिया पूरी होने दें। बटन इसके बाद भी न दबे, तो जाँचें कि «Ready» (तैयार) स्थिति वाले किसी फ़ोन का चेकबॉक्स चुना हुआ है।


#### चालू करने पर विफलता हुई

1. डिवाइस के पास त्रुटि पढ़ें। अनुमति न हो तो फ़ोन पर अनुमति दें; कनेक्शन टूटा हो तो केबल फिर लगाएँ।
2. फिर डिवाइस के पास «Retry» (फिर कोशिश करें) दबाएँ। कई फ़ोन पर प्रक्रिया विफल हुई हो, तो «Retry failed devices» (विफल डिवाइसों पर फिर कोशिश करें) दबाकर एक साथ दोबारा कोशिश करें।
3. Android 11 या बाद में वायरलेस डीबगिंग स्विच हो तो [सीधे फ़ोन पर पेयर करें](local-connection.md)।


<a id="connection-problems"></a>

### चालू होने के बाद कनेक्शन नहीं होता या टूटता है

#### कंप्यूटर सफलता दिखाता है पर adb toolbox नहीं जुड़ता

1. अपने फ़ोन के लिए [स्थानीय कनेक्शन](#connect-own-phone) के अनुसार पता व पोर्ट जाँचें और पेयरिंग कोड बंद रखें।
2. दूसरे फ़ोन के लिए [रिमोट कनेक्शन](#connect-another-phone) के अनुसार उसका IP व पोर्ट जाँचें। दोनों फ़ोन एक ही Wi-Fi पर हों। गेस्ट Wi-Fi आपसी कनेक्शन रोक सकता है।


<a id="after-restart"></a>

#### फ़ोन रीस्टार्ट हुआ या Wi-Fi बदला

1. फ़ोन रीस्टार्ट होने के बाद आम तौर पर उसे USB डेटा केबल से फिर कंप्यूटर से जोड़ना पड़ता है। फिर उसी ऐप से [वायरलेस डीबगिंग दोबारा चालू करें](#run-tool)।
2. केवल Wi-Fi बदला हो तो दोनों फ़ोन एक नेटवर्क पर जोड़ें। दूसरे फ़ोन के नए IP और पुराने पोर्ट से जुड़ें। स्थिर पोर्ट चालू हो तो कंप्यूटर से फिर चालू करने की ज़रूरत नहीं।


<a id="device-debugging-restrictions"></a>

### विशेष डिवाइस

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Chromebook अपडेट के बाद «Android ऐप विकसित करें» नहीं मिलता

1. «सेटिंग → ChromeOS के बारे में» में अपडेट देखें, फिर Linux विकास वातावरण की सेटिंग में «Android ऐप विकसित करें» खोजें।


<a id="managed-chromebook-adb"></a>

#### स्कूल या कंपनी के Chromebook पर ADB नहीं खुलता

1. प्रबंधित Chromebook पर व्यवस्थापक से पूछें कि ADB डीबगिंग चालू कर सकते हैं या नहीं।

- [ChromeOS ADB डीबगिंग सीमाएँ](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### दूसरे कंप्यूटर को USB से जुड़ा Chromebook नहीं मिलता

1. पहले समर्थन सूची में अपने Chromebook का मॉडल देखें। जाँचें कि USB डीबगिंग इस्तेमाल कर सकते हैं या नहीं और डेटा केबल किस पोर्ट में लगानी है। नेटवर्क कनेक्शन अपनाना पड़े तो ChromeOS के नेटवर्क डीबगिंग चरणों का पालन करें।

- [Chromium USB डीबगिंग मॉडल और पोर्ट सूची](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [ChromeOS नेटवर्क डीबगिंग चरण](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### कंप्यूटर Waydroid से जुड़ता है पर फ़ोन नहीं

1. Waydroid के डिफ़ॉल्ट नेटवर्क पर फ़ोन उसके दिखाए IP तक सीधे नहीं पहुँच सकता। Waydroid चला रहे Linux कंप्यूटर पर [Waydroid के आधिकारिक चरणों](https://docs.waydro.id/faq/using-adb-with-waydroid) से कनेक्ट करें।

- [Waydroid आधिकारिक ADB कनेक्शन चरण](https://docs.waydro.id/faq/using-adb-with-waydroid)

- डीबगिंग स्विच न मिले या कोड से न जुड़े तो [डिवाइस की डीबगिंग सीमाएँ](device-debugging-restrictions.md) देखें।
- कनेक्शन के बाद कमांड की अनुमति न मिले तो [Permission denied का समाधान](FAQ.md#faq-permission-denied) देखें।
