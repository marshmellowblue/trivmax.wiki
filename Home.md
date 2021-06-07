Benvenuti!
-Progetto
Il mio progetto, Trivia max è un gioco da tavolo, strutturato come i più disparati giochi di cultura generale, l'obiettivo è rispondere alle domande, e arrivare alla fine del percorso prima dei tuoi compagni.
Ho scelto di usare i Qr code perchè io sono un amante di giochi da tavolo, e ho pensato un modo per fondere divertimento e informatica in un unico gioco, che tralaltro è il miglior modo per condividere dei bellissimi momenti con amici.
Nel 2020 abbiamo avuto il covid e anche per questo l'uso dei Qr code può essere utile per non creare assembramenti mentre si gioca e ci si diverte.

-Gioco
Il gioco è strutturato in questo modo
 


composto da 13 caselle totali, ogni di esse ha delle valenze, e possono essere consultate tramite la legenda in basso a destra, dove sono stati posizionati gli appositi Qr code.

Le caselle partono dalla prima ove è presente la scritta partenza, e si arriva sino dove è presente la scritta vittoria che è la casella dove una volta arrivati è presente la vittoria.

nel mezzo, è presente una casella che confina con altre tre, il che implica una scelta da parte del giocatore per decidere la direzione in cui vuole procedere il suo percorso.

Il Qr code posizionato in alto sotto la scritta Trivia max, è il Qr code che permette di entrare nel sito e di registrarsi.
In ogni caso, se si utilizza scannerizzando il Qr code delle domande verrai reindirizzato alla pagina di login, mentre invece, scannerizzando il Qr code delle penitenze verranno solo visualizzate le penitenze date all’utente in fase di gioco.

-Scheletro
Trivia Max è un gioco da tavolo formato da la tabella da gioco, e il sito internet che costituisce la parte di back end del mio progetto d'esame.
L'uso di un sito internet mi permette di far giocare tutti i giocatori in modo molto più dinamico, ho usato php per creare tutta la parte di gestione utente e gestione del vero e proprio gioco effettivo. L'html mi ha aiutato a mantenere un'intelaiatura solida, e che potessi modificare, con l'uso del css per lo stile.
Mi sono servito anche del javascript e ajax, per implementare il contatore nella pagina della partita, in modo da farla sempre all'interno della page, e per scrivere le penitenze una volta che il tempo sarà scaduto.

Le pagine di login, e di creazione dell’utente ho usato html, con all’interno una form che punta ad una pagina php, la quale al suo interno prendono in POST i dati inseriti dall’utente, li inserisce dentro al database, creando quindi l’utente.
In tanto con i dati presi in Post nella pagina php vengono create delle sessioni che permetteranno all’utente di navigare nelle pagine e di poter usare la pagina php adibita per la partita.
Utilizzando le sessioni  mi permettono di salvare l’utente e per farlo accedere, non ho utilizzato i cookie perché l’utente non veniva salvato nel browser come viene salvato una sessione, la sessione sino a quando un utente non esce dal browser, la sessione rimane salvata e l’utente può tranquillamente usare il sito internet senza aver problemi.
All’interno di ogni pagina php, di gioco, di home,e di modifica delle domande (solo se si è entrati come admin[per entrare come admin: nome Lobby = admin , nickname=admin]), sono tutte caratterizzate dalle sessioni, per cui grazie ad esse riesco a tracciare l’utente e a capire chi è loggato al sito, e chi, grazie ad una query sql è all’interno della database gli altri utenti nella lobby.

Ho utilizzato un database, per gli utenti, un database in mysql,dove sono presenti due tabelle, una per gli utenti e invece una per le domande, che mi permettono di gestire tutto in larga scala, all’interno della mia relazione utenti ho inserito i dati utili per la gestione degli utenti, un id, il nome e cognome un nickname (fondamentale per il gioco), e un nome della lobby che servirà a mettere gli utenti tutti nella lobby scelta, per poterli far giocare con una lobby che li associa.
La tabelle contenente le domande invece ha 7 attributi, il primo è l’id che è anche la mia chiave primaria, è utile per la stampa delle domande all’interno della pagina della partita, prendendo l’id con una query al db, posso stampare la domanda.
Le domande quando vengono stampate vengono stampate in ordine casuale, per non riuscire a capire quale altra domanda ti uscirà fuori.
Gli altri attributi sono rispettivamente: Domande, le 4 risposte possibili, e la risposta corretta,
l’attributo della mia tabella risposta corretta viene utilizzato quando l’utente dopo aver risposto, inviando alla pagina corrispondente la risposta checkata , confronta la risposta che l’utente ha dato con quella scritta sul database presa tramite una query.
gli altri attributi vengono utilizzati solo per essere visualizzati sul sito con l’ausilio sempre di query al database.



Il mio sito internet è hostato su Altervista,

un sito gratuito che permette di utilizzare uno spazio per poter pubblicare i tuoi contenuti online, lo spazio non è protetto, e presenta anche restrizioni e limiti, come per esempio nell’url che viene creato una volta aggiunte le pagine del tuo sito su Altervista, questo presenta al suo interno il nome appunto di altervista, per cui il mio url sarà il seguente: http://websitemassimo.altervista.org, e come evidenziato sarà posizionato il nome del sito internet Altervista dentro al mio url.
Ho scelto Altervista, perchè presenta un sacco di vantaggi, come delle schermate grafiche per orientarsi meglio nel sito,una parte dove è possibile caricare file senza aprire obbligatoriamente una connessione ftp ,un editor per poter modificare le tue pagine web, e anche perché la sua facilità porta molta sicurezza, per utenti non molto esperti.
Per poter hostare il sito, ho usato un programma che si chiama file zilla, che mi permette di instaurare connessioni ftp con i server in modo da condividere i file desiderati.

 

-Storia
il Qr code nasce nel 1994 da una compagnia Giapponese Denso Wave  per tracciare pezzi di automobili nelle fabbriche toyota.
Questo portò buoni risultati perché il Qr code riusciva a portare più dati di un codice a barre,e così via venne sempre più usato nelle industrie per gestire pezzi nei magazzini.
Nel 1999 Denso wave liberò la licenza dei Qr code.
Negli anni 2000, divennero sempre più comuni le pubblicità che ricorrevano all'uso dei codici QR stampati sulle pagine di giornali e riviste, o sui cartelloni pubblicitari, per veicolare facilmente indirizzi e URL.
Nel settembre 2005, negli Stati Uniti, è nato il progetto Semapedia che permette di collegare, tramite codice QR, i luoghi fisici alle relative descrizioni su Wikipedia.
e Successivamente progredendo con gli anni il Qr code divenne sempre più utilizzato. 
Anche nel 2020 venne utilizzato molto in tempi di covid, per prendere ordinazioni nei ristoranti, e questo rende molto ma molto utile lo scambio di informazioni con il solo uso dei nostri telefoni.
