<a id="tutorial-remote-connection"></a>

# Connettere un altro telefono o tablet

Connetti un altro telefono o tablet Android via Wi-Fi con adb toolbox. Alla prima connessione, controlla il codice di associazione e le porte sull'altro dispositivo. Se l'associazione precedente è ancora valida, puoi riconnetterti direttamente.

[README](../../../README.md) · [Centro assistenza](README.md) · [Domande frequenti](FAQ.md) · [Guide](tutorials.md) · [Languages](../README.md)

## Sezioni della guida

- [Prima di iniziare](#preparation-title)
- [Android 11 e successivi: attiva il debug wireless](#section-1)
- [Inserisci i dati di associazione e connettiti](#section-2)
  - [Dispositivo già associato: basta riconnetterlo](#already-paired)
- [Attivare il debug wireless dal computer (Android 5.0 e successivi)](#section-3)
- [Verificare la connessione](#connection-check)

Attiva prima il debug sull'altro telefono o tablet Android da connettere, poi collegati via Wi-Fi da adb toolbox sul tuo telefono. Quando l'altro dispositivo mostra «Connesso», tocca l'ingranaggio accanto al suo nome, poi «Seleziona questo dispositivo».

Se l'altro dispositivo offre «Debug wireless», puoi [connetterti con un codice di associazione](#section-1). Se non trovi l'interruttore o preferisci configurarlo dal computer, consulta [Attivare il debug wireless dal computer](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Prima di iniziare

- Collega i due dispositivi allo stesso Wi-Fi. Le reti ospiti potrebbero impedire la comunicazione tra dispositivi.
- Sull'altro telefono o tablet, controlla la versione del sistema in «Impostazioni → Informazioni sul telefono / Informazioni sul tablet» e verifica se è disponibile «Debug wireless».

Le schermate delle impostazioni possono variare in base alla versione del sistema. Per l'IP, la porta e il codice di associazione, usa i dati mostrati sul dispositivo da connettere.

<a id="section-1"></a>

## Android 11 e successivi: attiva il debug wireless

1. Sull'altro telefono o tablet, apri le impostazioni e vai in «Informazioni sul telefono» o «Informazioni sul tablet».

   ![Apri «Informazioni sul telefono» sul telefono da connettere.](../assets/tutorials/t1.webp)

   Apri «Informazioni sul telefono» sul telefono da connettere.

2. Tocca più volte «Numero build» o «Numero di build» fino ad attivare le opzioni sviluppatore.

   ![Tocca più volte il numero build.](../assets/tutorials/t2.webp)

   Tocca più volte il numero build.

3. Torna nelle impostazioni e apri «Opzioni sviluppatore». Se non trovi questa voce, cercala nelle impostazioni.

   ![Apri Developer options (Opzioni sviluppatore).](../assets/tutorials/t3.webp)

   Apri Developer options (Opzioni sviluppatore).

4. Apri «Debug wireless». Se il telefono richiede anche il debug USB, attiva l'interruttore Debug USB.

   ![Debug USB e Debug wireless si trovano entrambi nelle opzioni sviluppatore.](../assets/tutorials/t4.webp)

   Debug USB e Debug wireless si trovano entrambi nelle opzioni sviluppatore.

5. Attiva il debug wireless e annota l'IP e la porta di connessione nella pagina principale.

   ![IP address & Port mostra l'indirizzo IP e la porta di connessione da inserire nei campi di connessione.](../assets/tutorials/t5.webp)

   IP address & Port mostra l'indirizzo IP e la porta di connessione da inserire nei campi di connessione.


<a id="section-2"></a>

## Inserisci i dati di associazione e connettiti


### Prima associazione o associazione precedente non più valida

1. Sull'altro telefono o tablet, tocca «Associa il dispositivo con un codice di associazione», annota la porta e il codice di associazione e tieni aperta la finestra.

2. Sul tuo telefono apri adb toolbox, vai in «Dispositivi» e tocca «Aggiungi nuovo dispositivo».

3. Scegli «Connessione remota» e «Metodo universale», poi tocca «Continua».

4. Attiva «Codice di abbinamento» e disattiva «Abilita TCP/IP 5555 (consigliato)». Questa volta usa la porta di connessione appena annotata.

5. Sul tuo telefono inserisci l'IP, la porta di connessione, la porta di associazione e il codice a sei cifre. I primi due dati si trovano nella pagina principale di «Debug wireless» dell'altro dispositivo; gli ultimi due nella finestra di associazione. Tieni aperta la finestra finché non hai compilato i campi.

   ![La porta di connessione è nella pagina principale del debug wireless; la porta di associazione è nella finestra con il codice.](../assets/tutorials/t9.webp)

   La porta di connessione è nella pagina principale del debug wireless; la porta di associazione è nella finestra con il codice.

6. Sul tuo telefono tocca «Abbina». Quando compare «Dispositivo associato. Ora puoi connetterti.», tocca «Connetti» nella stessa pagina.

   Se l'associazione fallisce, [riapri prima la finestra per ottenere un nuovo codice](device-debugging-restrictions.md#pairing-code-fails).

7. Torna in «Dispositivi» e verifica che l'altro dispositivo mostri «Connesso». Se risulta solo associato, segui i controlli per [dispositivo associato ma non connesso](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### Dispositivo già associato: basta riconnetterlo

1. Nella pagina principale di «Debug wireless» sull'altro telefono o tablet, controlla l'IP e la porta di connessione attuali.

2. In adb toolbox scegli «Aggiungi nuovo dispositivo → Connessione remota → Metodo universale → Continua».

3. Lascia attivo «Codice di abbinamento» e disattiva «Abilita TCP/IP 5555 (consigliato)». Inserisci l'IP e la porta di connessione. Non serve inserire di nuovo il codice di associazione.

4. Tocca «Connetti». Se compare un errore di autorizzazione, consulta prima i [passaggi per ADB non autorizzato](FAQ.md#faq-unauthorized-device), poi ripeti l'associazione.


- Se i dispositivi hanno cambiato Wi-Fi o il dispositivo da connettere è stato riavviato, riconnettiti con [l'indirizzo e la porta attualmente mostrati](device-debugging-restrictions.md#adb-reconnect-after-network).
- Se compare un errore di autorizzazione, segui i [passaggi per autorizzare il dispositivo](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Attivare il debug wireless dal computer (Android 5.0 e successivi)

1. Il metodo tramite computer funziona anche sui telefoni con Android 11 o successivo che supportano ADB. Prepara un cavo USB dati, poi segui la guida [Attivare il debug wireless](open-wireless-debugging.md) per scaricare l'app per computer, autorizzare la connessione e attivare il debug. Torna quindi in adb toolbox per connetterti. Non serve installare ADB separatamente né inserire comandi.


[Guide](open-wireless-debugging.md)


<a id="connection-check"></a>

## Verificare la connessione

1. Nella pagina «Dispositivi» di adb toolbox, trova il telefono o il tablet appena connesso.
2. Tocca l'ingranaggio a destra del nome del dispositivo, poi «Seleziona questo dispositivo». Attendi «Dispositivo selezionato» prima di aprire gli strumenti.
3. Apri «Terminale» e tocca la scheda con il nome di questo dispositivo in «Elenco dispositivi». Se il terminale del dispositivo è già aperto, passa alla sua scheda. Inserisci `pwd` e invia. Se compare un percorso di cartella, anche solo `/`, il terminale del dispositivo risponde.
4. Se il comando non restituisce risultati, segui i controlli per [connessione attiva ma comandi non funzionanti](FAQ.md#faq-command-not-working).
5. Per vedere un video su un altro dispositivo, puoi [trovarlo nei file del dispositivo e riprodurlo online nel browser](FAQ.md#faq-photos-and-videos), senza scaricarlo prima.

### Se la connessione non riesce

#### Il dispositivo non si connette dopo aver riattivato il debug wireless

1. Controlla di nuovo la porta di connessione nella pagina principale del debug wireless: potrebbe essere cambiata.
2. Inserisci la porta attuale in adb toolbox e tocca «Connetti». Se l'autorizzazione di associazione è ancora valida, non serve ripetere l'associazione.

#### La connessione wireless attivata dal computer non funziona dopo il riavvio del telefono

1. Ricollega il telefono al computer con un cavo USB dati.
2. Riapri [Open Wireless Debugging](open-wireless-debugging.md#run-tool) sul computer. Consenti il debug sul telefono, poi selezionalo sul computer e fai clic su «Enable wireless debugging».
