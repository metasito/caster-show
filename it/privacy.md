---
layout: page
lang: it
ref: privacy
permalink: /it/privacy/
title: "Informativa sulla privacy"
description: "Che cosa Caster Show salva sul tuo dispositivo, che cosa ne esce e chi lo riceve. Nessun account, nessuna analisi da parte nostra, nessun tracciamento."
lead: "Per le app Caster Show su iPhone, iPad, Apple TV, Android e Google TV, e per questo sito."
---

<div class="glance" markdown="1">

## In breve

- Nessun account, nessuna pubblicità nostra, nessuna analisi da parte nostra, nessun tracciamento. Non gestiamo alcun server e non vediamo che cosa apri o guardi.
- Cronologia, segnalibri, pannelli, cookie e TV collegate sono salvati solo sul tuo dispositivo.
- L’app si connette ai siti che apri, alla tua TV sulla tua rete e ai server delle liste per il blocco della pubblicità.
- L’app contiene il software Cast di Google, per Chromecast. Abbiamo disattivato la sua registrazione dei dati di analisi. Secondo Google, invia comunque a Google dati di diagnostica, la posizione approssimativa e, quando si usa l’elenco dei dispositivi di Google, dati di utilizzo.
- La fotocamera serve solo a scansionare il codice sulla tua TV. Nulla di ciò che vede viene salvato o inviato.
- Se ci scrivi, usiamo la tua e-mail solo per risponderti.
- Su Android e Google TV alcune cose sono diverse, soprattutto ciò che invia il software di Google: vedi la [sezione 11](#android).

</div>

Data: {{ site.privacy_date[page.lang] }}

## 1. Chi è il titolare {#controller}

<address>
{{ site.developer_name }}<br>
{{ site.postal_address }}<br>
E-mail: {% include email.html %}
</address>

Lo sviluppatore è una persona fisica con sede in Svizzera ed è il titolare del trattamento ai sensi della legge federale svizzera sulla protezione dei dati (LPD) e, dove si applica, del regolamento generale sulla protezione dei dati dell’UE (GDPR). Per qualsiasi domanda su questa informativa scrivi all’indirizzo qui sopra.

## 2. Che cosa resta sul tuo dispositivo {#on-device}

Caster Show è un browser. Come ogni browser conserva alcune cose per essere utile, e le conserva sul tuo iPhone o iPad. Niente di tutto questo viene inviato a noi: non abbiamo alcun server che possa riceverlo.

- **Pagine visitate:** indirizzo, titolo e ora, al massimo 5.000 visite. I pannelli privati non vengono mai registrati.
- **Video riprodotti:** l’indirizzo del video, la sua pagina, il titolo, il punto in cui ti sei fermato e dove è stato riprodotto, al massimo 200. Puoi disattivare questa funzione in Impostazioni → Privacy → **Salva cronologia video**. I pannelli privati non vengono mai registrati.
- **Segnalibri e preferiti:** al massimo 1.000.
- **Pannelli aperti:** indirizzo e titolo di un massimo di 30 pannelli, per ritrovarli dopo un riavvio. I pannelli privati non vengono conservati.
- **Cookie e dati dei siti web:** ciò che salvano i siti che visiti, come in ogni browser. Per i pannelli privati restano solo in memoria e spariscono alla chiusura del pannello.
- **Impostazioni e scelte per sito:** il motore di ricerca, i sottotitoli, i tempi di salto; i siti per cui hai disattivato il blocco, richiesto la versione desktop o nascosto un elemento.
- **Apple TV collegate:** il nome della TV, un identificativo casuale e una chiave segreta. La chiave è salvata nel portachiavi del dispositivo e non viene sincronizzata con iCloud. L’app conserva inoltre un proprio identificativo casuale, con cui una TV collegata riconosce il tuo dispositivo, e l’ultima TV usata.
- **Liste per il blocco della pubblicità:** le liste scaricate e la data dell’ultimo aggiornamento.
- **Registro delle attività:** l’elenco di ciò che l’app ha fatto nelle pagine aperte, al massimo 300 righe, solo in memoria. Sparisce quando l’app viene chiusa.
- **Log di debug:** disattivato per impostazione predefinita. Se attivi la modalità debug, l’app scrive un file di log (al massimo 2 MiB) che riporta i siti ma non indirizzi completi, cookie o chiavi. Resta sul dispositivo finché non lo condividi tu e, con la modalità debug disattivata, viene eliminato 7 giorni dopo l’ultima scrittura.

**Sull’Apple TV**, l’app Caster Show salva i nomi degli iPhone e iPad collegati con le loro chiavi segrete (nel portachiavi), un proprio identificativo casuale e il numero di tentativi di collegamento falliti. Non tiene alcuna cronologia. I dati di un video in riproduzione (vedi sezione 3) restano in memoria e vengono scartati quando il video si ferma.

La cronologia, la cronologia dei video, il log di debug e le chiavi delle TV sono esclusi dai backup del dispositivo. Gli altri dati dell’app possono far parte del tuo backup su iCloud o sul computer, se ne usi uno; questo riguarda te e Apple.

## 3. Che cosa esce dal tuo dispositivo, e verso chi {#recipients}

### I siti web e il motore di ricerca

Quando apri una pagina, il tuo dispositivo si connette a quel sito e ai servizi che incorpora, come con ogni browser. Ricevono il tuo indirizzo IP, informazioni sul dispositivo e sul browser e i propri cookie. Ciò che scrivi come ricerca nel campo dell’indirizzo va al motore di ricerca scelto nelle impostazioni (Google per impostazione predefinita; Bing, DuckDuckGo, Ecosia o Yahoo). In quelle pagine l’app blocca molte pubblicità e molti tracker, ma non tutti. Ogni sito e ogni motore di ricerca è responsabile di ciò che fa con questi dati; valgono le loro informative sulla privacy.

Per verificare se un video può essere riprodotto, e per mostrare piccole immagini nella cronologia dei video, l’app richiede anche il video e l’immagine della pagina al sito che li ospita.

### La tua TV, sulla tua rete

- **Apple TV con l’app Caster Show.** Quando si connette, il tuo iPhone comunica alla TV il proprio nome, l’identificativo casuale e la versione dell’app; questo primo scambio non è cifrato. Per un video che riproduci invia l’indirizzo, il titolo, il sito, l’indirizzo di un’immagine, le tue preferenze per sottotitoli e audio e la posizione. Quando un sito fornisce il video solo alla pagina che lo mostrava, vengono inviati anche l’indirizzo della pagina e i cookie del sito per quel video. I dati del video e i cookie viaggiano cifrati e solo verso una TV che hai collegato. Tutto resta all’interno della tua rete. La TV poi scarica da sé il video dal sito.
- **AirPlay.** L’app passa il video a iOS, che lo invia al dispositivo AirPlay scelto. Se ne occupa il software di Apple.
- **Chromecast e Google TV.** L’app invia al dispositivo scelto l’indirizzo, il titolo e il sito del video. Il Chromecast esegue il player di Google e scarica da sé il video. Vedi anche «Google» più sotto.
- **Attraverso l’iPhone (il relay).** Per alcuni video è l’iPhone a scaricare il video e a passarlo alla TV. Questa connessione resta all’interno del tuo Wi-Fi e non è cifrata: un’altra persona sulla stessa rete potrebbe vedere quale video viene trasmesso.

La ricerca delle TV usa il permesso di accesso alla rete locale. I nomi dei dispositivi vicini servono a mostrare l’elenco e non vengono inviati da nessuna parte.

### Google (il software Cast) {#google}

Per trovare e comandare i dispositivi Chromecast, l’app per iPhone e iPad contiene il Cast SDK di Google. Viene caricato all’avvio dell’app. Abbiamo disattivato la sua registrazione dei dati di analisi, la parte che secondo Google invia un identificativo del dispositivo a ogni invio dei log. Secondo Google, il software raccoglie comunque automaticamente **dati di diagnostica e sulle prestazioni, la posizione approssimativa e dati di utilizzo quando si usano l’elenco dei dispositivi o i comandi di Google Cast**. Google li usa per monitorare e migliorare l’affidabilità e le prestazioni del proprio software Cast. Questi dati vanno direttamente dal tuo dispositivo a Google. Noi non li riceviamo e non possiamo vederli. L’app per Apple TV non contiene questo software.

Destinatario: Google LLC, 1600 Amphitheatre Parkway, Mountain View, CA 94043, USA (per gli utenti dello Spazio economico europeo e della Svizzera, Google indica Google Ireland Limited, Gordon House, Barrow Street, Dublin 4, Irlanda, come titolare per i propri servizi). Informativa sulla privacy di Google: [policies.google.com/privacy](https://policies.google.com/privacy?hl=it).

### Le liste per il blocco della pubblicità {#lists}

Il blocco della pubblicità funziona con le liste di filtri pubbliche EasyList ed EasyList Italy. L’app le scarica al primo avvio e di nuovo quando hanno più di quattro giorni, oppure quando tocchi «Aggiorna». Come per ogni download, il server riceve il tuo indirizzo IP e i dati tecnici della richiesta. Non viene inviato nulla su ciò che apri nel web.

- `easylist.to`, pubblicato dagli autori di EasyList e distribuito tramite Cloudflare, Inc. e GitHub, Inc. (USA).
- `easylist-downloads.adblockplus.org`, gestito da eyeo GmbH, Kunibertsgasse 10, 50668 Colonia, Germania ([informativa sulla privacy](https://adblockplus.org/privacy)).

### Apple

Ottieni le app dall’App Store di Apple, secondo l’informativa sulla privacy di Apple. Se sul tuo dispositivo hai accettato di condividere i dati di analisi con gli sviluppatori di app, Apple ci fornisce segnalazioni di crash e statistiche di utilizzo in una forma che non ti identifica. Non usiamo altri servizi di segnalazione dei crash o di analisi.

### Quando ci scrivi

Se ci mandi un’e-mail, riceviamo il tuo indirizzo e tutto ciò che scrivi o alleghi, per esempio un log di debug che hai deciso di condividere. Lo usiamo solo per risponderti e risolvere il problema. Il nostro fornitore di posta elettronica tratta questi messaggi per nostro conto.

### Questo sito

Questo sito è ospitato da GitHub Pages (GitHub, Inc., USA). GitHub registra l’indirizzo IP dei visitatori per motivi di sicurezza. Il sito non imposta cookie, non carica nulla da altri server e non usa strumenti di analisi.

## 4. Perché, e su quale base giuridica {#basis}

- **Per fare ciò che chiedi all’app:** aprire pagine, trovare e riprodurre video, inviarli alla tua TV, bloccare la pubblicità. Ai sensi del GDPR si tratta dell’esecuzione del contratto d’uso con te (art. 6, par. 1, lett. b).
- **Perché l’app funzioni e resti sicura:** il download delle liste di filtri, la diagnostica di Google per il suo software Cast, i log di sicurezza di GitHub per questo sito. Ai sensi del GDPR si tratta del nostro legittimo interesse a offrire un prodotto sicuro e funzionante (art. 6, par. 1, lett. f).
- **Per risponderti:** le tue e-mail, sulla base della tua richiesta (art. 6, par. 1, lett. b) e del nostro legittimo interesse a fornire assistenza (art. 6, par. 1, lett. f).

I dati vengono salvati sul tuo dispositivo, e letti lì, solo nella misura necessaria alle funzioni che usi. Secondo il diritto svizzero trattiamo i dati personali nel rispetto dei principi della LPD: solo per gli scopi indicati qui e non oltre quanto essi richiedono.

Non vendiamo dati, non mostriamo pubblicità, non creiamo profili e non prendiamo decisioni automatizzate su di te.

## 5. Altri Paesi {#transfers}

Noi stessi non inviamo i tuoi dati da nessuna parte. I destinatari indicati nella sezione 3 si trovano in questi Paesi:

- **USA:** Google LLC, GitHub, Inc. e Cloudflare, Inc. Google e GitHub dichiarano di essere certificate secondo i Data Privacy Framework Svizzera-USA e UE-USA, che la Svizzera e l’UE riconoscono come protezione adeguata per le aziende certificate. Dove ciò non vale, i dati vengono inviati perché necessari a una funzione che hai richiesto (art. 17 cpv. 1 lett. b LPD; art. 49, par. 1, lett. b GDPR).
- **Germania** (eyeo GmbH) e **Irlanda** (Google Ireland Limited), che secondo il diritto svizzero offrono una protezione adeguata e applicano il GDPR.
- **I siti che apri** possono trovarsi in qualsiasi parte del mondo. Li scegli tu.

## 6. Per quanto tempo sono conservati i dati {#retention}

- **Sul tuo dispositivo:** finché non li elimini, entro i limiti indicati nella sezione 2. **Cronologia → Cancella** elimina pagine e video; puoi eliminare anche singole voci. Chiudere un pannello privato ne elimina i dati. Eliminando l’app si elimina tutto ciò che ha salvato, cookie compresi. Sull’Apple TV, eliminare l’app rimuove i collegamenti.
- **Le tue e-mail:** finché la tua richiesta non è risolta, e al massimo 12 mesi dopo la nostra ultima risposta.
- **Google, i server delle liste, GitHub e i siti che visiti** conservano i loro dati per il tempo previsto dalle rispettive informative. eyeo indica 30 giorni per i log dei download.

## 7. I tuoi diritti {#rights}

Puoi chiederci se trattiamo dati che ti riguardano e riceverne una copia; farli rettificare o cancellare; farne limitare il trattamento od opporti; e ricevere in un formato di uso comune i dati che ci hai fornito. Ai sensi del GDPR puoi anche revocare il consenso, dove un trattamento si basa su di esso. Scrivi all’indirizzo indicato nella sezione 1. Rispondiamo gratuitamente, di regola entro 30 giorni.

Tieni presente che cosa possiamo e non possiamo fare: gli unici dati personali in nostro possesso sono le tue e-mail. I tuoi dati di navigazione sono sul tuo dispositivo, dove sei tu a controllarli (sezione 6). Per i dati in possesso di Google, dei server delle liste o di un sito web, rivolgiti a loro.

## 8. Autorità di controllo {#authorities}

- **Svizzera:** Incaricato federale della protezione dei dati e della trasparenza (IFPDT), Feldeggweg 1, 3003 Berna, [edoeb.admin.ch](https://www.edoeb.admin.ch/it). Puoi segnalargli una presunta violazione.
- **UE e SEE:** hai il diritto di proporre reclamo all’autorità per la protezione dei dati del Paese in cui vivi o lavori. Le autorità sono elencate su [edpb.europa.eu](https://www.edpb.europa.eu/about-edpb/about-edpb/members_it).

## 9. Minori {#children}

Caster Show è un browser web generico e non è rivolta ai bambini. Dà libero accesso al web, e per questo sull’App Store ha una classificazione per età elevata. Non raccogliamo consapevolmente dati relativi a minori.

## 10. Sicurezza {#security}

Il collegamento tra l’iPhone e l’Apple TV viene creato con un codice monouso o un codice QR e da quel momento è cifrato. Le chiavi sono salvate nel portachiavi. I file della cronologia sono protetti dalla cifratura del dispositivo. I log non contengono mai cookie, chiavi o indirizzi completi.

## 11. Android e Google TV {#android}

Tutto quanto detto sopra vale anche per le app per telefoni Android, tablet Android e Google TV. Dove si parla dell’iPhone, si intende il tuo telefono o tablet; dove si parla dell’app sull’Apple TV, l’app su Google TV. Ecco che cosa cambia:

- **Il software Cast di Google.** L’app per telefoni e tablet Android contiene il Cast SDK di Google per Android. Secondo Google, raccoglie dati sulle interazioni con i dispositivi Cast, sul dispositivo e sull’app, per controllare l’uso e le prestazioni dell’SDK e individuare difetti. Google dichiara che questi dati sono anonimi, cifrati durante la trasmissione e conservati per poco tempo, e che né lo sviluppatore né l’utente possono disattivare la raccolta o far cancellare i dati. L’impostazione che disattiva la registrazione dei dati di analisi, citata nella sezione 3, esiste solo su iPhone e iPad. Il software si avvia solo sui dispositivi con Google Play Services. L’app per Google TV non lo contiene.
- **La scansione del codice.** L’app non ha accesso alla fotocamera. Quando scegli di scansionare il codice sulla tua TV, si apre il lettore di codici di Google, che fa parte di Google Play Services e consegna all’app solo il testo del codice. Secondo Google, il lettore elabora l’immagine sul dispositivo e invia a Google dati tecnici per la diagnostica e le statistiche di utilizzo, che possono comprendere un identificativo di questa installazione dell’app.
- **Le pagine.** Le pagine web sono mostrate da Android System WebView. Per avvisare dei siti pericolosi può usare Navigazione sicura di Google (Safe Browsing), che confronta gli indirizzi con elenchi di minacce note. Abbiamo chiesto a WebView di non inviare a Google le proprie statistiche di utilizzo.
- **Le smart TV senza la nostra app (DLNA).** Finché l’elenco delle TV è aperto, l’app chiede sulla tua rete Wi-Fi quali TV ci sono. La TV che scegli riceve il titolo del video e un indirizzo sul tuo telefono, e il telefono le passa il video. Questa connessione resta nella tua rete e non è cifrata.
- **Le TV collegate.** Quando si connette, l’app comunica alla TV il nome del tuo telefono impostato in Android, un identificativo casuale e la versione dell’app; questo primo scambio non è cifrato. Tutto ciò che riguarda il video viaggia poi cifrato, come descritto nella sezione 3.
- **L’ora.** Per alcune dirette, il player chiede l’ora esatta al server di Google (`time.android.com`). Il server riceve il tuo indirizzo IP.
- **Dove sono conservati i dati.** Le chiavi delle TV e dei telefoni collegati sono cifrate con una chiave dell’Android Keystore. I dati dell’app non fanno parte del backup di Android e non vengono copiati su un nuovo dispositivo. Disinstallando l’app vengono eliminati.
- **Google Play.** Ottieni le app da Google Play, secondo l’informativa sulla privacy di Google. Se sul tuo dispositivo hai accettato di condividere i dati di utilizzo e diagnostica, Google ci fornisce segnalazioni di arresti anomali e statistiche in una forma che non ti identifica. Non usiamo altri servizi di segnalazione dei crash o di analisi.

## 12. Modifiche {#changes}

Quando l’app o la legge cambiano, aggiorniamo questa informativa e la data in alto. La versione in vigore è sempre in questa pagina.
