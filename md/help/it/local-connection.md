<a id="tutorial-local-connection"></a>

# Connettere il proprio telefono

Sui telefoni con Android 11 o successivo che supportano il debug wireless, puoi eseguire l'associazione sul telefono stesso. Scopri come inserire il codice dalle notifiche, connettere e selezionare il dispositivo e riconnetterlo dopo un'interruzione.

[README](../../../README.md) · [Centro assistenza](README.md) · [Domande frequenti](FAQ.md) · [Guide](tutorials.md) · [Languages](../README.md)

## Sezioni della guida

- [Prima di iniziare](#preparation-title)
- [Attiva il debug wireless](#section-1)
- [Inserisci il codice di associazione](#section-2)
- [Facoltativo: fissa la porta durante l'associazione](#tcpip-on-pairing)
- [Facoltativo: fissa la porta di un dispositivo già connesso](#tcpip-connected-device)
- [Ripristinare la connessione dopo un riavvio](#tcpip-reconnect)
- [Verificare la connessione](#connection-check)

Se il telefono usa Android 11 o successivo e nelle impostazioni è presente «Debug wireless», puoi associarlo e connetterlo direttamente sul telefono stesso. Quando nella pagina «Dispositivi» di adb toolbox compare «Connesso», seleziona il telefono per aprire gli strumenti o eseguire comandi.

Se manca questo interruttore o vuoi usare un computer, segui i passaggi per [attivare il debug wireless](open-wireless-debugging.md). Per mantenere invariata la porta di connessione, consulta le impostazioni della porta fissa sotto.

<a id="preparation-title"></a>

## Prima di iniziare

- Il telefono deve usare Android 11 o successivo e offrire «Debug wireless».
- Collega prima il telefono al Wi-Fi.
- Consenti ad adb toolbox di inviare notifiche: durante l'associazione inserirai il codice dal pannello delle notifiche.

Le schermate delle impostazioni possono variare in base alla versione del sistema. Per l'IP, la porta e il codice di associazione, usa i dati mostrati sul dispositivo da connettere.

<a id="section-1"></a>

## Attiva il debug wireless

1. Apri le impostazioni del telefono e vai in «Informazioni sul telefono».

   ![Trova «Informazioni sul telefono» nelle impostazioni.](../assets/tutorials/t1.webp)

   Trova «Informazioni sul telefono» nelle impostazioni.

2. Trova «Numero build» o «Numero di build» e toccalo più volte finché il sistema conferma l'attivazione delle opzioni sviluppatore.

   ![Tocca più volte Build number, cioè «Numero build», nell'immagine.](../assets/tutorials/t2.webp)

   Tocca più volte Build number, cioè «Numero build», nell'immagine.

3. Torna nelle impostazioni e apri «Sistema → Opzioni sviluppatore». Su alcuni telefoni questa voce non si trova in «Sistema»: puoi cercare «Opzioni sviluppatore» nelle impostazioni.

   ![Apri Developer options (Opzioni sviluppatore).](../assets/tutorials/t3.webp)

   Apri Developer options (Opzioni sviluppatore).

4. Se il telefono chiede di attivare «Debug USB» o «Consenti debug ADB in modalità solo ricarica», attiva prima l'opzione richiesta. Nel passaggio successivo attiva «Debug wireless».

   ![L'interruttore Debug USB si trova nella sezione delle impostazioni di debug.](../assets/tutorials/t4.webp)

   L'interruttore Debug USB si trova nella sezione delle impostazioni di debug.

5. Apri «Debug wireless» e attiva l'interruttore.

   ![Attiva Wireless debugging (Debug wireless).](../assets/tutorials/t5.webp)

   Attiva Wireless debugging (Debug wireless).


<a id="section-2"></a>

## Inserisci il codice di associazione

1. Apri la pagina «Dispositivi» di adb toolbox e tocca «Aggiungi nuovo dispositivo».

2. Scegli «Connessione locale» e «Shizuku», poi tocca «Continua».

3. Tocca «Connetti» nella procedura guidata. «Abilita TCP/IP 5555 (consigliato)» è attivo per impostazione predefinita. Dopo l'associazione e la connessione, l'app tenterà di fissare la porta di connessione a 5555.

4. Se viene richiesta l'autorizzazione alla rete locale, tocca «Consenti accesso» e autorizza anche nella finestra di sistema. Tornando nell'app, l'operazione riprende: non serve toccare di nuovo «Connetti».

5. Se adb toolbox mostra «Consenti notifiche», tocca «Ok», poi «Consenti» nella finestra di sistema. Torna alla procedura guidata e tocca di nuovo «Connetti».

6. Tocca «Ok» nelle istruzioni di associazione per aprire le impostazioni del debug wireless del telefono.

7. Tocca «Associa il dispositivo con un codice di associazione» e tieni aperta la finestra.

   ![Le sei cifre nella finestra sono il codice di associazione da inserire.](../assets/tutorials/t6.webp)

   Le sei cifre nella finestra sono il codice di associazione da inserire.

8. Abbassa il pannello delle notifiche ed espandi la notifica «Associazione wireless» di adb toolbox. Tocca «Inserisci codice di associazione», inserisci le sei cifre appena viste e tocca l'icona di invio.

   Se manca la notifica, segui i controlli per [codice visibile sul telefono ma notifica assente](device-debugging-restrictions.md#pairing-notification-missing). Se il tentativo fallisce subito dopo l'inserimento, [genera prima un nuovo codice di associazione](device-debugging-restrictions.md#pairing-code-fails).

   ![Inserisci il codice di associazione nella notifica e tocca l'icona di invio.](../assets/tutorials/t7.webp)

   Inserisci il codice di associazione nella notifica e tocca l'icona di invio.

9. Quando compare «Associazione riuscita», torna nella pagina «Dispositivi» di adb toolbox e attendi che questo telefono mostri «Connesso».

   Se l'associazione riesce ma la connessione no, vai alla sezione [Verificare la connessione](#connection-check) e segui i passaggi di riconnessione per la modalità mostrata nella pagina Dispositivi.

10. Tocca l'ingranaggio a destra del nome del telefono, poi «Seleziona questo dispositivo». Quando compare «Dispositivo selezionato», puoi [provare un comando](#connection-check) per verificare la connessione.


<a id="tcpip-on-pairing"></a>

## Facoltativo: fissa la porta durante l'associazione

1. Nella pagina «Dispositivi», tocca «Aggiungi nuovo dispositivo» e scegli «Connessione locale → Shizuku → Continua».

2. Verifica che «Abilita TCP/IP 5555 (consigliato)» sia attivo nella procedura guidata. L'opzione è attiva per impostazione predefinita.

3. Tocca «Connetti» e segui i [passaggi di associazione dalle notifiche](#section-2). Dopo la connessione, l'app tenta di passare alla modalità con porta fissa.


- Quando la porta è fissata a 5555, puoi usare la stessa porta anche alla connessione successiva. Dopo il riavvio del telefono, di solito occorre riattivarla. L'opzione è attiva per impostazione predefinita nella procedura di associazione dalle notifiche.

<a id="tcpip-connected-device"></a>

## Facoltativo: fissa la porta di un dispositivo già connesso

1. Nella pagina «Dispositivi», trova il dispositivo da configurare, tocca l'ingranaggio a destra e scegli «Seleziona questo dispositivo».

2. Riapri il menu dell'ingranaggio a destra del dispositivo e tocca «Abilita/reimposta porta di debug TCP/IP».

3. Inserisci `5555` come porta e conferma.

4. Dopo la conferma, attendi la riconnessione automatica dell'app.

5. Quando il dispositivo mostra «Connesso», tocca di nuovo «Seleziona questo dispositivo» dal menu dell'ingranaggio a destra.


<a id="tcpip-reconnect"></a>

## Ripristinare la connessione dopo un riavvio

1. Se usavi la porta fissa 5555, dopo il riavvio del telefono di solito occorre riattivarla. Sui telefoni che supportano il debug wireless, puoi riconnetterti seguendo i [passaggi di associazione dalle notifiche](#section-2). In alternativa, collega il telefono al computer con un cavo USB dati e segui i [passaggi di attivazione dal computer](open-wireless-debugging.md#run-tool).

2. Se il passaggio alla porta fissa non riesce, disattiva «Abilita TCP/IP 5555 (consigliato)» nella procedura di associazione e connettiti seguendo i [passaggi dalle notifiche](#section-2). Mantieni poi attivi Wi-Fi e debug wireless e usa la porta di connessione attualmente mostrata nella pagina principale.

   ![Nel campo IP address & Port, il numero a destra dei due punti è la porta di connessione.](../assets/tutorials/t21.webp)

   Nel campo IP address & Port, il numero a destra dei due punti è la porta di connessione.


<a id="connection-check"></a>

## Verificare la connessione

1. Apri «Terminale» e tocca la scheda con il nome di questo dispositivo in «Elenco dispositivi». Se il terminale del dispositivo è già aperto, passa alla sua scheda. Inserisci `pwd` e invia. Se compare un percorso di cartella, anche solo `/`, il terminale del dispositivo risponde.
2. Se il comando non restituisce risultati, segui i controlli per [connessione attiva ma comandi non funzionanti](FAQ.md#faq-command-not-working).

### Se la connessione non riesce

#### Se la pagina Dispositivi mostra «Modalità di associazione»

1. Mantieni attivi Wi-Fi e debug wireless e annota l'IP e la porta di connessione nella pagina principale del debug wireless del telefono.
2. In adb toolbox scegli «Aggiungi nuovo dispositivo → Connessione locale → Metodo universale → Continua».
3. Lascia attivo «Codice di abbinamento» e disattiva «Abilita TCP/IP 5555 (consigliato)». Viene usata l'autorizzazione di associazione esistente: non serve inserire di nuovo il codice.
4. Inserisci l'IP e la porta di connessione appena annotati e tocca «Connetti». Non serve toccare di nuovo «Abbina».
5. Se compare un errore di autorizzazione, consulta prima i [passaggi per ADB non autorizzato](FAQ.md#faq-unauthorized-device), poi [inserisci di nuovo il codice di associazione](#section-2).

#### Se la pagina Dispositivi mostra «Modalità wireless TCP/IP» e la porta è 5555

1. Nella pagina «Dispositivi» di adb toolbox, tocca «Aggiungi nuovo dispositivo» e scegli «Connessione locale → Metodo universale → Continua».
2. Disattiva l'interruttore «Codice di abbinamento».
3. Inserisci `127.0.0.1` come IP e `5555` come porta di connessione.
4. Tocca «Connetti».

#### Il passaggio a TCP/IP 5555 non riesce

1. Torna alla procedura guidata Shizuku e disattiva «Abilita TCP/IP 5555 (consigliato)».
2. Mantieni attivi Wi-Fi e debug wireless e riconnettiti seguendo i passaggi per [inserire il codice di associazione](#section-2).

#### La riconnessione automatica non riesce dopo aver fissato la porta di un dispositivo connesso

1. Tocca «Aggiungi nuovo dispositivo». Per il tuo telefono scegli «Connessione locale», per un altro dispositivo «Connessione remota».
2. Scegli «Metodo universale», tocca «Continua» e disattiva «Codice di abbinamento».
3. Per il tuo telefono, inserisci `127.0.0.1` come IP. Per un altro dispositivo, usa l'IP mostrato nelle impostazioni Wi-Fi di quel dispositivo.
4. Inserisci `5555` come porta di connessione e tocca «Connetti».
