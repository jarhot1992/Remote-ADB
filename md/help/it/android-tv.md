<a id="tutorial-android-tv"></a>

# Connettere un Android TV

Attiva il debug su un Android TV o TV box che supporta il debug ADB di rete e inserisci dal telefono il codice di associazione oppure l'indirizzo e la porta del televisore. Dopo la connessione puoi usare il telefono come telecomando.

[README](../../../README.md) · [Centro assistenza](README.md) · [Domande frequenti](FAQ.md) · [Guide](tutorials.md) · [Languages](../README.md)

## Sezioni della guida

- [Prima di iniziare](#preparation-title)
- [Attiva il debug sul televisore](#section-1)
- [Se il televisore fornisce un codice di associazione](#section-2)
- [Se il televisore fornisce solo IP e porta](#section-3)
- [Verificare la connessione](#connection-check)

Questa guida riguarda Android TV e TV box che supportano il debug ADB di rete. Se il televisore fornisce un codice di associazione, associalo prima dal telefono. Se il produttore supporta la connessione diretta, inserisci l'indirizzo e la porta del televisore in adb toolbox. Dopo averlo connesso e selezionato, apri «Telecomando TV» e prova a spostare la selezione sul televisore.

<a id="preparation-title"></a>

## Prima di iniziare

- Collega telefono e televisore allo stesso Wi-Fi e tieni a portata di mano il telecomando.
- Il metodo standard di Android TV con codice a sei cifre richiede Android 13 o successivo. Se il televisore offre «Associa il dispositivo con un codice di associazione», segui i [passaggi di associazione del televisore](#section-2). Consulta le [informazioni Android sul debug wireless](https://developer.android.com/tools/adb#wireless).
- Se il debug di rete è già attivo e bastano IP e porta, segui i [passaggi per inserire indirizzo e porta](#section-3).
- Se il televisore offre solo «Debug USB», consulta prima le istruzioni del produttore per verificare se il modello supporta la connessione di rete.
- Dopo la connessione, puoi [verificarla dal terminale](#connection-check).
- Se dopo un riavvio il televisore TCL indica che l'indirizzo e la porta non sono disponibili, consulta [come riconnettere un televisore TCL](#tcl-google-tv-debug-port-unavailable).
- Fire TV mostra 5555 ma non si connette? [Controlla prima se usa Fire OS o Vega OS](#fire-tv-vega-os).

Le schermate delle impostazioni possono variare in base alla versione del sistema. Per l'IP, la porta e il codice di associazione, usa i dati mostrati sul dispositivo da connettere.

<a id="section-1"></a>

## Attiva il debug sul televisore

1. Apri le impostazioni del televisore dal telecomando, vai in «Preferenze del dispositivo» (Device Preferences) e scegli «Informazioni» (About).

   ![Apri la pagina delle informazioni sulla versione da About (Informazioni).](../assets/tutorials/t101.webp)

   Apri la pagina delle informazioni sulla versione da About (Informazioni).

2. Seleziona «Numero build» e premi più volte il pulsante di conferma del telecomando finché compare il messaggio di attivazione delle opzioni sviluppatore.

   ![Seleziona Android TV OS build (Numero build) e premi più volte il pulsante di conferma del telecomando.](../assets/tutorials/t102.webp)

   Seleziona Android TV OS build (Numero build) e premi più volte il pulsante di conferma del telecomando.

3. Torna in Preferenze del dispositivo e apri «Opzioni sviluppatore».

   ![Apri Developer options (Opzioni sviluppatore).](../assets/tutorials/t103.webp)

   Apri Developer options (Opzioni sviluppatore).

4. Attiva il debug USB o il debug ADB offerto dal televisore.

   ![Trova l'interruttore Debug USB o Debug ADB nelle opzioni sviluppatore.](../assets/tutorials/t104.webp)

   Trova l'interruttore Debug USB o Debug ADB nelle opzioni sviluppatore.

5. Se è disponibile «Debug wireless», aprilo e attivalo.

   ![Seleziona Enabled per attivare il debug wireless.](../assets/tutorials/t105.webp)

   Seleziona Enabled per attivare il debug wireless.


<a id="sony-bravia-developer-options"></a>

### Sony BRAVIA: le opzioni sviluppatore non compaiono dopo 7 pressioni sul numero build

Per i display professionali Sony BRAVIA delle serie BZ40P, BZ35P e BZ30P.

1. Premi «Opzioni» sul telecomando, apri «Impostazioni → Informazioni» e seleziona «Build del sistema operativo Android TV».
2. Premi il pulsante di conferma 10 volte di seguito, poi attiva il debug wireless in «Impostazioni → Sistema → Opzioni sviluppatore».

- [Manuale dei display professionali Sony BRAVIA](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### SHIELD TV: debug USB attivo, ma il computer non trova il dispositivo

Se SHIELD TV ha due porte USB-A e nessuna porta Micro-USB per il debug, puoi seguire questi passaggi per collegarla al computer.

1. Verifica che «Opzioni sviluppatore → Debug USB» sia attivo, poi usa la porta USB più lontana da HDMI per collegare il computer, come indicato nel manuale del produttore.
2. Al termine del debug, prima di ricollegare a quella porta una chiavetta USB, una tastiera o altre periferiche, ripristina la modalità USB predefinita.

- [Porte MTP e ADB di NVIDIA SHIELD TV](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### Il televisore TCL mostra IP e porta, ma non offre il codice di associazione

Il problema può verificarsi sui modelli TCL 85Q9M Pro e 75Q9L Pro con versione V8-0015T11-LF1V487.

1. Controlla il modello e la versione del firmware in «Impostazioni → Informazioni» sul televisore.
2. Se dopo aver attivato ADB compaiono solo IP e porta e manca «Associa il dispositivo con un codice di associazione», comunica modello e versione all'assistenza TCL e chiedi come autorizzare la connessione su quel televisore.


<a id="insignia-f30-developer-options-sign-in"></a>

### Insignia F30: le opzioni sviluppatore non compaiono dopo 7 pressioni

Se Insignia F30 usa Fire OS e non hai ancora effettuato l'accesso all'account Amazon, prova ad accedere prima di cercare di nuovo «Opzioni sviluppatore».

1. Accedi prima all'account Amazon sul televisore.
2. Apri «Impostazioni → La mia Fire TV → Informazioni», seleziona il nome del televisore e premi 7 volte il pulsante di conferma del telecomando. Torna al livello precedente e cerca «Opzioni sviluppatore».

- [Preparazione di Insignia F30 in Home Assistant](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Attivare il debug ADB su Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV offre le opzioni sviluppatore, ma ADB non si connette

Per dispositivi Fire TV con Vega OS, come Fire TV Stick 4K Select (2025).

1. Controlla il sistema in «Impostazioni → La mia Fire TV → Informazioni» oppure cerca il modello nella tabella dei dispositivi Amazon.
2. Se usa Vega OS, segui le istruzioni di Amazon per il debug VDA. Anche se compare la porta 5555, non puoi connetterti con i passaggi ADB di questa guida.

- [Modelli e sistemi di Amazon Fire TV](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Debug di Amazon Vega OS](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### La smart TV Fire TV ha una porta USB, ma il computer non trova un dispositivo ADB

Per i televisori con Fire OS integrato, Amazon prevede la connessione ADB tramite Wi-Fi.

1. Attiva «Debug ADB» nelle «Opzioni sviluppatore» del televisore.
2. Collega il televisore e il dispositivo che esegue adb toolbox allo stesso Wi-Fi affidabile, poi segui i [passaggi per inserire indirizzo e porta](#section-3).

- [Debug delle smart TV Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Chiavetta USB o tastiera non funzionano dopo aver attivato il debug USB su Fire TV

Fire TV usa Fire OS e l'interruttore separato «Debug USB» è attivo.

1. Al termine del debug USB, disattiva «Debug USB» nelle «Opzioni sviluppatore» di Fire TV.
2. Ricollega la chiavetta USB o la tastiera e verifica che funzioni.

- [Debug USB di Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Se il televisore fornisce un codice di associazione

1. Nella pagina principale del debug wireless del televisore, annota l'IP e la porta di connessione.

   ![Inserisci l'IP della pagina principale nel campo dell'indirizzo e la porta in «Porta di connessione».](../assets/tutorials/t106.webp)

   Inserisci l'IP della pagina principale nel campo dell'indirizzo e la porta in «Porta di connessione».

2. Apri sul televisore la finestra con il codice di associazione, annota la porta e il codice e tieni aperta la finestra.

3. Apri adb toolbox sul telefono, vai in «Dispositivi» e scegli «Aggiungi nuovo dispositivo → Connessione remota → Metodo universale → Continua».

4. Attiva «Codice di abbinamento» e disattiva «Abilita TCP/IP 5555 (consigliato)».

5. Sul telefono inserisci l'IP e la «Porta di connessione» dalla pagina principale di «Debug wireless» del televisore, poi la «Porta di associazione» e il «Codice di abbinamento» a sei cifre dalla finestra di associazione del televisore.

   ![Inserisci la porta della finestra in «Porta di associazione» e le sei cifre in «Codice di abbinamento».](../assets/tutorials/t107.webp)

   Inserisci la porta della finestra in «Porta di associazione» e le sei cifre in «Codice di abbinamento».

6. Sul telefono tocca «Abbina» e attendi «Dispositivo associato. Ora puoi connetterti.».

7. Tocca «Connetti». Se il dispositivo è associato ma non si connette, controlla di nuovo l'IP e la porta nella pagina principale di «Debug wireless» del televisore. Se il televisore ha cambiato Wi-Fi, collega anche il telefono alla stessa rete.


### L'associazione wireless si blocca quando Chromecast è collegato via Ethernet

Se Chromecast with Google TV usa Android 14 ed è collegato con un cavo Ethernet, ma l'associazione non termina, prova a passare al Wi-Fi.

1. Scollega prima il cavo Ethernet, poi collega Chromecast e telefono allo stesso Wi-Fi affidabile.
2. Riattiva «Debug wireless» su Chromecast e genera un nuovo codice di associazione.


<a id="section-3"></a>

## Se il televisore fornisce solo IP e porta

1. Verifica che il debug di rete sia attivo sul televisore. Se non trovi l'interruttore, chiedi prima al produttore se il modello lo supporta.

2. Cerca l'IP e la porta nelle impostazioni del televisore o nelle istruzioni del produttore. Spesso si usa la porta 5555, ma usa quella effettiva del televisore.

3. In adb toolbox sul telefono, scegli «Aggiungi nuovo dispositivo → Connessione remota → Metodo universale» e tocca «Continua».

4. Disattiva l'interruttore «Codice di abbinamento».

5. Inserisci l'IP e la porta di connessione del televisore.

   ![Inserisci l'IP e la porta effettivi del televisore.](../assets/tutorials/t20.webp)

   Inserisci l'IP e la porta effettivi del televisore.

6. Tocca «Connetti».

7. Quando sul televisore compare la richiesta di autorizzazione al debug, conferma con il telecomando.


<a id="philips-tpm191e-network-adb"></a>

### Il televisore Philips non offre un codice di associazione e la prima connessione risulta non autorizzata

Sui modelli Philips 55OLED705/12, 43PUS7304/12 e 55PUS7334/12 con Android TV 12 (STT2.230526.001, 4215), la prima connessione via Ethernet può risultare non autorizzata.

1. Attiva «Debug USB» nelle «Opzioni sviluppatore» del televisore, poi controlla il suo IP nelle impostazioni di rete.
2. Collega il telefono alla stessa rete domestica del televisore e connettiti usando l'IP del televisore e la porta 5555. Quando sul televisore compare «Consenti debug USB», conferma con il telecomando e ripeti la connessione.


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant controlla il televisore TCL, ma adb toolbox non si connette

Se il tuo TCL 55C61B (Google TV 12, firmware V8-0008T01-LF1V548.002110) è controllato dall'integrazione «Android Debug Bridge» di Home Assistant, prova a sospenderla prima di riprovare.

1. In Home Assistant, sospendi l'integrazione «Android Debug Bridge» di questo televisore.
2. Torna in adb toolbox e riconnetti il televisore.

- [Problemi di connessione ADB in Home Assistant](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### L'adattatore di rete USB del TV box si disconnette quando attivi il debug USB

Se Xiaomi TV Box S di 3ª generazione (MiTV-AFMU0, Google TV 14) usa un adattatore di rete USB e perde la connessione appena attivi «Debug USB», puoi provare a passare prima al Wi-Fi.

1. Per continuare il debug, collega prima il TV box a un Wi-Fi affidabile, poi connettiti usando l'IP attuale mostrato nelle impostazioni di rete.
2. Al termine del debug, disattiva «Debug USB» e verifica che l'adattatore di rete USB torni connesso.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### Il televisore Xiaomi o REDMI non si connette dopo un riavvio

Se usi Xiaomi o REDMI MiTV-ASTP0 (mulan, Android 9), controlla se «Debug ADB» si è disattivato dopo il riavvio.

1. Torna nelle opzioni sviluppatore del televisore e riattiva il debug ADB.
2. Controlla l'IP attuale del televisore nelle impostazioni di rete, poi riconnettiti da adb toolbox.


<a id="insignia-f30-screen-off-disconnect"></a>

### La connessione ADB di Insignia F30 si interrompe quando lo schermo si spegne

Per la serie Insignia F30 con Fire OS. Il televisore deve offrire l'opzione «Usa comandi vocali a schermo spento» per applicare l'impostazione seguente.

1. Riattiva il televisore con il telecomando, poi connettiti da adb toolbox.
2. Se vuoi mantenere la connessione a schermo spento, apri «Impostazioni → Schermo e suoni → Controlli di accensione» e attiva «Usa comandi vocali a schermo spento».
3. Spegni lo schermo e riprova. Questa impostazione aumenta il consumo in standby.

- [Disconnessioni di Insignia F30 in Home Assistant](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Modalità a basso consumo di Amazon Fire TV](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### Dopo il riavvio l'associazione funziona, ma «Indirizzo IP e porta» non è disponibile

Il problema può verificarsi su TCL 65Q7D Pro (V8-T653T01-LF1V641) e TCL 65T8C (V8-T653T01-LF1V643), con Google TV (Android 14, UTT2.250416.001 AU02).

1. Attendi che il televisore si connetta al Wi-Fi, poi disattiva e riattiva «Debug wireless».
2. Se 65T8C indica ancora che non è disponibile e non è in corso un aggiornamento, spegni normalmente il televisore, poi scollega e ricollega l'alimentazione per riaccenderlo.
3. Quando «Indirizzo IP e porta» mostra i valori, connettiti da adb toolbox con il nuovo indirizzo e la nuova porta di connessione.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### Il proiettore mostra il debug attivo, ma la connessione di rete viene rifiutata

Se su Aurzen BOOM air (Google TV, Android 11, versione RTMA.250416.043) hai disattivato ADB con un comando ma «Debug USB» risulta ancora attivo nelle impostazioni, prova a riattivare l'interruttore.

1. Nelle «Opzioni sviluppatore» del proiettore, disattiva e riattiva «Debug USB», poi riavvia il proiettore.
2. Collega telefono e proiettore allo stesso Wi-Fi affidabile e segui i [passaggi per inserire indirizzo e porta](#section-3). Su questa versione puoi provare la porta 5555.

- [Guida ufficiale BOOM air](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Verificare la connessione

1. Nella pagina «Dispositivi» di adb toolbox, verifica che il televisore mostri «Connesso».
2. Tocca l'ingranaggio a destra del televisore, scegli «Seleziona questo dispositivo» e attendi «Dispositivo selezionato».
3. Apri «Terminale» e tocca la scheda con il nome di questo dispositivo in «Elenco dispositivi». Se il terminale del dispositivo è già aperto, passa alla sua scheda. Inserisci `pwd` e invia. Se compare un percorso di cartella, anche solo `/`, il terminale del dispositivo risponde.
4. Se il comando non restituisce risultati, segui i controlli per [connessione attiva ma comandi non funzionanti](FAQ.md#faq-command-not-working).
5. Apri «Telecomando TV», premi un tasto direzionale e verifica se la selezione nel menu del televisore si sposta.
