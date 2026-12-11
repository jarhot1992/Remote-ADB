<div dir="rtl">

<a id="tutorial-open-wireless-debugging"></a>

# הפעלת ניפוי באגים אלחוטי באמצעות מחשב (Android 5.0 ואילך)

פתיחת היציאה הקבועה 5555 בטלפונים עם Android 5.0 ואילך שתומכים ב־ADB, באמצעות Open Wireless Debugging וכבל USB, ולאחר מכן חיבור דרך adb toolbox.

[README](../../../README.md) · [מרכז העזרה](README.md) · [שאלות נפוצות](FAQ.md) · [מדריכים](tutorials.md) · [Languages](../README.md)

## תוכן המדריך

- [לפני שמתחילים](#preparation-title)
- [הורדת האפליקציה וחילוץ הקבצים](#download)
- [הפעלת ניפוי באגים ב־USB בטלפון](#prepare-phone)
- [הפעלת ניפוי באגים אלחוטי במחשב](#run-tool)
- [חיבור הטלפון באמצעות adb toolbox](#connect-in-adb-toolbox)
  - [חיבור הטלפון הנוכחי](#connect-own-phone)
  - [חיבור טלפון אחר](#connect-another-phone)
- [וידוא שהחיבור הצליח](#connection-check)
- [שאלות נפוצות](#common-problems)
  - [האפליקציה אינה נפתחת במחשב או שאינה מזהה את הטלפון](#computer-usb-problems)
  - [הפעלת ניפוי באגים אלחוטי נכשלה](#enable-problems)
  - [אין חיבור או שיש ניתוקים לאחר הפעלה מוצלחת](#connection-problems)
  - [מכשירים מיוחדים](#device-debugging-restrictions)

חברו תחילה את הטלפון למחשב בכבל USB, והפעילו את יציאת ADB `5555` באמצעות Open Wireless Debugging. לאחר ניתוק הכבל אפשר להתחבר לטלפון ב־adb toolbox. נדרש טלפון עם Android 5.0 ואילך שתומך ב־ADB ובניפוי באגים ב־USB.

1. [בחרו גרסה למחשב](#download), הורידו את Open Wireless Debugging וחלצו את הקבצים.

   [הורדת v1.0.6 מ־GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [צפייה בפרויקט ב־GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

2. חברו את הטלפון בכבל USB ו[הפעילו ניפוי באגים ב־USB ואשרו את המחשב](#prepare-phone).

3. כשמופיע ״Ready״ תחת ״USB devices״, סמנו את הטלפון ולחצו על ״Enable wireless debugging״. המתינו להודעת הצלחה לפני ניתוק הכבל.

4. ב־adb toolbox בחרו [חיבור לטלפון הנוכחי](#connect-own-phone) או [חיבור לטלפון אחר](#connect-another-phone), והזינו יציאה `5555`.


adb toolbox דורשת Android 7.0 ואילך. לחיבור לטלפון עם Android 5 או 6, התקינו adb toolbox בטלפון אחר ופעלו לפי [שלבי החיבור מרוחק](#connect-another-phone).

<a id="preparation-title"></a>

## לפני שמתחילים

- הכינו מחשב וכבל USB שתומך בהעברת קבצים.
- השאירו את הטלפון לא נעול ושימו לב לבקשת ההרשאה לניפוי באגים ב־USB.

<a id="download"></a>

## הורדת האפליקציה וחילוץ הקבצים

1. ל־Windows בחרו x64. ל־Mac בחרו גרסת Apple silicon או Intel לפי השבב במחשב; ל־Linux בחרו x64 או ARM64 לפי המעבד. לאחר ההורדה, חלצו את כל הקבצים שבחבילת ZIP או .tar.xz לאותה תיקייה.


[הורדת v1.0.6 מ־GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [צפייה בפרויקט ב־GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

הורדת v1.0.6 מהאתר הרשמי

- [הורדה עבור Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — למחשבי x64 עם Windows 10 או 11. ב־Windows 11 ARM64 אפשר לנסות להפעיל במצב תאימות x64. · 17.0 MiB

  לאחר חילוץ הקבצים, יש לפתוח את `Open Wireless Debugging.exe`

- [הורדה עבור macOS (Apple silicon)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — למחשבי Mac עם שבב Apple ו־macOS 12 ואילך. · 13.6 MiB

  לאחר חילוץ הקבצים, יש לפתוח את `Open Wireless Debugging.app`

- [הורדה עבור macOS (Intel)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — למחשבי Mac עם מעבד Intel ו־macOS 12 ואילך. · 14.8 MiB

  לאחר חילוץ הקבצים, יש לפתוח את `Open Wireless Debugging.app`

- [הורדה עבור Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — נדרשים שולחן עבודה גרפי של Linux, GTK 3 והרשאת גישה למכשירי USB. · 10.5 MiB

  לאחר חילוץ הקבצים, יש לפתוח את `open-wireless-debugging`

- [הורדה עבור Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — נדרשים שולחן עבודה גרפי של Linux, GTK 3 והרשאת גישה למכשירי USB. · 9.2 MiB

  לאחר חילוץ הקבצים, יש לפתוח את `open-wireless-debugging`

<a id="prepare-phone"></a>

## הפעלת ניפוי באגים ב־USB בטלפון

1. פתחו ״הגדרות → מידע על הטלפון״ ומצאו ״מספר Build״ (Build number). ב־Samsung Galaxy הוא לרוב תחת ״מידע על הטלפון → פרטי תוכנה → מספר Build״. אם אינו מופיע, חפשו ״מספר Build״ בהגדרות.

   ![״מספר Build״ (Build number) מופיע בתחתית עמוד המידע על הטלפון.](../assets/tutorials/t2.webp)

   ״מספר Build״ (Build number) מופיע בתחתית עמוד המידע על הטלפון.

2. לחצו על מספר ה־Build שבע פעמים ברצף והזינו PIN או סיסמת נעילת מסך אם תתבקשו. כשמופיעה הודעה שאתם במצב מפתח, חזרו להגדרות.

3. חזרו ל״הגדרות״ ופתחו את ״אפשרויות למפתחים״ (Developer options). הן נמצאות בדרך כלל תחת ״מערכת״; אפשר גם לחפש אותן בהגדרות.

   ![פתחו ״אפשרויות למפתחים״ (Developer options) תחת ״מערכת״.](../assets/tutorials/t3.webp)

   פתחו ״אפשרויות למפתחים״ (Developer options) תחת ״מערכת״.

4. גללו לאזור ניפוי הבאגים והפעילו ״ניפוי באגים ב־USB״ (USB debugging). אם מופיעה בקשת אישור, לחצו על ״אישור״.

   ![המתג ״ניפוי באגים ב־USB״ (USB debugging) באפשרויות המפתחים מופעל.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   המתג ״ניפוי באגים ב־USB״ (USB debugging) באפשרויות המפתחים מופעל.

5. בטלו את נעילת הטלפון, חברו למחשב בכבל USB להעברת נתונים ופתחו במחשב את Open Wireless Debugging שחילצתם.

6. כשהטלפון מציג ״לאפשר ניפוי באגים ב־USB?״ ואת טביעת האצבע של מפתח RSA של המחשב, ודאו שזה המחשב שחיברתם ולחצו על ״אפשר״.

   אם המחשב אושר בעבר, ייתכן שהטלפון לא ישאל שוב. אם הטלפון חסר ברשימה או עדיין נדרש אישור, ראו [בדיקות כשהמחשב אינו מזהה את הטלפון](#computer-usb-problems).


- אם אין חיבור, אפשר [לבדוק את הרשאת ה־USB ואת מצב החיבור](usb-debugging.md#connection-check).
- אם מתג ניפוי הבאגים ב־USB חסר או מושבת, [מצאו את הגדרות ניפוי הבאגים לפי מותג](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## הפעלת ניפוי באגים אלחוטי במחשב

1. הפעילו את האפליקציה מתוך התיקייה שחולצה: ב־Windows פתחו `Open Wireless Debugging.exe`, ב־macOS פתחו `Open Wireless Debugging.app`, וב־Linux הפעילו `open-wireless-debugging`. להרשאה בטלפון ראו [הפעלת ניפוי באגים ב־USB ואישור המחשב](#prepare-phone).

   ![בהמתנה לחיבור USB מופיע ״Plug in your Android device״.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   בהמתנה לחיבור USB מופיע ״Plug in your Android device״.

2. מצאו את הטלפון תחת ״USB devices״. כשהוא במצב ״Ready״, סמנו אותו ולחצו על ״Enable wireless debugging״. אם מחוברים כמה טלפונים, סמנו רק את אלה שבהם רוצים להפעיל ניפוי באגים אלחוטי.

   אם הטלפון אינו מגיע למצב ״Ready״, ראו [בדיקות כשהמחשב אינו מזהה את הטלפון](#computer-usb-problems).

   ![סמנו את הטלפון ולחצו על ״Enable wireless debugging״ בפינה הימנית התחתונה.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   סמנו את הטלפון ולחצו על ״Enable wireless debugging״ בפינה הימנית התחתונה.

3. במצב ״Enabling…״ השאירו את הכבל מחובר והמתינו להודעת הצלחה במחשב.

   ![״Enabling…״ פירושו שהפעלת ניפוי הבאגים האלחוטי מתבצעת כעת.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   ״Enabling…״ פירושו שהפעלת ניפוי הבאגים האלחוטי מתבצעת כעת.

4. כשמופיע לצד הטלפון הכיתוב הירוק ״Wireless debugging is on״, אפשר לנתק את הכבל. בגרסאות מסוימות מופיע ״Wireless debugging enabled״.

   כעת השתמשו ב־adb toolbox ל[חיבור הטלפון הנוכחי](#connect-own-phone) או ל[חיבור טלפון אחר](#connect-another-phone).

   ![כתובת ה־IP והיציאה של הטלפון מופיעות מתחת להודעה הירוקה.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   כתובת ה־IP והיציאה של הטלפון מופיעות מתחת להודעה הירוקה.


<a id="connect-in-adb-toolbox"></a>

## חיבור הטלפון באמצעות adb toolbox


<a id="connect-own-phone"></a>

### חיבור הטלפון הנוכחי

1. בטלפון שבו הפעלתם ניפוי באגים אלחוטי, פתחו את adb toolbox. בעמוד המכשירים לחצו על הוספת מכשיר חדש ובחרו חיבור מקומי.

2. בחרו בשיטה האוניברסלית ולחצו על ״המשך״. אם מופיע מדריך למתחילים, לחצו על ״בסדר״ וגללו לראש העמוד. כבו את מתג Pairing code (קוד צימוד).

3. הזינו `127.0.0.1` ככתובת IP ו־`5555` כיציאת חיבור, ולחצו על ״התחבר״. לחיבור לטלפון הנוכחי אין צורך ב־Wi-Fi.


<a id="connect-another-phone"></a>

### חיבור טלפון אחר

1. חברו תחילה את שני הטלפונים לאותה רשת Wi-Fi.

2. רשמו את כתובת ה־IP של הטלפון האחר מהאפליקציה במחשב. אם אינה מופיעה, בדקו בהגדרות ה־Wi-Fi של אותו טלפון.

3. בטלפון שלכם פתחו את adb toolbox, ובעמוד המכשירים לחצו על הוספת מכשיר חדש ובחרו חיבור מרוחק.

4. בחרו בשיטה האוניברסלית ולחצו על ״המשך״. אם מופיע מדריך למתחילים, לחצו על ״בסדר״ וגללו לראש העמוד. כבו את מתג Pairing code (קוד צימוד).

5. בשדה IP address or domain הזינו את כתובת ה־IP שרשמתם, ובשדה Connection port הזינו `5555`. לחצו על Connect (התחבר). הכתובת `192.0.2.10:5555` שבתמונה היא דוגמה; השתמשו בכתובת האמיתית של טלפון היעד.

   ![הזינו את כתובת ה־IP של הטלפון האחר ואת יציאת החיבור 5555.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   הזינו את כתובת ה־IP של הטלפון האחר ואת יציאת החיבור 5555.


<a id="connection-check"></a>

## וידוא שהחיבור הצליח

1. חזרו לעמוד המכשירים ב־adb toolbox וודאו שהטלפון מוצג כמחובר.

2. לחצו על סמל גלגל השיניים שמימין לשם הטלפון ובחרו ״בחר מכשיר זה״. כשמופיע ״המכשיר נבחר״, פתחו את המסוף.

3. פתחו את ״מסוף״ וברשימת המכשירים לחצו על כרטיס המסוף עם שם המכשיר הזה. אם המסוף שלו כבר פתוח, עברו לכרטיסייה שלו. הזינו `pwd` ושלחו. הופעת נתיב תיקייה, גם `/` בלבד, מעידה שהמסוף של המכשיר מגיב.

   אם אין פלט, בדקו לפי [המכשיר מחובר אך אי אפשר להריץ פקודות](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## שאלות נפוצות


<a id="computer-usb-problems"></a>

### האפליקציה אינה נפתחת במחשב או שאינה מזהה את הטלפון

#### Mac אינו מצליח לאמת את המפתח

1. נסו תחילה לפתוח את האפליקציה. אחר כך פתחו ״הגדרות מערכת → פרטיות ואבטחה״, בחרו בפתיחה בכל זאת ואשרו. במחשב Mac ארגוני אפשר לפנות למנהל המערכת.

- [הוראות Apple לפתיחת אפליקציות](https://support.apple.com/102445)

#### הטלפון אינו ברשימה או שנדרש אישור לניפוי באגים ב־USB

1. בטלו את נעילת הטלפון וודאו שניפוי באגים ב־USB פעיל. אם מופיעה הבקשה ״לאפשר ניפוי באגים ב־USB?״, לחצו על ״אפשר״.
2. אם הטלפון עדיין חסר, נתקו וחברו שוב את הכבל. נסו גם כבל אחר להעברת נתונים או יציאת USB אחרת.


#### Windows עדיין אינו מזהה את הטלפון, או שב־Linux חסרה הרשאת USB

1. ב־Windows התקינו [מנהל התקן USB של יצרן הטלפון](https://developer.android.com/studio/run/oem-usb). Windows למעבדי ARM דורשת מנהל התקן שתומך ב־ARM64.
2. אם ב־Linux חסרה הרשאת USB, פעלו לפי [הוראות Android להגדרת ניפוי באגים ב־USB](https://developer.android.com/studio/run/device#setting-up) למתן גישה לחשבון המשתמש הנוכחי במחשב.
3. לאחר התקנת מנהל ההתקן או הגדרת ההרשאות, נתקו וחברו שוב את הכבל ופתחו את האפליקציה.


#### רשימת המכשירים מתרעננת ללא הפסקה או שהטלפון נעלם ממנה

1. סגרו כלי ניפוי באגים אחרים שפועלים במחשב ופתחו שוב את Open Wireless Debugging. אם הטלפון ממשיך להתנתק, בדקו עדכונים לכלי ניפוי הבאגים במחשב.


<a id="samsung-older-adb-detection"></a>

#### ADB ישן במחשב אינו מזהה טלפון Samsung

1. אם כלי ניפוי הבאגים במחשב כולל ADB, עדכנו את הכלי ונסו שוב. אם התקנתם את Platform-Tools של Google בנפרד, עדכנו לגרסה 36.0.2 ואילך.

- [הערות הגרסה של Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### הפעלת ניפוי באגים אלחוטי נכשלה

#### אי אפשר ללחוץ על כפתור ההפעלה

1. אם מופיע ״Enabling…״, המתינו לסיום. אם עדיין אי אפשר ללחוץ, ודאו שסימנתם טלפון אחד שמוצג במצב ״Ready״.


#### ההפעלה נכשלה אחרי הלחיצה

1. קראו את הודעת השגיאה לצד המכשיר. אם מופיעה הודעת חוסר הרשאה, לחצו על ״אפשר״ בטלפון. אם החיבור נותק, נתקו וחברו שוב את כבל הנתונים.
2. לחצו על ״Retry״ לצד המכשיר. אם ההפעלה נכשלה בכמה טלפונים, לחצו על ״Retry failed devices״ כדי לנסות שוב בכולם יחד.
3. בטלפון עם Android 11 ואילך ועם מתג לניפוי באגים אלחוטי, אפשר גם [לבצע צימוד ישירות בטלפון](local-connection.md).


<a id="connection-problems"></a>

### אין חיבור או שיש ניתוקים לאחר הפעלה מוצלחת

#### המחשב מציג הצלחה אך adb toolbox אינה מתחברת

1. בחיבור לטלפון הנוכחי, בדקו את הכתובת ואת היציאה לפי [שלבי החיבור המקומי](#connect-own-phone), וודאו שמתג ״קוד צימוד״ כבוי.
2. בחיבור לטלפון אחר, בדקו את הכתובת והיציאה שלו לפי [שלבי החיבור מרוחק](#connect-another-phone). שני הטלפונים צריכים להיות באותה רשת Wi-Fi. רשת אורחים עשויה לחסום חיבור ביניהם.


<a id="after-restart"></a>

#### הטלפון הופעל מחדש או עבר לרשת Wi-Fi אחרת

1. לאחר הפעלה מחדש לרוב צריך לחבר שוב למחשב בכבל USB ו[להפעיל מחדש ניפוי באגים אלחוטי](#run-tool) באותו כלי.
2. אם רק רשת ה־Wi-Fi השתנתה, חברו את שני הטלפונים לאותה רשת והתחברו מחדש עם כתובת ה־IP החדשה של הטלפון האחר ועם אותה יציאה. אם היציאה הקבועה עדיין פעילה, אין צורך בהפעלה נוספת מהמחשב.


<a id="device-debugging-restrictions"></a>

### מכשירים מיוחדים

<a id="chromebook-144-develop-android-apps-missing"></a>

#### האפשרות לפיתוח אפליקציות Android חסרה לאחר עדכון Chromebook

1. בדקו עדכונים ב״הגדרות → מידע על ChromeOS״, ואז חפשו את האפשרות לפיתוח אפליקציות Android בהגדרות סביבת הפיתוח של Linux.


<a id="managed-chromebook-adb"></a>

#### אי אפשר להפעיל ADB ב־Chromebook שמנוהל בידי בית ספר או חברה

1. אם בית ספר או חברה מנהלים את ה־Chromebook, שאלו את מנהל המערכת אם אפשר להפעיל ניפוי באגים ב־ADB.

- [מגבלות ניפוי באגים ב־ADB ב־ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### מחשב אחר אינו מזהה Chromebook דרך USB

1. בדקו ברשימת התמיכה אם דגם ה־Chromebook תומך בניפוי באגים ב־USB ובאיזו יציאה לחבר את הכבל. אם נדרש חיבור רשת, פעלו לפי הוראות ChromeOS לניפוי באגים ברשת.

- [רשימת דגמים ויציאות לניפוי באגים ב־USB של Chromium](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [שלבי ניפוי באגים דרך הרשת ב־ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### המחשב מתחבר ל־Waydroid אך הטלפון אינו מתחבר

1. ברשת ברירת המחדל של Waydroid, הטלפון אינו יכול לגשת ישירות לכתובת ה־IP המוצגת. בצעו את החיבור במחשב Linux שמריץ את Waydroid לפי [ההוראות הרשמיות של Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid).

- [הוראות Waydroid הרשמיות לחיבור ADB](https://docs.waydro.id/faq/using-adb-with-waydroid)

- אם מתג ניפוי הבאגים חסר או שהחיבור באמצעות קוד צימוד נכשל, בדקו לפי הדגם ב[מגבלות ניפוי באגים לפי מכשיר](device-debugging-restrictions.md).
- אם החיבור הצליח אך פקודות נכשלות עקב הרשאות, ראו [מה עושים עם Permission denied](FAQ.md#faq-permission-denied).

</div>
