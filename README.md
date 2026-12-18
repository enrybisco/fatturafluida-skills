# FatturaFluida per Codex

**AVSOF · Bisco Enrico** · 9 skill e 6 strumenti MCP locali · versione 1.0.0

**Il cliente ha ordinato 8 pezzi. Quanti sono ancora da consegnare e quanti da fatturare?** Il pacchetto segue le righe dalla proposta all'ordine confermato, ai documenti di trasporto (DDT), alla fattura accompagnatoria e alle ricevute della fattura elettronica (FE). Puoi provarlo sui dati di esempio senza account FatturaFluida.

[Scarica FatturaFluida 1.0.0](https://github.com/enrybisco/fatturafluida-skills/raw/refs/heads/main/FatturaFluida-1.0.0.zip) · [Guida tecnica](GUIDA.md) · [Apri FatturaFluida](https://fatturafluida.it/)

## Una vendita, riga per riga

Il preventivo P1 contiene 10 pezzi A e 2 pezzi B. L'ordine confermato O1 riduce A a 8, elimina B e aggiunge 3 pezzi C. Il primo DDT consegna 5 A e 3 C, il secondo altri 2 A. La fattura F1 copre il primo DDT. La ricevuta R1 riguarda la stessa fattura.

| Articolo | Preventivo | Ordine | Consegnati | Fatturati | Da consegnare | Consegnati da fatturare |
|---|---:|---:|---:|---:|---:|---:|
| A | 10 | 8 | 7 | 5 | **1** | **2** |
| B | 2 | 0 | 0 | 0 | 0 | 0 |
| C | 0 | 3 | 3 | 3 | 0 | 0 |

Il primo cambiamento è concordato nell'ordine. Per completare la vendita verifica la riga A del secondo DDT. Il controllo segnala anche riferimenti mancanti, unità incompatibili e quantità fatturate oltre la singola consegna.

## Installazione

1. Scarica lo ZIP dal collegamento sopra e decomprimi il contenuto in una cartella stabile. Occorrono Codex con supporto ai plugin e Node.js 22 o successivo. Lo ZIP contiene il catalogo locale, incluso il percorso nascosto `.agents`.
2. Nella cartella estratta che contiene `.agents` e `plugins`, esegui questi due comandi.

```sh
codex plugin marketplace add .
codex plugin add fatturafluida@avsof-bisco-enrico
```

3. Riapri Codex e chiedi “Usa $ff-traccia sull'esempio vendita.json. Dimmi dove è cambiato il prodotto A”. Per verificare direttamente il pacchetto esegui `node plugins/fatturafluida/verifica.mjs`.

## Scegli il lavoro

| Skill | Esempio |
|---|---|
| `$ff-profilo` | Rivediamo i dieci passaggi aziendali. Chiedimi solo i dati che mancano. |
| `$ff-preventivo` | Prepara un preventivo stampabile, valido per 30 giorni. |
| `$ff-proforma` | Usa l'ultima versione dell'ordine per la pro forma. |
| `$ff-traccia` | Dove sono finiti i due articoli mancanti? Controlla ogni consegna. |
| `$ff-fattura` | Verifica i dati di trasporto e il canale fiscale da usare per questa operazione. |
| `$ff-email` | Prepara oggetto e testo della copia di cortesia e controlla la revisione. |
| `$ff-badge` | Crea il biglietto da visita aziendale con il QR della pagina pubblica. |
| `$ff-dpp` | Prepara la scheda prodotto. Chiedimi se voglio una foto o un'illustrazione. |
| `$ff-magazzino` | Aggiungi una voce alla copia del listino e simula una consegna parziale. |

## Cosa resta locale

Le skill e i calcoli forniti sono gratuiti. Restano valide le condizioni del client AI scelto. Il server MCP incluso usa i dati passati alla singola operazione. Non richiede chiavi, non contatta il gestionale e non registra dati sul sito. Il client può elaborare i dati della conversazione secondo le proprie impostazioni. Usa codici di esempio, esportazioni ridotte e dati autorizzati.

Per salvare nel gestionale, pubblicare un passaporto, inviare email, emettere una fattura o controllare le ricevute ufficiali occorrono il portale, il profilo e i permessi appropriati. Questo pacchetto non abilita la trasmissione fiscale. I percorsi per Italia, Francia, Germania e Spagna sono verifiche guidate. Gli strumenti non certificano la conformità di un DPP e non determinano il regime fiscale.

[Configurazione](https://fatturafluida.it/onboarding) · [Informazioni sul servizio](https://fatturafluida.it/#prezzi) · [Privacy](https://fatturafluida.it/privacy) · [Exec Trace per sviluppatori](https://github.com/enrybisco/avsof-bisco-enrico-exec-tracing)
