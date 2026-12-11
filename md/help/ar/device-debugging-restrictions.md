<div dir="rtl">

<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# إصلاح مشاكل الاتصال والأذونات ADB

ابحث عن جهازك حسب العلامة التجارية أو الطراز، أو قم باستكشاف الخطأ وإصلاحه. احصل على مساعدة بشأن مفاتيح تصحيح الأخطاء المفقودة، وفشل الاقتران، والاتصالات المسقطة، وأخطاء الأذونات.

[README](../../../README.md) · [مركز المساعدة](README.md) · [الأسئلة الشائعة](FAQ.md) · [أدلة](tutorials.md) · [Languages](../README.md)

## محتويات الدليل

- [ابحث عن جهازك](#device-brands)
  - [اختر علامة تجارية](#choose-debugging-brand)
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
  - [اختر نظام التشغيل](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [مشاكل الاقتران اللاسلكي](#wireless-pairing)
  - [التصحيح اللاسلكي مفقود](#wireless-setting-missing)
  - [يتعثر adb toolbox في البحث عن خدمة الاقتران](#pairing-service-search)
  - [رمز الاقتران مرئي، ولكن لا يوجد إشعار](#pairing-notification-missing)
  - [تنتهي صلاحية رمز الاقتران أو يفشل على الفور](#pairing-code-fails)
- [عندما ينقطع الاتصال](#reconnect-adb)
  - [يتم قطع اتصال الجهاز عند قفل الشاشة أو دخول التطبيق إلى الخلفية](#adb-background-disconnect)
  - [لقد قمت بتبديل شبكات Wi-Fi أو أعدت تشغيل الهاتف](#adb-reconnect-after-network)
  - [تم إقران الجهاز ولكن لن يتم الاتصال به](#adb-paired-no-connection)
- [مشاكل إذن ADB](#adb-permissions)
  - [مفتاح تصحيح الأخطاء باللون الرمادي](#debugging-switch-blocked)
  - [يتصل الجهاز، ولكن تم رفض الإجراء](#adb-operation-denied)
  - [لن يتم فتح الملفات أو تظهر لقطات الشاشة باللون الأسود](#adb-files-and-screenshots)
  - [لن يتم تثبيت أو تحديث APK](#adb-apk-installation)
    - [التوقيعات غير متطابقة](#apk-signature-mismatch)
    - [إصدار Android غير متوافق](#apk-android-version)
    - [المثبت غير مكتمل](#apk-missing-split)
    - [لا يمكن لـ APK الأقدم أن يحل محل الإصدار المثبت](#apk-version-downgrade)
    - [فشل التحقق من التثبيت](#apk-verification-failed)
    - [تم رفض التثبيت](#apk-install-confirmation-cancelled)
- [يتوقف تصحيح أخطاء USB عن العمل](#usb-debugging)
  - [لا يوجد "السماح بتصحيح أخطاء USB؟" موجه](#usb-authorization-missing)
  - [يتم شحن الهاتف فقط عند قفله](#usb-locked-charge-only)
  - [ينقطع الاتصال بعد تغيير وضع USB](#usb-mode-disconnect)

لا يمكن العثور على تصحيح الأخطاء USB أو التصحيح اللاسلكي؟ حدد [العلامة التجارية لجهازك](#device-brands). إذا لم تتمكن من الاتصال، فابدأ بـ [الاقتران اللاسلكي](#wireless-pairing). راجع [انقطاع الاتصال](#reconnect-adb) أو [أخطاء الأذونات](#adb-permissions) إذا حدثت المشكلة بعد الاتصال.

<a id="device-brands"></a>

## ابحث عن جهازك


<a id="choose-debugging-brand"></a>

### اختر علامة تجارية

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### يتعذر على الكمبيوتر العثور على جهاز Fire Tablet حتى مع تشغيل تصحيح الأخطاء USB

أطلق النار على OS 7 مع ضبط USB على **الكاميرا (PTP)** أو وضع آخر.

1. اسحب مركز الإشعارات للأسفل، وانقر فوق إشعار USB، واختر **نقل الملفات (File transfer)**. إذا لم يكن هناك إشعار، فانتقل إلى **الإعدادات → خيارات الجهاز → خيارات المطور → اتصال الكمبيوتر USB**.
2. عند سؤالك **السماح بتصحيح أخطاء USB؟**، تأكد من أنه خاص بجهاز الكمبيوتر الخاص بك قبل السماح به.

- [دليل اتصال Amazon's Fire Tablet ADB](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### لا يستطيع الكمبيوتر رؤية الهاتف مع وجود ملحق متصل بالمنفذ الجانبي

عندما يكون كلا المنفذين USB-C قيد الاستخدام، عادةً ما يأخذ المنفذ الجانبي الأولوية. قد يكون للمنفذ السفلي وظائف محدودة.

1. افصل الملحق من منفذ USB-C الجانبي واترك كابل بيانات الكمبيوتر فقط متصلاً بالمنفذ السفلي.
2. تحقق مما إذا كان الهاتف يظهر الآن في قائمة أجهزة الكمبيوتر.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [دليل منفذ ASUS المزدوج USB-C](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### لا يؤدي النقر على رقم الإصدار إلى فتح خيارات المطور

Android 14، إصدار النظام 2.4.8.

1. في متجر تطبيقات Bigme، انتقل إلى **النظام → الإعدادات** وقم بتحديث تطبيق الإعدادات.
2. ارجع إلى **حول الهاتف**، وانقر فوق رقم الإصدار مرة أخرى، وتحقق من ظهور **Developer options (Developer options)**.

- Bigme HiBreak Pro

- [مواصفات نظام HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### يتوقف اكتشاف الاقتران عند التبديل بعيدًا عن adb toolbox

Android 14، البرنامج الثابت 3.0.6، مع **تحديث تطبيق الخلفية** متوفر في الإعدادات.

1. انتقل إلى **الإعدادات → تحديث التطبيقات في الخلفية** واسمح بتشغيل adb toolbox. أعد فتح adb toolbox وقم بالإقران مرة أخرى.

- Bigme HiBreak Pro Color

- [مواصفات نظام الألوان HiBreak Pro](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### يتم قطع اتصال Wi-Fi عندما يذهب القارئ الإلكتروني إلى وضع السكون

Android 12.

1. ضمن **الإعدادات → الطاقة**، قم بزيادة التأخير قبل قطع اتصال Wi-Fi أثناء النوم. يمكنك أيضًا إبقاء الشاشة نشطة أثناء تصحيح الأخطاء.
2. قم بتنشيط القارئ وتأكد من أن Wi-Fi متصل وأن **تصحيح الأخطاء اللاسلكية (Wireless debugging)** قيد التشغيل قبل إعادة الاتصال في adb toolbox.

- Note Air3 C

- [إعدادات الطاقة والنوم في BOOX](https://help.boox.com/653d4/bf180/f6bee)
- [مواصفات BOOX الرسمية](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### تتم إعادة تشغيل adb toolbox عند التبديل مرة أخرى من الإعدادات

Android 15 على إصدار أقدم من FP5.VT2P.C.089.

1. انتقل إلى **الإعدادات → النظام → تحديث النظام** وقم بتثبيت FP5.VT2P.C.089 أو إصدار أحدث.
2. بعد إعادة تشغيل الهاتف، قم بإقرانه مرة أخرى في adb toolbox.

- Fairphone 5

- [ملاحظات إصدار Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### لن يتم الاتصال بتصحيح الأخطاء اللاسلكية على 6 GHz Wi-Fi

Fairphone 5 يعمل بنظام التشغيل Android 15 على إصدار أقدم من FP5.VT31.C.114. هذا البناء يعمل على حل المشكلة.

1. ضع كلا الجهازين على نفس شبكة 2.4 جيجا هرتز أو 5 جيجا هرتز الموثوق بها، ثم قم بإقرانهما مرة أخرى.
2. لاستخدام 6 جيجاهرتز، انتقل إلى **الإعدادات → النظام → تحديث النظام** وقم بتثبيت FP5.VT31.C.114 أو إصدار أحدث.

- [إصلاح Fairphone 5 لـ 6 GHz Wi-Fi](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### تصحيح الأخطاء USB قيد التشغيل، لكن الهاتف يشحن فقط

في /e/OS 4.2، تم تعيين **Restrict USB** ضمن **Trust** على رفض اتصالات USB دائمًا.

1. انتقل إلى **الإعدادات ← الأمان والخصوصية ← المزيد من الأمان والخصوصية ← الثقة** وحدد **تقييد USB**.
2. على هاتفك الخاص، يمكنك السماح مؤقتًا بـ USB فقط أثناء إلغاء القفل. افتح قفل الهاتف وتحقق مما إذا كان الكمبيوتر يراه أم لا. قم باستعادة الإعداد الأصلي عند الانتهاء.

- Fairphone 5

- [دعم Fairphone 5 /e/OS](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### لا توجد مطالبة لتصحيح أخطاء USB بعد تحديد نقل الملفات

Android 15.

1. انتقل إلى **خيارات المطور → التكوين الافتراضي USB** واختر **عدم نقل البيانات**.
2. أبقِ الهاتف مفتوحًا. إذا ظهرت رسالة **السماح بتصحيح أخطاء USB؟**، فتأكد من أنها مخصصة لجهاز الكمبيوتر الخاص بك قبل السماح بها.

- Fairphone 6 (The Fairphone Gen. 6)

- [إصدارات Android المدعومة لـ Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### يختفي إشعار الاقتران بعد مسح الذاكرة

إصدار au يعمل بنظام Android 16.

1. أعد فتح adb toolbox وابدأ في الاقتران مرة أخرى.
2. اترك **メモリクリーナー** (Memory Cleaner) مغلقًا حتى تقوم بإدخال رمز الاقتران.

- arrows We2

- [السهام دليل المستخدم We2](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### الهاتف في وضع Fastboot ولا يستطيع ADB رؤيته

1. استخدم أزرار الصوت لتحديد **ابدأ** ثم اضغط على زر الطاقة.
2. بمجرد بدء تشغيل Android، قم بإلغاء قفل الهاتف، وتحقق من مفاتيح تصحيح الأخطاء، ثم أعد الاتصال.

- [دليل الوضع Android Fastboot](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### لا يظهر إشعار الاقتران مع تشغيل ميزة توفير البطارية القصوى

جهاز Pixel 3 أو إصدار أحدث يدعم ميزة توفير الطاقة القصوى.

1. انتقل إلى **الإعدادات → البطارية → موفر البطارية → موفر البطارية الفائق**.
2. اختر adb toolbox كتطبيق يمكنه الاستمرار في التشغيل، ثم ابدأ في الاقتران.

- [إعدادات توفير طاقة البطارية في Pixel Extreme](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### يتم إغلاق لوحة المفاتيح بمجرد النقر على إشعار الاقتران

يعمل الهاتف بنظام Android 14 وقد تم تثبيت Edge Gestures.

1. إيقاف إيماءات الحافة مؤقتًا. قم بتوسيع إشعار الاقتران adb toolbox وأدخل الرمز المكون من ستة أرقام في حقل النص الخاص به.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### فشل رمز الاقتران على Wi-Fi 7

Android 15 مع Wi-Fi 7 باستخدام نطاقي 5 جيجا هرتز و6 جيجا هرتز.

1. ضع الهاتف على شبكة 2.4 جيجا هرتز الموثوق بها لجهاز التوجيه. إذا كنت تقوم بالاقتران من جهاز آخر، فضعه على نفس الشبكة.
2. افتح مربع حوار اقتران جديد على الهاتف واستخدم الرمز الجديد المكون من ستة أرقام.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### تم إقران الهاتف ولكن لن يتم الاتصال به

Android 17 QPR1 بيتا 1 (CP31.260403.005.A1).

1. تحقق من رقم الإصدار ضمن **الإعدادات → حول الهاتف**.
2. إذا كان رقم الإصدار متطابقًا، فقم بتثبيت أي تحديث متاح للنظام ثم قم بالإقران مرة أخرى.

- [ملاحظات إصدار Android 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### يتم قطع اتصال تصحيح الأخطاء بعد النقر على الإعداد السريع Wi-Fi

في Android 17 (CP3A.261005.005)، يمكن للهاتف إسقاط الشبكة السابقة حتى عندما يكون Wi-Fi لا يزال قيد التشغيل.

1. المس مع الاستمرار الإعداد السريع Wi-Fi لفتح قائمة الشبكات.
2. أعد الانضمام إلى شبكة Wi-Fi الموثوقة التي كنت تقوم بتصحيح الأخطاء عليها. عندما يظهر **متصل**، تحقق من العنوان الموجود ضمن **تصحيح الأخطاء اللاسلكية (Wireless debugging)** مرة أخرى.

- Google Pixel 10a

- [إعدادات اتصال Pixel Wi-Fi](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### تختفي تطبيقاتك أو ملفاتك في وضع الإصلاح

بكسل مدعوم مع تحديث 2023 Android 14 لشهر ديسمبر أو الإصدارات الأحدث.

1. بعد الإصلاح، يمكن للمالك الخروج من خلال **الإعدادات → النظام → وضع الإصلاح** والتحقق من هويته عند المطالبة بذلك.
2. بعد إعادة تشغيل الهاتف، افتح adb toolbox وتحقق من وجود التطبيقات أو الملفات الأصلية.

- [دليل وضع إصلاح البكسل](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### لن يتم تثبيت 32-bit APK

يدعم طرازا Pixel هذين تطبيقات 64-bit فقط منذ إصدار Android 13 الأصلي. يمكن أن يفشل 32-bit APK مع INSTALL_FAILED_NO_MATCHING_ABIS.

1. اطلب من ناشر التطبيق إصدار 64-bit وقم بتثبيت هذا الإصدار.

- Google Pixel 7
- Google Pixel 7 Pro

- [التوافق مع تطبيق Android 64-bit](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### يظهر تحذير بوجود سائل أو حطام ولا يتمكن الكمبيوتر من رؤية الهاتف

1. افصل كابل USB. إذا كان المنفذ مبللاً، فأوقف تشغيل الهاتف واتركه يجف في درجة حرارة الغرفة.
2. أعد توصيل الكمبيوتر بمجرد أن يقول Android أنه من الآمن استخدام منفذ USB.

- [مساعدة تحذير منفذ Pixel USB](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### تفشل اتصالات USB الجديدة أثناء قفل الهاتف

Android 16 أو إصدار أحدث مع تمكين **USB Protection** ضمن الحماية المتقدمة.

1. قم بإلغاء قفل هاتفك، ثم أعد توصيله بالكمبيوتر.

- [نماذج البكسل وتواريخ الإصدار](https://support.google.com/pixelphone/answer/15738422)
- [إصدارات Android مع حماية USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [حماية USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### حول الهاتف ليس له رقم إصدار يمكنك النقر عليه

سهم هيسنس Android 11.

1. انتقل إلى **الإعدادات → حول الهاتف** واضغط على **إصدار Kernel** بشكل متكرر حتى يقوم الهاتف بتمكين وضع المطور.
2. ارجع إلى الإعدادات وافتح **خيارات المطور (Developer options)** للعثور على مفاتيح تصحيح الأخطاء.

- Hisense A9 (HLTE556N)


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### خيارات المطور مفقودة عند إعداد الجهاز لطفل

Magic UI 4–6 أو MagicOS 7–11، مع تمكين وضع الطفل في التوازن الرقمي على الهاتف أو الجهاز اللوحي.

1. افتح **التوازن الرقمي** في الإعدادات وتحقق من تشغيل وضع الطفل.
2. اطلب من ولي الأمر تأكيد ما إذا كان تصحيح الأخطاء مسموحًا به. استخدم جهازًا آخر إذا كانت وسائل حماية الطفل بحاجة إلى البقاء في مكانها.

- [قيود وضع الطفل HONOR والإصدارات المدعومة](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [قيود جهاز التوازن الرقمي HONOR](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### التصحيح اللاسلكي مفقود من خيارات المطور

HONOR 50 على واجهة المستخدم السحرية 5.0 أو HONOR X30 على واجهة المستخدم السحرية 6.1 (Android 12).

1. تحقق من الإصدار ضمن **الإعدادات → حول الهاتف**. على HONOR 50، ابحث عن MagicOS 7.0 أو الإصدارات الأحدث ضمن **النظام والتحديثات → تحديث البرنامج**.
2. إذا كان المفتاح لا يزال مفقودًا بعد التحديث، [قم بتشغيل تصحيح الأخطاء اللاسلكية من جهاز كمبيوتر](open-wireless-debugging.md).

- HONOR 50 5G
- HONOR X30


<a id="honor-70-wireless-auth-retry"></a>

##### يظهر الاتصال الأول "غير مصرح به" بعد الاقتران

Android 14 عند استخدام عنوان تم اكتشافه تلقائيًا.

1. تأكد من أن السجل لا يزال يظهر في **الأجهزة المقترنة**. ارجع إلى **تصحيح الأخطاء اللاسلكية (Wireless debugging)** ولاحظ عنوان IP الحالي ومنفذ الاتصال.
2. أدخل العنوان والمنفذ يدويًا في adb toolbox. إذا كان الاتصال الأول غير مصرح به، فحاول مرة أخرى بنفس التفاصيل.
3. إذا استمر عدم الاتصال، [قم بتشغيل تصحيح الأخطاء اللاسلكية من جهاز كمبيوتر](open-wireless-debugging.md) واستخدم منفذًا ثابتًا.

- HONOR 70 (FNE-AN00)


<a id="honor-stay-connected-while-asleep"></a>

##### يسقط Wi-Fi عند إيقاف تشغيل الشاشة

Magic UI 4–6 أو MagicOS 7–11 مع **البقاء على اتصال أثناء النوم** في الإعدادات.

1. ابحث في الإعدادات عن **البقاء على اتصال أثناء النوم**، وقم بتشغيله، ثم أعد الاتصال في adb toolbox.

- [إعدادات قطع الاتصال HONOR Wi-Fi والإصدارات المدعومة](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [الوصول إلى الشبكة HONOR أثناء النوم](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### يقوم Android بإغلاق التطبيق عندما تنطفئ الشاشة أو ينتقل التطبيق إلى الخلفية

يتوفر نظام MagicOS مع **تشغيل التطبيق** ولا تزال إدارة adb toolbox تتم تلقائيًا.

1. ابحث في الإعدادات عن **تشغيل التطبيق**، وابحث عن adb toolbox، وقم بإيقاف تشغيل **الإدارة تلقائيًا**.
2. قم بتشغيل **تشغيل في الخلفية**. أعد فتح adb toolbox وأغلق الشاشة مرة أخرى للتحقق.

- [إعدادات تطبيق الخلفية HONOR](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### يتم تشغيل تصحيح الأخطاء اللاسلكية بعد إعادة التشغيل، ولكن لن يتمكن الهاتف من الاتصال

ماجيك أو إس 11 (Android 17).

1. قم بإلغاء قفل الهاتف والانضمام مرة أخرى إلى شبكة Wi-Fi الموثوقة التي استخدمتها لتصحيح الأخطاء.
2. انتقل إلى **خيارات المطور → تصحيح الأخطاء اللاسلكية** وقم بإيقاف تشغيله ثم تشغيله مرة أخرى. أعد الاتصال في adb toolbox بالعنوان والمنفذ الحاليين.

- HONOR Magic8 Pro (BKQ-N49)

- [نماذج وتحديثات HONOR Magic8 Pro](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### ملفاتك مفقودة في وضع الصيانة

في الإصدارات المدعومة من Magic UI أو MagicOS، يخفي وضع الصيانة البيانات الشخصية للمالك أثناء عملية الإصلاح.

1. بعد الإصلاح، يمكن للمالك الانتقال إلى **My HONOR → الخدمات → المزيد → إصلاح الجهاز → وضع الصيانة**.
2. قم بعمل نسخة احتياطية من أي ملفات تم إنشاؤها أثناء عملية الإصلاح التي تريد الاحتفاظ بها. قم بإيقاف تشغيل وضع الصيانة، وقم بإلغاء قفل الجهاز عندما يُطلب منك ذلك، ثم أعد الاتصال في adb toolbox.

- [وضع الصيانة HONOR: خطوات الخروج والإصدارات المدعومة](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [كيف يحمي وضع الصيانة HONOR البيانات الشخصية](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB متصل، ولكن لا توجد مطالبة بالتصحيح

تم ضبط MagicOS 7.0 مع USB على **الشحن فقط**.

1. تأكد من تشغيل **تصحيح الأخطاء USB (USB debugging)**. إذا كان **مصدر الصوت** متاحًا ضمن **خيارات المطورين → حدد تكوين USB**، فحاول تحديده مؤقتًا.
2. عندما تظهر مطالبة التصحيح، تأكد من أنها مخصصة لجهاز الكمبيوتر الخاص بك وانقر فوق **السماح (Allow)**. تحقق من قائمة الأجهزة. قم باستعادة وضع USB الأصلي عند الانتهاء.

- HONOR 80 GT (AGT-AN00)


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### يتم إيقاف تصحيح أخطاء USB بعد ترك خيارات المطور أو ترك الهاتف في وضع الخمول

1. في **خيارات المطور (Developer options)**، قم بتشغيل **السماح بتصحيح أخطاء ADB في وضع الشحن فقط**.
2. قم بتشغيل **تصحيح أخطاء USB (USB debugging)** مرة أخرى وتحقق مما إذا كان الكمبيوتر قد عثر على الهاتف.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### التصحيح اللاسلكي مفقود من خيارات المطور

بعض إصدارات EMUI 10–13، وEMUI 15.0، وHarmonyOS 2–4، بالإضافة إلى EMUI 14.2 على هاتف Mate X3.

1. افتح **الإعدادات → حول الهاتف** ولاحظ رقم الإصدار الكامل. قارنه بأدلة Huawei أدناه.
2. إذا لم يكن هذا الإصدار يحتوي على مفتاح الاقتران اللاسلكي، توصي Huawei بتصحيح أخطاء USB باستخدام كابل بيانات وجهاز كمبيوتر.

- [إصدارات هواوي بدون مفتاح تصحيح الأخطاء اللاسلكي](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [معلومات Huawei Mate X3 لـ EMUI 14.2](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### لا تتوفر خيارات المطور أو تصحيح أخطاء USB في وضع الطفل

يتم تمكين وضع الطفل في Digital Balance على هاتف Huawei أو جهازه اللوحي.

1. اطلب من ولي الأمر تأكيد ما إذا كان تصحيح الأخطاء مسموحًا به على هذا الجهاز.

- [استكشاف أخطاء مفتاح التصحيح Huawei USB وإصلاحها](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### لا يعرض HarmonyOS NEXT رمز الاقتران اللاسلكي Android

لا يمكن لـ adb toolbox الاتصال عبر ADB بالهواتف التي تعمل بنظام HarmonyOS NEXT. تستخدم هذه الأجهزة HDC لتصحيح الأخطاء.

1. تحقق من إصدار النظام ضمن **الإعدادات → حول الهاتف**.
2. إذا كان الضغط على **خيارات المطور (Developer options)** في Zhuoyitong لا يفعل شيئًا ولا يوجد رمز مكون من ستة أرقام، فاستخدم جهاز Android الذي يدعم ADB.

- [النماذج وإصدارات النظام](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [النماذج وإصدارات المنتج](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [دعم ADB وHDC من خلال نظام التشغيل](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [دليل التصحيح HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [دليل توافق تطبيقات HarmonyOS من هواوي](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### يتوقف اكتشاف الاقتران عند التبديل إلى الإعدادات

نظام EMUI 9.0 أو الإصدارات الأحدث مع **تشغيل التطبيق** في مدير النظام.

1. افتح **المُحسِّن → تشغيل التطبيق** وابحث عن adb toolbox.
2. إدارة التطبيق يدويًا والسماح له بالعمل في الخلفية. ثم ارجع إلى adb toolbox وقم بالاقتران.

- [إعدادات تطبيق الخلفية هواوي](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### يتحول الهاتف إلى بيانات الجوال ويسقط تصحيح الأخطاء عندما يكون Wi-Fi ضعيفًا

يحتوي الهاتف على **Wi-Fi+** في الإعدادات.

1. افتح المزيد من الخيارات ضمن **Settings → Wi-Fi** وابحث عن **Wi-Fi+**.
2. قم بإيقاف تشغيل **Wi-Fi+** مؤقتًا وانضم مجددًا إلى شبكة Wi-Fi الموثوقة التي استخدمتها لتصحيح الأخطاء. إذا لزم الأمر، راجع [كيفية إعادة الاتصال بعد تغيير Wi-Fi أو إعادة التشغيل](#adb-reconnect-after-network).

- [دليل هواوي Wi-Fi+](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### لا تزال خيارات المطور تعمل، ولكن تطبيقاتك وملفاتك مفقودة

وضع الصيانة نشط على هاتف أو جهاز لوحي من Huawei. تحتوي بعض أجهزة EMUI 12–15 على هذا الإعداد.

1. بعد الإصلاح، يمكن للمالك فتح إشعار **وضع الصيانة (Maintenance mode)** وتحديد **إغلاق**. المسار الآخر هو **My HUAWEI → الدعم → الخدمات السريعة → المزيد → وضع الصيانة**.
2. قم بعمل نسخة احتياطية لأية ملفات تريد الاحتفاظ بها من وضع الصيانة قبل الخروج. أدخل رقم التعريف الشخصي أو النمط أو كلمة المرور لشاشة القفل عندما يُطلب منك ذلك، ثم أعد الاتصال.

- [قيود وضع صيانة Huawei على التطبيقات والملفات](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [وضع صيانة هواوي وإصدارات EMUI المدعومة](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### يمكن لـ HiSuite الاتصال، لكن أداة ADB الخاصة بالكمبيوتر لا يمكنها العثور على الهاتف

ينطبق هذا إذا كان HiSuite متصلاً عبر HDB وكان الهاتف يدعم أيضًا تصحيح أخطاء USB.

1. يعد إعداد HDB الخاص بـ HiSuite منفصلاً عن **تصحيح أخطاء USB (USB debugging)**. على الهاتف، قم بتشغيل **تصحيح أخطاء USB (USB debugging)** في **خيارات المطور (Developer options)**.
2. عندما يسألك الهاتف **السماح بتصحيح أخطاء USB؟**، تأكد من أنه خاص بجهاز الكمبيوتر الموثوق به، ثم انقر فوق **السماح (Allow)**.

- [دليل اتصال Huawei HiSuite HDB وADB](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### ADB لا يعمل في وضع الشحن فقط

يعمل الهاتف بإصدار EMUI أو HarmonyOS 4.x الذي يدعم ADB. ابحث في **خيارات المطور (Developer options)** عن الإعداد الذي يسمح بتصحيح أخطاء ADB في وضع الشحن فقط.

1. في **خيارات المطور (Developer options)**، قم بتشغيل الإعداد الذي يسمح بتصحيح أخطاء ADB في وضع **الشحن فقط**.
2. تأكد من تشغيل **تصحيح الأخطاء USB (USB debugging)**.

- [النماذج وإصدارات النظام](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [تصحيح أخطاء ADB في وضع الشحن فقط](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### يطلب الهاتف الإذن في المرة الأولى التي تقوم فيها بتثبيت APK من خلال ADB

XOS 16 (Android 16).

1. اقرأ المطالبة **التثبيت عبر USB** على الهاتف حيث تقوم بتثبيت التطبيق. تأكيد أنك بدأت التثبيت.
2. إذا كنت تثق بمصدر APK، فتأكد عبر الهاتف. ثم ارجع إلى adb toolbox للتحقق من النتيجة.

- Infinix HOT 60 Pro+ (X6886)

- [توفر تحديث XOS 16 لهاتف Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB متصل، لكن الهاتف يرفض تثبيت APK

الموديل X678B يعمل بنظام Android 14.

1. التحقق من توفر التطبيق في متجر التطبيقات.
2. إذا كان التطبيق متاحًا فقط كـ APK، فتأكد من حصولك عليه من الناشر. افتحه في مدير الملفات على الهاتف حيث تريد تثبيته. إذا كان لا يزال محظورًا، فاقرأ المطالبة واطلب من الناشر إصدارًا متوافقًا.

- Infinix NOTE 30 Pro (X678B)


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### يتوقف التطبيق عن البحث عن خدمة الاقتران عند التبديل إلى الإعدادات

إذا توقف الاكتشاف عند التبديل إلى الإعدادات، فابحث عن **استهلاك طاقة الخلفية العالي** أو إدارة طاقة الخلفية في إعدادات البطارية. تحتوي بعض أجهزة OriginOS 6 على هذا الخيار أيضًا.

1. انتقل إلى **الإعدادات → البطارية** وافتح الإعداد لاستخدام الطاقة في الخلفية. اسمح بتشغيل adb toolbox في الخلفية، ثم ابدأ في الاقتران مرة أخرى.


<a id="iqoo-usb-simulated-touch"></a>

##### الصنابير المرسلة عبر USB لا تفعل شيئًا

تحتوي بعض هواتف OriginOS أو Funtouch OS على خيار محاكاة النقر USB في **خيارات المطور (Developer options)**.

1. قم بتشغيل **USB محاكاة النقرات** في **خيارات المطور (Developer options)** وحاول النقر مرة أخرى.
2. قم باستعادة الإعداد الأصلي عند الانتهاء.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### لا تتوفر خيارات المطور أو تصحيح أخطاء USB على هاتف مُدار

إذا كان هاتفك مُدارًا باستخدام Kyocera Device Control 6.0، فيمكن للمسؤول تعطيل خيارات المطور أو تصحيح أخطاء USB. يمكن أن يؤثر هذا أيضًا على DuraForce EX الذي يعمل بنظام Android 13–15.

1. إذا لم تتمكن من فتح **خيارات المطور (Developer options)** على الإطلاق، فاطلب من المسؤول التحقق من **تعطيل ميزات تصحيح الأخطاء** (デバッグ機能の無効化) في Device Control.
2. إذا كان تصحيح أخطاء USB فقط غير متاح، فاطلب من المسؤول التحقق من **تعطيل تصحيح أخطاء USB** (USB デバッグの無効化) بموجب قيود USB.

- [الأجهزة والأنظمة المدعومة من Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [سياسات تصحيح أخطاء Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### لا يستطيع الكمبيوتر رؤية الجهاز اللوحي مع استخدام منفذي USB-C

إذا كان كلا المنفذين USB-C يحتويان على ملحقات أو كابلات موصولة، فإن الجهاز اللوحي يعطي الأولوية لمنفذ 10 جيجابت في الثانية الموجود على الجانب.

1. افصل الملحق من منفذ USB-C الآخر. اترك فقط الكابل المتصل بالكمبيوتر.
2. إذا كان الكمبيوتر متصلاً بالمنفذ السفلي، فانقل الكابل إلى المنفذ الجانبي 10 Gbps وتحقق من قائمة الأجهزة مرة أخرى.

- Lenovo Legion Tab (TB320FC)

- [مخطط Lenovo Legion Tab USB-C وأولوية المنفذ](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### يتصل هاتف Flyme، ولكن يتم رفض الإجراء

ابحث عن **حماية دفع Flyme** في **خيارات المطور (Developer options)**.

1. إذا كانت حماية دفع Flyme تحظر الإجراء، فلاحظ الإعداد الحالي، ثم قم بإيقاف تشغيله مؤقتًا. يتم إيقاف حماية الدفع مؤقتًا أثناء إيقافها.
2. أعد الاتصال وأعد محاولة الإجراء المحظور. قم باستعادة الإعداد الأصلي عند الانتهاء.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### وضع المطور قيد التشغيل، ولكن لا يوجد مفتاح تصحيح الأخطاء USB

Android 11، إصدار النظام MAS_EPD305_L81B804_T44_V09.

1. افتح **الإعدادات → إدارة التطبيقات** على القارئ الإلكتروني وقم بتشغيل **USB debugging (USB debugging)** هناك.
2. تحقق مما إذا كان الكمبيوتر يمكنه رؤية الجهاز. إذا كان لا يزال مفقودًا، فراجع [توقف تصحيح أخطاء USB عن العمل](#usb-debugging).

- Moaan InkPalm Plus


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### يُظهر تصحيح الأخطاء اللاسلكية عنوان IP ولكن لا يوجد منفذ بعد إعادة التشغيل

يمكن أن يحدث هذا على Android 15 إذا قمت بإعادة التشغيل بعد استخدام تصحيح الأخطاء USB.

1. على الهاتف الذي تريد الاتصال به، قم بإيقاف تشغيل **تصحيح الأخطاء اللاسلكية (Wireless debugging)** ثم أعد تشغيله مرة أخرى في **خيارات المطور (Developer options)**.
2. انتظر حتى تظهر القيمتان ضمن **عنوان ومنفذ IP**، ثم أعد الاتصال في adb toolbox باستخدام المنفذ الجديد.

- motorola edge 40 neo

- [دليل موتورولا إيدج 40 Neo Android 15](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### لا يعرض التطبيق الموجود في Secure Folder إشعارًا بالاقتران

إذا تم تثبيت adb toolbox في **Secure Folder** الخاص بـ Moto Secure على Android 13 أو 14 أو 16، فتحقق مما إذا كان المجلد يخفي الإشعارات.

1. يمكنك الاقتران باستخدام نسخة من adb toolbox خارج المجلد الآمن.
2. للإقران داخل المجلد، قم بإلغاء قفله وفتح **مدير الإشعارات** من القائمة الخاصة به. في الإصدارات الأحدث، افتح **المزيد من الإعدادات** أولاً. السماح بالإشعارات قبل الاقتران مرة أخرى.

- [إشعارات Moto Secure على Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [إشعارات Moto Secure على Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [إشعارات Moto Secure على Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### إشعار الاقتران مفقود عند تشغيل Moto Unplugged

في Android 14 و16، يخفي Moto Unplugged الإشعارات من لوحة الإشعارات.

1. قم بإنهاء Moto Unplugged من الإعدادات السريعة أو أداة الشاشة الرئيسية الخاصة به.
2. أعد فتح adb toolbox وقم بالإقران مرة أخرى. اسحب مركز الإشعارات لأسفل وابحث عن إشعار الاقتران.

- [دليل Moto Unplugged لـ Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [دليل Moto Unplugged لـ Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### يؤدي توفير طاقة البطارية إلى ظهور adb toolbox باللون الرمادي ويخفي إشعار الاقتران

على Android 16 مع تشغيل **الحد الأقصى لتوفير طاقة البطارية**.

1. افتح "الإعدادات السريعة" وانقر مع الاستمرار على **توفير شحن البطارية**. قم بالتبديل إلى **قياسي** أو قم بإيقاف تشغيل توفير شحن البطارية مؤقتًا.
2. انتظر حتى تعود أيقونة adb toolbox إلى وضعها الطبيعي، ثم افتح التطبيق وقم بالإقران.

- [موتورولا الحد الأقصى لتوفير البطارية على Android 16](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### ينقطع الاتصال فقط عند إيقاف تشغيل الشاشة

Android 16.

1. انتقل إلى **الإعدادات → البطارية → تحسين وضع الاستعداد للتطبيقات** واختر adb toolbox.
2. قم بإيقاف تشغيل التحسين التلقائي للتطبيق. اضبط **تحسين وضع الاستعداد** على **عدم التحسين**، ثم أوقف تشغيل الشاشة وحاول مرة أخرى.

- moto g35 5G

- [إعدادات تحسين وضع الاستعداد Moto G35 5G](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### لن يتم فتح إشعار الاقتران أثناء مشاركة شاشتك

الموديل CPH2451 يعمل بنظام OxygenOS 15.0.0.203.

1. توقف عن مشاركة شاشتك وقم بالإقران مرة أخرى. إذا لم يكن هناك أي إشعار، فراجع [رمز الاقتران مرئي، ولكن لا يوجد إشعار](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### يتم قطع الاتصال بتصحيح الأخطاء لفترة وجيزة عند قفل الشاشة أو إلغاء قفلها

Android 16 باستخدام المنفذ الثابت 5555.

1. انتظر حتى يعود الهاتف إلى الاتصال بالإنترنت، ثم استأنف ما كنت تفعله.
2. إذا ظل غير متصل بالإنترنت، فأعد الاتصال في adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### مشاكل إذن ADB

في OnePlus Nord CE5 (OxygenOS 16.0.0)، يتم رفض الإجراء على الرغم من اتصال الهاتف. في OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01))، قد يكون مفتاح **مراقبة الأذونات** مفقودًا.

1. افتح **خيارات المطور (Developer options)** وابحث عن المفتاح الموضح أدناه. لاحظ الإعداد الأصلي.
2. قم بإيقاف **مراقبة الأذونات**، أو قم بتشغيل **تعطيل مراقبة الأذونات** أو **تعطيل تحسين النظام** مؤقتًا إذا كان هاتفك يستخدم هذا التصنيف.
3. أعد الاتصال في adb toolbox وأعد محاولة الإجراء. قم باستعادة إعداد التبديل الأصلي عند الانتهاء.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### يعمل نقل الملفات، لكن يتعذر على الكمبيوتر العثور على جهاز تصحيح الأخطاء USB

يعمل الهاتف بنظام OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) ويعمل الكمبيوتر بنظام Windows 10.

1. إذا كانت خيارات المطور تحتوي على **تعطيل مراقبة الأذونات**، فيمكنك تشغيلها مؤقتًا. أعد تشغيل الهاتف وحدد **نقل الملفات (File transfer)** كوضع USB.
2. تحقق من قائمة الأجهزة. بمجرد ترخيص الهاتف مرة أخرى، قم باستعادة **تعطيل مراقبة الأذونات** إلى حالته الأصلية وتأكد من أن الاتصال لا يزال يعمل.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### خيارات المطور مفقودة بعد التحسين في مدير الهاتف

1. انتقل إلى **الإعدادات → حول الجهاز → الإصدار** ثم اضغط على **رقم الإصدار (Build number)** سبع مرات.
2. ارجع إلى **خيارات المطور (Developer options)** وتحقق من تشغيل **تصحيح الأخطاء اللاسلكية (Wireless debugging)**.

- [دليل خيارات مطور OPPO](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### لا يمكن لـ adb toolbox الوصول إلى جهاز آخر على الرغم من أن الهاتف موجود على Wi-Fi

ColorOS 7 أو الإصدارات الأحدث مع إعدادات الوصول إلى الشبكة للتطبيقات الفردية.

1. انتقل إلى **الإعدادات → شبكة الهاتف المحمول** أو **بطاقة SIM وبيانات الهاتف المحمول**، ثم ابحث عن أذونات شبكة التطبيقات ضمن **استخدام البيانات**.
2. ابحث عن adb toolbox واسمح له باستخدام Wi-Fi. إذا ظل التطبيق غير قادر على العثور على الجهاز، فراجع [ما يجب فعله عند توقف الاقتران](#pairing-service-search).

- [أذونات شبكة تطبيق OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### قد يتوقف TCP/IP عن العمل بعد فصل الشاشة أو إيقاف تشغيلها

في بعض هواتف OPPO، قد يتوقف منفذ TCP/IP عن العمل بعد قطع الاتصال أو إيقاف تشغيل الشاشة. إذا لم تتمكن من إعادة الاتصال، فقم بتشغيل TCP/IP مرة أخرى.

1. قم بتوصيل الهاتف بالكمبيوتر باستخدام كابل USB، ثم اتبع [تشغيل تصحيح الأخطاء اللاسلكية من جهاز كمبيوتر](open-wireless-debugging.md) لتشغيل TCP/IP مرة أخرى.
2. ارجع إلى adb toolbox وأعد الاتصال بالجهاز.


<a id="oppo-adb-permissions"></a>

##### مشاكل إذن ADB

إذا تم رفض الإجراء، فابحث عن مراقبة الأذونات في **خيارات المطور (Developer options)**.

1. لاحظ الإعداد الأصلي. قم بإيقاف **مراقبة الأذونات**، أو قم بتشغيل **تعطيل مراقبة الأذونات** إذا كانت هذه هي الطريقة التي يتم بها تسمية المفتاح.
2. أعد الاتصال وأعد محاولة الإجراء المحظور. قم باستعادة الإعداد الأصلي عند الانتهاء.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### تختفي خيارات المطور بعد فحص تطبيق الأمان

1. افتح **حول الهاتف** وانقر على إصدار نظام التشغيل أو MIUI عدة مرات.
2. انتقل إلى **إعدادات إضافية → خيارات المطور** وتحقق من **تصحيح أخطاء USB (USB debugging)**.
3. انتظر حتى تنتهي من تصحيح الأخطاء قبل مسح الهاتف أو تحسينه مرة أخرى.

- [تختفي خيارات المطور بعد التحسين في تطبيق الأمان](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### يفشل الاقتران بمجرد إدخال الرمز

تحقق مما إذا كانت إعدادات الإشعارات في MIUI تتضمن **نمط عرض الإشعارات (Notification display style)**.

1. في إعدادات الإشعارات، افتح **نمط عرض الإشعارات (Notification display style)** واختر **Android** أو النمط الأصلي.
2. أعد فتح مربع حوار الاقتران وأدخل الرمز الجديد المكون من ستة أرقام في إشعار الاقتران.
3. عندما يظهر إدخال جديد ضمن **تصحيح الأخطاء اللاسلكية ← الأجهزة المقترنة**، قم بالاتصال في adb toolbox.


<a id="poco-adb-permissions"></a>

##### يتصل الهاتف، ولكن Android يمنع الإجراء

ابحث عن **تصحيح أخطاء USB (إعدادات الأمان) (USB debugging (Security settings))** في **خيارات المطور (Developer options)**.

1. قم بتشغيل كل من **تصحيح أخطاء USB (USB debugging)** و **تصحيح أخطاء USB (إعدادات الأمان) (USB debugging (Security settings))** في خيارات المطور.
2. إذا طلب منك الهاتف التحقق من حسابك أو بطاقة SIM، فاتبع المطالبة.
3. أعد الاتصال وحاول الإجراء مرة أخرى. قد يستمر Android في حظر الوصول إلى الملفات الخاصة للتطبيقات الأخرى.


<a id="poco-miui-debugging-account"></a>

##### يطلب منك الهاتف تسجيل الدخول أو إدخال بطاقة SIM

تطلب منك بعض هواتف MIUI أو HyperOS تسجيل الدخول إلى حساب Xiaomi أو إدخال بطاقة SIM عند تشغيل **تصحيح أخطاء USB (إعدادات الأمان) (USB debugging (Security settings))** أو **التثبيت عبر USB**.

1. احتفظ بالهاتف متصلاً بالإنترنت. اتبع المطالبة لتسجيل الدخول إلى حساب Xiaomi الخاص بك أو تأكد من أن الهاتف يتعرف على بطاقة SIM الخاصة بك.
2. ارجع إلى **خيارات المطور (Developer options)** وحاول استخدام نفس المفتاح مرة أخرى. إذا كنت لا تزال غير قادر على تشغيله، فاتصل بدعم Xiaomi.

- [قيود Xiaomi SIM لتثبيت USB](https://privacy.mi.com/security-pad-global/en_US/)

##### ضغطات المفاتيح المرسلة من adb toolbox لا تعمل

Android 12 مع  **تصحيح USB (إعدادات الأمان) (USB debugging (Security settings**))  متوفر في خيارات المطور.

1. في خيارات المطور، قم بتشغيل **تصحيح أخطاء USB (USB debugging)** و **تصحيح أخطاء USB (إعدادات الأمان) (USB debugging (Security settings))**.
2. أكمل أي حساب أو التحقق من بطاقة SIM يطلبه الهاتف.
3. أعد تشغيل الهاتف، وأعد الاتصال في adb toolbox، وحاول المفتاح مرة أخرى.

- POCO F3

- [دليل إعداد تصحيح أخطاء جهاز Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### يتم الاتصال بتصحيح الأخطاء اللاسلكية، ولكن تم رفض الإجراء

Android 13 (realme UI 4.0) مع **تعطيل مراقبة الأذونات** في خيارات المطور.

1. قم بالتمرير لأسفل إلى **التطبيقات** في **خيارات المطور (Developer options)** وقم بتشغيل **تعطيل مراقبة الأذونات** في أسفل هذا القسم.
2. ارجع إلى adb toolbox وأعد محاولة الإجراء. قم باستعادة الإعداد الأصلي عند الانتهاء.

- realme GT 2 Pro

- [ملاحظات Realme GT 2 Pro Android 13](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### يتم شحن الهاتف فقط عبر USB بعد التحديث

في REDMAGICOS10.0.6MR1_EU، يمكن أن يحدث هذا عند تشغيل تصحيح أخطاء USB وعدم المطالبة باختيار وضع USB.

1. احفظ عملك. قم بإيقاف تشغيل الهاتف تمامًا، ثم اضغط على زر الطاقة لتشغيله.
2. إذا استمر حدوث ذلك، فتحقق من **تحديث النظام** للحصول على إصدار أحدث.

- REDMAGIC 9S Pro (NX769J)

- [ملاحظات الإصدار الرسمية لـ REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### يتوقف الاكتشاف عند إيقاف تشغيل الشاشة ويستأنف العمل عند تنشيطه

HyperOS OS4.0.5 (Android 16).

1. قم بتنشيط الهاتف الذي تريد توصيله وتحقق من عنوان IP الحالي ومنفذ الاتصال على الشاشة الرئيسية **تصحيح الأخطاء اللاسلكية (Wireless debugging)**.
2. إذا كان الجهاز لا يزال مقترنًا، فأدخل هذا العنوان والمنفذ في adb toolbox وأعد الاتصال.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### إيقاف التشغيل المجدول يقاطع تصحيح الأخطاء

إذا انقطع الاتصال في نفس الوقت كل يوم، فتحقق مما إذا كان الهاتف مضبوطًا على إيقاف التشغيل وفقًا لجدول زمني.

1. انتقل إلى **الإعدادات → البطارية → ميزات إضافية → جدولة التشغيل/إيقاف التشغيل** وتحقق من وقت إيقاف التشغيل.
2. قم بجدولة إيقاف التشغيل بعد الانتهاء من تصحيح الأخطاء. إذا كان الهاتف مغلقًا بالفعل، فقم بتشغيله وفتحه. تحقق من **تصحيح الأخطاء اللاسلكية (Wireless debugging)** وأعد الاتصال.

- REDMI Note 13 Pro 5G

- [REDMI Note استكشاف أخطاء الطاقة المجدولة وإصلاحها 13 Pro 5G](https://www.mi.com/global/support/faq/details/KA-569519/)

##### ضغطات المفاتيح المرسلة من adb toolbox لا تعمل

Android 12 مع  **تصحيح USB (إعدادات الأمان) (USB debugging (Security settings**))  متوفر في خيارات المطور.

1. في خيارات المطور، قم بتشغيل **تصحيح أخطاء USB (USB debugging)** و **تصحيح أخطاء USB (إعدادات الأمان) (USB debugging (Security settings))**.
2. أكمل أي حساب أو التحقق من بطاقة SIM يطلبه الهاتف.
3. أعد تشغيل الهاتف، وأعد الاتصال في adb toolbox، وحاول المفتاح مرة أخرى.

- Redmi K40

- [دليل إعداد تصحيح أخطاء جهاز Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### يطلب منك الهاتف تسجيل الدخول أو إدخال بطاقة SIM

تطلب منك بعض هواتف MIUI أو HyperOS تسجيل الدخول إلى حساب Xiaomi أو إدخال بطاقة SIM عند تشغيل **تصحيح أخطاء USB (إعدادات الأمان) (USB debugging (Security settings))** أو **التثبيت عبر USB**.

1. احتفظ بالهاتف متصلاً بالإنترنت. اتبع المطالبة لتسجيل الدخول إلى حساب Xiaomi الخاص بك أو تأكد من أن الهاتف يتعرف على بطاقة SIM الخاصة بك.
2. ارجع إلى **خيارات المطور (Developer options)** وحاول استخدام نفس المفتاح مرة أخرى. إذا كنت لا تزال غير قادر على تشغيله، فاتصل بدعم Xiaomi.

- [قيود Xiaomi SIM لتثبيت USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### لن يتم فتح خيارات المطور على الإطلاق

هاتف Samsung تديره إحدى المؤسسات ويعمل بنظام Android 11 أو إصدار أحدث.

1. اسأل المسؤول عما إذا كان Knox Guard قد قام بتعطيل ADB ووضع المطور.

- [سياسات تصحيح أخطاء Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### يمنع Auto Blocker التصحيح

One UI 6.0 أو الأحدث. على Galaxy S23 Ultra، تحقق من Auto Blocker إذا كان كلا مفتاحي تصحيح الأخطاء باللون الرمادي.

1. افتح **الإعدادات ← الأمان والخصوصية ← Auto Blocker**  وتحقق من تشغيله.
2. قم بإيقاف تشغيل **Auto Blocker (Auto Blocker)** فقط على جهازك الخاص وأثناء استخدام شبكة موثوقة مع الأجهزة التي تثق بها. ارجع إلى **خيارات المطور (Developer options)** وقم بتشغيل مفتاح التصحيح الذي تحتاجه. قم بتشغيل الحظر التلقائي مرة أخرى عند الانتهاء.
3. إذا نجحت عملية تصحيح الأخطاء ثم توقفت، فتحقق مما إذا كان **تشغيل تلقائيًا** مفعّلًا. في One UI 8.5 أو الإصدارات الأحدث، يمكن لـ Auto Blocker إعادة تشغيل نفسه بعد حوالي 30 دقيقة عند تمكين هذا الإعداد.
4. إذا كان الجهاز يخضع لإدارة مدرسة أو شركة ولا يمكنك تغيير المفتاح، فاطلب من المسؤول التحقق من إعدادات الحظر التلقائي.

- [النماذج والإصدارات One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [إعلان تحديث One UI والنماذج المدعومة](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [الحظر التلقائي وقيود USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [إعداد إعادة التشغيل 30-دقيقة لـ Samsung Auto Blocker](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [سياسات Samsung Auto Blocker للأجهزة المُدارة](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### يعرض الهاتف رمز الاقتران، لكن الإشعار لا يحتوي على حقل إدخال

1. انتقل إلى **الإعدادات → الإشعارات → الإعدادات المتقدمة** وقم بتشغيل **إدارة فئات الإشعارات لكل تطبيق**.
2. انتقل إلى **الإعدادات → التطبيقات → adb toolbox → الإشعارات → فئات الإشعارات** وقم بتشغيل **اكتشاف الاقتران اللاسلكي**. إقران مرة أخرى. إذا كان الإشعار لا يزال مفقودًا، فراجع [رمز الاقتران مرئي، ولكن لا يوجد إشعار](#pairing-notification-missing).

- [إعدادات فئة إشعارات سامسونج](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### لا يُظهر adb toolbox في المجلد الآمن إشعارًا بالاقتران

تم تثبيت adb toolbox داخل **Secure Folder** الخاص بشركة Samsung.

1. انتقل إلى **المجلد الآمن ← مزيد من الخيارات ← الإعدادات ← الإشعارات ← إشعارات التطبيقات** وتأكد من السماح بالإشعارات لـ adb toolbox.
2. إذا اختفت الإشعارات فقط عندما يكون المجلد مقفلاً، فقم بإلغاء قفله، وافتح adb toolbox بداخله، وقم بالإقران مرة أخرى.

- [استكشاف أخطاء إشعارات مجلد Samsung الآمن وإصلاحها](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### يؤدي عدم الإزعاج إلى إخفاء إشعار الاقتران من لوحة الإشعارات

تم ضبط **عدم الإزعاج** على **إخفاء الكل** أو لإخفاء الإشعارات من اللوحة.

1. المس مع الاستمرار **عدم الإزعاج** في الإعدادات السريعة، ثم افتح **مسموح به أثناء عدم الإزعاج ← إشعارات التطبيقات**.
2. أضف adb toolbox إلى التطبيقات المسموح لها بإظهار الإشعارات، ثم ابدأ في الاقتران.

- [سامسونج لا تزعج إعدادات الإخطار](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### يتوقف adb toolbox عن الاكتشاف عند التبديل إلى الإعدادات

1. انتقل إلى **الإعدادات → البطارية → حدود استخدام الخلفية → تطبيقات النوم العميق**.
2. إذا كان adb toolbox مدرجًا، فقم بإزالته وإعادة فتحه للاقتران. إذا ظل التطبيق غير قادر على العثور على الجهاز، فراجع [ما يجب فعله عند توقف الاقتران](#pairing-service-search).

- [إعدادات تطبيقات النوم العميق من سامسونج](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### تتم إعادة تشغيل الهاتف عند انقطاع الاتصال في وضع الخمول وتصحيح الأخطاء

إذا تم إعادة تشغيل الهاتف من تلقاء نفسه، فتحقق مما إذا كان **إعادة التشغيل عند الحاجة** أو **إعادة التشغيل في الموعد المحدد** قيد التشغيل ضمن العناية بالجهاز.

1. افتح **الإعدادات ← العناية بالجهاز ← التحسين التلقائي ← إعادة التشغيل التلقائي** .
2. قم بإيقاف تشغيل **إعادة التشغيل عند الحاجة** مؤقتًا أثناء تصحيح الأخطاء، أو انقل عملية إعادة التشغيل المجدولة إلى وقت لاحق.
3. إذا تمت إعادة تشغيل الهاتف بالفعل، فقم بإلغاء قفله، وحدد **تصحيح الأخطاء اللاسلكية (Wireless debugging)**، وأعد الاتصال.

- [دليل التحسين التلقائي وإعادة التشغيل من سامسونج](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### يتم قطع اتصال تصحيح الأخطاء بعد إدخال رقم التعريف الشخصي لقفل الشاشة

Android 16 عبر USB أو منفذ Wi-Fi ثابت.

1. قم بإلغاء قفل الهاتف وانتظر ظهور الشاشة الرئيسية قبل إعادة الاتصال في adb toolbox.
2. عندما يعود الجهاز متصلاً بالإنترنت، استأنف ما كنت تفعله.

- Samsung Galaxy S21 FE 5G (SM-G990B)

- [موديلات Samsung Galaxy S21 FE ودليل Android 16](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### تطبيقاتك أو ملفاتك مفقودة في وضع الصيانة

One UI 5 أو الأحدث.

1. بعد الإصلاح، يمكن للمالك الانتقال إلى **الإعدادات → العناية بالجهاز → وضع الصيانة** واختيار الخروج وإعادة التشغيل والتحقق من هويته.
2. بعد إعادة التشغيل، قم بالتبديل مرة أخرى إلى حساب المالك وتحقق من وجود التطبيقات والملفات الأصلية في adb toolbox.

- [دليل وضع صيانة سامسونج](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### الملفات المحفوظة بواسطة نسخة ثانية من تطبيق المراسلة مفقودة في adb toolbox

على هاتف +Galaxy Note10 الذي يعمل بنظام Android 11، يتم تخزين الملفات التي تم تنزيلها من خلال **Dual Messenger** بشكل منفصل.

1. على الهاتف، انتقل إلى **ملفاتي → وحدة التخزين الداخلية → DualApp → DCIM** وافتح مجلد تطبيق المراسلة.
2. إذا كانت My Files تسمح لك بنسخ العناصر أو مشاركتها، فاحفظها في مجلد عادي مثل **Download** ضمن حساب المالك، ثم قم بتسجيل الدخول إلى adb toolbox.

- Samsung Galaxy Note10+

- [دليل سامسونج المزدوج رسول](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### تفشل لقطات الشاشة في العديد من التطبيقات على جهاز Samsung المُدار بواسطة العمل أو المدرسة

Android 8 أو إصدار أحدث مع Knox تم تعطيل إدارة التقاط الشاشة من قبل المسؤول.

1. افتح بعض الشاشات العادية على الهاتف أو في ملف تعريف العمل وجرب اختصار لقطة الشاشة المدمج في Android.
2. إذا أخبرك الهاتف أن المسؤول يقيد لقطات الشاشة، فاطلب من المسؤول التحقق من إعداد التقاط الشاشة في إدارة Knox.

- [Samsung Knox إدارة إعدادات التقاط الشاشة](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### يتم قطع اتصال تصحيح الأخطاء عند توصيل USB أو تغيير وضع USB

على Galaxy S20 (One UI 5.1، Android 13)، يمكن أن يحدث هذا عند الاتصال بجهاز كمبيوتر. على Galaxy S23 (One UI 9، Android 17)، يمكن أن يحدث ذلك عند تبديل USB إلى **نقل الملفات (File transfer)**.

1. انتظر حتى يظهر الهاتف مرة أخرى في قائمة الأجهزة.
2. أعد الاتصال قبل استئناف ما كنت تفعله.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [معلومات إصدار سامسونج One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### يتم إغلاق DeX عند توصيل جهاز كمبيوتر لتصحيح الأخطاء

يقوم الهاتف بتشغيل DeX على قاعدة DeX Station.

1. لمواصلة استخدام DeX، قم بتوصيل الهاتف والجهاز الذي تقوم بتصحيح الأخطاء منه بنفس الشبكة الموثوقة.
2. إذا كان الهاتف يدعم تصحيح الأخطاء اللاسلكية، فتابع عبر Wi-Fi.

- [دليل تصحيح أخطاء محطة Samsung DeX](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### يتم شحن الهاتف فقط عبر USB بعد مرور ساعة على شاشة القفل

One UI 7 مع **حظر اتصالات USB أثناء القفل**. يقيد الإعداد اتصالات USB الجديدة بعد قفل الهاتف لمدة ساعة.

1. إذا طلب منك Android إلغاء القفل وإعادة الاتصال، فقم بإلغاء قفل الهاتف أولاً.
2. أعد توصيل الكمبيوتر وتحقق مما إذا كان تصحيح أخطاء USB يعمل مرة أخرى.

- [قيود Samsung One UI 7 USB أثناء القفل](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### يتوقف اكتشاف الاقتران في وضع توفير الطاقة

تم تشغيل إعداد **長エネスイッチ** لتوفير الطاقة.

1. قم بإيقاف تشغيل **長エネスイッチ** مؤقتًا وابق على نفس شبكة Wi-Fi.
2. ارجع إلى adb toolbox وقم بالاقتران مرة أخرى.

- AQUOS sense8

- [إعدادات توفير الطاقة AQUOS Sens8](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### يتم إيقاف تشغيل الهاتف تلقائيًا بعد إزالته من قاعدة الشحن

Android 14 مع **USB Power Saving** تم ضبطه على إيقاف تشغيل الهاتف بعد فصل الطاقة الخارجية.

1. قم بتشغيل وفتح الهاتف. انتقل إلى **الإعدادات → البطارية → USB توفير الطاقة**.
2. تحقق من **إيقاف التشغيل التلقائي** بعد فصل الطاقة. إذا قمت بضبطه بنفسك، قم بإطالة فترة التأخير أو إيقاف تشغيله، ثم أعد الاتصال في adb toolbox.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [دليل توفير الطاقة Sonim XP Pro USB](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [دليل توفير الطاقة Sonim XP Pro Thermal USB](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### يتوقف اكتشاف الاقتران في الإعدادات عند تشغيل STAMINA

تنطبق هذه الخطوات إذا كان STAMINA قيد التشغيل ويمكنك تغيير إعدادات البطارية للتطبيقات الفردية.

1. انتقل إلى **الإعدادات → التطبيقات → adb toolbox → استخدام بطارية التطبيق**.
2. قم بتشغيل **السماح باستخدام الخلفية**، واختيار **غير مقيد**، ثم العودة إلى adb toolbox للاقتران.

- [إعدادات سوني STAMINA](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [إعدادات استخدام بطارية تطبيق سوني](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### يسأل الهاتف عن وضع USB الذي سيتم استخدامه

1. احتفظ بالوضع الحالي وأغلق مربع الحوار.
2. إذا ظهر **السماح بتصحيح أخطاء USB؟**، فتأكد من أنه خاص بجهاز الكمبيوتر الخاص بك قبل السماح به.
3. تحقق من قائمة أجهزة الكمبيوتر لمعرفة ما إذا كان الهاتف لا يزال موجودًا أم لا.

- [دليل اتصال Xperia USB](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### لا يوجد رقم إصدار، والضغط على مفتاح التأكيد لا يفتح خيارات المطور

Android 11 مع **SVN** مدرج ضمن **معلومات البرنامج**.

1. انتقل إلى **الإعدادات → حول الهاتف → معلومات البرنامج** وقم بتمييز **SVN**.
2. اضغط على المفتاح الوظيفي الأيسر الموجود أسفل الشاشة بشكل متكرر حتى يتم تمكين وضع المطور. ارجع إلى الإعدادات وابحث عن **خيارات المطور (Developer options)**.

- TCL FLIP Go (4058W)

- [نماذج ودعم TCL FLIP Go الرسمية](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### يتوقف اكتشاف الاقتران عند إيقاف تشغيل الشاشة

جيلي 2 (Android 11) أو جيلي ستار (Android 13). إذا لم يساعد تغيير تحسين البطارية، فتحقق من الإعدادين أدناه.

1. انتقل إلى **الإعدادات → DuraSpeed** واسمح لـ adb toolbox بالعمل في الخلفية.
2. ضمن **الإعدادات ← المساعدة الذكية ← أداة حظر التطبيقات**، تأكد من عدم حظر adb toolbox. ثم الاقتران مرة أخرى.

- [دليل تطبيق الخلفية Android 11](https://www.unihertz.com/products/jelly-2)
- [دليل تطبيق الخلفية Android 13](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### يتوقف الاكتشاف عند فتح الإعدادات أو إيقاف تشغيل الشاشة

OriginOS مع إعداد إدارة الطاقة في الخلفية ضمن البطارية.

1. إذا توقف adb toolbox عن البحث عن الأجهزة، فانتقل إلى **الإعدادات → البطارية → إدارة طاقة الخلفية**، وحدد adb toolbox، واسمح باستخدام طاقة خلفية أعلى.
2. إذا قام **وضع السكون** أيضًا بفصل Wi-Fi، فقم بإيقاف تشغيله مؤقتًا في **الإعدادات → البطارية**. أعد الانضمام إلى Wi-Fi وأعد الاتصال في adb toolbox.

- [طاقة خلفية الجسم الحي وإعدادات الشبكة](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [قطع اتصال vivo Wi-Fi في وضع السكون](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### ينقطع اتصال تصحيح الأخطاء عندما ينتقل الهاتف إلى بيانات الجوال

OriginOS مع تشغيل **شبكة بيانات التبديل التلقائي** في **مساعد الشبكة**.

1. انتقل إلى **الإعدادات → WLAN → مساعد الشبكة** وقم بإيقاف تشغيل **تبديل شبكة البيانات تلقائيًا** مؤقتًا. أعد الانضمام إلى شبكة Wi-Fi الأصلية وأعد الاتصال في adb toolbox.

- [استكشاف أخطاء التبديل التلقائي للشبكة في vivo وإصلاحها](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### لقطات شاشة كلمة المرور سوداء

OriginOS 4 (Android 14) مع تشغيل الإدخال الآمن أو لقطة الشاشة وحماية التسجيل.

1. أدخل كلمة المرور على الهاتف. التقط لقطة الشاشة بعد مغادرة شاشة كلمة المرور.

- vivo S18

- [مواصفات نظام فيفو S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### الصنابير المرسلة عبر USB لا تفعل شيئًا

تحتوي بعض هواتف OriginOS أو Funtouch OS على خيار محاكاة النقر USB في **خيارات المطور (Developer options)**.

1. قم بتشغيل **USB محاكاة النقرات** في **خيارات المطور (Developer options)** وحاول النقر مرة أخرى.
2. قم باستعادة الإعداد الأصلي عند الانتهاء.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### تختفي خيارات المطور بعد فحص تطبيق الأمان

1. افتح **حول الهاتف** وانقر على إصدار نظام التشغيل أو MIUI عدة مرات.
2. انتقل إلى **إعدادات إضافية → خيارات المطور** وتحقق من **تصحيح أخطاء USB (USB debugging)**.
3. انتظر حتى تنتهي من تصحيح الأخطاء قبل مسح الهاتف أو تحسينه مرة أخرى.

- [النماذج وإصدارات النظام](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [مميزات تطبيق Xiaomi Security](https://www.mi.com/global/support/faq/details/KA-507670/)
- [يتم إخفاء خيارات المطور بعد التحسين](https://www.mi.com/global/support/faq/details/KA-168765/)
- [ابحث عن خيارات المطور](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### يفشل الاقتران بمجرد إدخال الرمز

تحقق مما إذا كانت إعدادات الإشعارات في MIUI تتضمن **نمط عرض الإشعارات (Notification display style)**.

1. في إعدادات الإشعارات، افتح **نمط عرض الإشعارات (Notification display style)** واختر **Android** أو النمط الأصلي.
2. أعد فتح مربع حوار الاقتران وأدخل الرمز الجديد المكون من ستة أرقام في إشعار الاقتران.
3. عندما يظهر إدخال جديد ضمن **تصحيح الأخطاء اللاسلكية ← الأجهزة المقترنة**، قم بالاتصال في adb toolbox.


<a id="xiaomi-network-switching"></a>

##### يتم قطع اتصال تصحيح الأخطاء عندما يقوم الهاتف بتبديل الشبكات

إذا قام الهاتف بتغيير الشبكات عند انقطاع الاتصال، فتحقق من إعداد **مفتاح الشبكة**.

1. انتقل إلى **الإعدادات → Wi-Fi → تسريع الشبكة** وابحث عن **مفتاح الشبكة**.
2. قم بإيقاف تشغيل **مفتاح الشبكة** مؤقتًا ثم انضم مجددًا إلى شبكة Wi-Fi الموثوقة التي تستخدمها لتصحيح الأخطاء. إذا كنت لا تزال غير قادر على الاتصال، فراجع [كيفية إعادة الاتصال بعد تغيير Wi-Fi أو إعادة التشغيل](#adb-reconnect-after-network).

- [دليل تبديل شبكة Xiaomi](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### ضغطات المفاتيح المرسلة من adb toolbox لا تعمل

Android 12 مع  **تصحيح USB (إعدادات الأمان) (USB debugging (Security settings**))  متوفر في خيارات المطور.

1. في خيارات المطور، قم بتشغيل **تصحيح أخطاء USB (USB debugging)** و **تصحيح أخطاء USB (إعدادات الأمان) (USB debugging (Security settings))**.
2. أكمل أي حساب أو التحقق من بطاقة SIM يطلبه الهاتف.
3. أعد تشغيل الهاتف، وأعد الاتصال في adb toolbox، وحاول المفتاح مرة أخرى.

- Mi 11X

- [دليل إعداد تصحيح أخطاء جهاز Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### يتصل الهاتف، ولكن Android يمنع الإجراء

ابحث عن **تصحيح أخطاء USB (إعدادات الأمان) (USB debugging (Security settings))** في **خيارات المطور (Developer options)**.

1. قم بتشغيل كل من **تصحيح أخطاء USB (USB debugging)** و **تصحيح أخطاء USB (إعدادات الأمان) (USB debugging (Security settings))** في خيارات المطور.
2. إذا طلب منك الهاتف التحقق من حسابك أو بطاقة SIM، فاتبع المطالبة.
3. أعد الاتصال وحاول الإجراء مرة أخرى. قد يستمر Android في حظر الوصول إلى الملفات الخاصة للتطبيقات الأخرى.
4. إذا كانت المفاتيح التي تمت محاكاتها لا تزال لا تعمل، فأعد تشغيل الهاتف، وأعد الاتصال، ثم حاول استخدام المفاتيح مرة أخرى.


<a id="miui-debugging-sim-account"></a>

##### يطلب منك الهاتف تسجيل الدخول أو إدخال بطاقة SIM

تطلب منك بعض هواتف MIUI أو HyperOS تسجيل الدخول إلى حساب Xiaomi أو إدخال بطاقة SIM عند تشغيل **تصحيح أخطاء USB (إعدادات الأمان) (USB debugging (Security settings))** أو **التثبيت عبر USB**.

1. احتفظ بالهاتف متصلاً بالإنترنت. اتبع المطالبة لتسجيل الدخول إلى حساب Xiaomi الخاص بك أو تأكد من أن الهاتف يتعرف على بطاقة SIM الخاصة بك.
2. ارجع إلى **خيارات المطور (Developer options)** وحاول استخدام نفس المفتاح مرة أخرى. إذا كنت لا تزال غير قادر على تشغيله، فاتصل بدعم Xiaomi.

- [قيود Xiaomi SIM لتثبيت USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### يؤدي فتح تطبيق مزدوج إلى تشغيل التطبيق الأصلي

MIUI أو HyperOS مع تمكين **التطبيقات المزدوجة**.

1. على الشاشة الرئيسية للهاتف، انقر فوق أيقونة التطبيق التي تحمل شارة التطبيقات المزدوجة.
2. تأكد من تسجيل الدخول إلى الحساب الذي تتوقعه في النسخة الثانية قبل المتابعة.

- [دليل تطبيقات Xiaomi المزدوجة](https://www.mi.com/global/support/faq/details/KA-484739/)
- [سلوك تشغيل تطبيق Android عبر المستخدمين](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB متصل، ولكن تم حظر تثبيت USB

MIUI مع مفتاح منفصل **التثبيت عبر USB** في **خيارات المطور (Developer options)** وخطأ INSTALL_FAILED_USER_RESTRICTED.

1. تأكد من ثقتك بمصدر APK. افتح قفل الهاتف وابحث عن رسالة التثبيت في انتظار التأكيد.
2. إذا كان **التثبيت عبر USB** قيد إيقاف التشغيل، فقم بتشغيله وحاول مرة أخرى. يمكنك أيضًا تثبيت التطبيق من متجره الأصلي.
3. إذا طلب منك تشغيل **التثبيت عبر USB** تسجيل الدخول أو التحقق من بطاقة SIM، فراجع [يطلب منك الهاتف تسجيل الدخول أو إدخال بطاقة SIM](#miui-debugging-sim-account).

- [قيود التثبيت Xiaomi USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### اختر نظام التشغيل

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### يقوم جدار الحماية بحظر الاتصال اللاسلكي

إذا قمت بتقييد الوصول إلى Wi-Fi أو الوصول إلى الشبكة الخلفية لـ adb toolbox في **جدار الحماية**، فتحقق من هذا الإعداد.

1. افتح جدار الحماية CalyxOS، واسمح لـ adb toolbox باستخدام الشبكة الحالية، ثم قم بالإقران مرة أخرى.

- [السماح بالوصول إلى شبكة التطبيق في جدار الحماية CalyxOS](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### لن يبدأ تصحيح أخطاء USB أثناء قفل الهاتف

باستخدام إعدادات USB الافتراضية، تقوم شاشة القفل بتقييد أجهزة USB المتصلة حديثًا. إذا كان هاتف Fairphone 5 المقفل لا يزال يقبل أجهزة USB الجديدة، فقم بالتحديث إلى CalyxOS 6.4.1 أو إصدار أحدث.

1. قم بإلغاء قفل الهاتف، ثم أعد توصيله بالكمبيوتر.
2. إذا كان لا يزال يتم الشحن فقط أثناء إلغاء القفل، فابحث ضمن **الإعدادات ← الأمان والخصوصية ← تقييد USB** وتحقق مما إذا كان قد تم ضبطه على الرفض دائمًا. إذا كان مسموحًا باتصالات USB ولكن لا توجد مطالبة، فراجع [لا يوجد "السماح بتصحيح أخطاء USB؟" موجه](#usb-authorization-missing).

- [قيود CalyxOS USB الافتراضية](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [قيود الاتصال Fairphone 5 USB](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### لقد اختفى الإعداد السريع لتصحيح الأخطاء اللاسلكية

يمكن أن يختفي البلاط بعد الترقية إلى Android 17.

1. انتقل إلى **الإعدادات → النظام → خيارات المطور** وقم بتشغيل **تصحيح الأخطاء اللاسلكية (Wireless debugging)**.

- [إعدادات تصحيح الأخطاء اللاسلكية Android](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### يتعذر على adb toolbox العثور على الجهاز بعد إيقاف تشغيل إذن الشبكة

بدون إذن **الشبكة**، لا يمكن لـ adb toolbox الاتصال بهاتفك حتى من خلال عنوان محلي.

1. في إعدادات Android، افتح **معلومات التطبيق** لـ adb toolbox، وقم بتشغيل **الشبكة**، ثم قم بالإقران مرة أخرى. إذا ظل التطبيق غير قادر على العثور على الجهاز، فراجع [ما يجب فعله عند توقف الاقتران](#pairing-service-search).

- [إذن الشبكة GrapheneOS](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### لا يتم شحن USB إلا بعد فتح الهاتف

تحقق مما إذا كان **منفذ USB-C** مضبوطًا على **الشحن فقط**.

1. انتقل إلى **الإعدادات → الأمان → استغلال الحماية → منفذ USB-C** وتحقق من الوضع.
2. بالنسبة لتصحيح أخطاء USB، اختر الإعداد الافتراضي **الشحن فقط عند القفل**. قم بإلغاء قفل الهاتف قبل توصيله بالكمبيوتر الخاص بك. إذا لم تكن هناك مطالبة، فراجع [لا يوجد "السماح بتصحيح أخطاء USB؟" موجه](#usb-authorization-missing).

- [إعدادات المنفذ GrapheneOS USB-C](https://grapheneos.org/faq#file-transfer)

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

## مشاكل الاقتران اللاسلكي


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### التصحيح اللاسلكي مفقود

1. يتطلب الاقتران بالرمز Android 11 أو إصدارًا أحدث على الهاتف. تحقق من الإصدار في **الإعدادات → حول الهاتف**، ثم ابحث عن **تصحيح الأخطاء اللاسلكية (Wireless debugging)** في **خيارات المطور (Developer options)**.
2. إذا كان هاتفك يستضيف نقطة اتصال فقط أو متصلاً عبر Ethernet، فانضم إلى شبكة Wi-Fi الموثوقة أولاً. إذا كان المفتاح مرئيًا ولكنه غير متاح، فراجع [مفتاح تصحيح الأخطاء باللون الرمادي](#debugging-switch-blocked).
3. إذا لم يكن هاتفك يحتوي على هذا المفتاح، فيمكنك [تشغيل تصحيح الأخطاء اللاسلكية من جهاز كمبيوتر](open-wireless-debugging.md).

- [دليل التصحيح اللاسلكي لـ Android](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### يتعثر adb toolbox في البحث عن خدمة الاقتران

1. على الجهاز الذي تريد توصيله، افتح **إقران الجهاز برمز الاقتران (Pair device with pairing code)** واترك مربع الحوار مفتوحًا. على الهاتف الذي يعمل بنظام adb toolbox، افتح الإعدادات واسمح للتطبيق بالعمل في الخلفية. في Android 17 أو الأحدث، انقر فوق **Allow (Allow)** إذا طلب Android الوصول إلى الشبكة المحلية. إذا رفضت الوصول مسبقًا، فقم بتشغيله ضمن **أذونات** التطبيق في الإعدادات.
2. بالنسبة لجهاز آخر، ضع كلا الجهازين على نفس شبكة Wi-Fi الموثوقة. قم بتبديل الشبكات إذا كان ضيفك Wi-Fi يمنع الأجهزة من الوصول إلى بعضها البعض.
3. إذا كان adb toolbox مدرجًا بالفعل ضمن **الأجهزة المقترنة**، فراجع [كيفية إعادة الاتصال دون الاقتران مرة أخرى](#adb-paired-no-connection).

- [دليل التصحيح اللاسلكي لـ Android](https://developer.android.com/tools/adb#wireless)
- [أذونات الشبكة المحلية Android](https://developer.android.com/privacy-and-security/local-network-permission)
- [دليل عزل عميل جهاز التوجيه](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### رمز الاقتران مرئي، ولكن لا يوجد إشعار

1. افتح قفل الهاتف واسحب مركز الإشعارات للأسفل للبحث عن إشعار adb toolbox. مع تشغيل **فترة تهدئة الإشعارات**، قد يظهر فقط في لوحة الإشعارات.
2. على Android 13 أو الإصدارات الأحدث، انتقل إلى **الإعدادات → التطبيقات → adb toolbox → الإشعارات** واسمح بالإشعارات، ثم قم بالإقران مرة أخرى.
3. إذا قمت بإيقاف adb toolbox للتو، فافتحه مرة أخرى. إذا كان التطبيق في مساحة خاصة أو ملف شخصي للعمل، فافتح المساحة أو استأنف الملف الشخصي أولاً. إذا كانت مشاركة الشاشة تؤدي إلى إخفاء الإشعار، فتوقف عن المشاركة وقم بالإقران مرة أخرى.

- [أذونات الإعلام Android 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Android 15 مشاركة الشاشة](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### تنتهي صلاحية رمز الاقتران أو يفشل على الفور

1. ارجع إلى **تصحيح الأخطاء اللاسلكية (Wireless debugging)** وأعد فتح مربع حوار الاقتران.
2. اترك مربع الحوار مفتوحًا. إذا كنت تستخدم إشعارًا لإقران هاتفك، فأدخل الرمز الجديد المكون من ستة أرقام في الإشعار. إذا كان مفقودًا، فراجع [رمز الاقتران مرئي، لكن لا يوجد إشعار](#pairing-notification-missing). إذا كنت تقوم بإقران جهاز آخر، فقم بتحديث الكود ومنفذ الإقران في نموذج adb toolbox.
3. إذا تم إغلاق مربع حوار الاقتران عند مغادرة الإعدادات، فأعد فتحه واتبع الخطوات الخاصة بـ [هاتفك الخاص](local-connection.md#section-2) أو [جهاز آخر](remote-connection.md#section-2).

- [تعليمات الاقتران اللاسلكي لـ Android](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## عندما ينقطع الاتصال


<a id="adb-background-disconnect"></a>

### يتم قطع اتصال الجهاز عند قفل الشاشة أو دخول التطبيق إلى الخلفية

1. افتح الهاتف. تأكد من وجوده على Wi-Fi وأن **تصحيح الأخطاء اللاسلكية (Wireless debugging)** لا يزال قيد التشغيل، ثم أعد الاتصال.
2. إذا تم قطع الاتصال بمجرد مغادرة adb toolbox، فاسمح للتطبيق بالعمل في الخلفية في إعدادات البطارية الخاصة به.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### لقد قمت بتبديل شبكات Wi-Fi أو أعدت تشغيل الهاتف

1. بالنسبة لتصحيح الأخطاء اللاسلكي المدمج في Android، قم بإلغاء قفل الجهاز وتوصيله بـ Wi-Fi. افتح **تصحيح الأخطاء اللاسلكية (Wireless debugging)** وأعد الاتصال باستخدام عنوان IP ومنفذ الاتصال الموضحين الآن.
2. إذا كنت تستخدم المنفذ الثابت 5555 للاتصال بجهاز آخر، فتحقق من عنوان IP الجديد الخاص به بعد تبديل شبكات Wi-Fi. ستحتاج عادةً إلى تمكين المنفذ مرة أخرى بعد إعادة التشغيل. إذا قمت بتمكينه من خلال إقران الإشعارات، راجع [إعادة توصيل هاتفك الخاص](local-connection.md#tcpip-reconnect). إذا كنت تستخدم جهاز كمبيوتر، فاتبع [خطوات إعداد الكمبيوتر](open-wireless-debugging.md#after-restart).

- [استكشاف أخطاء التصحيح اللاسلكي وإصلاحها Android](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### تم إقران الجهاز ولكن لن يتم الاتصال به

1. إذا كان adb toolbox لا يزال مدرجًا ضمن **الأجهزة المقترنة**، فاستخدم عنوان IP الحالي ومنفذ الاتصال من **تصحيح الأخطاء اللاسلكية (Wireless debugging)**. راجع [إعادة توصيل هاتفك الخاص](local-connection.md#connection-check) أو [إعادة توصيل جهاز آخر](remote-connection.md#already-paired).
2. إذا فشل فقط عند تشغيل VPN، فتحقق مما إذا كان VPN يسمح بالوصول إلى شبكتك المحلية.
3. قم بالإقران مرة أخرى إذا رأيت خطأ في التفويض أو كان الاقتران القديم مفقودًا. إذا قمت بمسح بيانات تطبيق adb toolbox، فانسَ الاقتران القديم على الهاتف الذي تتصل به قبل الاقتران مرة أخرى.

- [استكشاف أخطاء التصحيح اللاسلكي وإصلاحها Android](https://developer.android.com/tools/adb#wireless)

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

## مشاكل إذن ADB


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### مفتاح تصحيح الأخطاء باللون الرمادي

1. إذا كنت تستخدم ملفًا شخصيًا لضيف أو مستخدم آخر، فارجع مرة أخرى إلى الملف الشخصي للمالك قبل فتح **خيارات المطور (Developer options)**.
2. إذا كان أحد الوالدين أو المدرسة أو الشركة يدير الجهاز، فاسأل ولي الأمر أو المسؤول عما إذا كان تصحيح الأخطاء مسموحًا به.

- [قيود إدارة الجهاز Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [إعدادات Family Link لأجهزة Android](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### يتصل الجهاز، ولكن تم رفض الإجراء

1. إذا كانت التطبيقات التي تحتوي على رمز حقيبة فقط هي التي تأثرت، فاسأل المشرف عما إذا كان الملف الشخصي للعمل يسمح بتصحيح الأخطاء.
2. إذا لم تتمكن من تعطيل تطبيق نظام أو إلغاء تثبيته، فتحقق من **تعطيل (Disable)** أو **إلغاء التثبيت (Uninstall)** ضمن **الإعدادات → التطبيقات** على الهاتف. بالنسبة إلى مشاكل الملفات أو لقطات الشاشة، راجع [لن يتم فتح الملفات أو تظهر لقطات الشاشة باللون الأسود](#adb-files-and-screenshots).
3. إذا كانت الأرقام تعمل ولكن الأحرف الصينية أو الرموز التعبيرية لا تعمل، فارجع مرة أخرى إلى **وضع إدخال النص (الافتراضي)** في adb toolbox وأدخل النص مرة أخرى.

- [قيود تصحيح أخطاء ملف تعريف العمل Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### لن يتم فتح الملفات أو تظهر لقطات الشاشة باللون الأسود

1. إذا قمت بإعادة تشغيل الهاتف للتو، فقم بإلغاء قفله مرة واحدة قبل محاولة قراءة مساحة التخزين المشتركة. بالنسبة للملفات الموجودة في ملف شخصي أو مستخدم آخر للعمل، قم بالتبديل إلى هذا الملف الشخصي وشارك الملفات أو قم بتصديرها من التطبيق الذي أنشأها، إذا كان ذلك مسموحًا به. لا يؤدي تبديل ملفات التعريف إلى منح ADB إمكانية الوصول إلى ملفات ملف التعريف هذا تلقائيًا.
2. في Android 11 أو الإصدارات الأحدث، لا يمكن لصفحة **الملفات المحلية** في adb toolbox فتح مجلد `Android/data` لتطبيق آخر. قم بتصدير الملفات من التطبيق الأصلي إذا كنت في حاجة إليها.
3. إذا ظهرت لقطة الشاشة باللون الأسود، فالتقط لقطة شاشة للشاشة الرئيسية لمعرفة ما إذا كانت تعمل هناك. إذا تأثرت شاشة معينة فقط، فاستخدم خيار المشاركة أو التصدير الخاص بالتطبيق إذا كان متاحًا.

- [قيود لقطة الشاشة Android للنوافذ الآمنة](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [قيود التخزين Android عبر ملفات تعريف المستخدمين](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### لن يتم تثبيت أو تحديث APK

1. ابحث عن رمز الخطأ الموضح في adb toolbox أدناه. إذا طلب منك الهاتف تثبيت التطبيق، فتحقق من اسم التطبيق والمكان الذي حصلت فيه على APK قبل التأكيد.

<a id="apk-signature-mismatch"></a>

#### التوقيعات غير متطابقة

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

يحتوي APK على توقيع مختلف عن التطبيق المثبت. قم بالتحديث من خلال متجر التطبيقات الأصلي أو اطلب APK بتوقيع مطابق من الناشر. إذا كان عليك إلغاء التثبيت أولاً، فقم بعمل نسخة احتياطية لبيانات التطبيق قبل القيام بذلك.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### إصدار Android غير متوافق

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK يعني أن المثبت يحتاج إلى إصدار أحدث من Android. احصل على إصدار يدعم هاتفك. DEPRECATED_SDK_VERSION يعني أن Android قام بحظر تطبيق مصمم لإصدار أقدم. اطلب من ناشر التطبيق إصدارًا أحدث.

<a id="apk-missing-split"></a>

#### المثبت غير مكتمل

- `INSTALL_FAILED_MISSING_SPLIT`

يحتاج هذا التطبيق إلى أكثر من ملف تثبيت، وهناك ملف واحد على الأقل مفقود. قم بتثبيته من المتجر الأصلي أو اطلب من الناشر برنامج التثبيت الكامل.

<a id="apk-version-downgrade"></a>

#### لا يمكن لـ APK الأقدم أن يحل محل الإصدار المثبت

- `INSTALL_FAILED_VERSION_DOWNGRADE`

APK أقدم من الإصدار الموجود على هاتفك. احصل على نفس الإصدار أو إصدار أحدث.

<a id="apk-verification-failed"></a>

#### فشل التحقق من التثبيت

- `INSTALL_FAILED_VERIFICATION_FAILURE`

لم يجتاز برنامج التثبيت عملية التحقق من Android. اقرأ المطالبة على الهاتف، ثم احصل على APK من متجر التطبيقات الأصلي أو الناشر.

<a id="apk-install-confirmation-cancelled"></a>

#### تم رفض التثبيت

- `INSTALL_FAILED_ABORTED: User rejected permissions`

رفض الهاتف طلب التثبيت. افتحه وحاول مرة أخرى. عندما يُطلب منك ذلك، تحقق من اسم التطبيق قبل التأكيد.

- [قواعد تحديث التطبيق Android](https://developer.android.com/google/play/app-updates)
- [الحد الأدنى لإصدار Android للتطبيق](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [قيود Android 14 على التطبيقات القديمة](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [تقسيم حزمة تطبيقات Android لمتطلبات APK](https://developer.android.com/guide/app-bundle#other_considerations)
- [Google Play Protect](https://support.google.com/googleplay/answer/2812853)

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

## يتوقف تصحيح أخطاء USB عن العمل


<a id="usb-authorization-missing"></a>

### لا يوجد "السماح بتصحيح أخطاء USB؟" موجه

1. افتح قفل الهاتف وتأكد من تشغيل **تصحيح أخطاء USB (USB debugging)** في **خيارات المطور (Developer options)**. قد لا يقوم جهاز الكمبيوتر الذي قمت بترخيصه بالفعل بتشغيل المطالبة مرة أخرى. إذا أظهر Open Wireless Debugging على الكمبيوتر **جاهز**، فيمكنك المتابعة.
2. افصل أي ملحقات USB من الهاتف، مثل محرك أقراص محمول أو لوحة مفاتيح. إذا كان هاتفك تتم إدارته بواسطة العمل أو المدرسة وكان المفتاح باللون الرمادي، فاسأل المسؤول عما إذا كان USB مسموحًا بنقل البيانات.


<a id="usb-locked-charge-only"></a>

### يتم شحن الهاتف فقط عند قفله

1. افتح قفل الهاتف وتحقق مما إذا كان الكمبيوتر يمكنه رؤيته.


<a id="usb-mode-disconnect"></a>

### ينقطع الاتصال بعد تغيير وضع USB

1. قم بإلغاء قفل الهاتف والعودة إلى وضع USB الذي كنت تستخدمه قبل السقوط.
2. عندما تظهر مطالبة التفويض، تأكد من أنها خاصة بجهاز الكمبيوتر الخاص بك وانقر فوق **السماح (Allow)**. إذا لم تكن هناك مطالبة، فراجع [لا يوجد "السماح بتصحيح أخطاء USB؟" موجه](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

راجع [خطوات استكشاف الأخطاء وإصلاحها في دليل التلفزيون](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

راجع [خطوات استكشاف الأخطاء وإصلاحها في دليل إعداد الكمبيوتر](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

راجع [خطوات استكشاف الأخطاء وإصلاحها في دليل التلفزيون](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

راجع [خطوات استكشاف الأخطاء وإصلاحها في دليل إعداد الكمبيوتر](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

راجع [خطوات استكشاف الأخطاء وإصلاحها في دليل إعداد الكمبيوتر](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

راجع [خطوات استكشاف الأخطاء وإصلاحها في دليل إعداد الكمبيوتر](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

راجع [خطوات استكشاف الأخطاء وإصلاحها في دليل إعداد الكمبيوتر](open-wireless-debugging.md#chromebook-usb-debugging-port).

</div>
