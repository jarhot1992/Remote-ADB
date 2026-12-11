<a id="tutorial-usb-debugging"></a>

# Attivare il debug USB su un telefono Android

Trova il numero build e le opzioni sviluppatore sul telefono Android, attiva il debug USB e autorizza il computer. Con screenshot completi e controlli per dispositivi non autorizzati o non riconosciuti dal computer.

[README](../../../README.md) · [Centro assistenza](README.md) · [Domande frequenti](FAQ.md) · [Guide](tutorials.md) · [Languages](../README.md)

## Sezioni della guida

- [Prima di iniziare](#preparation-title)
- [Attiva le opzioni sviluppatore](#enable-developer-options)
- [Attiva l'interruttore Debug USB](#turn-on-usb-debugging)
- [Collega il telefono e autorizza il computer](#authorize-computer)
- [Verificare la connessione](#connection-check)
- [Risolvere i problemi del debug USB](#troubleshoot-usb-debugging)

Per usare ADB dal computer su un telefono Android, attiva prima il debug USB sul telefono e autorizza poi la connessione del computer.

<a id="preparation-title"></a>

## Prima di iniziare

- Un cavo USB che supporti il trasferimento dati.
- Un telefono Android e un computer di cui ti fidi.

<a id="enable-developer-options"></a>

## Attiva le opzioni sviluppatore

1. Apri «Impostazioni → Informazioni sul telefono» e cerca «Numero build» (Build number), chiamato «Numero di build» su alcuni telefoni. Sui Samsung Galaxy si trova di solito in «Informazioni sul telefono → Informazioni software → Versione build». Se non lo trovi, cerca «Numero build» nelle impostazioni.

   ![«Numero build» (Build number) si trova in fondo alla pagina Informazioni sul telefono.](../assets/tutorials/t2.webp)

   «Numero build» (Build number) si trova in fondo alla pagina Informazioni sul telefono.

2. Tocca «Numero build» sette volte di seguito e inserisci il PIN o la password del blocco schermo quando richiesto. Quando compare «Ora sei uno sviluppatore» o un messaggio simile, torna nelle impostazioni.


- Le [istruzioni ufficiali Android sulle opzioni sviluppatore](https://developer.android.com/studio/debug/dev-options) indicano dove trovare il numero build su altri modelli.

<a id="turn-on-usb-debugging"></a>

## Attiva l'interruttore Debug USB

1. Torna in «Impostazioni» e apri «Opzioni sviluppatore» (Developer options). Questa voce si trova di solito in «Sistema»; puoi anche cercarla direttamente nelle impostazioni.

   ![Apri «Opzioni sviluppatore» (Developer options) in «Sistema».](../assets/tutorials/t3.webp)

   Apri «Opzioni sviluppatore» (Developer options) in «Sistema».

2. Scorri fino a «Debug» e attiva «Debug USB» (USB debugging). Quando compare la richiesta di conferma, tocca «Ok».

   ![L'interruttore «Debug USB» (USB debugging) nelle opzioni sviluppatore è attivo.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   L'interruttore «Debug USB» (USB debugging) nelle opzioni sviluppatore è attivo.


<a id="authorize-computer"></a>

## Collega il telefono e autorizza il computer

1. Sblocca il telefono e collegalo al computer con un cavo USB che supporti il trasferimento dati. Apri Open Wireless Debugging sul computer. Se ADB è già installato, puoi anche eseguire `adb devices` nel terminale.

2. Quando il telefono chiede «Consentire debug USB?» e mostra l'impronta della chiave RSA del computer, verifica che si tratti del computer appena collegato e tocca «Consenti».


<a id="connection-check"></a>

## Verificare la connessione

1. Trova il telefono nell'elenco «USB devices» (Dispositivi USB) di Open Wireless Debugging. «Ready» (Pronto) indica che la connessione USB funziona. Puoi quindi [attivare la porta fissa 5555 dal computer](open-wireless-debugging.md#run-tool).

2. Se Android Platform Tools è installato sul computer, puoi eseguire `adb devices`. Se il comando non viene trovato, apri un terminale nella cartella Platform Tools. In Windows PowerShell usa `.\adb.exe devices`; su macOS o Linux usa `./adb devices`. Se accanto al numero di serie del telefono compare `device`, la connessione è attiva. La [documentazione ufficiale Android ADB](https://developer.android.com/tools/adb) spiega gli stati dell'elenco dispositivi.


<a id="troubleshoot-usb-debugging"></a>

## Risolvere i problemi del debug USB


- **L'interruttore manca o è grigio e non selezionabile.** Verifica prima di aver attivato le opzioni sviluppatore, poi [cerca le impostazioni di debug per marca o sistema](device-debugging-restrictions.md#device-brands).
- **Non compare la richiesta di autorizzazione.** Sblocca il telefono, apri l'app sul computer, poi scollega e ricollega il cavo dati. Se compare già «Ready» o `device`, puoi proseguire.
- **ADB mostra `unauthorized`.** Controlla la richiesta sul telefono e tocca «Consenti». Se risulta ancora non autorizzato, tocca «Revoca autorizzazioni debug USB» nelle opzioni sviluppatore. Questo cancella le autorizzazioni di tutti i computer. Ricollega il telefono e tocca di nuovo «Consenti».
- **Il computer non riconosce il telefono.** Prova un altro cavo USB dati oppure collegalo direttamente a un'altra porta USB del computer. Se il dispositivo non compare ancora, [controlla i driver USB e le autorizzazioni](open-wireless-debugging.md#computer-usb-problems).
