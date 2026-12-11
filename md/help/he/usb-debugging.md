<div dir="rtl">

<a id="tutorial-usb-debugging"></a>

# הפעלת ניפוי באגים ב־USB בטלפון Android

איתור מספר ה־Build ואפשרויות המפתחים, הפעלת ניפוי באגים ב־USB ואישור המחשב בטלפון Android. כולל צילומי מסך מלאים ושלבי בדיקה כשהמחשב אינו מורשה או אינו מזהה את הטלפון.

[README](../../../README.md) · [מרכז העזרה](README.md) · [שאלות נפוצות](FAQ.md) · [מדריכים](tutorials.md) · [Languages](../README.md)

## תוכן המדריך

- [לפני שמתחילים](#preparation-title)
- [הפעלת אפשרויות למפתחים](#enable-developer-options)
- [הפעלת המתג לניפוי באגים ב־USB](#turn-on-usb-debugging)
- [חיבור המחשב ואישורו](#authorize-computer)
- [וידוא שהחיבור הצליח](#connection-check)
- [פתרון בעיות בניפוי באגים ב־USB](#troubleshoot-usb-debugging)

כדי לבצע פעולות בטלפון Android באמצעות ADB מהמחשב, הפעילו תחילה ניפוי באגים ב־USB בטלפון ואשרו למחשב להתחבר.

<a id="preparation-title"></a>

## לפני שמתחילים

- כבל USB שתומך בהעברת נתונים.
- טלפון Android ומחשב שאתם סומכים עליו.

<a id="enable-developer-options"></a>

## הפעלת אפשרויות למפתחים

1. פתחו ״הגדרות → מידע על הטלפון״ ומצאו ״מספר Build״ (Build number). ב־Samsung Galaxy הוא לרוב תחת ״מידע על הטלפון → פרטי תוכנה → מספר Build״. אם אינו מופיע, חפשו ״מספר Build״ בהגדרות.

   ![״מספר Build״ (Build number) מופיע בתחתית עמוד המידע על הטלפון.](../assets/tutorials/t2.webp)

   ״מספר Build״ (Build number) מופיע בתחתית עמוד המידע על הטלפון.

2. לחצו על מספר ה־Build שבע פעמים ברצף והזינו PIN או סיסמת נעילת מסך אם תתבקשו. כשמופיעה הודעה שאתם במצב מפתח, חזרו להגדרות.


- ב[תיעוד הרשמי של Android לאפשרויות למפתחים](https://developer.android.com/studio/debug/dev-options) מפורטים מיקומי מספר ה־Build בדגמים נוספים.

<a id="turn-on-usb-debugging"></a>

## הפעלת המתג לניפוי באגים ב־USB

1. חזרו ל״הגדרות״ ופתחו את ״אפשרויות למפתחים״ (Developer options). הן נמצאות בדרך כלל תחת ״מערכת״; אפשר גם לחפש אותן בהגדרות.

   ![פתחו ״אפשרויות למפתחים״ (Developer options) תחת ״מערכת״.](../assets/tutorials/t3.webp)

   פתחו ״אפשרויות למפתחים״ (Developer options) תחת ״מערכת״.

2. גללו לאזור ניפוי הבאגים והפעילו ״ניפוי באגים ב־USB״ (USB debugging). אם מופיעה בקשת אישור, לחצו על ״אישור״.

   ![המתג ״ניפוי באגים ב־USB״ (USB debugging) באפשרויות המפתחים מופעל.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   המתג ״ניפוי באגים ב־USB״ (USB debugging) באפשרויות המפתחים מופעל.


<a id="authorize-computer"></a>

## חיבור המחשב ואישורו

1. בטלו את נעילת הטלפון וחברו אותו למחשב בכבל USB להעברת נתונים. פתחו במחשב את Open Wireless Debugging. אם ADB כבר מותקן, אפשר גם להריץ `adb devices` במסוף.

2. כשהטלפון מציג ״לאפשר ניפוי באגים ב־USB?״ ואת טביעת האצבע של מפתח RSA של המחשב, ודאו שזה המחשב שחיברתם ולחצו על ״אפשר״.


<a id="connection-check"></a>

## וידוא שהחיבור הצליח

1. מצאו את הטלפון ברשימת ״USB devices״ ב־Open Wireless Debugging. המצב ״Ready״ מעיד שחיבור ה־USB תקין. כעת אפשר [להפעיל במחשב את היציאה הקבועה 5555](open-wireless-debugging.md#run-tool).

2. במחשב עם Android Platform Tools אפשר להריץ `adb devices`. אם הפקודה אינה מזוהה, פתחו מסוף בתיקיית Platform Tools. ב־Windows PowerShell השתמשו ב־`.\adb.exe devices`; ב־macOS או Linux השתמשו ב־`./adb devices`. המצב `device` לצד המספר הסידורי של הטלפון מעיד על חיבור פעיל. [תיעוד ADB הרשמי של Android](https://developer.android.com/tools/adb) מסביר את המצבים ברשימה.


<a id="troubleshoot-usb-debugging"></a>

## פתרון בעיות בניפוי באגים ב־USB


- **המתג חסר או מושבת.** ודאו שאפשרויות המפתחים מופעלות, ואז [מצאו את הגדרות ניפוי הבאגים לפי מותג או מערכת](device-debugging-restrictions.md#device-brands).
- **חלון האישור אינו מופיע.** בטלו את נעילת הטלפון, פתחו את האפליקציה במחשב ונתקו וחברו שוב את הכבל. אם כבר מופיע ״Ready״ או `device`, אפשר להמשיך.
- **ADB מציג `unauthorized`.** אשרו בטלפון את בקשת ניפוי הבאגים. אם המחשב עדיין אינו מורשה, בחרו באפשרויות המפתחים ״ביטול הרשאות לניפוי באגים ב־USB״. הפעולה מוחקת את הרשאות כל המחשבים. התחברו מחדש ואשרו שוב.
- **המחשב אינו מזהה את הטלפון.** נסו כבל USB אחר להעברת נתונים או חיבור ישיר ליציאת USB אחרת במחשב. אם המכשיר עדיין אינו מופיע, [בדקו מנהלי התקנים והרשאות USB](open-wireless-debugging.md#computer-usb-problems).

</div>
