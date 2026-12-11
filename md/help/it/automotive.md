<a id="tutorial-automotive"></a>

# Connettere un dispositivo Android per auto

Collega all'hotspot del telefono un sistema Android per auto che supporti il debug ADB di rete. Inserisci i dati di connessione in adb toolbox, seleziona il sistema dell'auto e verifica la connessione dal terminale.

[README](../../../README.md) · [Centro assistenza](README.md) · [Domande frequenti](FAQ.md) · [Guide](tutorials.md) · [Languages](../README.md)

## Sezioni della guida

- [Prima di iniziare](#preparation-title)
- [Collega il sistema dell'auto all'hotspot del telefono](#section-1)
- [Attiva il debug e connettiti](#section-2)
- [Verificare la connessione](#connection-check)

Esegui queste operazioni a veicolo parcheggiato. Se il sistema dell'auto supporta il debug di rete, collegalo all'hotspot del telefono, poi connettilo e selezionalo in adb toolbox. Se in «Terminale» compare il percorso di cartella restituito dal sistema dell'auto, la connessione funziona.

<a id="preparation-title"></a>

## Prima di iniziare

- Verifica prima nelle istruzioni del produttore che il sistema dell'auto supporti il debug di rete. Se offre solo «Debug USB», chiedi al costruttore se è possibile connettersi via rete.
- Dopo aver collegato il sistema dell'auto all'hotspot, devi attivare anche l'interruttore di debug sul sistema stesso.
- Se il sistema dell'auto fornisce un codice di associazione, controlla sul suo schermo indirizzo, porta e codice e inseriscili sul telefono seguendo i [passaggi di associazione manuale](remote-connection.md#section-2). Se il produttore indica che è possibile connettersi direttamente con IP e porta, segui i passaggi sotto.

Le schermate delle impostazioni possono variare in base alla versione del sistema. Per l'IP, la porta e il codice di associazione, usa i dati mostrati sul dispositivo da connettere.

<a id="section-1"></a>

## Collega il sistema dell'auto all'hotspot del telefono

1. Attiva l'hotspot Wi-Fi sul telefono.

2. Nelle impostazioni di rete del sistema dell'auto, scegli l'hotspot del telefono, inserisci la password e connettiti.


<a id="section-2"></a>

## Attiva il debug e connettiti

1. Segui le istruzioni del produttore per attivare sul sistema dell'auto il debug di rete che supporta la connessione diretta.

2. Dopo aver collegato il sistema dell'auto all'hotspot del telefono, controlla il suo IP nelle impostazioni di rete. Usa la porta di connessione indicata nelle impostazioni o dal produttore; il valore comune è 5555.

3. Nella pagina «Dispositivi» di adb toolbox, tocca «Aggiungi nuovo dispositivo», scegli «Connessione remota» e «Metodo universale», poi tocca «Continua».

4. Disattiva «Codice di abbinamento» in adb toolbox.

5. Inserisci l'IP e la porta di connessione del sistema dell'auto.

   ![Inserisci l'indirizzo IP e la porta di connessione del sistema dell'auto.](../assets/tutorials/t20.webp)

   Inserisci l'indirizzo IP e la porta di connessione del sistema dell'auto.

6. Tocca «Connetti».

7. Quando il sistema dell'auto chiede l'autorizzazione al debug, consenti la connessione dal suo schermo.

   Se non si connette ancora, verifica prima che il sistema dell'auto sia ancora collegato all'hotspot del telefono, poi controlla il suo IP attuale e la porta indicata dal produttore. Se mancano le autorizzazioni, chiedi al costruttore o all'amministratore se il debug è consentito su quel modello.


### Le opzioni sviluppatore del sistema dell'auto non si aprono toccando più volte il numero build

Alcuni sistemi Android Automotive OS richiedono l'autorizzazione del costruttore per aprire «Opzioni sviluppatore».

1. Consulta le istruzioni del costruttore e verifica se il modello limita le opzioni sviluppatore o ADB.
2. Se il sistema consente il debug solo a personale autorizzato, chiedi assistenza al costruttore o a un centro autorizzato.

- [Debug Android Automotive autorizzato dal costruttore](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Verificare la connessione

1. Torna nella pagina «Dispositivi» di adb toolbox e verifica che il sistema dell'auto mostri «Connesso».
2. Tocca l'ingranaggio a destra del sistema dell'auto, scegli «Seleziona questo dispositivo» e attendi «Dispositivo selezionato».
3. Apri «Terminale» e tocca la scheda con il nome di questo dispositivo in «Elenco dispositivi». Se il terminale del dispositivo è già aperto, passa alla sua scheda. Inserisci `pwd` e invia. Se compare un percorso di cartella, anche solo `/`, il terminale del dispositivo risponde.
4. Se il comando non restituisce risultati, segui i controlli per [connessione attiva ma comandi non funzionanti](FAQ.md#faq-command-not-working).
