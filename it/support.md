---
layout: page
lang: it
ref: support
permalink: /it/support/
title: "Supporto"
description: "Come usare Caster Show: primi passi, riproduzione su Apple TV, AirPlay e Chromecast, collegamento dell’Apple TV, soluzione dei problemi, blocco della pubblicità e contatti."
lead: "Come portare un video del web sulla tua TV, e cosa fare quando non funziona."
---

<nav class="toc" aria-label="In questa pagina" markdown="1">
- [Primi passi](#start)
- [Riprodurre su un’Apple TV](#apple-tv)
- [Riprodurre su una TV con AirPlay](#airplay)
- [Riprodurre su Chromecast o Google TV](#chromecast)
- [La TV non viene trovata](#not-found)
- [Un video non parte](#wont-play)
- [Il blocco della pubblicità](#blocker)
- [La privacy in breve](#privacy)
- [Contatti](#contact)
</nav>

## Primi passi {#start}

1. Apri Caster Show e vai a una pagina con un video. Scrivi l’indirizzo oppure tocca **Incolla** per aprire un link che hai copiato.
2. Tocca il pulsante blu dei video nella barra in basso. Elenca tutti i video della pagina, con il più probabile in cima.
3. Tocca un video per aprire il player, poi scegli sotto **Riproduci su** dove riprodurlo: Questo iPhone, Apple TV, AirPlay o Chromecast.

La prima volta iOS chiede se Caster Show può cercare dispositivi sulla rete locale. Tocca **Consenti**: senza questo permesso l’app non può trovare la tua TV.

Il tuo iPhone o iPad e la TV devono essere sulla stessa rete Wi-Fi.

## Riprodurre su un’Apple TV {#apple-tv}

È il modo migliore. L’Apple TV riproduce da sola la maggior parte dei video: puoi uscire dall’app, bloccare l’iPhone o rispondere a una chiamata. Serve un’Apple TV con tvOS 17 o versioni successive.

### Scaricare l’app sull’Apple TV

Sull’Apple TV apri l’**App Store**, cerca **Caster Show**, scarica l’app e aprila. È gratuita.

### Collegare l’iPhone, una volta sola

Con Caster Show aperta sull’Apple TV, sull’iPhone scegli uno di questi modi:

- **Con il codice.** Nel player tocca **Apple TV**, poi la tua TV sotto **Aggiungi Apple TV**. La TV mostra un codice di quattro cifre. Scrivilo sull’iPhone.
- **Con il codice QR.** Nel player tocca **Apple TV**, poi **Scansiona il codice QR o digita l’indirizzo**, poi **Scansiona il codice QR sulla TV**, e inquadra il codice sullo schermo della TV. Scansiona solo il codice mostrato dalla tua TV.
- **Con l’indirizzo.** Sull’Apple TV scegli **Non trovi questa TV?** per vedere il suo indirizzo. Sull’iPhone scrivilo sotto **Tramite indirizzo**.

Puoi collegare una TV anche senza un video aperto: in **Impostazioni → Apple TV**, oppure con **Connetti una TV** in una pagina iniziale vuota.

Da quel momento l’iPhone si connette da solo. Quando una pagina ha un video e l’Apple TV è accesa, in fondo alla pagina compare una scheda **Riproduci su** con il nome della TV: un tocco e parte.

## Riprodurre su una TV con AirPlay {#airplay}

Molte smart TV (Samsung, LG, Sony e altre) e tutte le Apple TV hanno AirPlay. Nel player tocca il pulsante **AirPlay** e scegli la tua TV.

- Se la TV non è nell’elenco, controlla nelle sue impostazioni che AirPlay sia attivo.
- Alcuni video arrivano alla TV passando dall’iPhone (vedi [il relay](#relay)). In quel caso tieni Caster Show aperta e l’iPhone connesso al Wi-Fi.
- AirPlay non riproduce i video DASH o WebM. Per quelli usa un Chromecast.

## Riprodurre su Chromecast o Google TV {#chromecast}

Nel player tocca il pulsante **Cast** e scegli il tuo dispositivo. Appena è connesso, il video parte lì. I tasti del volume dell’iPhone regolano il volume della TV.

Se il tuo Chromecast non compare, leggi [La TV non viene trovata](#not-found).

## La TV non viene trovata {#not-found}

- **Stessa rete Wi-Fi.** L’iPhone e la TV devono essere sulla stessa rete. Una rete ospiti di solito tiene separati i dispositivi: usa la rete principale per entrambi. Anche una VPN sull’iPhone può nascondere la TV: disattivala e riprova.
- **Accesso alla rete locale.** Sull’iPhone apri **Impostazioni → Privacy e sicurezza → Rete locale** e attiva Caster Show. Consenti l’accesso anche sull’Apple TV quando te lo chiede.
- **Apple TV.** Apri Caster Show sull’Apple TV: l’iPhone la trova solo mentre l’app è aperta lì. Se ancora non compare, collegala con il codice QR o scrivi l’indirizzo sotto **Tramite indirizzo**. Funziona anche sulle reti in cui i dispositivi non si vedono da soli.
- **Chromecast.** Alcune reti (hotel, uffici, studentati, alcune reti mesh o per ospiti) bloccano la ricerca dei Chromecast. Se nemmeno Google Home, sullo stesso iPhone, vede il Chromecast, è la rete a bloccarlo. Usa il tuo router o un hotspot, oppure un altro modo di riproduzione.
- **Ancora niente.** Riavvia la TV e il router, poi riapri Caster Show.

## Un video non parte {#wont-play}

Il player dice che cosa è successo e che cosa puoi fare. I casi più comuni:

- **DRM.** I video protetti da DRM, come quelli dei servizi di streaming a pagamento, non possono essere riprodotti né inviati a una TV da Caster Show.
- **Il sito rifiuta.** Alcuni siti danno il video solo al browser che ha aperto la pagina. Caster Show allora lo fa passare dall’iPhone. Se la TV non riesce comunque a riprodurlo, guardalo sull’iPhone.
- **Il video sbagliato.** Una pagina contiene spesso più video, tra cui pubblicità. Apri l’elenco dei video e scegline un altro.
- **Nessun video trovato.** Avvia prima il video nella pagina: alcuni siti lo caricano solo allora. Se l’elenco resta vuoto, prova **Richiedi sito web desktop** nel menu della pagina (i tre puntini).
- **Il link è scaduto.** Un video aperto dalla cronologia potrebbe non esistere più al vecchio indirizzo. Caster Show riapre la pagina, così puoi avviarlo da lì.
- **Il formato.** AirPlay e l’Apple TV riproducono HLS e MP4. DASH e WebM funzionano solo su un Chromecast.

### Attraverso l’iPhone (il relay) {#relay}

Alcuni video richiedono dati che ha solo il browser, come i cookie del sito. In questi casi l’iPhone scarica il video e lo passa alla TV attraverso il tuo Wi-Fi. Il player lo indica con **tramite questo iPhone**. Durante la riproduzione tieni Caster Show aperta e l’iPhone sulla stessa rete Wi-Fi della TV. Su un’Apple TV puoi anche scegliere **Prova tramite questo iPhone** dopo un rifiuto.

## Il blocco della pubblicità {#blocker}

Caster Show blocca pubblicità, pop-up e reindirizzamenti. Lo scudo a sinistra dell’indirizzo mostra quanti elementi sono stati bloccati nella pagina. Toccalo per:

- attivare o disattivare il blocco per tutti i siti (**Blocca pubblicità e popup**) o per il sito in cui ti trovi, se non funziona con il blocco;
- nascondere qualcosa che è passato (**Nascondi un elemento…**, poi toccalo);
- aggiornare le liste di filtri (**Aggiorna**).

Le liste di filtri sono EasyList ed EasyList Italy. L’app le scarica e le rinnova ogni pochi giorni. Nessun blocco ferma tutto.

## La privacy in breve {#privacy}

- Nessun account, nessuna pubblicità nostra, nessuna analisi da parte nostra, nessun tracciamento.
- Cronologia, segnalibri, pannelli e cookie restano sul tuo dispositivo. I pannelli privati non lasciano tracce.
- Puoi disattivare **Salva cronologia video** in Impostazioni → Privacy e cancellare la cronologia con **Cronologia → Cancella**.
- La fotocamera viene usata solo quando scansioni il codice della tua TV.

I dettagli sono nell’[informativa sulla privacy]({% include prefix.html %}privacy/).

## Contatti {#contact}

Scrivi a {% include email.html %}. È utile indicare il sito, il tipo di TV e il messaggio mostrato dal player.

Se ti chiediamo un log: attiva **Impostazioni → Aiuto → Modalità debug**, ripeti il problema, poi condividi il file dalla stessa schermata. Il log riporta i siti, non gli indirizzi completi, e non viene inviato nulla se non lo condividi tu.
