<div dir="rtl">

<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# מגבלות ניפוי באגים לפי מכשיר

איתור פתרונות לבעיות ניפוי באגים לפי דגם Android או הודעת שגיאה, כולל מתג ניפוי באגים ב־USB או ניפוי באגים אלחוטי שאינו מופיע, צימוד שהצליח ללא חיבור, ניתוקים והרשאות חסרות.

[README](../../../README.md) · [מרכז העזרה](README.md) · [שאלות נפוצות](FAQ.md) · [מדריכים](tutorials.md) · [Languages](../README.md)

## תוכן המדריך

- [חיפוש לפי דגם](#device-brands)
  - [בחירת מותג](#choose-debugging-brand)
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
  - [בחירת מערכת הפעלה](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [הצימוד האלחוטי נכשל](#wireless-pairing)
  - [ניפוי באגים אלחוטי אינו מופיע](#wireless-setting-missing)
  - [החיפוש אחר שירות צימוד אינו מסתיים](#pairing-service-search)
  - [קוד צימוד מופיע בטלפון אך ההתראה חסרה](#pairing-notification-missing)
  - [קוד הצימוד פג תוקף, או שהצימוד נכשל מיד לאחר הזנתו](#pairing-code-fails)
- [שחזור החיבור לאחר ניתוק](#reconnect-adb)
  - [החיבור מתנתק בנעילת מסך או במעבר לרקע](#adb-background-disconnect)
  - [רשת ה־Wi-Fi השתנתה או שהטלפון הופעל מחדש](#adb-reconnect-after-network)
  - [המכשיר מוצג כמצומד אך אינו מתחבר](#adb-paired-no-connection)
- [הרשאות ADB מוגבלות](#adb-permissions)
  - [מתג ניפוי הבאגים אפור או שאי אפשר להפעיל אותו](#debugging-switch-blocked)
  - [המכשיר מחובר אך הפעולה נכשלת עקב הרשאות](#adb-operation-denied)
  - [חלק מהקבצים אינם נגישים או שצילום המסך שחור](#adb-files-and-screenshots)
  - [התקנה או עדכון APK נכשלו](#adb-apk-installation)
    - [החתימות אינן תואמות](#apk-signature-mismatch)
    - [גרסת מערכת לא תואמת](#apk-android-version)
    - [חבילת ההתקנה אינה מלאה](#apk-missing-split)
    - [אי אפשר להתקין גרסה ישנה על גרסה חדשה](#apk-version-downgrade)
    - [אימות ההתקנה נכשל](#apk-verification-failed)
    - [אישור ההתקנה בוטל](#apk-install-confirmation-cancelled)
- [ניפוי הבאגים ב־USB נותק](#usb-debugging)
  - [בקשת האישור לניפוי באגים ב־USB אינה מופיעה](#usb-authorization-missing)
  - [לאחר נעילת המסך אפשר רק לטעון](#usb-locked-charge-only)
  - [החיבור מתנתק אחרי שינוי מצב חיבור ה־USB](#usb-mode-disconnect)

אם מתג ניפוי הבאגים ב־USB או מתג ניפוי הבאגים האלחוטי חסר, ראו את [הוראות המותג של הטלפון או הטאבלט](#device-brands). אם אין חיבור, ראו את [השלבים לפתרון בעיות בצימוד אלחוטי](#wireless-pairing). לאחר החיבור, אפשר לעבור ישירות להוראות לטיפול ב[ניתוקים תכופים](#reconnect-adb) או ב[הרשאות חסרות](#adb-permissions).

<a id="device-brands"></a>

## חיפוש לפי דגם


<a id="choose-debugging-brand"></a>

### בחירת מותג

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### המחשב אינו מזהה טאבלט Fire גם כשניפוי באגים ב־USB פעיל

Fire OS 7, כשמצב חיבור ה־USB מוגדר ל״מצלמה״ (PTP) או למצב אחר.

1. משכו מטה את סרגל ההתראות, פתחו את התראת ה־USB ובחרו ״העברת קבצים״. אם אין התראה, בחרו באפשרות הזו תחת ״הגדרות → אפשרויות מכשיר → אפשרויות למפתחים → חיבור USB למחשב״.
2. כשמופיעה בקשת אישור לניפוי באגים ב־USB, ודאו שזה המחשב שלכם ואשרו.

- [הוראות חיבור ADB לטאבלט Amazon Fire](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### המחשב לא מזהה את הטלפון כשאביזר מחובר ליציאה הצדדית

כששתי יציאות USB-C בשימוש יחד, לרוב יש עדיפות ליציאה הצדדית ותפקוד היציאה התחתונה עשוי להיות מוגבל.

1. נתקו תחילה את האביזר מיציאת USB-C הצדדית והשאירו רק את כבל הנתונים למחשב ביציאה התחתונה.
2. בדקו אם הטלפון מופיע ברשימת המכשירים במחשב.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [תיעוד ASUS לשתי יציאות USB-C](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### אין תגובה ללחיצות על מספר ה־Build ואפשרויות המפתחים לא נפתחות

Android 14, גרסת מערכת 2.4.8.

1. פתחו את חנות Bigme, מצאו ״מערכת → הגדרות״ ועדכנו את אפליקציית ההגדרות.
2. לאחר העדכון חזרו למידע על הטלפון, לחצו שוב על מספר ה־Build ובדקו אם אפשרויות המפתחים מופיעות.

- Bigme HiBreak Pro

- [מפרט מערכת HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### חיפוש הצימוד נעצר כשעוזבים את adb toolbox

Android 14, קושחה 3.0.6, עם הגדרת Background App Refresh לרענון אפליקציות ברקע.

1. פתחו ״הגדרות → רענון אפליקציות ברקע״ ואפשרו ל־adb toolbox לפעול ברקע. פתחו מחדש את adb toolbox ובצעו צימוד מחדש.

- Bigme HiBreak Pro Color

- [מפרט מערכת HiBreak Pro Color](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### ה־Wi-Fi מתנתק כשהקורא נכנס למצב שינה

Android 12.

1. פתחו ״הגדרות → צריכת חשמל״ והאריכו את זמן ההמתנה לפני ניתוק הרשת לאחר המעבר למצב שינה. בזמן ניפוי הבאגים אפשר גם להשאיר את המסך פעיל.
2. העירו את הקורא, ודאו ש־Wi-Fi מחובר ושניפוי באגים אלחוטי פעיל, והתחברו ב־adb toolbox.

- Note Air3 C

- [הגדרות חשמל ושינה ב־BOOX](https://help.boox.com/653d4/bf180/f6bee)
- [מפרט המערכת הרשמי של BOOX](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### adb toolbox מופעלת מחדש בחזרה מההגדרות

Android 15, גרסת מערכת ישנה מ־FP5.VT2P.C.089.

1. פתחו ״הגדרות → מערכת → עדכון מערכת״ והתקינו FP5.VT2P.C.089 או גרסה חדשה יותר.
2. לאחר הפעלה מחדש של הטלפון, בצעו צימוד מחדש ב־adb toolbox.

- Fairphone 5

- [היסטוריית גרסאות Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### אי אפשר להתחבר ל־Wi-Fi בתדר 6 GHz לצורך ניפוי באגים אלחוטי

Fairphone 5 עם Android 15 המקורי וגרסת מערכת ישנה מ־FP5.VT31.C.114. הבעיה תוקנה ב־FP5.VT31.C.114.

1. חברו תחילה את שני המכשירים לאותה רשת Wi-Fi מהימנה בתדר 2.4 GHz או 5 GHz ובצעו צימוד מחדש.
2. לשימוש ב־6 GHz, פתחו ״הגדרות → מערכת → עדכון מערכת״ והתקינו FP5.VT31.C.114 או גרסה חדשה יותר.

- [תיקון Wi-Fi בתדר 6 GHz ב־Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### ניפוי באגים ב־USB פעיל אך הטלפון רק נטען

/e/OS 4.2, כשהגבלת USB ב־Trust מוגדרת לדחות תמיד חיבורי USB.

1. בדקו את ״הגבלת USB״ (Restrict USB) תחת ״הגדרות → אבטחה ופרטיות → הגדרות אבטחה ופרטיות נוספות → Trust״.
2. בטלפון שלכם אפשר זמנית להתיר USB רק כשהמכשיר לא נעול. בטלו נעילה ובדקו אם המחשב מזהה אותו. בסיום ניפוי הבאגים החזירו את ההגדרה המקורית.

- Fairphone 5

- [גרסאות /e/OS נתמכות ב־Fairphone 5](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### נבחרה העברת קבצים, אבל לא מופיעה בקשת הרשאה לניפוי באגים ב־USB

Android 15.

1. פתחו ״אפשרויות למפתחים → תצורת USB כברירת מחדל״ ובחרו ללא העברת נתונים.
2. השאירו את הטלפון לא נעול. כשמתבקשת הרשאת ניפוי באגים ב־USB, ודאו שזה המחשב שלכם ואשרו.

- Fairphone 6（The Fairphone Gen. 6）

- [גרסאות Android נתמכות ב־Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### התראת הצימוד נעלמה אחרי ניקוי זיכרון

גרסת au, Android 16.

1. פתחו מחדש את adb toolbox והתחילו צימוד שוב.
2. אל תפעילו ״メモリクリーナー״ (מנקה הזיכרון) לפני הזנת קוד הצימוד.

- arrows We2

- [מדריך המשתמש של arrows We2](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### הטלפון נשאר במסך Fastboot mode ו־ADB אינו מזהה אותו

1. בחרו ״Start״ באמצעות מקשי עוצמת הקול ואשרו בלחיצה על מקש ההפעלה.
2. לאחר כניסה ל־Android וביטול הנעילה, בדקו מחדש את מתג ניפוי הבאגים והתחברו.

- [תיעוד מצב Fastboot ב־Android](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### התראת הצימוד חסרה במצב חיסכון קיצוני בסוללה

Pixel 3 ואילך שתומך במצב חיסכון קיצוני בסוללה.

1. פתחו ״הגדרות → סוללה → חיסכון בסוללה → חיסכון קיצוני בסוללה״.
2. בחרו ב־adb toolbox ברשימת האפליקציות שמותר להן להמשיך לפעול, ואז התחילו צימוד.

- [הגדרות חיסכון קיצוני בסוללה ב־Pixel](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### המקלדת נעלמת מיד אחרי לחיצה על התראת הצימוד

הטלפון מריץ Android 14 ומותקנת בו Edge Gestures.

1. השהו את Edge Gestures, הרחיבו את התראת הצימוד של adb toolbox ולחצו על שדה ההזנה כדי להזין קוד בן שש ספרות.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### הצימוד נכשל לאחר הזנת קוד בחיבור Wi-Fi 7

Android 15, כש־Wi-Fi 7 משתמש יחד בתדרי 5 GHz ו־6 GHz.

1. חברו את הטלפון לרשת 2.4 GHz מהימנה באותו נתב. אם מצמדים ממכשיר אחר, חברו גם אותו לאותה רשת.
2. פתחו בטלפון חלון צימוד חדש והשתמשו בקוד החדש בן שש הספרות.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### הטלפון מוצג כמצומד אך בפועל אינו מתחבר

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. בדקו את מספר הגרסה תחת ״הגדרות → מידע על הטלפון״.
2. אם זו הגרסה המצוינת, התקינו תחילה עדכון מערכת זמין ובצעו צימוד מחדש.

- [הערות הגרסה של Android 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### ניפוי הבאגים מתנתק אחרי לחיצה על כפתור ה־Wi-Fi בהגדרות המהירות

Android 17 (CP3A.261005.005). גם כשמתג ה־Wi-Fi עדיין פעיל, ייתכן שהטלפון כבר התנתק מהרשת הקודמת.

1. לחצו לחיצה ארוכה על כפתור ה־Wi-Fi בהגדרות המהירות כדי לפתוח את רשימת הרשתות.
2. התחברו מחדש לרשת ה־Wi-Fi המהימנה ששימשה לניפוי באגים. אחרי שמופיע ״מחובר״, חזרו לניפוי באגים אלחוטי לבדיקת הכתובת.

- Google Pixel 10a

- [הגדרות חיבור Wi-Fi ב־Pixel](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### האפליקציות או הקבצים המקוריים חסרים במצב תיקון

Pixel שתומך במצב תיקון, עם עדכון Android 14 מדצמבר 2023 או חדש יותר.

1. לאחר התיקון, על הבעלים לצאת ממצב התיקון דרך ״הגדרות → מערכת → מצב תיקון״ ולאמת זהות לפי ההנחיות.
2. המתינו להפעלה מחדש ופתחו adb toolbox כדי לבדוק את האפליקציות או הקבצים המקוריים.

- [תיעוד מצב תיקון ב־Pixel](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### אי אפשר להתקין APK של 32 סיביות

שני דגמי Pixel האלה תומכים רק באפליקציות 64 סיביות, החל מ־Android 13 שהותקן במפעל. התקנת APK של 32 סיביות עשויה להחזיר INSTALL_FAILED_NO_MATCHING_ABIS.

1. בקשו ממפרסם האפליקציה גרסת 64 סיביות והתקינו אותה.

- Google Pixel 7
- Google Pixel 7 Pro

- [תאימות אפליקציות 64 סיביות ב־Android](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### המחשב אינו מזהה את הטלפון ומופיעה אזהרה על נוזלים או לכלוך ביציאת USB

1. נתקו את כבל ה־USB. אם היציאה לחה, כבו את הטלפון והניחו לה להתייבש בטמפרטורת החדר.
2. חברו שוב למחשב רק לאחר שהמערכת מודיעה שאפשר להשתמש ביציאת ה־USB.

- [פתרון בעיות באזהרות יציאת USB ב־Pixel](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### אי אפשר ליצור חיבור USB חדש כשהמסך נעול

Android 16 ואילך, כשהגנת USB בהגנה המתקדמת פעילה.

1. בטלו את נעילת הטלפון ואז חברו אותו למחשב שלכם.

- [דגמי Pixel ומועדי ההשקה שלהם](https://support.google.com/pixelphone/answer/15738422)
- [גרסאות Android שתומכות בהגנת USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [הגנת USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### אין מספר Build שאפשר ללחוץ עליו במידע על הטלפון

מערכת Android 11 המקורית של Hisense.

1. פתחו ״הגדרות → מידע על הטלפון״ ולחצו ברצף על ״גרסת הליבה״ עד שמופיעה הודעה שמצב המפתח הופעל.
2. חזרו להגדרות ופתחו אפשרויות למפתחים כדי למצוא את מתג ניפוי הבאגים.

- Hisense A9（HLTE556N）


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### אפשרויות המפתחים חסרות כשהמכשיר מוגדר לשימוש של ילד

Magic UI 4–6 או MagicOS 7–11, כאשר מצב קטינים מופעל באיזון השימוש בטלפון או בטאבלט.

1. פתחו בהגדרות את איזון השימוש בטלפון או בטאבלט ובדקו אם מצב קטינים פעיל.
2. בררו עם ההורה אם מותר להפעיל ניפוי באגים. אם צריך להשאיר את ההגנה פעילה, השתמשו במכשיר אחר שבו ניפוי באגים מותר.

- [מגבלות ADB וגרסאות מערכת במצב קטינים של HONOR](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [מגבלות מכשיר ב־HONOR Digital Balance](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### ניפוי באגים אלחוטי חסר באפשרויות המפתחים

HONOR 50 עם Magic UI 5.0, או HONOR X30 עם Magic UI 6.1 (Android 12).

1. בדקו את גרסת המערכת תחת ״הגדרות → מידע על הטלפון״. ב־HONOR 50 אפשר לבדוק תחת ״מערכת ועדכונים → עדכון תוכנה״ אם זמין עדכון ל־MagicOS 7.0 או לגרסה חדשה יותר.
2. אם המתג עדיין חסר אחרי העדכון, אפשר [להפעיל ניפוי באגים אלחוטי באמצעות מחשב](open-wireless-debugging.md).

- HONOR 50 5G (HONOR 50)
- HONOR X30


<a id="honor-70-wireless-auth-retry"></a>

##### המכשיר כבר מצומד אך החיבור הראשון אינו מורשה

Android 14, בחיבור לכתובת שנמצאה אוטומטית.

1. ודאו שהרשומה עדיין מופיעה במכשירים המצומדים. חזרו לעמוד ניפוי הבאגים האלחוטי ורשמו את כתובת ה־IP ויציאת החיבור הנוכחיות.
2. הזינו ב־adb toolbox את הכתובת והיציאה ידנית. אם הניסיון הראשון אינו מורשה, נסו שוב עם אותם פרטים.
3. אם עדיין אין חיבור, אפשר [להפעיל ניפוי באגים אלחוטי במחשב](open-wireless-debugging.md) ולהשתמש ביציאה קבועה.

- HONOR 70 (FNE-AN00)


<a id="honor-stay-connected-while-asleep"></a>

##### החיבור וגם Wi-Fi מתנתקים כשהמסך כבה

Magic UI 4 עד 6 או MagicOS 7 עד 11, עם אפשרות לשמור תמיד על חיבור הרשת במצב שינה.

1. חפשו בהגדרות את האפשרות לשמירת חיבור הרשת תמיד במצב שינה, הפעילו אותה והתחברו שוב ב־adb toolbox.

- [הגדרות וגרסאות מערכת לניתוקי Wi-Fi ב־HONOR](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [תיעוד HONOR לשמירת חיבור רשת בשינה](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### המערכת סוגרת את האפליקציה כשהמסך כבה או כשהיא ברקע

ב־MagicOS קיימת הגדרת ניהול הפעלת אפליקציות ו־adb toolbox עדיין מנוהלת אוטומטית.

1. חפשו ניהול הפעלת אפליקציות בהגדרות, מצאו את adb toolbox וכבו את הניהול האוטומטי שלה.
2. התירו פעילות ברקע. פתחו מחדש את adb toolbox ובדקו שוב לאחר נעילת המסך.

- [הוראות HONOR לפעילות אפליקציות ברקע](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### ניפוי באגים אלחוטי מוצג כפעיל אחרי הפעלה מחדש אך אין חיבור

MagicOS 11 (Android 17).

1. בטלו את נעילת הטלפון והתחברו לרשת ה־Wi-Fi המהימנה ששימשה לניפוי באגים.
2. פתחו ניפוי באגים אלחוטי באפשרויות המפתחים וכבו והפעילו שוב את המתג. חזרו ל־adb toolbox והתחברו עם הכתובת והיציאה שמוצגות כעת בעמוד.

- HONOR Magic8 Pro（BKQ-N49）

- [דגם ועדכונים של HONOR Magic8 Pro](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### הנתונים המקוריים אינם מופיעים במצב תיקון

בגרסאות Magic UI או MagicOS שתומכות במצב תיקון, הנתונים האישיים של הבעלים מוסתרים בזמן התיקון.

1. לאחר התיקון, על הבעלים לפתוח ״My HONOR → שירות → עוד → תיקון מכשיר → מצב תיקון״.
2. גבו תחילה קבצים חדשים שנוצרו בזמן התיקון אם ברצונכם לשמור אותם. כבו מצב תיקון, הזינו סיסמת נעילת מסך והתחברו מחדש ב־adb toolbox.

- [נתיב יציאה וגרסאות נתמכות במצב תיקון של HONOR](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [כיצד מצב תיקון ב־HONOR מגן על נתונים אישיים](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB מחובר, אבל לא מופיעה בטלפון בקשת הרשאה לניפוי באגים

MagicOS 7.0, כשה־USB מוגדר לטעינה בלבד.

1. ודאו שניפוי באגים ב־USB פעיל. אם ״מקור שמע״ מופיע תחת ״אפשרויות למפתחים → בחירת תצורת USB״, אפשר לבחור בו באופן זמני.
2. כשמופיעה בקשת הרשאה לניפוי באגים, ודאו שזה המחשב שלכם ולחצו על ״אפשר״. לאחר מכן בדקו את רשימת המכשירים. בסיום ניפוי הבאגים אפשר לחזור למצב חיבור ה־USB המקורי.

- HONOR 80 GT (AGT-AN00)


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### ניפוי באגים ב־USB נכבה ביציאה מאפשרויות המפתחים או לאחר זמן ללא שימוש

1. חזרו לאפשרויות המפתחים והתירו ניפוי באגים של ADB במצב טעינה בלבד.
2. הפעילו שוב ניפוי באגים ב־USB ובדקו אם המחשב מזהה את הטלפון.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### ניפוי באגים אלחוטי חסר באפשרויות המפתחים

חלק מגרסאות EMUI 10–13, EMUI 15.0 ו־HarmonyOS 2–4, וכן EMUI 14.2 ב־Mate X3.

1. פתחו ״הגדרות → מידע על הטלפון״, רשמו את מספר הגרסה המלא והשוו אותו לתיעוד Huawei שבהמשך.
2. אם אין בגרסה זו מתג לצימוד אלחוטי, Huawei ממליצה לחבר למחשב בכבל USB לצורך ניפוי באגים.

- [גרסאות Huawei ללא מתג ניפוי באגים אלחוטי](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [מידע על EMUI 14.2 ב־Huawei Mate X3](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### אי אפשר לפתוח אפשרויות למפתחים או ניפוי באגים ב־USB במצב קטינים

מצב קטינים באיזון השימוש בטלפון מופעל בטלפון או בטאבלט Huawei.

1. בקשו מההורה לבדוק אם ניפוי באגים מותר במכשיר הזה.

- [בדיקת מתג ניפוי הבאגים ב־USB ב־Huawei](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### אין קוד צימוד אלחוטי של Android ב־HarmonyOS NEXT

adb toolbox אינה יכולה להתחבר ב־ADB לטלפונים שמריצים HarmonyOS NEXT. הם משתמשים בניפוי באגים באמצעות HDC.

1. בדקו תחילה את גרסת המערכת תחת ״הגדרות → מידע על הטלפון״.
2. אם אין תגובה ללחיצה על אפשרויות המפתחים בתוך 卓易通 וגם אין קוד צימוד בן שש ספרות, השתמשו במכשיר Android אחר שתומך ב־ADB.

- [דגם וגרסת מערכת](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [דגם וגרסת מוצר](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [באילו מערכות משתמשים ב־ADB ובאילו ב־HDC](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [תיעוד ניפוי באגים ב־HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [תיעוד Huawei על אפליקציות תואמות HarmonyOS](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### חיפוש הצימוד נעצר במעבר להגדרות

EMUI 9.0 ואילך, כשקיים ניהול הפעלת אפליקציות במנהל הטלפון.

1. פתחו ״מנהל הטלפון → ניהול הפעלת אפליקציות״ ומצאו את adb toolbox.
2. עברו לניהול ידני, התירו פעילות ברקע וחזרו ל־adb toolbox לצימוד.

- [הגדרות פעילות ברקע ב־Huawei](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### מעבר אוטומטי לנתונים סלולריים כשאות Wi-Fi חלש מנתק את ניפוי הבאגים

קיימת בהגדרות הטלפון אפשרות Wi-Fi+.

1. פתחו אפשרויות נוספות תחת ״הגדרות → Wi-Fi״ ומצאו את ״Wi-Fi+״.
2. כבו זמנית Wi-Fi+ והתחברו מחדש לרשת המהימנה ששימשה לניפוי באגים. לחיבור מחדש ראו [שינוי Wi-Fi או הפעלה מחדש](#adb-reconnect-after-network).

- [תיעוד Huawei ל־Wi-Fi+](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### אפשרויות המפתחים זמינות אך האפליקציות והקבצים נעלמו

טלפון או טאבלט Huawei נמצא במצב תיקון. ההגדרה קיימת בחלק מהטלפונים עם EMUI 12 עד 15.

1. לאחר התיקון, על הבעלים לפתוח את התראת מצב התיקון ולבחור בסגירה. אפשר גם דרך ״My HUAWEI → שירות → שירותים מהירים → עוד → מצב תיקון״.
2. אם רוצים לשמור קבצים שנוצרו במהלך התיקון, גבו אותם לפני היציאה. הזינו את סיסמת נעילת המסך לפי ההנחיה, צאו ממצב התיקון והתחברו מחדש.

- [מגבלות אפליקציות וקבצים במצב תיקון של Huawei](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [גרסאות EMUI שתומכות במצב תיקון של Huawei](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite מתחברת אך כלי ADB במחשב אינו מזהה את הטלפון

מתאים לטלפון שכבר מחובר באמצעות HDB של HiSuite ושתומך בניפוי באגים ב־USB.

1. HDB של HiSuite וניפוי באגים ב־USB הם מתגים נפרדים. הפעילו ניפוי באגים ב־USB באפשרויות המפתחים בטלפון.
2. כשמופיעה הבקשה לאפשר ניפוי באגים ב־USB, ודאו שזה המחשב המהימן שלכם ולחצו על ״אפשר״.

- [תיעוד Huawei לחיבורי HDB ו־ADB ב־HiSuite](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### ADB אינו זמין במצב טעינה בלבד

הטלפון משתמש ב־EMUI או HarmonyOS 4.x שתומכים ב־ADB. חפשו באפשרויות המפתחים מתג שמתיר ניפוי באגים של ADB בטעינה בלבד.

1. באפשרויות המפתחים התירו ניפוי באגים של ADB במצב טעינה בלבד.
2. ודאו שניפוי באגים ב־USB פעיל.

- [דגם וגרסת מערכת](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [ניפוי באגים ב־ADB במצב טעינה בלבד](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### בהתקנת APK ראשונה דרך ADB הטלפון מציג בקשת התקנה דרך USB

XOS 16 (Android 16).

1. קראו את הבקשה בטלפון היעד וודאו שזו ההתקנה שזה עתה יזמתם.
2. אם מקור החבילה מהימן, אשרו בטלפון וחזרו ל־adb toolbox לבדיקת התוצאה.

- Infinix HOT 60 Pro+（X6886）

- [זמינות עדכון XOS 16 ל־Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB מחובר אך התקנת APK נדחית

דגם X678B עם Android 14.

1. בדקו תחילה אם האפליקציה זמינה בחנות.
2. אם האפליקציה זמינה רק כ־APK, ודאו שהקובץ הגיע מהמפרסם ופתחו אותו במנהל הקבצים בטלפון היעד. אם עדיין נחסם, קראו את ההודעה ושאלו את המפרסם איזו גרסה מתאימה.

- Infinix NOTE 30 Pro（X678B）


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### האפליקציה מפסיקה לחפש שירות צימוד במעבר להגדרות

אם החיפוש נפסק במעבר להגדרות, חפשו בהגדרות הסוללה ניהול צריכת חשמל ברקע או צריכת חשמל גבוהה ברקע. ההגדרה קיימת גם בחלק ממכשירי OriginOS 6.

1. פתחו בהגדרות הסוללה ניהול צריכת חשמל ברקע או צריכת חשמל גבוהה ברקע, מצאו את adb toolbox, התירו פעילות ברקע ובצעו צימוד מחדש.


<a id="iqoo-usb-simulated-touch"></a>

##### USB מחובר אך הדמיית לחיצות אינה מגיבה

בחלק ממכשירי OriginOS או Funtouch OS קיימת אפשרות להדמיית לחיצות ב־USB באפשרויות המפתחים.

1. הפעילו הדמיית לחיצות ב־USB באפשרויות המפתחים ונסו ללחוץ שוב.
2. בסיום ניפוי הבאגים החזירו את המתג למצבו המקורי.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### אפשרויות המפתחים או ניפוי באגים ב־USB חסומים בטלפון מנוהל

בטלפון שמנוהל באמצעות Kyocera Device Control 6.0, מנהל המערכת יכול להשבית את אפשרויות המפתחים או את ניפוי הבאגים ב־USB. גם DuraForce EX עם Android 13 עד 15 עשוי להיות מושפע.

1. אם כל אפשרויות המפתחים חסומות, בקשו מהמנהל לבדוק ב־Device Control את השבתת פונקציות ניפוי הבאגים (デバッグ機能の無効化).
2. אם רק מתג ניפוי הבאגים ב־USB חסום, בקשו ממנהל המערכת לבדוק בהגבלות USB את האפשרות להשבתת ניפוי באגים ב־USB (USB デバッグの無効化).

- [מכשירים ומערכות נתמכים ב־Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [מדיניות ניפוי באגים ב־Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### המחשב אינו מזהה את הטאבלט כששתי יציאות USB-C בשימוש

אם אביזרים או כבלים מחוברים לשתי היציאות, הטאבלט נותן עדיפות ליציאה הצדדית במהירות 10 Gbps.

1. נתקו את האביזר מהיציאה האחרת והשאירו רק את הכבל למחשב.
2. אם המחשב מחובר ליציאה התחתונה, העבירו ליציאה הצדדית של 10 Gbps ובדקו אם הטאבלט מזוהה.

- Lenovo Legion Tab（TB320FC）

- [תרשים יציאות USB-C וסדר עדיפויות ב־Lenovo Legion Tab](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### טלפון Flyme מחובר אך הפעולות נכשלות עקב הרשאות

בדקו אם קיימת הגנת תשלומים של Flyme באפשרויות המפתחים.

1. אם וידאתם שהגנת התשלומים של Flyme חוסמת את הפעולה, רשמו את מצב המתג וכבו זמנית. הגנת התשלומים תושהה בזמן הכיבוי.
2. התחברו מחדש וחזרו על הפעולה שנחסמה. בסיום ניפוי הבאגים החזירו את המתג למצבו המקורי.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### מצב מפתח פעיל אך מתג ניפוי הבאגים ב־USB חסר

Android 11, גרסת מערכת MAS_EPD305_L81B804_T44_V09.

1. פתחו בקורא את ״הגדרות → ניהול אפליקציות״ והפעילו שם ניפוי באגים ב־USB.
2. בדקו אם המכשיר מופיע במחשב. אם לא, ראו [ניפוי באגים ב־USB נותק](#usb-debugging).

- Moaan InkPalm Plus


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### לאחר ניפוי באגים ב־USB והפעלה מחדש, ניפוי באגים אלחוטי מציג IP ללא יציאה

Android 15, לאחר שימוש בניפוי באגים ב־USB והפעלה מחדש של הטלפון.

1. באפשרויות המפתחים בטלפון היעד כבו והפעילו שוב ניפוי באגים אלחוטי.
2. המתינו שיופיעו גם כתובת IP וגם יציאה, וחזרו ל־adb toolbox לחיבור באמצעות היציאה החדשה.

- motorola edge 40 neo

- [מדריך Android 15 ל־motorola edge 40 neo](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### אין התראת צימוד באפליקציה שבתיקייה המאובטחת

ב־Android 13, 14 או 16, אם adb toolbox מותקנת בתיקייה המאובטחת של Moto Secure, בדקו אם התיקייה מסתירה התראות.

1. אפשר לבצע צימוד ישירות מ־adb toolbox שמחוץ לתיקייה המאובטחת.
2. לצימוד מתוך התיקייה, בטלו תחילה את נעילתה ופתחו את מנהל ההתראות בתפריט. בגרסאות חדשות לחצו קודם על הגדרות נוספות. התירו הצגת התראות ובצעו צימוד.

- [תיעוד התראות Moto Secure ב־Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [תיעוד התראות Moto Secure ב־Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [תיעוד התראות Moto Secure ב־Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### התראת הצימוד חסרה כש־Moto Unplugged פעיל

ב־Android 14 ו־16, Moto Unplugged מסתיר התראות מסרגל ההתראות.

1. סיימו את Moto Unplugged דרך ההגדרות המהירות או הווידג׳ט במסך הבית.
2. פתחו שוב את adb toolbox לצימוד, משכו את סרגל ההתראות וודאו שהתראת הצימוד מופיעה.

- [מדריך Moto Unplugged ל־Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [מדריך Moto Unplugged ל־Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### סמל adb toolbox אפור והתראת הצימוד נעלמה לאחר הפעלת חיסכון בסוללה

Android 16, עם Maximum battery saver (חיסכון מרבי בסוללה) פעיל.

1. פתחו הגדרות מהירות, לחצו לחיצה ארוכה על חיסכון בסוללה ועברו לחיסכון רגיל או כבו אותו זמנית.
2. המתינו שסמל adb toolbox יחזור למצב רגיל ופתחו את האפליקציה לצימוד.

- [חיסכון מרבי בסוללה ב־Motorola Android 16](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### החיבור תקין כשהמסך דולק ומתנתק כשהוא כבה

Android 16.

1. פתחו ״הגדרות → סוללה → מיטוב המתנה של אפליקציות״ ובחרו adb toolbox.
2. כבו את המיטוב האוטומטי של האפליקציה והגדירו את מיטוב השינה במצב המתנה (Standby sleep optimization) ל״ללא מיטוב״. כבו שוב את המסך ובדקו.

- moto g35 5G

- [הגדרות מיטוב המתנה ב־moto g35 5G](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### אי אפשר ללחוץ על התראת הצימוד בזמן שיתוף מסך

דגם CPH2451, מערכת OxygenOS 15.0.0.203.

1. סיימו תחילה את שיתוף המסך ונסו צימוד מחדש. אם אין התראה, ראו [קוד צימוד מופיע אך ההתראה חסרה](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### החיבור מתנתק לזמן קצר בנעילה או בביטול נעילה

Android 16, בחיבור ביציאה קבועה 5555.

1. המתינו שהמכשיר יחזור להיות מקוון והמשיכו בפעולה שהופסקה.
2. אם המכשיר עדיין לא מקוון, התחברו מחדש ב־adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### הרשאות ADB מוגבלות

OnePlus Nord CE5 עם OxygenOS 16.0.0 מחובר אך חסרות הרשאות, או ש־OnePlus 15 עם ColorOS 16.0.8.301(CN01B60P01) אינו מציג ניטור הרשאות.

1. פתחו את אפשרויות המפתחים ומצאו את המתג המתואר בהמשך. לפני השינוי, רשמו אם הוא פעיל או כבוי.
2. אם המתג נקרא ״ניטור הרשאות״, כבו אותו. אם הוא נקרא ״השבתת ניטור הרשאות״ או ״השבתת מיטוב המערכת״ (Disable system optimization), הפעילו אותו זמנית.
3. התחברו מחדש ב־adb toolbox ובדקו אם הפעולה שנחסמה זמינה. בסיום ניפוי הבאגים החזירו את המתג למצבו המקורי.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### העברת קבצים אפשרית אך המחשב אינו מזהה מכשיר לניפוי באגים ב־USB

OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) בטלפון ו־Windows 10 במחשב.

1. אם ״השבתת ניטור הרשאות״ מופיעה באפשרויות המפתחים, אפשר להפעיל אותה זמנית. הפעילו מחדש את הטלפון ובחרו ״העברת קבצים״ כמצב חיבור ה־USB.
2. בדקו את רשימת המכשירים. לאחר שהטלפון שוב מורשה להתחבר, החזירו את המתג ״השבתת ניטור הרשאות״ למצבו המקורי וודאו שהחיבור עדיין פעיל.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### אפשרויות המפתחים חסרות אחרי מיטוב במנהל הטלפון

1. פתחו ״הגדרות → מידע על המכשיר → גרסה״ ולחצו על מספר ה־Build שבע פעמים ברצף.
2. חזרו לאפשרויות המפתחים ובדקו שניפוי באגים אלחוטי פעיל.

- [תיעוד OPPO לאפשרויות למפתחים](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### הטלפון מחובר ל־Wi-Fi אך רק adb toolbox אינה מתחברת למכשיר אחר

ColorOS 7 ואילך, כשהמערכת מאפשרת הרשאות רשת נפרדות לכל אפליקציה.

1. פתחו בהגדרות את ״רשת סלולרית״ או ״כרטיס SIM ונתונים סלולריים״, ואז את ״ניהול צריכת נתונים → הרשאות רשת״.
2. מצאו את adb toolbox והתירו שימוש ב־Wi-Fi. אם אין מכשירים בחיפוש, ראו [חיפוש שירות הצימוד אינו מסתיים](#pairing-service-search).

- [הגדרות הרשאות רשת ב־OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### TCP/IP עלול להפסיק לעבוד אחרי ניתוק או כיבוי המסך

בחלק מטלפוני OPPO, יציאת TCP/IP עלולה להפסיק לעבוד אחרי ניתוק החיבור או כיבוי המסך. אם לא מצליחים להתחבר מחדש, הפעילו שוב את TCP/IP.

1. חברו את הטלפון למחשב בכבל USB והפעילו שוב את TCP/IP לפי המדריך [הפעלת ניפוי באגים אלחוטי באמצעות מחשב](open-wireless-debugging.md).
2. חזרו ל־adb toolbox והתחברו שוב למכשיר.


<a id="oppo-adb-permissions"></a>

##### הרשאות ADB מוגבלות

אם הפעולה נכשלת עקב הרשאות, חפשו ניטור הרשאות באפשרויות המפתחים.

1. רשמו את מצב המתג המקורי. אם שמו ניטור הרשאות, כבו אותו; אם שמו השבתת ניטור הרשאות, הפעילו אותו.
2. התחברו מחדש וחזרו על הפעולה שנחסמה. בסיום ניפוי הבאגים החזירו את המתג למצבו המקורי.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### אפשרויות המפתחים נעלמו אחרי סריקת מנהל הטלפון

1. פתחו מידע על הטלפון ולחצו ברצף על גרסת OS או MIUI.
2. חזרו להגדרות נוספות, פתחו אפשרויות למפתחים ובדקו ניפוי באגים ב־USB.
3. הפעילו סריקה או מיטוב במנהל הטלפון רק לאחר סיום ניפוי הבאגים.

- [אפשרויות המפתחים נעלמו אחרי מיטוב במנהל הטלפון](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### הצימוד נכשל מיד לאחר הזנת הקוד

בדקו אם בניהול ההתראות של MIUI קיימות הגדרות תצוגת התראות.

1. פתחו ״ניהול התראות → הגדרות תצוגת התראות״ ובחרו בסגנון המקורי של המערכת.
2. פתחו שוב את חלון קוד הצימוד והזינו בהתראה את הקוד החדש בן שש הספרות.
3. כשמופיעה רשומה חדשה במכשירים המצומדים תחת ניפוי באגים אלחוטי, התחברו באמצעות adb toolbox.


<a id="poco-adb-permissions"></a>

##### הטלפון מחובר אך הפעולה נכשלת עקב הרשאות

בדקו אם באפשרויות המפתחים קיימת אפשרות לניפוי באגים ב־USB (הגדרות אבטחה).

1. באפשרויות המפתחים הפעילו גם ניפוי באגים ב־USB וגם ניפוי באגים ב־USB (הגדרות אבטחה).
2. אם נדרש אימות חשבון או SIM, השלימו אותו לפי ההוראות במסך.
3. התחברו מחדש וחזרו על הפעולה שנחסמה. קבצים פרטיים של אפליקציות אחרות עדיין עשויים להיות לא נגישים.


<a id="poco-miui-debugging-account"></a>

##### בעת הפעלת מתג ניפוי הבאגים, הטלפון מבקש להיכנס לחשבון או להכניס כרטיס SIM

ההודעה מופיעה בחלק ממכשירי MIUI או HyperOS בעת הפעלת ניפוי באגים ב־USB (הגדרות אבטחה) או התקנה דרך USB.

1. השאירו את הטלפון מחובר לרשת. לפי ההוראות במסך, היכנסו לחשבון Xiaomi שלכם או ודאו שכרטיס ה־SIM שלכם מזוהה.
2. חזרו לאפשרויות המפתחים ונסו שוב. אם עדיין מופיעה הגבלה זמנית, פנו לתמיכת Xiaomi.

- [מגבלות SIM בהתקנה דרך USB במכשירי Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

##### הטלפון מחובר אך הדמיית מקשים אינה מגיבה

Android 12, עם אפשרות לניפוי באגים ב־USB (הגדרות אבטחה) באפשרויות המפתחים.

1. הפעילו באפשרויות המפתחים ניפוי באגים ב־USB וניפוי באגים ב־USB (הגדרות אבטחה).
2. אם נדרש אישור חשבון או SIM, השלימו תחילה את האישור לפי ההנחיות בטלפון.
3. הפעילו מחדש את הטלפון, התחברו שוב ב־adb toolbox ובדקו אם המקשים מגיבים.

- POCO F3

- [הגדרות ניפוי באגים במכשיר בתיעוד Android הרשמי](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### ניפוי באגים אלחוטי מחובר אך עדיין חסרות הרשאות לפעולה

Android 13 (realme UI 4.0), עם אפשרות להשבתת ניטור הרשאות באפשרויות המפתחים.

1. גללו באפשרויות המפתחים לקבוצת האפליקציות והפעילו בתחתיתה השבתת ניטור הרשאות.
2. חזרו ל־adb toolbox ובצעו את הפעולה שנחסמה. בסיום ניפוי הבאגים החזירו את המתג למצבו המקורי.

- realme GT 2 Pro

- [תיעוד מערכת Android 13 ל־realme GT 2 Pro](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### אחרי עדכון, הטלפון רק נטען דרך USB ולא מציג בחירת מצב חיבור

REDMAGICOS10.0.6MR1_EU, כשניפוי באגים ב־USB פעיל אך המכשיר רק נטען.

1. שמרו את העבודה הפתוחה, כבו את הטלפון לחלוטין והפעילו אותו במקש ההפעלה.
2. אם הבעיה חוזרת, בדקו אם קיים עדכון מערכת.

- REDMAGIC 9S Pro（NX769J）

- [היסטוריית עדכונים רשמית של REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### המכשיר לא מתגלה כשהמסך כבוי, ומתגלה שוב כשהמסך נדלק

HyperOS OS4.0.5 (Android 16).

1. העירו את טלפון היעד ובדקו בעמוד הראשי של ניפוי הבאגים האלחוטי את כתובת ה־IP ואת יציאת החיבור הנוכחיות.
2. אם רשומת הצימוד המקורית קיימת, התחברו מחדש ב־adb toolbox עם הכתובת והיציאה האלה.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### הטלפון כבה בשעה קבועה ומנתק את ניפוי הבאגים

אם הניתוק מתרחש תמיד באותה שעה, בדקו אם מוגדר כיבוי מתוזמן בטלפון.

1. פתחו ״הגדרות → סוללה → תכונות נוספות → הפעלה וכיבוי מתוזמנים״ ובדקו את שעת הכיבוי.
2. דחו את הכיבוי לאחר סיום ניפוי הבאגים. אם הטלפון כבר כבה, הפעילו אותו, בטלו נעילה ובדקו ניפוי באגים אלחוטי לפני חיבור מחדש.

- REDMI Note 13 Pro 5G

- [בדיקת הפעלה וכיבוי אוטומטיים ב־REDMI Note 13 Pro 5G](https://www.mi.com/global/support/faq/details/KA-569519/)

##### הטלפון מחובר אך הדמיית מקשים אינה מגיבה

Android 12, עם אפשרות לניפוי באגים ב־USB (הגדרות אבטחה) באפשרויות המפתחים.

1. הפעילו באפשרויות המפתחים ניפוי באגים ב־USB וניפוי באגים ב־USB (הגדרות אבטחה).
2. אם נדרש אישור חשבון או SIM, השלימו תחילה את האישור לפי ההנחיות בטלפון.
3. הפעילו מחדש את הטלפון, התחברו שוב ב־adb toolbox ובדקו אם המקשים מגיבים.

- Redmi K40

- [הגדרות ניפוי באגים במכשיר בתיעוד Android הרשמי](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### בעת הפעלת מתג ניפוי הבאגים, הטלפון מבקש להיכנס לחשבון או להכניס כרטיס SIM

ההודעה מופיעה בחלק ממכשירי MIUI או HyperOS בעת הפעלת ניפוי באגים ב־USB (הגדרות אבטחה) או התקנה דרך USB.

1. השאירו את הטלפון מחובר לרשת. לפי ההוראות במסך, היכנסו לחשבון Xiaomi שלכם או ודאו שכרטיס ה־SIM שלכם מזוהה.
2. חזרו לאפשרויות המפתחים ונסו שוב. אם עדיין מופיעה הגבלה זמנית, פנו לתמיכת Xiaomi.

- [מגבלות SIM בהתקנה דרך USB במכשירי Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### כל אפשרויות המפתחים חסומות

טלפון Samsung שמנוהל בידי ארגון, עם Android 11 ואילך.

1. בקשו ממנהל המערכת לבדוק אם Knox Guard השבית ADB ומצב מפתח.

- [מדיניות ניפוי באגים ב־Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### ניפוי באגים אינו זמין כשהחוסם האוטומטי פעיל

One UI 6.0 ואילך. גם ב־Galaxy S23 Ultra, אם שני מתגי ניפוי הבאגים מושבתים יחד, בדקו תחילה את החוסם האוטומטי.

1. פתחו ״הגדרות → אבטחה ופרטיות → חוסם אוטומטי״ ובדקו אם הוא פעיל.
2. ודאו שזה המכשיר שלכם ושהמכשירים והרשת סביבכם מהימנים, ואז כבו זמנית את החוסם האוטומטי. הפעילו את מתגי ניפוי הבאגים הנחוצים באפשרויות המפתחים. בסיום הפעילו שוב את ההגנה.
3. אם ניפוי הבאגים עבד ושוב נחסם, בדקו אם ״הפעלה אוטומטית״ פעילה. ב־One UI 8.5 ואילך, כשהאפשרות הזו פעילה, החוסם האוטומטי חוזר לפעול לאחר כ־30 דקות.
4. אם המכשיר מנוהל בידי חברה או בית ספר ואי אפשר לשנות את המתג, בקשו ממנהל המערכת לבדוק את הגדרות החוסם האוטומטי.

- [דגם וגרסת One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [דגם והודעות עדכון One UI](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [חוסם אוטומטי ומגבלות USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [כלל ההפעלה מחדש אחרי 30 דקות בחוסם האוטומטי של Samsung](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [מדיניות חוסם אוטומטי במכשירים ארגוניים של Samsung](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### קוד צימוד מופיע בטלפון אך שדה ההזנה חסר בהתראה

1. פתחו ״הגדרות → התראות → הגדרות מתקדמות״ והפעילו ניהול קטגוריות התראות לכל אפליקציה.
2. פתחו ״הגדרות → אפליקציות → adb toolbox → התראות → קטגוריות התראות״ והפעילו גילוי צימוד אלחוטי. נסו צימוד מחדש. אם ההתראה עדיין חסרה, ראו [קוד צימוד מופיע אך אין התראה](#pairing-notification-missing).

- [הגדרות קטגוריות התראות לאפליקציות ב־Samsung](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### adb toolbox בתיקייה המאובטחת אינה מקבלת התראות צימוד

adb toolbox מותקנת בתיקייה המאובטחת של Samsung.

1. פתחו ״תיקייה מאובטחת → אפשרויות נוספות → הגדרות → התראות → התראות אפליקציות״ וודאו שהתראות adb toolbox מותרות.
2. אם ההתראות חסרות רק כשהתיקייה נעולה, בטלו את נעילתה ופתחו את adb toolbox שבתוכה לצימוד מחדש.

- [בדיקת התראות בתיקייה המאובטחת של Samsung](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### התראת הצימוד מוסתרת גם בלוח ההתראות במצב נא לא להפריע

נבחרה הסתרת הכול או הסתרה מלוח ההתראות בהגדרות נא לא להפריע.

1. לחצו לחיצה ארוכה על ״נא לא להפריע״ בהגדרות המהירות. תחת האפשרויות המותרות בזמן ״נא לא להפריע״, פתחו את התראות האפליקציות.
2. הוסיפו את adb toolbox לאפליקציות שמותר להן להציג התראות והתחילו צימוד.

- [הגדרות התראות בנא לא להפריע ב־Samsung](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### adb toolbox מפסיקה לחפש במעבר להגדרות

1. פתחו ״הגדרות → סוללה → מגבלות שימוש ברקע → אפליקציות בשינה עמוקה״.
2. אם adb toolbox מופיעה ברשימה, הוציאו אותה מהרשימה ופתחו את האפליקציה לצימוד. אם החיפוש עדיין נכשל, ראו [חיפוש שירות הצימוד אינו מסתיים](#pairing-service-search).

- [הגדרות אפליקציות בשינה עמוקה ב־Samsung](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### הטלפון מופעל מחדש כשהוא לא בשימוש ומנתק ניפוי באגים

אם הטלפון מופעל מחדש מעצמו, בדקו תחת ״טיפול במכשיר״ אם האפשרות להפעלה מחדש לפי הצורך או להפעלה מחדש לפי לוח זמנים פעילה.

1. בדקו תחת ״הגדרות → טיפול במכשיר → מיטוב אוטומטי → הפעלה מחדש אוטומטית״.
2. בזמן ניפוי באגים אפשר לכבות זמנית הפעלה מחדש לפי הצורך או לדחות את השעה המתוזמנת.
3. אם הטלפון כבר הופעל מחדש, בטלו נעילה, בדקו ניפוי באגים אלחוטי והתחברו שוב.

- [תיעוד Samsung למיטוב ולהפעלה מחדש אוטומטיים](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### ניפוי הבאגים מתנתק לאחר הזנת PIN לנעילת המסך

Android 16, בחיבור USB או Wi-Fi עם יציאה קבועה.

1. בטלו את נעילת הטלפון, המתינו שיופיע מסך הבית והתחברו ב־adb toolbox.
2. כשהמכשיר חוזר להיות מקוון, המשיכו בפעולה שהופסקה.

- Samsung Galaxy S21 FE 5G（SM-G990B）

- [דגם ומדריך Android 16 ל־Samsung Galaxy S21 FE](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### האפליקציות או הקבצים המקוריים חסרים במצב תחזוקה

One UI 5 ואילך.

1. לאחר התיקון, על הבעלים לבחור יציאה והפעלה מחדש תחת ״הגדרות → טיפול במכשיר → מצב תחזוקה״ ולאמת זהות לפי ההנחיה.
2. לאחר ההפעלה מחדש חזרו לחשבון שלכם ופתחו adb toolbox לבדיקת האפליקציות או הקבצים המקוריים.

- [תיעוד Samsung למצב תחזוקה](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### קבצים שנשמרו באפליקציית צ׳אט משוכפלת אינם מופיעים ב־adb toolbox

ב־Galaxy Note10+ עם Android 11, קבצים שהורדו דרך Dual Messenger נשמרים בנפרד.

1. בטלפון פתחו ״הקבצים שלי → אחסון פנימי → DualApp → DCIM״ ואת תיקיית אפליקציית הצ׳אט.
2. אם אפליקציית ״הקבצים שלי״ מאפשרת להעתיק או לשתף את הקבצים, שמרו אותם בתיקייה רגילה כגון Download בחשבון הבעלים, ואז חזרו ל־adb toolbox כדי לראות אותם.

- Samsung Galaxy Note10+

- [תיעוד Samsung ל־Dual Messenger](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### אי אפשר לצלם מסך בכמה אפליקציות במכשיר Samsung שמנוהל בידי חברה או בית ספר

Android 8 ואילך, עם Knox Manage וכאשר המנהל השבית הרשאת צילום מסך.

1. פתחו כמה עמודים רגילים בטלפון או בפרופיל העבודה ונסו צילום מסך באמצעות הכלי המובנה בטלפון.
2. אם הטלפון מציין שהמנהל הגביל צילום מסך, בקשו ממנו לבדוק את הרשאת הצילום ב־Knox Manage.

- [הרשאת צילום מסך ב־Samsung Knox Manage](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### החיבור מתנתק כשמחברים את הטלפון למחשב או משנים את מצב חיבור ה־USB

Galaxy S20 עם One UI 5.1 ו־Android 13 בחיבור למחשב, או Galaxy S23 עם One UI 9 ו־Android 17 במעבר להעברת קבצים ב־USB.

1. המתינו שהטלפון יופיע שוב ברשימת המכשירים.
2. לאחר חיבור מחדש המשיכו בפעולה שהופסקה.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [תיעוד גרסת מערכת Samsung One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### DeX נסגר כשמחברים את הטלפון למחשב לניפוי באגים בזמן שימוש ב־DeX Station

הטלפון מפעיל DeX באמצעות תחנת העגינה DeX Station.

1. כדי להמשיך להשתמש ב־DeX, חברו את הטלפון ואת המכשיר שממנו מבצעים את ניפוי הבאגים לאותה רשת מהימנה.
2. אם הטלפון תומך בניפוי באגים אלחוטי, אפשר להמשיך באמצעות חיבור אלחוטי.

- [תיעוד ניפוי באגים ב־Samsung DeX Station](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### לאחר שעה של נעילת מסך, חיבור למחשב מאפשר רק טעינה

One UI 7, עם חסימת חיבורי USB בעת נעילה. אחרי שעה של מסך נעול, התקני USB חדשים מוגבלים.

1. אם המערכת מבקשת לבטל נעילה ולחבר מחדש, בטלו תחילה את הנעילה.
2. חברו שוב למחשב ובדקו אם ניפוי באגים ב־USB חזר לפעול.

- [מגבלות USB במסך נעול ב־Samsung One UI 7](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### שירות הצימוד אינו מתגלה במצב חיסכון בסוללה

כאשר ״長エネスイッチ״ פעיל.

1. כבו זמנית ״長エネスイッチ״ והישארו מחוברים לאותה רשת Wi-Fi.
2. חזרו ל־adb toolbox ובצעו צימוד שוב.

- AQUOS sense8

- [הגדרות חיסכון בסוללה ב־AQUOS sense8](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### הטלפון כבה אוטומטית זמן מה אחרי שמוציאים אותו מתחנת הטעינה

Android 14, כאשר חיסכון בחשמל ב־USB מוגדר לכיבוי אוטומטי אחרי ניתוק מהחשמל.

1. הפעילו את הטלפון ובטלו את הנעילה. פתחו ״הגדרות → סוללה״ ומצאו את ״חיסכון בחשמל ב־USB״ (USB Power Saving).
2. בדקו את ההגדרה לכיבוי אוטומטי לאחר ניתוק החשמל (Automatic power OFF). אם הגדרתם אותה בעצמכם, אפשר להאריך את זמן ההמתנה או לכבות אותה, ואז להתחבר ב־adb toolbox.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [תיעוד חיסכון בחשמל ב־USB ב־Sonim XP Pro](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [תיעוד חיסכון בחשמל ב־USB ב־Sonim XP Pro Thermal](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### שירות הצימוד אינו מתגלה במעבר להגדרות כש־STAMINA פעיל

ודאו ש־STAMINA פעיל ושהמערכת מאפשרת הגדרת צריכת סוללה ברקע לכל אפליקציה בנפרד.

1. פתחו ״הגדרות → אפליקציות → adb toolbox → שימוש בסוללה של האפליקציה״.
2. התירו שימוש ברקע, בחרו ללא הגבלה וחזרו ל־adb toolbox לצימוד.

- [תיעוד הגדרות Sony STAMINA](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [הגדרות השימוש בסוללה לאפליקציות במכשירי Sony](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### אחרי חיבור USB מופיע חלון לבחירת מצב החיבור

1. השאירו את מצב חיבור ה־USB הנוכחי וסגרו את החלון.
2. אם מופיעה גם בקשת הרשאה לניפוי באגים ב־USB, ודאו שזה המחשב שלכם ואשרו.
3. חזרו למחשב ובדקו אם הטלפון עדיין מופיע ברשימת המכשירים.

- [תיעוד חיבור USB ב־Xperia](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### מספר ה־Build חסר ולחיצה על אישור אינה פותחת אפשרויות למפתחים

Android 11, כאשר SVN מופיע בפרטי התוכנה.

1. בטלפון פתחו ״הגדרות → מידע על הטלפון → פרטי תוכנה״ והעבירו את הסמן ל־SVN.
2. לחצו ברצף על מקש הבחירה השמאלי שמתחת למסך עד שמופיעה הודעה שמצב המפתח הופעל. חזרו להגדרות ובדקו אם אפשרויות המפתחים מופיעות.

- TCL FLIP Go（4058W）

- [דגם ותמיכה רשמיים של TCL FLIP Go](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### חיפוש הצימוד נעצר כשהמסך כבה

Jelly 2 עם Android 11 ו־Jelly Star עם Android 13. אם שיניתם מיטוב סוללה והחיפוש עדיין נעצר בכיבוי המסך, בדקו את שתי ההגדרות הבאות.

1. פתחו ״הגדרות → DuraSpeed״ והתירו ל־adb toolbox לפעול ברקע.
2. פתחו ״הגדרות → סיוע חכם → App blocker״ וודאו שאינו חוסם את adb toolbox. בצעו צימוד מחדש.

- [תיעוד פעילות ברקע ב־Android 11](https://www.unihertz.com/products/jelly-2)
- [תיעוד פעילות ברקע ב־Android 13](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### החיפוש נעצר במעבר להגדרות או בכיבוי המסך

בהגדרות הסוללה של OriginOS קיים ניהול צריכת חשמל ברקע.

1. אם רק adb toolbox מפסיקה לחפש, בחרו בה תחת ״הגדרות → סוללה → ניהול צריכת חשמל ברקע״ והתירו צריכת חשמל גבוהה ברקע.
2. אם גם Wi-Fi מתנתק במצב שינה, כבו את המצב זמנית בהגדרות הסוללה. לאחר חזרה ל־Wi-Fi, התחברו מחדש ב־adb toolbox.

- [הגדרות צריכת חשמל ברקע וחיבור רשת ב־vivo](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [פתרון ניתוק אלחוטי במצב שינה של vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### הטלפון עבר לנתונים סלולריים כשניפוי הבאגים התנתק

ב־OriginOS קיים עוזר רשת והמעבר האוטומטי לרשת נתונים פעיל.

1. כבו זמנית מעבר אוטומטי לרשת נתונים תחת ״הגדרות → WLAN → עוזר רשת״. חזרו ל־Wi-Fi המקורי והתחברו מחדש ב־adb toolbox.

- [בדיקת מעבר אוטומטי לרשת נתונים ב־vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### צילום המסך בעמוד הסיסמה שחור

OriginOS 4 (Android 14), אם מופעל קלט מאובטח או שמופעלת הגנה מפני צילום והקלטת מסך.

1. הזינו את הסיסמה בטלפון. צלמו מסך רק לאחר יציאה מעמוד הסיסמה.

- vivo S18

- [מפרט מערכת vivo S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### USB מחובר אך הדמיית לחיצות אינה מגיבה

בחלק ממכשירי OriginOS או Funtouch OS קיימת אפשרות להדמיית לחיצות ב־USB באפשרויות המפתחים.

1. הפעילו הדמיית לחיצות ב־USB באפשרויות המפתחים ונסו ללחוץ שוב.
2. בסיום ניפוי הבאגים החזירו את המתג למצבו המקורי.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### אפשרויות המפתחים נעלמו אחרי סריקת מנהל הטלפון

1. פתחו מידע על הטלפון ולחצו ברצף על גרסת OS או MIUI.
2. חזרו להגדרות נוספות, פתחו אפשרויות למפתחים ובדקו ניפוי באגים ב־USB.
3. הפעילו סריקה או מיטוב במנהל הטלפון רק לאחר סיום ניפוי הבאגים.

- [דגם וגרסת מערכת](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [תיעוד תכונות מנהל הטלפון](https://www.mi.com/global/support/faq/details/KA-507670/)
- [אפשרויות המפתחים מוסתרות לאחר מיטוב](https://www.mi.com/global/support/faq/details/KA-168765/)
- [תיעוד הכניסה לאפשרויות המפתחים](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### הצימוד נכשל מיד לאחר הזנת הקוד

בדקו אם בניהול ההתראות של MIUI קיימות הגדרות תצוגת התראות.

1. פתחו ״ניהול התראות → הגדרות תצוגת התראות״ ובחרו בסגנון המקורי של המערכת.
2. פתחו שוב את חלון קוד הצימוד והזינו בהתראה את הקוד החדש בן שש הספרות.
3. כשמופיעה רשומה חדשה במכשירים המצומדים תחת ניפוי באגים אלחוטי, התחברו באמצעות adb toolbox.


<a id="xiaomi-network-switching"></a>

##### ניפוי הבאגים מתנתק אחרי מעבר אוטומטי בין רשתות

אם הטלפון החליף רשת בזמן הניתוק, בדקו אם קיימת בהגדרות אפשרות למעבר רשת.

1. פתחו ״הגדרות → Wi-Fi → האצת רשת״ ומצאו מעבר רשת.
2. כבו זמנית מעבר רשת וחזרו ל־Wi-Fi המהימן שמשמש לניפוי באגים. אם עדיין אין חיבור, ראו [שינוי Wi-Fi או הפעלה מחדש](#adb-reconnect-after-network).

- [תיעוד מעבר רשת ב־Xiaomi](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### הטלפון מחובר אך הדמיית מקשים אינה מגיבה

Android 12, עם אפשרות לניפוי באגים ב־USB (הגדרות אבטחה) באפשרויות המפתחים.

1. הפעילו באפשרויות המפתחים ניפוי באגים ב־USB וניפוי באגים ב־USB (הגדרות אבטחה).
2. אם נדרש אישור חשבון או SIM, השלימו תחילה את האישור לפי ההנחיות בטלפון.
3. הפעילו מחדש את הטלפון, התחברו שוב ב־adb toolbox ובדקו אם המקשים מגיבים.

- Mi 11X

- [הגדרות ניפוי באגים במכשיר בתיעוד Android הרשמי](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### הטלפון מחובר אך הפעולה נכשלת עקב הרשאות

בדקו אם באפשרויות המפתחים קיימת אפשרות לניפוי באגים ב־USB (הגדרות אבטחה).

1. באפשרויות המפתחים הפעילו גם ניפוי באגים ב־USB וגם ניפוי באגים ב־USB (הגדרות אבטחה).
2. אם נדרש אימות חשבון או SIM, השלימו אותו לפי ההוראות במסך.
3. התחברו מחדש וחזרו על הפעולה שנחסמה. קבצים פרטיים של אפליקציות אחרות עדיין עשויים להיות לא נגישים.
4. אם הדמיית המקשים עדיין אינה מגיבה, הפעילו מחדש את הטלפון, התחברו שוב ובדקו את המקשים.


<a id="miui-debugging-sim-account"></a>

##### בעת הפעלת מתג ניפוי הבאגים, הטלפון מבקש להיכנס לחשבון או להכניס כרטיס SIM

ההודעה מופיעה בחלק ממכשירי MIUI או HyperOS בעת הפעלת ניפוי באגים ב־USB (הגדרות אבטחה) או התקנה דרך USB.

1. השאירו את הטלפון מחובר לרשת. לפי ההוראות במסך, היכנסו לחשבון Xiaomi שלכם או ודאו שכרטיס ה־SIM שלכם מזוהה.
2. חזרו לאפשרויות המפתחים ונסו שוב. אם עדיין מופיעה הגבלה זמנית, פנו לתמיכת Xiaomi.

- [מגבלות SIM בהתקנה דרך USB במכשירי Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### ניסיון לפתוח אפליקציה משוכפלת פותח את המקורית

MIUI או HyperOS, עם אפליקציות כפולות פעילות.

1. במסך הבית של טלפון היעד לחצו על סמל האפליקציה שמסומן כשכפול.
2. ודאו שמופיע החשבון של האפליקציה המשוכפלת לפני המשך הפעולה.

- [תיעוד אפליקציות כפולות ב־Xiaomi](https://www.mi.com/global/support/faq/details/KA-484739/)
- [תיעוד Android להפעלת אפליקציות לפי משתמש](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB מחובר אך התקנת APK דרך USB חסומה

באפשרויות המפתחים של MIUI קיים מתג נפרד להתקנה דרך USB, ומופיעה השגיאה INSTALL_FAILED_USER_RESTRICTED.

1. ודאו שמקור החבילה מהימן. בטלו את נעילת הטלפון ובדקו אם בקשת התקנה ממתינה לאישור.
2. אם התקנה דרך USB כבויה, הפעילו אותה והתקינו שוב. אפשר גם להתקין ישירות מהחנות המקורית.
3. אם הפעלת ״התקנה דרך USB״ דורשת כניסה לחשבון או זיהוי כרטיס SIM, ראו [הטלפון מבקש להיכנס לחשבון או להכניס כרטיס SIM](#miui-debugging-sim-account).

- [מגבלות התקנה דרך USB ב־Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### בחירת מערכת הפעלה

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### חומת האש חוסמת את החיבור האלחוטי

אם הגבלתם בחומת האש (Firewall) את גישת adb toolbox ל־Wi-Fi או לרשת ברקע, בדקו את ההגדרה הזו.

1. פתחו את חומת האש של CalyxOS, התירו ל־adb toolbox להשתמש ברשת הנוכחית ובצעו צימוד מחדש.

- [מתן גישת רשת לאפליקציה בחומת האש של CalyxOS](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### אי אפשר להתחיל ניפוי באגים ב־USB כשהמסך נעול

בהגדרות USB המוגדרות כברירת מחדל, נעילה מגבילה התקני USB חדשים. אם ב־Fairphone 5 עדיין אפשר לחבר התקנים חדשים בזמן נעילה, עדכנו ל־CalyxOS 6.4.1 ואילך.

1. בטלו תחילה את נעילת הטלפון וחברו שוב למחשב שלכם.
2. אם לאחר ביטול הנעילה הטלפון עדיין רק נטען, פתחו ״הגדרות → אבטחה ופרטיות → הגבלת USB״ ובדקו אם ההגדרה דוחה תמיד חיבורי USB. אם חיבור USB מותר אבל אין חלון אישור, ראו [בקשת הרשאה לניפוי באגים ב־USB אינה מופיעה](#usb-authorization-missing).

- [מגבלות USB המוגדרות כברירת מחדל ב־CalyxOS](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [מגבלות חיבור USB ב־Fairphone 5](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### כפתור ניפוי הבאגים האלחוטי נעלם מההגדרות המהירות

אחרי שדרוג מגרסה ישנה ל־Android 17, הכפתור בהגדרות המהירות עשוי להיעלם.

1. הפעילו ״ניפוי באגים אלחוטי״ תחת ״הגדרות → מערכת → אפשרויות למפתחים״.

- [הגדרות ניפוי באגים אלחוטי ב־Android](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### המכשירים אינם מתגלים אחרי כיבוי הרשאת הרשת של האפליקציה

אם הרשאת הרשת של adb toolbox כבויה, האפליקציה לא יכולה להתחבר לטלפון הנוכחי אפילו דרך כתובת מקומית.

1. הפעילו הרשאת רשת בפרטי האפליקציה של adb toolbox ובצעו צימוד מחדש. אם אין מכשירים בחיפוש, ראו [חיפוש שירות הצימוד אינו מסתיים](#pairing-service-search).

- [תיעוד הרשאת הרשת של GrapheneOS](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### גם לאחר ביטול נעילה אפשר רק לטעון

בדקו אם יציאת USB-C מוגדרת לטעינה בלבד.

1. פתחו ״הגדרות → אבטחה → הגנה מפני ניצול חולשות → יציאת USB-C״ ובדקו את מצב היציאה.
2. לניפוי באגים ב־USB, בחרו בברירת המחדל ״טעינה בלבד בזמן נעילה״, בטלו את נעילת הטלפון וחברו אותו למחשב שלכם. אם אין חלון אישור, ראו [בקשת הרשאה לניפוי באגים ב־USB אינה מופיעה](#usb-authorization-missing).

- [הגדרות יציאת USB-C ב־GrapheneOS](https://grapheneos.org/faq#file-transfer)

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

## הצימוד האלחוטי נכשל


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### ניפוי באגים אלחוטי אינו מופיע

1. חיבור באמצעות קוד צימוד דורש טלפון עם Android 11 ואילך. בדקו את הגרסה תחת ״הגדרות → מידע על הטלפון״, ואז חפשו ניפוי באגים אלחוטי באפשרויות המפתחים.
2. אם הטלפון רק מפעיל נקודה חמה או מחובר רק בכבל רשת, חברו אותו תחילה ל־Wi-Fi מהימן. אם המתג מופיע אך אי אפשר להפעיל אותו, ראו [מתג ניפוי הבאגים אפור או שאי אפשר להפעיל אותו](#debugging-switch-blocked).
3. אם המתג אינו קיים בטלפון, אפשר [להפעיל ניפוי באגים אלחוטי באמצעות מחשב](open-wireless-debugging.md).

- [תיעוד Android לניפוי באגים אלחוטי](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### החיפוש אחר שירות צימוד אינו מסתיים

1. במכשיר שאליו רוצים להתחבר, פתחו צימוד באמצעות קוד והשאירו את החלון פתוח. בטלפון שבו פועלת adb toolbox, פתחו את ההגדרות ואפשרו לאפליקציה לפעול ברקע. ב־Android 17 ואילך, לחצו על ״אפשר״ אם מופיעה בקשת גישה לרשת המקומית. אם סירבתם בעבר, הפעילו את הרשאת הרשת המקומית תחת ״הרשאות״ בפרטי האפליקציה של adb toolbox.
2. לחיבור למכשיר אחר, חברו את שניהם לאותה רשת Wi-Fi מהימנה. אם רשת אורחים חוסמת חיבור בין מכשירים, עברו לרשת אחרת.
3. אם כבר קיימת בטלפון רשומת צימוד, ראו [מוצג כמצומד אך אינו מתחבר](#adb-paired-no-connection).

- [תיעוד Android לניפוי באגים אלחוטי](https://developer.android.com/tools/adb#wireless)
- [תיעוד Android על הרשאת רשת מקומית](https://developer.android.com/privacy-and-security/local-network-permission)
- [הסבר על בידוד לקוחות בנתב](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### קוד צימוד מופיע בטלפון אך ההתראה חסרה

1. בטלו את נעילת הטלפון ומשכו מטה את סרגל ההתראות לחיפוש התראת הצימוד של adb toolbox. אם צינון התראות פעיל, ייתכן שההתראה תופיע רק בסרגל ההתראות.
2. ב־Android 13 ואילך, התירו התראות תחת ״הגדרות → אפליקציות → adb toolbox → התראות״ ובצעו צימוד מחדש.
3. אם עצרתם את adb toolbox, פתחו אותה מחדש. אם היא מותקנת במרחב פרטי או בפרופיל עבודה, בטלו את נעילת המרחב או הפעילו שוב את פרופיל העבודה לפני הפתיחה. אם תוכן ההתראות מוסתר בזמן שיתוף מסך, סיימו את השיתוף ובצעו צימוד מחדש.

- [תיעוד הרשאת ההתראות ב־Android 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [תיעוד שיתוף המסך ב־Android 15](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### קוד הצימוד פג תוקף, או שהצימוד נכשל מיד לאחר הזנתו

1. חזרו לניפוי באגים אלחוטי ופתחו מחדש את חלון קוד הצימוד.
2. השאירו את חלון הקוד פתוח. בחיבור לטלפון הנוכחי מהתראה, הזינו בהתראה את הקוד החדש בן שש הספרות. אם ההתראה חסרה, ראו [קוד צימוד מופיע אך אין התראה](#pairing-notification-missing). בחיבור למכשיר אחר עדכנו את הקוד ואת יציאת הצימוד בטופס ב־adb toolbox.
3. אם חלון הקוד נסגר כשעוזבים את ההגדרות, פתחו אותו שוב ופעלו לפי [צימוד מקומי](local-connection.md#section-2) או [צימוד מרחוק](remote-connection.md#section-2), בהתאם למכשיר.

- [תיעוד Android לצימוד אלחוטי](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## שחזור החיבור לאחר ניתוק


<a id="adb-background-disconnect"></a>

### החיבור מתנתק בנעילת מסך או במעבר לרקע

1. בטלו את נעילת הטלפון, ודאו ש־Wi-Fi מחובר ושניפוי באגים אלחוטי פעיל, והתחברו מחדש.
2. אם החיבור מתנתק כשעוזבים את adb toolbox, התירו פעילות ברקע בהגדרות הסוללה של האפליקציה.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### רשת ה־Wi-Fi השתנתה או שהטלפון הופעל מחדש

1. במכשיר שמשתמש בניפוי הבאגים האלחוטי של המערכת, בטלו נעילה והתחברו ל־Wi-Fi. פתחו את עמוד ניפוי הבאגים האלחוטי והתחברו עם כתובת ה־IP ויציאת החיבור שמוצגות כעת.
2. בחיבור למכשיר אחר ביציאה קבועה 5555, בדקו את כתובת ה־IP שלו לאחר החלפת Wi-Fi. לאחר הפעלה מחדש לרוב צריך להפעיל שוב את היציאה הקבועה. אם הופעלה דרך צימוד מהתראה, ראו [שחזור חיבור מקומי](local-connection.md#tcpip-reconnect). אם הופעלה במחשב, ראו [שלבי ההפעלה במחשב](open-wireless-debugging.md#after-restart).

- [פתרון בעיות חיבור בניפוי באגים אלחוטי ב־Android](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### המכשיר מוצג כמצומד אך אינו מתחבר

1. אם רשומת הצימוד עדיין קיימת, השתמשו בכתובת ה־IP וביציאת החיבור הנוכחיות שבעמוד ניפוי הבאגים האלחוטי. לטלפון הנוכחי ראו [חיבור מקומי מחדש](local-connection.md#connection-check); למכשיר אחר ראו [חיבור מרוחק מחדש](remote-connection.md#already-paired).
2. אם החיבור נכשל רק כש־VPN פעיל, בדקו אם הוא מתיר גישה לרשת המקומית.
3. אם מופיעה הודעת חוסר הרשאה או שרשומת הצימוד חסרה, בצעו צימוד מחדש. אם ניקיתם את נתוני האפליקציה של adb toolbox, מחקו תחילה את רשומת הצימוד הישנה בטלפון שאליו רוצים להתחבר, ורק אז בצעו צימוד מחדש.

- [פתרון בעיות חיבור בניפוי באגים אלחוטי ב־Android](https://developer.android.com/tools/adb#wireless)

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

## הרשאות ADB מוגבלות


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### מתג ניפוי הבאגים אפור או שאי אפשר להפעיל אותו

1. אם הטלפון במצב אורח או בחשבון משתמש אחר, עברו לחשבון הבעלים לפני פתיחת אפשרויות המפתחים.
2. בטלפון שמנוהל בידי הורים, בית ספר או חברה, שאלו את ההורה או מנהל המערכת אם אפשר להפעיל ניפוי באגים.

- [מדיניות ניהול Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [הגדרות מכשירי Android ב־Family Link](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### המכשיר מחובר אך הפעולה נכשלת עקב הרשאות

1. אם הבעיה משפיעה רק על אפליקציות עם סמל תיק עבודה, שאלו את מנהל המערכת אם ניפוי באגים מותר בפרופיל העבודה.
2. אם אי אפשר להשבית או להסיר אפליקציית מערכת, חפשו כפתור השבתה או הסרה תחת ״הגדרות → אפליקציות״ בטלפון. לבעיות בקבצים או בצילומי מסך, ראו [קבצים אינם נגישים או צילום מסך שחור](#adb-files-and-screenshots).
3. אם אפשר להזין מספרים אך לא סינית או אימוג׳י, עברו ב־adb toolbox למצב הזנת טקסט (ברירת המחדל) ונסו שוב את אותו טקסט.

- [מדיניות ניפוי באגים בפרופיל עבודה ב־Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### חלק מהקבצים אינם נגישים או שצילום המסך שחור

1. לאחר הפעלה מחדש של הטלפון, בטלו את הנעילה פעם אחת לפני הגישה לאחסון המשותף. אם הקובץ שייך למשתמש אחר או לפרופיל עבודה, פתחו את האפליקציה המקורית באותו חשבון או פרופיל והשתמשו באפשרויות השיתוף או הייצוא שהמערכת מאפשרת. מעבר בין משתמשים לא מעניק ל־ADB גישה אוטומטית לקבצים של אותו משתמש.
2. ב־Android 11 ואילך, אי אפשר לפתוח את תיקיית `Android/data` של אפליקציות אחרות דרך ״קבצים מקומיים״ ב־adb toolbox. אם הקבצים נחוצים, ייצאו אותם מהאפליקציה המקורית.
3. אם צילום המסך שחור, נסו לצלם את מסך הבית. אם הוא מצטלם כרגיל, חזרו לאפליקציה ובדקו אם אפשר לשתף או לייצא ממנה את התוכן הנחוץ.

- [מגבלות צילום מסך בחלונות מאובטחים ב־Android](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [מגבלות Android על גישה לאחסון של משתמשים שונים](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### התקנה או עדכון APK נכשלו

1. מצאו בהמשך את קוד השגיאה שמוצג ב־adb toolbox. אם הטלפון מציג בקשת התקנה, בדקו קודם את שם האפליקציה ואת מקור החבילה.

<a id="apk-signature-mismatch"></a>

#### החתימות אינן תואמות

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

חתימת החבילה החדשה שונה מזו של האפליקציה המותקנת. עדכנו מהחנות המקורית או בקשו מהמפרסם חבילה עם חתימה תואמת. אם חייבים להסיר תחילה, גבו את נתוני האפליקציה.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### גרסת מערכת לא תואמת

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK מציין שהחבילה דורשת Android חדש יותר; השתמשו בגרסה שתומכת במערכת הנוכחית. DEPRECATED_SDK_VERSION מציין שהמערכת חסמה אפליקציה שיועדה ל־Android ישן; הורידו גרסה חדשה מהמפרסם.

<a id="apk-missing-split"></a>

#### חבילת ההתקנה אינה מלאה

- `INSTALL_FAILED_MISSING_SPLIT`

האפליקציה מורכבת מכמה קובצי התקנה וחלקם חסרים. התקינו מהחנות המקורית או בקשו מהמפרסם חבילה מלאה.

<a id="apk-version-downgrade"></a>

#### אי אפשר להתקין גרסה ישנה על גרסה חדשה

- `INSTALL_FAILED_VERSION_DOWNGRADE`

החבילה ישנה יותר מהגרסה שמותקנת בטלפון. השתמשו באותה גרסה או בגרסה חדשה יותר.

<a id="apk-verification-failed"></a>

#### אימות ההתקנה נכשל

- `INSTALL_FAILED_VERIFICATION_FAILURE`

החבילה לא עברה אימות מערכת. קראו את ההודעה בטלפון והשיגו חבילה מהחנות המקורית או ממפרסם האפליקציה.

<a id="apk-install-confirmation-cancelled"></a>

#### אישור ההתקנה בוטל

- `INSTALL_FAILED_ABORTED: User rejected permissions`

בקשת ההתקנה נדחתה בטלפון. בטלו נעילה ונסו שוב; עם הופעת ההודעה בדקו את שם האפליקציה ואשרו.

- [כללי עדכון אפליקציות Android](https://developer.android.com/google/play/app-updates)
- [תיעוד דרישות גרסת המערכת המזערית לאפליקציות Android](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [הגבלת התקנת אפליקציות ישנות החל מ־Android 14](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [מגבלות התקנת חבילות מפוצלות של Android App Bundle](https://developer.android.com/guide/app-bundle#other_considerations)
- [תיעוד Google Play Protect](https://support.google.com/googleplay/answer/2812853)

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

## ניפוי הבאגים ב־USB נותק


<a id="usb-authorization-missing"></a>

### בקשת האישור לניפוי באגים ב־USB אינה מופיעה

1. בטלו את נעילת הטלפון וודאו שניפוי באגים ב־USB פעיל באפשרויות המפתחים. אם המחשב כבר אושר בעבר, ייתכן שלא תופיע בקשת הרשאה נוספת. אם ברשימה של Open Wireless Debugging במחשב מופיע ״Ready״, אפשר להמשיך.
2. אם מחוברים לטלפון כונן USB, מקלדת או אביזר אחר, נתקו אותם תחילה. אם המתג מושבת בטלפון שמנוהל בידי חברה או בית ספר, בקשו ממנהל המערכת לבדוק אם העברת נתונים ב־USB מותרת.


<a id="usb-locked-charge-only"></a>

### לאחר נעילת המסך אפשר רק לטעון

1. בטלו תחילה את נעילת הטלפון ובדקו אם המחשב מזהה אותו.


<a id="usb-mode-disconnect"></a>

### החיבור מתנתק אחרי שינוי מצב חיבור ה־USB

1. בטלו את נעילת הטלפון והחזירו את מצב חיבור ה־USB להגדרה שהייתה לפני הניתוק.
2. כשמופיעה בקשת הרשאה, ודאו שזה המחשב שלכם ואשרו. אם אין חלון, ראו [בקשת אישור לניפוי באגים ב־USB חסרה](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

ראו את [שלבי פתרון הבעיות במדריך לחיבור טלוויזיה](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

ראו את [שלבי פתרון הבעיות במדריך למחשב](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

ראו את [שלבי פתרון הבעיות במדריך לחיבור טלוויזיה](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

ראו את [שלבי פתרון הבעיות במדריך למחשב](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

ראו את [שלבי פתרון הבעיות במדריך למחשב](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

ראו את [שלבי פתרון הבעיות במדריך למחשב](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

ראו את [שלבי פתרון הבעיות במדריך למחשב](open-wireless-debugging.md#chromebook-usb-debugging-port).

</div>
