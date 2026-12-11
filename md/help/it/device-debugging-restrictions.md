<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Limitazioni di debug per dispositivo

Trova i passaggi per risolvere i problemi in base al modello Android o al messaggio: debug USB o wireless assente, dispositivo associato ma non connesso, disconnessioni e autorizzazioni insufficienti.

[README](../../../README.md) · [Centro assistenza](README.md) · [Domande frequenti](FAQ.md) · [Guide](tutorials.md) · [Languages](../README.md)

## Sezioni della guida

- [Cerca per modello](#device-brands)
  - [Scegli la marca](#choose-debugging-brand)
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
  - [Scegli il sistema](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [L'associazione wireless non riesce](#wireless-pairing)
  - [Non trovo «Debug wireless»](#wireless-setting-missing)
  - [La ricerca del servizio di associazione non termina](#pairing-service-search)
  - [Il codice di associazione è visibile sul telefono, ma manca la notifica](#pairing-notification-missing)
  - [Il codice di associazione non è più valido o viene rifiutato subito](#pairing-code-fails)
- [Ripristinare una connessione interrotta](#reconnect-adb)
  - [La connessione cade a schermo bloccato o con l'app in background](#adb-background-disconnect)
  - [Cambio Wi-Fi o riavvio del telefono](#adb-reconnect-after-network)
  - [Il dispositivo risulta associato, ma non si connette](#adb-paired-no-connection)
- [Autorizzazioni ADB limitate](#adb-permissions)
  - [L'interruttore di debug non è selezionabile o non si attiva](#debugging-switch-blocked)
  - [Il dispositivo è connesso, ma le operazioni segnalano ancora autorizzazioni insufficienti](#adb-operation-denied)
  - [Alcuni file sono inaccessibili o gli screenshot sono neri](#adb-files-and-screenshots)
  - [L'installazione o l'aggiornamento di un APK non riesce](#adb-apk-installation)
    - [Le firme non corrispondono](#apk-signature-mismatch)
    - [Versione del sistema non compatibile](#apk-android-version)
    - [Pacchetto di installazione incompleto](#apk-missing-split)
    - [Non puoi sovrascrivere la versione installata con una precedente](#apk-version-downgrade)
    - [Verifica dell'installazione non riuscita](#apk-verification-failed)
    - [Conferma dell'installazione annullata](#apk-install-confirmation-cancelled)
- [Interruzioni del debug USB](#usb-debugging)
  - [Non compare la richiesta «Consenti debug USB»](#usb-authorization-missing)
  - [A schermo bloccato è disponibile solo la ricarica](#usb-locked-charge-only)
  - [La connessione cade dopo aver cambiato modalità USB](#usb-mode-disconnect)

Se non trovi l'interruttore Debug USB o Debug wireless, consulta le [indicazioni per la marca](#device-brands) del telefono o tablet. Se non riesci a connetterti, segui i [controlli per l'associazione wireless](#wireless-pairing). Se dopo la connessione il dispositivo [si disconnette spesso](#reconnect-adb) o [segnala autorizzazioni insufficienti](#adb-permissions), puoi andare direttamente ai passaggi corrispondenti.

<a id="device-brands"></a>

## Cerca per modello


<a id="choose-debugging-brand"></a>

### Scegli la marca

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### Il debug USB è attivo sul tablet Fire, ma il computer non lo trova

Fire OS 7, con «Fotocamera» (PTP) o un'altra modalità selezionata per l'USB.

1. Abbassa il pannello delle notifiche, apri la notifica USB e scegli «Trasferimento file». Se manca la notifica, cambia la modalità in «Impostazioni → Opzioni dispositivo → Opzioni sviluppatore → Connessione USB al computer».
2. Quando compare «Consenti debug USB», verifica che si tratti del tuo computer e consenti la connessione.

- [Connessione ADB dei tablet Amazon Fire](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### Il computer non riconosce il telefono quando colleghi un accessorio alla porta laterale

Quando usi entrambe le porte USB-C, di solito quella laterale ha la priorità e le funzioni della porta inferiore possono essere limitate.

1. Scollega prima l'accessorio USB-C laterale, lasciando solo il cavo dati che collega la porta inferiore al computer.
2. Controlla se il telefono compare nell'elenco dei dispositivi sul computer.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [Le due porte USB-C di ASUS](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Toccare il numero build non apre «Opzioni sviluppatore»

Android 14, versione del sistema 2.4.8.

1. Apri lo store Bigme, trova «Sistema → Impostazioni» e aggiorna l'app «Impostazioni».
2. Dopo l'aggiornamento, torna in «Informazioni sul telefono», tocca di nuovo il numero build e verifica se compaiono le «Opzioni sviluppatore».

- Bigme HiBreak Pro

- [Specifiche di sistema di HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### La ricerca di associazione si ferma appena esci da adb toolbox

Android 14, firmware 3.0.6, con «Aggiornamento app in background» (Background App Refresh) disponibile nelle impostazioni.

1. In «Impostazioni → Aggiornamento app in background», consenti ad adb toolbox di funzionare in background. Apri adb toolbox e ripeti l'associazione.

- Bigme HiBreak Pro Color

- [Specifiche di sistema di HiBreak Pro Color](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### Il Wi-Fi si disconnette quando il lettore va in sospensione

Android 12.

1. Apri «Impostazioni → Alimentazione» e aumenta il tempo di attesa prima della disconnessione di rete dopo la sospensione. Durante il debug puoi anche tenere lo schermo attivo.
2. Riattiva il lettore, verifica che il Wi-Fi sia connesso e «Debug wireless» attivo, poi connettiti da adb toolbox.

- Note Air3 C

- [Impostazioni di alimentazione e sospensione BOOX](https://help.boox.com/653d4/bf180/f6bee)
- [Specifiche di sistema ufficiali BOOX](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### adb toolbox si riavvia quando torni dalle impostazioni

Android 15, con versione del sistema precedente a FP5.VT2P.C.089.

1. Apri «Impostazioni → Sistema → Aggiornamento di sistema» e installa FP5.VT2P.C.089 o successiva.
2. Dopo il riavvio del telefono, ripeti l'associazione in adb toolbox.

- Fairphone 5

- [Note di rilascio di Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Il Wi-Fi a 6 GHz usato per il debug wireless non si connette

Fairphone 5 con Android 15 originale del produttore e versione del sistema precedente a FP5.VT31.C.114. Il problema è stato risolto in FP5.VT31.C.114.

1. Collega prima entrambi i dispositivi allo stesso Wi-Fi affidabile a 2.4 GHz o 5 GHz, poi ripeti l'associazione.
2. Se devi usare 6 GHz, installa FP5.VT31.C.114 o successiva da «Impostazioni → Sistema → Aggiornamento di sistema».

- [Correzione del Wi-Fi a 6 GHz su Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### Il debug USB è attivo, ma il telefono si ricarica soltanto

/e/OS 4.2, con «Limita USB» in «Trust» impostato per rifiutare sempre le connessioni USB.

1. Controlla «Limita USB» (Restrict USB) in «Impostazioni → Sicurezza e privacy → Altre impostazioni di sicurezza e privacy → Trust».
2. Se il telefono è tuo, puoi consentire temporaneamente le connessioni USB solo a schermo sbloccato. Sbloccalo e verifica se il computer lo riconosce. Al termine del debug, ripristina l'impostazione precedente.

- Fairphone 5

- [Versioni /e/OS supportate da Fairphone 5](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### «Trasferimento file» è selezionato, ma non compare l'autorizzazione al debug USB

Android 15.

1. Apri «Opzioni sviluppatore → Configurazione USB predefinita» e scegli «Nessun trasferimento di dati».
2. Mantieni il telefono sbloccato. Quando compare «Consenti debug USB», verifica che si tratti del tuo computer e autorizzalo.

- Fairphone 6（The Fairphone Gen. 6）

- [Versioni Android supportate da Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### La notifica di associazione scompare dopo la pulizia della memoria

Versione au, Android 16.

1. Riapri adb toolbox e avvia l'associazione.
2. Prima di inserire il codice di associazione, non toccare «メモリクリーナー» (pulizia memoria).

- arrows We2

- [Manuale utente arrows We2](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### Lo schermo rimane su Fastboot mode e ADB non trova il telefono

1. Seleziona «Start» con i tasti del volume e conferma con il tasto di accensione.
2. Dopo l'avvio di Android, sblocca il telefono, ricontrolla gli interruttori di debug e connettiti.

- [Modalità Fastboot di Android](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### La notifica di associazione non arriva con il risparmio energetico estremo attivo

Pixel 3 o successivi che supportano il risparmio energetico estremo.

1. Apri «Impostazioni → Batteria → Risparmio energetico → Risparmio energetico estremo».
2. Seleziona adb toolbox tra le app che possono continuare a funzionare, poi avvia l'associazione.

- [Risparmio energetico estremo su Pixel](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### La tastiera scompare appena tocchi la notifica di associazione

Il telefono usa Android 14 e ha Edge Gestures installato.

1. Sospendi prima Edge Gestures, poi espandi la notifica di associazione di adb toolbox, tocca il campo di input e inserisci il codice a sei cifre.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### L'associazione fallisce dopo aver inserito il codice su Wi-Fi 7

Android 15, con Wi-Fi 7 che usa contemporaneamente le bande a 5 GHz e 6 GHz.

1. Collega il telefono alla rete affidabile a 2.4 GHz dello stesso router. Se usi un altro dispositivo per l'associazione, collega anche quello alla stessa rete.
2. Apri sul telefono una nuova finestra di associazione e usa il nuovo codice a sei cifre.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### Il telefono risulta associato, ma non si connette

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Controlla il numero build in «Impostazioni → Informazioni sul telefono».
2. Se è questa la versione installata, applica prima gli aggiornamenti di sistema disponibili e poi ripeti l'associazione.

- [Note di rilascio di Android 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Il debug si disconnette dopo aver toccato il pulsante rapido Wi-Fi

Android 17 (CP3A.261005.005). Il telefono potrebbe essersi disconnesso dalla rete precedente anche se il Wi-Fi risulta ancora attivo.

1. Tieni premuto il pulsante rapido Wi-Fi per aprire l'elenco delle reti.
2. Ricollegati al Wi-Fi affidabile usato prima per il debug. Quando compare «Connesso», torna in «Debug wireless» per controllare l'indirizzo.

- Google Pixel 10a

- [Impostazioni della connessione Wi-Fi di Pixel](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Le app o i file originali non si trovano dopo l'accesso alla modalità riparazione

Pixel che supporta la modalità riparazione, con l'aggiornamento di dicembre 2023 di Android 14 o successivo installato.

1. Al termine della riparazione, il proprietario deve aprire «Impostazioni → Sistema → Modalità riparazione», uscire dalla modalità riparazione e verificare la propria identità quando richiesto.
2. Attendi il riavvio del telefono, poi apri adb toolbox per controllare le app o i file originali.

- [Modalità riparazione di Pixel](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### L'APK a 32 bit non si installa

Questi due modelli Pixel supportano solo app a 64 bit a partire da Android 13, preinstallato in fabbrica. Installando un APK a 32 bit potresti vedere INSTALL_FAILED_NO_MATCHING_ABIS.

1. Chiedi allo sviluppatore dell'app una versione a 64 bit e installala.

- Google Pixel 7
- Google Pixel 7 Pro

- [Compatibilità Android con le app a 64 bit](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### Compare un avviso di liquidi o corpi estranei nella porta USB e il computer non trova il telefono

1. Scollega il cavo USB. Se la porta è bagnata, spegni il telefono e lascialo asciugare a temperatura ambiente.
2. Ricollega il computer solo quando il sistema indica che puoi usare la porta USB.

- [Controlli per gli avvisi sulla porta USB di Pixel](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Non è possibile creare nuove connessioni USB a schermo bloccato

Android 16 o successivo, con «Protezione USB» attiva in Protezione avanzata.

1. Sblocca il telefono, poi collegalo al tuo computer.

- [Modelli Pixel e date di lancio](https://support.google.com/pixelphone/answer/15738422)
- [Versioni Android che supportano la protezione USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [Protezione USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### In «Informazioni sul telefono» non trovo un numero build da toccare

Sistema Android 11 originale di Hisense.

1. Apri «Impostazioni → Informazioni sul telefono» e tocca più volte «Versione kernel» finché compare il messaggio della modalità sviluppatore.
2. Torna nelle impostazioni e apri «Opzioni sviluppatore» per cercare l'interruttore di debug.

- Hisense A9（HLTE556N）


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### Le opzioni sviluppatore non compaiono dopo aver attivato «Mio figlio»

Magic UI 4–6 o MagicOS 7–11, con modalità minori attiva in «Gestione digitale» per telefono o tablet.

1. Nelle impostazioni, apri «Gestione digitale» del telefono o tablet e controlla se la modalità minori è attiva.
2. Chiedi al genitore di confermare se il debug è consentito. Se questa protezione deve restare attiva, usa un altro dispositivo su cui il debug è consentito.

- [Limitazioni ADB della modalità minori HONOR e versioni del sistema interessate](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [Limitazioni dei dispositivi in HONOR Digital Balance](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### «Debug wireless» non è presente nelle opzioni sviluppatore

HONOR 50 con Magic UI 5.0, oppure HONOR X30 con Magic UI 6.1 (Android 12).

1. Controlla la versione del sistema in «Impostazioni → Informazioni sul telefono». Su HONOR 50 puoi verificare la disponibilità di MagicOS 7.0 o successivo in «Sistema e aggiornamenti → Aggiornamento software».
2. Se l'interruttore manca anche dopo l'aggiornamento, puoi [attivare il debug wireless dal computer](open-wireless-debugging.md).

- HONOR 50 5G（荣耀 50）
- HONOR X30（荣耀 X30）


<a id="honor-70-wireless-auth-retry"></a>

##### Il dispositivo è associato, ma la prima connessione risulta non autorizzata

Android 14, durante la connessione a un indirizzo trovato automaticamente.

1. Verifica che la voce sia ancora in «Dispositivi associati». Torna in «Debug wireless» e annota l'IP e la porta di connessione attuali.
2. Inserisci manualmente indirizzo e porta in adb toolbox. Se il primo tentativo risulta non autorizzato, riprova una volta con gli stessi dati.
3. Se la connessione non riesce ancora, puoi [attivare il debug wireless dal computer](open-wireless-debugging.md) e usare una porta fissa.

- HONOR 70（荣耀 70，FNE-AN00）


<a id="honor-stay-connected-while-asleep"></a>

##### A schermo spento si interrompono sia il debug sia il Wi-Fi

Magic UI da 4 a 6 o MagicOS da 7 a 11, con l'opzione «Resta connesso quando il dispositivo è in sospensione» disponibile.

1. Cerca e attiva «Resta connesso quando il dispositivo è in sospensione» nelle impostazioni, poi torna in adb toolbox e riconnettiti.

- [Impostazioni per le disconnessioni Wi-Fi HONOR e versioni del sistema interessate](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [Connessione di rete durante la sospensione su HONOR](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### Il sistema chiude l'app quando spegni lo schermo o passi in background

MagicOS con «Avvio app» disponibile e adb toolbox ancora gestito automaticamente dal sistema.

1. Cerca «Avvio app» nelle impostazioni, trova adb toolbox e disattiva «Gestisci automaticamente».
2. Attiva «Esegui in background». Riapri adb toolbox, poi blocca lo schermo e riprova.

- [Esecuzione delle app in background su HONOR](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Dopo il riavvio il debug wireless risulta attivo, ma non si connette

MagicOS 11 (Android 17).

1. Sblocca il telefono e collegalo al Wi-Fi affidabile usato prima per il debug.
2. Apri «Opzioni sviluppatore → Debug wireless», disattiva e riattiva l'interruttore. Torna in adb toolbox e riconnettiti con l'indirizzo e la porta attuali della pagina.

- HONOR Magic8 Pro（BKQ-N49）

- [Modello e aggiornamenti di HONOR Magic8 Pro](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### I dati originali non si trovano dopo l'accesso alla modalità riparazione

Su Magic UI o MagicOS che supportano la modalità riparazione, i dati personali del proprietario vengono nascosti durante la riparazione.

1. Al termine della riparazione, il proprietario deve aprire «My HONOR → Servizi → Altro → Riparazione dispositivo → Modalità riparazione».
2. Se vuoi conservare i file creati durante la riparazione, esegui prima un backup. Disattiva la modalità riparazione, inserisci il codice di blocco schermo, poi torna in adb toolbox per connetterti.

- [Uscita dalla modalità riparazione HONOR e versioni del sistema interessate](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [Come la modalità riparazione HONOR protegge i dati personali](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### L'USB è collegato, ma il telefono non chiede di autorizzare il debug

MagicOS 7.0, con «Solo ricarica» selezionato per l'USB.

1. Verifica che «Debug USB» sia attivo. Se in «Opzioni sviluppatore → Seleziona configurazione USB» è presente «Sorgente audio», puoi selezionarla temporaneamente.
2. Quando compare la richiesta di debug, verifica che si tratti del tuo computer e tocca «Consenti», poi controlla l'elenco dei dispositivi. Al termine del debug, puoi ripristinare la modalità USB precedente.

- HONOR 80 GT（荣耀 80 GT，AGT-AN00）


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### Il debug USB si disattiva dopo aver lasciato le opzioni sviluppatore o dopo un periodo di inattività

1. Torna in «Opzioni sviluppatore» e attiva «Consenti debug ADB in modalità solo ricarica».
2. Poi attiva «Debug USB» e verifica se il computer riconosce il telefono.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### «Debug wireless» manca nelle opzioni sviluppatore

Alcune versioni di EMUI 10–13, EMUI 15.0 e HarmonyOS 2–4, oltre a EMUI 14.2 su Mate X3.

1. Apri «Impostazioni → Informazioni sul telefono», annota il numero di versione completo e confrontalo con le informazioni HUAWEI sotto.
2. Se questa versione non offre l'associazione wireless, HUAWEI consiglia di collegare il telefono al computer con un cavo USB dati per il debug.

- [Versioni HUAWEI prive dell'interruttore Debug wireless](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [EMUI 14.2 su HUAWEI Mate X3](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### Opzioni sviluppatore o Debug USB non si attivano in modalità minori

Telefono o tablet HUAWEI con modalità minori attiva in «Gestione digitale».

1. Chiedi al genitore di confermare se il debug è consentito su questo dispositivo.

- [Controlli per l'interruttore Debug USB di HUAWEI](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### Non trovo il codice di associazione wireless Android su HarmonyOS NEXT

adb toolbox non può connettersi via ADB ai telefoni con HarmonyOS NEXT. Questi telefoni usano il debug HDC.

1. Controlla prima la versione del sistema in «Impostazioni → Informazioni sul telefono».
2. Se in «卓易通» toccare «Opzioni sviluppatore» non produce effetti e non trovi il codice a sei cifre, usa un altro dispositivo Android che supporti ADB.

- [Modello e versione del sistema](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Modello e versione del prodotto](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [Sistemi che usano ADB e HDC](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [Debug HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [App compatibili con HarmonyOS di HUAWEI](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### La ricerca di associazione si ferma quando passi alle impostazioni

EMUI 9.0 o successivo, con «Avvio app» presente in Gestione telefono.

1. Apri «Gestione telefono → Avvio app» e trova adb toolbox.
2. Passa alla gestione manuale e consenti l'esecuzione in background, poi torna in adb toolbox per l'associazione.

- [Impostazioni HUAWEI per l'esecuzione in background](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Il telefono passa ai dati mobili quando il Wi-Fi è debole e il debug si disconnette

«Wi-Fi+» disponibile nelle impostazioni del telefono.

1. Apri le altre opzioni in «Impostazioni → Wi-Fi» e trova «Wi-Fi+».
2. Disattiva temporaneamente «Wi-Fi+» e ricollegati al Wi-Fi affidabile usato prima per il debug. Se devi riconnetterti, segui i controlli per [cambio Wi-Fi o riavvio del telefono](#adb-reconnect-after-network).

- [Wi-Fi+ di HUAWEI](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### Le opzioni sviluppatore funzionano, ma app e file non si trovano

Telefono o tablet HUAWEI in «Modalità manutenzione». L'impostazione è presente su alcuni telefoni con EMUI da 12 a 15.

1. Al termine della riparazione, il proprietario deve aprire l'avviso «Modalità manutenzione» nel pannello delle notifiche e scegliere «Disattiva». Può disattivarla anche in «My HUAWEI → Servizi → Servizi rapidi → Altro → Modalità manutenzione».
2. Inserisci il codice di blocco schermo quando richiesto e riconnettiti dopo l'uscita dalla modalità. Se vuoi conservare i file creati durante la riparazione, esegui un backup prima di uscire.

- [Limitazioni di app e file nella modalità manutenzione HUAWEI](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Versioni EMUI che supportano la modalità manutenzione HUAWEI](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite si connette, ma lo strumento ADB sul computer non trova il telefono

Per telefoni già connessi con la funzione HDB di HiSuite e che supportano «Debug USB».

1. HDB di HiSuite e «Debug USB» del telefono sono due interruttori distinti. Attiva «Debug USB» nelle «Opzioni sviluppatore» del telefono.
2. Quando compare «Consenti debug USB», verifica che si tratti del tuo computer affidabile e tocca «Consenti».

- [Connessioni HDB e ADB di HUAWEI HiSuite](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### ADB non funziona in modalità solo ricarica

Il telefono usa una versione di EMUI o HarmonyOS 4.x che supporta ADB. Cerca prima nelle «Opzioni sviluppatore» l'interruttore che consente il debug ADB in modalità solo ricarica.

1. Nelle opzioni sviluppatore, consenti il debug ADB in modalità «Solo ricarica».
2. Verifica che «Debug USB» sia attivo.

- [Modello e versione del sistema](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [Debug ADB in modalità solo ricarica](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### Alla prima installazione di un APK via ADB, il telefono mostra «Installa tramite USB»

XOS 16 (Android 16).

1. Controlla il messaggio sul telefono su cui stai installando l'app e verifica che l'installazione sia quella appena avviata da te.
2. Se il pacchetto proviene da una fonte affidabile, conferma sul telefono, poi torna in adb toolbox per vedere il risultato.

- Infinix HOT 60 Pro+（X6886）

- [Disponibilità dell'aggiornamento XOS 16 per Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB è connesso, ma l'installazione dell'APK viene rifiutata

Modello X678B con Android 14.

1. Controlla prima se l'app è disponibile nello store.
2. Se l'app è disponibile solo come APK, verifica che il file provenga dal suo sviluppatore e aprilo con il gestore file sul telefono in cui vuoi installarla. Se viene ancora bloccato, leggi attentamente l'avviso e chiedi allo sviluppatore quale versione sia adatta.

- Infinix NOTE 30 Pro（X678B）


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### L'app smette di cercare il servizio di associazione quando passi alle impostazioni

Se la ricerca si ferma quando passi alle impostazioni, controlla se nelle impostazioni della batteria è presente «Consumo elevato in background» o «Gestione consumo in background». L'impostazione è disponibile anche su alcuni dispositivi OriginOS 6.

1. Apri «Impostazioni → Batteria → Consumo elevato in background» o «Gestione consumo in background», trova adb toolbox e consenti l'esecuzione in background, poi riavvia l'associazione.


<a id="iqoo-usb-simulated-touch"></a>

##### L'USB è connesso, ma i tocchi simulati non funzionano

Alcuni telefoni OriginOS o Funtouch OS offrono «Simulazione tocchi USB» nelle «Opzioni sviluppatore».

1. Attiva «Simulazione tocchi USB» nelle «Opzioni sviluppatore», poi prova di nuovo un tocco.
2. Al termine del debug, ripristina lo stato originale dell'interruttore.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Opzioni sviluppatore o Debug USB non si aprono su un telefono gestito

Se il telefono è gestito da Kyocera Device Control 6.0, l'amministratore può disattivare le opzioni sviluppatore o il debug USB. Il problema può presentarsi anche su DuraForce EX con Android da 13 a 15.

1. Se non si apre l'intera sezione «Opzioni sviluppatore», chiedi all'amministratore di controllare «Disattiva funzioni di debug» (デバッグ機能の無効化) in Device Control.
2. Se non si attiva solo Debug USB, chiedi all'amministratore di controllare «Disattiva debug USB» (USB デバッグの無効化) in «Restrizioni USB».

- [Dispositivi e sistemi supportati da Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Criteri di debug di Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### Il computer non riconosce il tablet quando usi entrambe le porte USB-C

Se entrambe le porte USB-C hanno accessori o cavi collegati, il tablet dà la priorità alla porta laterale da 10 Gbps.

1. Scollega prima l'accessorio dall'altra porta USB-C, lasciando solo il cavo collegato al computer.
2. Se il computer è collegato alla porta inferiore, usa quella laterale da 10 Gbps e verifica se il computer trova il tablet.

- Lenovo Legion Tab（TB320FC）

- [Schema e priorità delle porte USB-C di Lenovo Legion Tab](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Il telefono Flyme è connesso, ma le operazioni segnalano autorizzazioni insufficienti

Controlla prima se nelle «Opzioni sviluppatore» è presente «Protezione pagamenti Flyme».

1. Se hai verificato che «Protezione pagamenti Flyme» blocca l'operazione, annota prima lo stato dell'interruttore e disattivalo temporaneamente. Finché è disattivato, la protezione dei pagamenti è sospesa.
2. Riconnettiti e ripeti l'operazione bloccata. Al termine del debug, ripristina lo stato originale dell'interruttore.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### La modalità sviluppatore è attiva, ma non trovo l'interruttore Debug USB

Android 11, versione del sistema MAS_EPD305_L81B804_T44_V09.

1. Apri «Impostazioni → Gestione app» del lettore e attiva «Debug USB» al suo interno.
2. Controlla se il dispositivo compare sul computer. Se non lo trovi ancora, consulta [Interruzioni del debug USB](#usb-debugging).

- Moaan InkPalm Plus（墨案迷你阅 Plus）


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Dopo un riavvio successivo al debug USB, il debug wireless mostra l'IP ma non la porta

Android 15, con telefono riavviato dopo aver usato il debug USB.

1. Nelle «Opzioni sviluppatore» del telefono di destinazione, disattiva e riattiva «Debug wireless».
2. Attendi che compaiano sia l'IP sia la porta, poi torna in adb toolbox e connettiti con la nuova porta.

- motorola edge 40 neo

- [Manuale Android 15 di motorola edge 40 neo](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### L'app nella cartella sicura non riceve la notifica di associazione

Su Android 13, 14 o 16, se adb toolbox è installato nella «Cartella sicura» di Moto Secure, controlla prima se la cartella nasconde le notifiche.

1. Puoi eseguire l'associazione direttamente con adb toolbox fuori dalla cartella sicura.
2. Per associare dall'interno della cartella, sblocca prima la cartella sicura e apri «Gestione notifiche» dal menu. Nelle versioni più recenti devi prima toccare «Altre impostazioni». Consenti la visualizzazione delle notifiche e ripeti l'associazione.

- [Notifiche di Moto Secure su Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Notifiche di Moto Secure su Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Notifiche di Moto Secure su Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### La notifica di associazione non compare dopo aver attivato Moto Unplugged

Su Android 14 e 16, Moto Unplugged nasconde le notifiche nel pannello delle notifiche.

1. Termina Moto Unplugged dalle impostazioni rapide o dal widget della schermata Home.
2. Riapri adb toolbox per l'associazione, abbassa il pannello delle notifiche e verifica che la notifica di associazione sia visibile.

- [Manuale Moto Unplugged per Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Manuale Moto Unplugged per Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### Il risparmio energetico rende grigia l'icona di adb toolbox e nasconde la notifica di associazione

Android 16, con «Risparmio energetico massimo» (Maximum battery saver) attivo.

1. Abbassa le impostazioni rapide, tieni premuto «Risparmio energetico» e torna a «Risparmio energetico standard» oppure disattiva temporaneamente il risparmio energetico.
2. Attendi che l'icona di adb toolbox torni normale, poi apri l'app per l'associazione.

- [Risparmio energetico massimo di Motorola su Android 16](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### La connessione funziona a schermo acceso, ma cade quando lo spegni

Android 16.

1. Apri «Impostazioni → Batteria → Ottimizzazione standby app» e seleziona adb toolbox.
2. Disattiva l'ottimizzazione automatica dell'app e imposta «Ottimizzazione sospensione in standby» (Standby sleep optimization) su «Non ottimizzare», poi spegni lo schermo e riprova.

- moto g35 5G

- [Ottimizzazione standby di moto g35 5G](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### La notifica di associazione non si apre durante la condivisione dello schermo

Modello CPH2451 con OxygenOS 15.0.0.203.

1. Termina prima la condivisione dello schermo, poi ripeti l'associazione. Se non vedi ancora la notifica, consulta [codice visibile sul telefono ma notifica assente](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### Il debug si disconnette brevemente quando blocchi o sblocchi lo schermo

Android 16, durante la connessione con porta fissa 5555.

1. Attendi che il dispositivo torni online, poi riprendi l'operazione interrotta.
2. Se il dispositivo rimane offline, riconnettiti da adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### Autorizzazioni ADB limitate

OnePlus Nord CE5 (OxygenOS 16.0.0) connesso ma con errori di autorizzazione durante le operazioni, oppure OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)) senza «Monitoraggio autorizzazioni».

1. Apri «Opzioni sviluppatore» e cerca l'interruttore indicato sotto. Prima di modificarlo, annota se è attivo o disattivo.
2. Se si chiama «Monitoraggio autorizzazioni», disattivalo. Se si chiama «Disattiva monitoraggio autorizzazioni» o «Disattiva ottimizzazione di sistema» (Disable system optimization), attivalo temporaneamente.
3. Riconnettiti da adb toolbox e verifica se l'operazione bloccata funziona. Al termine del debug, ripristina lo stato originale dell'interruttore.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### Il trasferimento file funziona, ma il computer non trova il dispositivo per il debug USB

Il telefono usa OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) e il computer Windows 10.

1. Se nelle opzioni sviluppatore è presente «Disattiva monitoraggio autorizzazioni», puoi attivarlo temporaneamente, poi riavviare il telefono e scegliere «Trasferimento file» per l'USB.
2. Controlla l'elenco dei dispositivi. Quando il telefono torna autorizzato, ripristina lo stato originale di «Disattiva monitoraggio autorizzazioni» e verifica che la connessione funzioni ancora.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### Le opzioni sviluppatore non si trovano dopo l'ottimizzazione con Gestione telefono

1. Apri «Impostazioni → Informazioni sul dispositivo → Versione» e tocca «Numero build» 7 volte di seguito.
2. Torna in «Opzioni sviluppatore» e verifica che «Debug wireless» sia attivo.

- [Opzioni sviluppatore di OPPO](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### Il telefono è connesso al Wi-Fi, ma solo adb toolbox non riesce a raggiungere un altro dispositivo

ColorOS 7 o successivo, con impostazioni separate per l'accesso alla rete delle app.

1. Apri «Impostazioni → Rete mobile» o «Scheda SIM e dati mobili», poi «Utilizzo dati → Autorizzazioni di rete».
2. Trova adb toolbox e consenti l'uso del Wi-Fi. Se il dispositivo non viene ancora trovato, consulta [La ricerca del servizio di associazione non termina](#pairing-service-search).

- [Autorizzazioni di rete di OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### TCP/IP può smettere di funzionare dopo la disconnessione o quando lo schermo si spegne

Su alcuni telefoni OPPO, la porta TCP/IP può smettere di funzionare dopo la disconnessione o quando lo schermo si spegne. Se non riesci a riconnetterti, riattiva TCP/IP.

1. Collega il telefono al computer con un cavo USB, poi riattiva TCP/IP seguendo la guida [Attivare il debug wireless dal computer](open-wireless-debugging.md).
2. Torna in adb toolbox e riconnetti il dispositivo.


<a id="oppo-adb-permissions"></a>

##### Autorizzazioni ADB limitate

Se l'operazione segnala autorizzazioni insufficienti, cerca prima «Monitoraggio autorizzazioni» nelle «Opzioni sviluppatore».

1. Annota lo stato originale dell'interruttore. Se si chiama «Monitoraggio autorizzazioni», disattivalo; se si chiama «Disattiva monitoraggio autorizzazioni», attivalo.
2. Riconnettiti e ripeti l'operazione bloccata. Al termine del debug, ripristina lo stato originale dell'interruttore.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### Le opzioni sviluppatore non si trovano dopo una scansione con Gestione telefono

1. Apri «Informazioni sul telefono» e tocca più volte la versione OS o MIUI.
2. Torna in «Impostazioni aggiuntive», apri «Opzioni sviluppatore» e controlla «Debug USB».
3. Esegui scansioni o ottimizzazioni con Gestione telefono dopo aver terminato il debug.

- [Le opzioni sviluppatore scompaiono dopo l'ottimizzazione con Gestione telefono](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### L'associazione fallisce subito dopo aver inserito il codice

Controlla prima se in «Gestione notifiche» di MIUI è presente «Impostazioni di visualizzazione notifiche».

1. Apri «Gestione notifiche → Impostazioni di visualizzazione notifiche» e scegli «Stile Android».
2. Riapri la finestra del codice e inserisci il nuovo codice a sei cifre nella notifica di associazione.
3. Quando compare una nuova voce in «Debug wireless → Dispositivi associati», connettiti da adb toolbox.


<a id="poco-adb-permissions"></a>

##### Il telefono è connesso, ma l'operazione segnala autorizzazioni insufficienti

Controlla prima se nelle «Opzioni sviluppatore» è presente «Debug USB (Impostazioni di sicurezza)».

1. Nelle opzioni sviluppatore, attiva sia «Debug USB» sia «Debug USB (Impostazioni di sicurezza)».
2. Se il telefono richiede la verifica dell'account o della SIM, segui le istruzioni sullo schermo.
3. Dopo esserti riconnesso, ripeti l'operazione che segnalava autorizzazioni insufficienti. I file privati delle altre app potrebbero restare inaccessibili.


<a id="poco-miui-debugging-account"></a>

##### Il telefono chiede di accedere all'account o inserire una SIM quando attivi il debug

Su alcuni telefoni MIUI o HyperOS, questo messaggio compare quando attivi «Debug USB (Impostazioni di sicurezza)» o «Installa tramite USB».

1. Mantieni il telefono connesso a Internet e segui le istruzioni per accedere al tuo account Xiaomi oppure verifica che il telefono riconosca la tua SIM.
2. Torna in «Opzioni sviluppatore» e riprova ad attivarlo. Se compare ancora «Temporaneamente limitato», contatta l'assistenza Xiaomi.

- [Limitazioni SIM per l'installazione USB di Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

##### Il telefono è connesso, ma la simulazione dei tasti non risponde

Android 12, con «Debug USB (Impostazioni di sicurezza)» disponibile nelle opzioni sviluppatore.

1. Attiva «Debug USB» e «Debug USB (Impostazioni di sicurezza)» nelle opzioni sviluppatore.
2. Se il sistema richiede la verifica dell'account o della SIM, completala prima seguendo le istruzioni sul telefono.
3. Riavvia il telefono, riconnettiti da adb toolbox e prova di nuovo i tasti.

- POCO F3

- [Impostazioni ufficiali Android per il debug dei dispositivi](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### La connessione al debug wireless funziona, ma le operazioni segnalano ancora autorizzazioni insufficienti

Android 13 (realme UI 4.0), con «Disattiva monitoraggio autorizzazioni» presente nelle opzioni sviluppatore.

1. Nelle «Opzioni sviluppatore», scorri fino ad «App» e attiva «Disattiva monitoraggio autorizzazioni» in fondo a quel gruppo.
2. Torna in adb toolbox e ripeti l'operazione che segnalava autorizzazioni insufficienti. Al termine del debug, ripristina lo stato originale dell'interruttore.

- realme GT 2 Pro

- [Sistema Android 13 di realme GT 2 Pro](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Dopo l'aggiornamento l'USB ricarica soltanto e non chiede la modalità d'uso

REDMAGICOS10.0.6MR1_EU, con Debug USB attivo ma dispositivo in sola ricarica.

1. Salva prima ciò su cui stai lavorando. Spegni completamente il telefono e riaccendilo con il tasto di accensione.
2. Se il problema si ripete, controlla la disponibilità di aggiornamenti in «Aggiornamento di sistema».

- REDMAGIC 9S Pro（NX769J）

- [Note di aggiornamento ufficiali di REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### Il dispositivo non si trova a schermo spento e ricompare quando lo accendi

HyperOS OS4.0.5 (Android 16).

1. Riattiva prima il telefono di destinazione e controlla l'IP e la porta di connessione attuali nella pagina principale di «Debug wireless».
2. Se l'associazione precedente è ancora presente, riconnettiti da adb toolbox con questi dati.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### Il telefono si spegne all'ora programmata e interrompe il debug

Se la connessione cade sempre alla stessa ora, controlla prima se è programmato lo spegnimento del telefono.

1. Apri «Impostazioni → Batteria → Altre funzioni → Accensione/spegnimento programmati» e controlla l'ora di spegnimento.
2. Sposta l'ora di spegnimento a dopo il termine del debug. Se il telefono è già spento, accendilo e sbloccalo, poi controlla «Debug wireless» e riconnettiti.

- REDMI Note 13 Pro 5G

- [Controlli per l'accensione e lo spegnimento automatici di REDMI Note 13 Pro 5G](https://www.mi.com/global/support/faq/details/KA-569519/)

##### Il telefono è connesso, ma la simulazione dei tasti non risponde

Android 12, con «Debug USB (Impostazioni di sicurezza)» disponibile nelle opzioni sviluppatore.

1. Attiva «Debug USB» e «Debug USB (Impostazioni di sicurezza)» nelle opzioni sviluppatore.
2. Se il sistema richiede la verifica dell'account o della SIM, completala prima seguendo le istruzioni sul telefono.
3. Riavvia il telefono, riconnettiti da adb toolbox e prova di nuovo i tasti.

- Redmi K40

- [Impostazioni ufficiali Android per il debug dei dispositivi](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### Il telefono chiede di accedere all'account o inserire una SIM quando attivi il debug

Su alcuni telefoni MIUI o HyperOS, questo messaggio compare quando attivi «Debug USB (Impostazioni di sicurezza)» o «Installa tramite USB».

1. Mantieni il telefono connesso a Internet e segui le istruzioni per accedere al tuo account Xiaomi oppure verifica che il telefono riconosca la tua SIM.
2. Torna in «Opzioni sviluppatore» e riprova ad attivarlo. Se compare ancora «Temporaneamente limitato», contatta l'assistenza Xiaomi.

- [Limitazioni SIM per l'installazione USB di Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### L'intera sezione «Opzioni sviluppatore» non si apre

Telefono Samsung gestito da un'organizzazione, con Android 11 o successivo.

1. Chiedi all'amministratore di verificare se Knox Guard ha disattivato ADB e la modalità sviluppatore.

- [Criteri di debug di Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### Il debug non funziona con «Blocco automatico» attivo

One UI 6.0 o successiva. Se su Galaxy S23 Ultra entrambi gli interruttori di debug non sono selezionabili, controlla prima anche «Blocco automatico».

1. Apri «Impostazioni → Sicurezza e privacy → Blocco automatico» e controlla se è attivo.
2. Verifica che il dispositivo sia tuo e che dispositivi e rete nelle vicinanze siano affidabili, poi disattiva temporaneamente «Blocco automatico». Torna in «Opzioni sviluppatore» e attiva il debug necessario. Al termine, riattiva la protezione.
3. Se il debug funzionava e dopo un po' viene bloccato di nuovo, controlla se «Attivazione automatica» è attiva. Su One UI 8.5 o successiva, con questa impostazione «Blocco automatico» si riattiva da solo dopo circa 30 minuti.
4. Se un dispositivo gestito da un'azienda o una scuola non consente di modificare questo interruttore, chiedi all'amministratore di controllare le impostazioni di blocco automatico.

- [Modello e versione One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [Modello e annuncio di aggiornamento One UI](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Blocco automatico e limitazioni USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Riattivazione di Blocco automatico Samsung dopo 30 minuti](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Criteri di blocco automatico sui dispositivi Samsung gestiti](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### Il codice di associazione è sul telefono, ma nella notifica manca il campo di input

1. Apri «Impostazioni → Notifiche → Impostazioni avanzate» e attiva «Gestisci categorie di notifiche per ogni app».
2. In «Impostazioni → App → adb toolbox → Notifiche → Categorie di notifiche», attiva «Rilevamento associazione wireless». Ripeti l'associazione. Se la notifica non arriva ancora, consulta [codice visibile sul telefono ma notifica assente](#pairing-notification-missing).

- [Categorie di notifiche delle app Samsung](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### adb toolbox nell'Area Personale non riceve la notifica di associazione

adb toolbox è installato nell'«Area Personale» di Samsung.

1. Apri «Area Personale → Altre opzioni → Impostazioni → Notifiche → Notifiche app» e verifica che le notifiche siano consentite per adb toolbox.
2. Se la notifica manca solo quando l'Area Personale è bloccata, sbloccala prima, poi apri adb toolbox al suo interno e ripeti l'associazione.

- [Problemi di notifiche nell'Area Personale Samsung](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### La notifica di associazione non compare neppure nel pannello con Non disturbare attivo

In «Non disturbare» è selezionato «Nascondi tutto» o «Nascondi dal pannello notifiche».

1. Tieni premuto «Non disturbare» nelle impostazioni rapide e apri «Consentiti durante Non disturbare → Notifiche app».
2. Aggiungi adb toolbox alle app di cui sono consentite le notifiche, poi avvia l'associazione.

- [Notifiche di Non disturbare su Samsung](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### adb toolbox smette di cercare quando passi alle impostazioni

1. Apri «Impostazioni → Batteria → Limiti per l'uso in background → App in sospensione avanzata».
2. Se adb toolbox è nell'elenco, rimuovilo, poi apri l'app per l'associazione. Se il dispositivo non viene ancora trovato, consulta [La ricerca del servizio di associazione non termina](#pairing-service-search).

- [App in sospensione avanzata su Samsung](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### Il telefono si riavvia da solo quando è inattivo e interrompe il debug

Se il telefono si riavvia da solo, controlla prima se «Riavvia quando necessario» o «Riavvia in base al programma» è attivo in «Assistenza dispositivo».

1. Controlla le impostazioni in «Impostazioni → Assistenza dispositivo → Ottimizzazione automatica → Riavvio automatico».
2. Durante il debug puoi disattivare temporaneamente «Riavvia quando necessario» o posticipare il riavvio programmato.
3. Se il telefono si è già riavviato, sbloccalo prima, poi controlla «Debug wireless» e riconnettiti.

- [Ottimizzazione e riavvio automatici di Samsung](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### Il debug si disconnette dopo aver inserito il PIN di blocco schermo

Android 16, con connessione Wi-Fi a porta fissa o USB.

1. Sblocca il telefono e attendi la schermata Home, poi connettiti da adb toolbox.
2. Quando il dispositivo torna online, riprendi l'operazione interrotta.

- Samsung Galaxy S21 FE 5G（SM-G990B）

- [Modello e manuale Android 16 di Samsung Galaxy S21 FE](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### Le app o i file originali non si trovano in modalità manutenzione

One UI 5 o successiva.

1. Al termine della riparazione, il proprietario deve aprire «Impostazioni → Assistenza dispositivo → Modalità manutenzione», scegliere di uscire e riavviare, quindi verificare la propria identità quando richiesto.
2. Dopo il riavvio, torna al tuo account e apri adb toolbox per vedere le app o i file originali.

- [Modalità manutenzione di Samsung](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### I file salvati dalla copia dell'app di messaggistica non si trovano in adb toolbox

Su Galaxy Note10+ con Android 11, i file scaricati con «Doppio account» (Dual Messenger) vengono salvati separatamente.

1. Sul telefono apri «Archivio → Memoria interna → DualApp → DCIM», poi la cartella dell'app di messaggistica.
2. Se «Archivio» consente la copia o la condivisione, salva il file in una normale cartella dell'account del proprietario, come «Download», poi torna in adb toolbox per visualizzarlo.

- Samsung Galaxy Note10+

- [Doppio account di Samsung](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### Molte app non consentono screenshot su un Samsung gestito da un'azienda o una scuola

Android 8 o successivo, con Knox Manage e «Autorizzazione screenshot» disattivata dall'amministratore.

1. Apri alcune pagine normali sul telefono o nel profilo di lavoro e prova la funzione screenshot del telefono.
2. Se il telefono indica che gli screenshot sono limitati dall'amministratore, chiedigli di controllare l'autorizzazione screenshot in Knox Manage.

- [Autorizzazione screenshot di Samsung Knox Manage](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### La connessione cade collegando il computer o cambiando modalità USB

La connessione cade quando Galaxy S20 (One UI 5.1, Android 13) viene collegato al computer, oppure quando su Galaxy S23 (One UI 9, Android 17) selezioni «Trasferimento file» per l'USB.

1. Attendi che il telefono ricompaia nell'elenco dei dispositivi.
2. Dopo la riconnessione, riprendi l'operazione interrotta.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Versioni del sistema Samsung One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### Il telefono esce da DeX quando lo colleghi al computer per il debug mentre è su DeX Station

Il telefono sta eseguendo DeX tramite la base DeX Station.

1. Per continuare a usare DeX, collega il telefono e il dispositivo usato per il debug alla stessa rete affidabile.
2. Se il telefono supporta il debug wireless, puoi continuare tramite connessione wireless.

- [Debug con Samsung DeX Station](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### Dopo un'ora di blocco schermo, collegare il telefono al computer permette solo la ricarica

One UI 7, con «Blocca connessioni USB quando bloccato» attivo. Dopo un'ora di blocco schermo, i nuovi dispositivi USB sono soggetti a limitazioni.

1. Quando il sistema chiede di sbloccare e ricollegare, sblocca prima il telefono.
2. Ricollegalo al computer e verifica se il debug USB è tornato disponibile.

- [Limitazioni USB a schermo bloccato in Samsung One UI 7](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### Il servizio di associazione non viene trovato con il risparmio energetico attivo

Con «長エネスイッチ» attivo.

1. Disattiva temporaneamente «長エネスイッチ» e rimani connesso allo stesso Wi-Fi.
2. Torna in adb toolbox e ripeti l'associazione.

- AQUOS sense8

- [Risparmio energetico di AQUOS sense8](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### Il telefono si spegne automaticamente poco dopo essere stato rimosso dalla base di ricarica

Android 14, con «Risparmio energetico USB» configurato per lo spegnimento automatico dopo la disconnessione dell'alimentazione.

1. Accendi e sblocca il telefono, poi cerca «Risparmio energetico USB» (USB Power Saving) in «Impostazioni → Batteria».
2. Controlla lo spegnimento automatico «Dopo la disconnessione dell'alimentazione» (Automatic power OFF). Se l'hai configurato tu, puoi aumentare l'attesa o disattivarlo, poi tornare in adb toolbox per connetterti.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Risparmio energetico USB di Sonim XP Pro](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Risparmio energetico USB di Sonim XP Pro Thermal](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### Con STAMINA attivo, il servizio di associazione non viene trovato quando passi alle impostazioni

Verifica prima che STAMINA sia attivo e che il sistema consenta di impostare separatamente il consumo delle app in background.

1. Apri «Impostazioni → App → adb toolbox → Utilizzo batteria app».
2. Attiva «Consenti utilizzo in background», scegli «Senza restrizioni», poi torna in adb toolbox per l'associazione.

- [Impostazioni Sony STAMINA](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Utilizzo della batteria delle app Sony](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### Dopo la connessione USB compare la finestra per scegliere la modalità d'uso

1. Mantieni la modalità attuale e chiudi la finestra.
2. Se compare anche «Consenti debug USB», verifica che si tratti del tuo computer prima di autorizzarlo.
3. Torna al computer e controlla se il telefono è ancora nell'elenco dei dispositivi.

- [Connessione USB di Xperia](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Il numero build non si trova e il pulsante di conferma non apre le opzioni sviluppatore

Android 11, con «SVN» presente in «Informazioni software».

1. Sul telefono apri «Impostazioni → Informazioni sul telefono → Informazioni software» e sposta il cursore su «SVN».
2. Premi più volte il tasto funzione sinistro sotto lo schermo finché compare il messaggio di attivazione della modalità sviluppatore. Torna nelle impostazioni e verifica se sono comparse le «Opzioni sviluppatore».

- TCL FLIP Go（4058W）

- [Modello ufficiale e assistenza TCL FLIP Go](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### La ricerca di associazione si ferma quando lo schermo si spegne

Jelly 2 (Android 11) e Jelly Star (Android 13). Se hai modificato l'ottimizzazione della batteria ma la ricerca si ferma ancora a schermo spento, controlla anche le due impostazioni sotto.

1. Apri «Impostazioni → DuraSpeed» e consenti ad adb toolbox di funzionare in background.
2. In «Impostazioni → Assistenza intelligente → App blocker», verifica che adb toolbox non sia bloccato, poi ripeti l'associazione.

- [Esecuzione in background su Android 11](https://www.unihertz.com/products/jelly-2)
- [Esecuzione in background su Android 13](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### La ricerca si ferma quando passi alle impostazioni o spegni lo schermo

OriginOS con «Gestione consumo in background» nelle impostazioni della batteria.

1. Se solo adb toolbox smette di cercare, selezionalo in «Impostazioni → Batteria → Gestione consumo in background» e attiva «Consenti consumo elevato in background».
2. Se si interrompe anche il Wi-Fi quando «Modalità sospensione» è attiva, disattivala temporaneamente in «Impostazioni → Batteria». Ricollegati al Wi-Fi, poi riconnettiti da adb toolbox.

- [Consumo in background e connessione di rete di vivo](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [Disconnessioni wireless nella modalità sospensione di vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### Il telefono passa ai dati mobili quando il debug si disconnette

OriginOS con «Assistente di rete» e «Cambia automaticamente rete dati» attivo.

1. Disattiva temporaneamente «Cambia automaticamente rete dati» in «Impostazioni → WLAN → Assistente di rete». Ricollegati al Wi-Fi precedente, poi apri adb toolbox e riconnettiti.

- [Controlli sul cambio automatico della rete dati di vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### Lo screenshot della pagina di inserimento password è nero

OriginOS 4 (Android 14), con «Input sicuro» o protezione dagli screenshot e dalla registrazione dello schermo attiva.

1. Inserisci la password sul telefono. Esci dalla pagina della password prima di acquisire lo screenshot.

- vivo S18

- [Specifiche di sistema di vivo S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### L'USB è connesso, ma i tocchi simulati non funzionano

Alcuni telefoni OriginOS o Funtouch OS offrono «Simulazione tocchi USB» nelle «Opzioni sviluppatore».

1. Attiva «Simulazione tocchi USB» nelle «Opzioni sviluppatore», poi prova di nuovo un tocco.
2. Al termine del debug, ripristina lo stato originale dell'interruttore.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### Le opzioni sviluppatore non si trovano dopo una scansione con Gestione telefono

1. Apri «Informazioni sul telefono» e tocca più volte la versione OS o MIUI.
2. Torna in «Impostazioni aggiuntive», apri «Opzioni sviluppatore» e controlla «Debug USB».
3. Esegui scansioni o ottimizzazioni con Gestione telefono dopo aver terminato il debug.

- [Modello e versione del sistema](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Funzioni di Gestione telefono](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Opzioni sviluppatore nascoste dopo l'ottimizzazione](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Dove trovare le opzioni sviluppatore](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### L'associazione fallisce subito dopo aver inserito il codice

Controlla prima se in «Gestione notifiche» di MIUI è presente «Impostazioni di visualizzazione notifiche».

1. Apri «Gestione notifiche → Impostazioni di visualizzazione notifiche» e scegli «Stile Android».
2. Riapri la finestra del codice e inserisci il nuovo codice a sei cifre nella notifica di associazione.
3. Quando compare una nuova voce in «Debug wireless → Dispositivi associati», connettiti da adb toolbox.


<a id="xiaomi-network-switching"></a>

##### Il debug si disconnette dopo il cambio automatico di rete del telefono

Se il telefono ha cambiato rete quando è caduta la connessione, controlla se nelle impostazioni è presente «Cambio rete».

1. Apri «Impostazioni → Wi-Fi → Accelerazione rete» e trova «Cambio rete».
2. Disattiva temporaneamente «Cambio rete» e ricollegati al Wi-Fi affidabile usato per il debug. Se il debug non si connette ancora, consulta [Cambio Wi-Fi o riavvio del telefono](#adb-reconnect-after-network).

- [Cambio rete di Xiaomi](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### Il telefono è connesso, ma la simulazione dei tasti non risponde

Android 12, con «Debug USB (Impostazioni di sicurezza)» disponibile nelle opzioni sviluppatore.

1. Attiva «Debug USB» e «Debug USB (Impostazioni di sicurezza)» nelle opzioni sviluppatore.
2. Se il sistema richiede la verifica dell'account o della SIM, completala prima seguendo le istruzioni sul telefono.
3. Riavvia il telefono, riconnettiti da adb toolbox e prova di nuovo i tasti.

- Mi 11X

- [Impostazioni ufficiali Android per il debug dei dispositivi](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### Il telefono è connesso, ma l'operazione segnala autorizzazioni insufficienti

Controlla prima se nelle «Opzioni sviluppatore» è presente «Debug USB (Impostazioni di sicurezza)».

1. Nelle opzioni sviluppatore, attiva sia «Debug USB» sia «Debug USB (Impostazioni di sicurezza)».
2. Se il telefono richiede la verifica dell'account o della SIM, segui le istruzioni sullo schermo.
3. Dopo esserti riconnesso, ripeti l'operazione che segnalava autorizzazioni insufficienti. I file privati delle altre app potrebbero restare inaccessibili.
4. Se la simulazione dei tasti non risponde ancora, riavvia il telefono. Riconnettiti e verifica se i tasti funzionano.


<a id="miui-debugging-sim-account"></a>

##### Il telefono chiede di accedere all'account o inserire una SIM quando attivi il debug

Su alcuni telefoni MIUI o HyperOS, questo messaggio compare quando attivi «Debug USB (Impostazioni di sicurezza)» o «Installa tramite USB».

1. Mantieni il telefono connesso a Internet e segui le istruzioni per accedere al tuo account Xiaomi oppure verifica che il telefono riconosca la tua SIM.
2. Torna in «Opzioni sviluppatore» e riprova ad attivarlo. Se compare ancora «Temporaneamente limitato», contatta l'assistenza Xiaomi.

- [Limitazioni SIM per l'installazione USB di Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Si apre l'app originale invece della sua copia

Telefono con MIUI o HyperOS e l’opzione «App clonate» attiva.

1. Nella schermata Home del telefono di destinazione, tocca l'icona dell'app con il simbolo della copia.
2. Quando vedi l'account della copia dell'app, continua l'operazione.

- [App clonate di Xiaomi](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Avviare app per utente su Android](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB è connesso, ma l'installazione di APK tramite USB viene bloccata

MIUI con un interruttore separato «Installa tramite USB» nelle «Opzioni sviluppatore» e errore INSTALL_FAILED_USER_RESTRICTED durante l'installazione.

1. Verifica prima che il pacchetto provenga da una fonte affidabile. Sblocca il telefono e controlla se c'è una richiesta di installazione da confermare.
2. Se «Installa tramite USB» è disattivo, attivalo e installa l'APK. Puoi anche installare l'app direttamente dallo store originale.
3. Se per attivare «Installa tramite USB» devi accedere all'account o verificare la SIM, consulta [Il telefono richiede l'accesso all'account o una SIM](#miui-debugging-sim-account).

- [Limitazioni dell'installazione USB di Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Scegli il sistema

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### Il firewall blocca la connessione wireless

Se hai limitato l'uso del Wi-Fi o della rete in background di adb toolbox in «Firewall», controlla questa impostazione.

1. Apri il firewall di CalyxOS, consenti ad adb toolbox di usare la rete attuale e ripeti l'associazione.

- [Consentire l'accesso alla rete nel firewall di CalyxOS](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### Il debug USB non può iniziare a schermo bloccato

Con le impostazioni USB predefinite, il blocco schermo limita i nuovi dispositivi USB. Se Fairphone 5 consente ancora nuovi dispositivi USB a schermo bloccato, puoi aggiornare a CalyxOS 6.4.1 o successivo.

1. Sblocca prima il telefono, poi ricollegalo al tuo computer.
2. Se anche dopo lo sblocco è disponibile solo la ricarica, controlla se in «Impostazioni → Sicurezza e privacy → Limita USB» è selezionato il rifiuto permanente. Se le connessioni sono consentite ma non compare la richiesta, consulta [Nessuna richiesta di autorizzazione al debug USB](#usb-authorization-missing).

- [Limitazioni USB predefinite di CalyxOS](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Limitazioni delle connessioni USB di Fairphone 5](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### Il pulsante «Debug wireless» è scomparso dalle impostazioni rapide

Dopo aver aggiornato il sistema ad Android 17 da una versione precedente, il pulsante rapido potrebbe scomparire.

1. Attiva «Debug wireless» da «Impostazioni → Sistema → Opzioni sviluppatore».

- [Impostazioni del debug wireless di Android](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### I dispositivi non vengono trovati dopo aver revocato l'autorizzazione «Rete» all'app

Se disattivi l'autorizzazione «Rete» di adb toolbox, l'app non può connettersi neppure a questo telefono tramite l'indirizzo locale.

1. Attiva l'autorizzazione «Rete» nelle informazioni di adb toolbox e ripeti l'associazione. Se il dispositivo non viene ancora trovato, consulta [La ricerca del servizio di associazione non termina](#pairing-service-search).

- [Autorizzazione di rete di GrapheneOS](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### È disponibile solo la ricarica anche dopo lo sblocco

Controlla se «Porta USB-C» è impostata su «Solo ricarica».

1. Apri «Impostazioni → Sicurezza → Protezione dagli exploit → Porta USB-C» e controlla la modalità della porta.
2. Per usare il debug USB, scegli l'impostazione predefinita «Solo ricarica quando bloccato», sblocca il telefono e collegalo al tuo computer. Se manca la richiesta di autorizzazione, consulta [Nessuna richiesta di autorizzazione al debug USB](#usb-authorization-missing).

- [Impostazioni della porta USB-C di GrapheneOS](https://grapheneos.org/faq#file-transfer)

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

## L'associazione wireless non riesce


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### Non trovo «Debug wireless»

1. La connessione con codice di associazione richiede Android 11 o successivo. Controlla la versione in «Impostazioni → Informazioni sul telefono», poi cerca «Debug wireless» nelle «Opzioni sviluppatore».
2. Se il telefono ha solo l'hotspot attivo o solo un cavo Ethernet collegato, connettilo prima a un Wi-Fi affidabile. Se l'interruttore è visibile ma non selezionabile, consulta [Interruttore di debug non selezionabile o impossibile da attivare](#debugging-switch-blocked).
3. Se il telefono non offre l'interruttore, puoi [attivare il debug wireless dal computer](open-wireless-debugging.md).

- [Debug wireless di Android](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### La ricerca del servizio di associazione non termina

1. Apri prima «Associa il dispositivo con un codice di associazione» sul dispositivo da connettere e tieni aperta la finestra. Nelle impostazioni del telefono, trova adb toolbox e consenti l'esecuzione in background. Su Android 17 o successivo, se viene richiesta l'autorizzazione alla rete locale, tocca «Consenti». Se l'avevi rifiutata, attivala in «Autorizzazioni» nelle informazioni dell'app adb toolbox.
2. Per connettere un altro dispositivo, collega entrambi allo stesso Wi-Fi affidabile. Se la rete ospiti blocca la comunicazione tra dispositivi, usa un'altra rete.
3. Se sul telefono è già presente un'associazione, consulta [Dispositivo associato ma non connesso](#adb-paired-no-connection).

- [Debug wireless di Android](https://developer.android.com/tools/adb#wireless)
- [Autorizzazione alla rete locale di Android](https://developer.android.com/privacy-and-security/local-network-permission)
- [Isolamento dei client del router](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### Il codice di associazione è visibile sul telefono, ma manca la notifica

1. Sblocca prima il telefono e abbassa il pannello delle notifiche per cercare quella di associazione di adb toolbox. Se «Riduzione notifiche» è attiva, la notifica potrebbe comparire solo nel pannello.
2. Su Android 13 o successivo, consenti le notifiche da «Impostazioni → App → adb toolbox → Notifiche», poi ripeti l'associazione.
3. Se hai appena arrestato adb toolbox, riaprilo. Se l'app è installata nello spazio privato o in un profilo di lavoro, sblocca prima lo spazio o riattiva il profilo, poi apri l'app. Se la condivisione dello schermo nasconde il contenuto delle notifiche, termina la condivisione e ripeti l'associazione.

- [Autorizzazione alle notifiche di Android 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Condivisione dello schermo in Android 15](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### Il codice di associazione non è più valido o viene rifiutato subito

1. Torna in «Debug wireless» e riapri la finestra del codice di associazione.
2. Tieni aperta la finestra del codice. Se connetti il tuo telefono dalle notifiche, inserisci il nuovo codice a sei cifre nella notifica di associazione. Se non trovi la notifica, consulta [Codice visibile sul telefono ma notifica assente](#pairing-notification-missing). Per un altro dispositivo, aggiorna il codice e la porta di associazione nel modulo di adb toolbox.
3. Se la finestra del codice scompare quando chiudi o lasci le impostazioni, riaprila e segui i passaggi per l'[associazione locale](local-connection.md#section-2) o l'[associazione remota](remote-connection.md#section-2), secondo il dispositivo da connettere.

- [Associazione wireless di Android](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Ripristinare una connessione interrotta


<a id="adb-background-disconnect"></a>

### La connessione cade a schermo bloccato o con l'app in background

1. Sblocca il telefono, verifica che sia connesso al Wi-Fi e che «Debug wireless» sia attivo, poi riconnettiti.
2. Se la connessione cade appena esci da adb toolbox, consenti l'esecuzione in background nelle impostazioni della batteria dell'app.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Cambio Wi-Fi o riavvio del telefono

1. Sul dispositivo che usa il debug wireless del sistema, sblocca prima lo schermo e collegati al Wi-Fi. Apri «Debug wireless» e riconnettiti con l'IP e la porta di connessione attualmente mostrati.
2. Se connetti un altro dispositivo tramite la porta fissa 5555 e il Wi-Fi è cambiato, controlla l'IP di quel dispositivo. Dopo un riavvio, di solito occorre riattivare la porta fissa. Se l'hai attivata con l'associazione dalle notifiche, segui i [passaggi di ripristino locale](local-connection.md#tcpip-reconnect). Se l'hai attivata dal computer, segui i [passaggi sul computer](open-wireless-debugging.md#after-restart).

- [Problemi di connessione del debug wireless Android](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### Il dispositivo risulta associato, ma non si connette

1. Se l'associazione è ancora presente, usa l'IP e la porta di connessione attuali della pagina «Debug wireless». Per il tuo telefono, segui i [passaggi di riconnessione locale](local-connection.md#connection-check); per un altro dispositivo, quelli di [riconnessione remota](remote-connection.md#already-paired).
2. Se la connessione fallisce solo con la VPN attiva, verifica che la VPN consenta l'accesso alla rete locale.
3. Se manca l'autorizzazione o l'associazione precedente non si trova, ripeti l'associazione. Se hai appena cancellato i dati di archiviazione di adb toolbox, elimina prima la vecchia associazione sul telefono da connettere, poi associalo di nuovo.

- [Problemi di connessione del debug wireless Android](https://developer.android.com/tools/adb#wireless)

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

## Autorizzazioni ADB limitate


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### L'interruttore di debug non è selezionabile o non si attiva

1. Se sul telefono è attivo un account ospite o un altro utente, passa prima all'account del proprietario e apri «Opzioni sviluppatore».
2. Se il telefono è gestito da un genitore, una scuola o un'azienda, chiedi al genitore o all'amministratore se è possibile attivare il debug.

- [Criteri di gestione Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Impostazioni dei dispositivi Android in Family Link](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### Il dispositivo è connesso, ma le operazioni segnalano ancora autorizzazioni insufficienti

1. Se non riesci a operare solo sulle app con l'icona della valigetta, chiedi all'amministratore se il profilo di lavoro consente il debug.
2. Se non puoi disattivare o disinstallare un'app di sistema, cerca i pulsanti «Disattiva» o «Disinstalla» in «Impostazioni → App» sul telefono. Per problemi con file o screenshot, consulta [File inaccessibili o screenshot neri](#adb-files-and-screenshots).
3. Se riesci a inserire numeri ma non caratteri cinesi o emoji, torna a «Modalità di inserimento testo (predefinita)» in adb toolbox e inserisci di nuovo il testo.

- [Criteri di debug del profilo di lavoro Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Alcuni file sono inaccessibili o gli screenshot sono neri

1. Dopo un riavvio del telefono, sbloccalo una volta prima di accedere alla memoria condivisa. Se il file appartiene a un altro utente o profilo di lavoro, apri l'app originale con quell'utente o profilo e usa le funzioni di condivisione o esportazione consentite dal sistema. Cambiare utente non concede automaticamente ad ADB l'accesso ai suoi file.
2. Su Android 11 o successivo, «File locali» di adb toolbox non può aprire le cartelle `Android/data` di altre app. Se ti servono quei file, esportali dall'app originale.
3. Se lo screenshot è nero, torna alla schermata Home e acquisiscine un altro. Se lo screenshot della Home funziona, torna all'app precedente e verifica se puoi condividere o esportare il contenuto che ti serve.

- [Limitazioni degli screenshot nelle finestre protette di Android](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Limitazioni Android sull'accesso alla memoria di altri utenti](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### L'installazione o l'aggiornamento di un APK non riesce

1. Cerca sotto il codice di errore mostrato da adb toolbox. Quando sul telefono compare la richiesta di installazione, verifica prima il nome dell'app e l'origine del pacchetto.

<a id="apk-signature-mismatch"></a>

#### Le firme non corrispondono

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

La firma del nuovo pacchetto non corrisponde a quella dell'app installata. Aggiorna dallo store originale oppure chiedi allo sviluppatore un pacchetto con la stessa firma. Se devi prima disinstallare l'app, ricorda di salvare i suoi dati.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Versione del sistema non compatibile

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK indica che il pacchetto richiede una versione più recente di Android: usa una versione dell'app compatibile con il sistema attuale del telefono. DEPRECATED_SDK_VERSION indica che il sistema ha bloccato un'app sviluppata per una vecchia versione di Android: scarica una versione aggiornata dallo sviluppatore.

<a id="apk-missing-split"></a>

#### Pacchetto di installazione incompleto

- `INSTALL_FAILED_MISSING_SPLIT`

L'app è composta da più file di installazione e alcuni mancano. Installala dallo store originale oppure chiedi allo sviluppatore il pacchetto completo.

<a id="apk-version-downgrade"></a>

#### Non puoi sovrascrivere la versione installata con una precedente

- `INSTALL_FAILED_VERSION_DOWNGRADE`

Il pacchetto che hai è più vecchio della versione sul telefono. Usa un pacchetto della stessa versione o di una più recente.

<a id="apk-verification-failed"></a>

#### Verifica dell'installazione non riuscita

- `INSTALL_FAILED_VERIFICATION_FAILURE`

Il pacchetto non ha superato la verifica del sistema. Leggi prima l'avviso sul telefono, poi scarica il pacchetto dallo store originale o dallo sviluppatore dell'app.

<a id="apk-install-confirmation-cancelled"></a>

#### Conferma dell'installazione annullata

- `INSTALL_FAILED_ABORTED: User rejected permissions`

La richiesta di installazione è stata rifiutata sul telefono. Sbloccalo e ripeti l'installazione; quando compare la richiesta, controlla il nome dell'app e conferma.

- [Regole di aggiornamento delle app Android](https://developer.android.com/google/play/app-updates)
- [Versione minima di sistema delle app Android](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Limitazioni all'installazione di vecchie app da Android 14](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Limitazioni di installazione dei pacchetti suddivisi Android App Bundle](https://developer.android.com/guide/app-bundle#other_considerations)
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

## Interruzioni del debug USB


<a id="usb-authorization-missing"></a>

### Non compare la richiesta «Consenti debug USB»

1. Sblocca il telefono e verifica che «Debug USB» sia attivo nelle «Opzioni sviluppatore». I computer già autorizzati potrebbero non generare una nuova richiesta. Se l'elenco di Open Wireless Debugging sul computer mostra «Ready» (Pronto), puoi proseguire direttamente.
2. Se alla porta USB del telefono sono collegati accessori come chiavette o tastiere, scollegali prima. Su un telefono gestito da un'azienda o una scuola, se l'interruttore non è selezionabile, chiedi all'amministratore se il trasferimento dati USB è consentito.


<a id="usb-locked-charge-only"></a>

### A schermo bloccato è disponibile solo la ricarica

1. Sblocca prima il telefono, poi verifica se il computer lo riconosce.


<a id="usb-mode-disconnect"></a>

### La connessione cade dopo aver cambiato modalità USB

1. Sblocca il telefono e ripristina la modalità USB usata prima della disconnessione.
2. Quando compare la richiesta di autorizzazione, verifica che si tratti del tuo computer e tocca «Consenti». Se non compare, consulta [Nessuna richiesta di autorizzazione al debug USB](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Consulta i [controlli nella guida alla connessione del televisore](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Consulta i [controlli nella guida alla connessione dal computer](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Consulta i [controlli nella guida alla connessione del televisore](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Consulta i [controlli nella guida alla connessione dal computer](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Consulta i [controlli nella guida alla connessione dal computer](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Consulta i [controlli nella guida alla connessione dal computer](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Consulta i [controlli nella guida alla connessione dal computer](open-wireless-debugging.md#chromebook-usb-debugging-port).
