# FatturaFluida · Guida agli strumenti locali

Puoi preparare gratuitamente preventivi, pro forma e controlli locali anche per la tua attività professionale. L’invio allo SdI tramite FatturaFluida è un servizio a pagamento separato. Prima di procedere controlla la disponibilità del servizio per l’azienda selezionata e lascia la conferma finale a chi ha il permesso di inviare. Il comando remoto `invoice_draft_create` è disponibile soltanto in ambiente di prova. Per una bozza reale usa il gestionale.

Il pacchetto contiene un server MCP (Model Context Protocol) avviato dal client sul computer. I nove strumenti ricevono dati JSON, non aprono connessioni di rete e non scrivono su archivi aziendali. Gli stessi calcoli si possono eseguire senza un modello. Dalla cartella estratta entra in `plugins/fatturafluida`.

```sh
node verifica.mjs
node fatturafluida.mjs ff_traccia < esempi/vendita.json
node fatturafluida.mjs ff_documento --html < esempi/preventivo.json
```

Per PowerShell usa ad esempio `Get-Content -Raw -Encoding utf8 esempi/vendita.json | node fatturafluida.mjs ff_traccia`. L'uscita è JSON, oppure HTML per i documenti con `--html`. Salva l'HTML in un file nuovo, aprilo e usa Stampa per il PDF. I dati negli esempi sono inventati.

## Traccia di vendita

**ff_traccia** riceve il formato completo di `esempi/vendita.json`. Usa un riferimento azienda pseudonimo identico su ogni documento e una sola revisione confermata per ordine. La data e il tipo di attività vanno verificati prima di dichiarare l'obbligo FE. Valori ammessi per `fe` sono `si`, `no` e `da_verificare`.

- Conserva gli ID originali delle righe, anche a parità di codice prodotto. Nelle righe ordine, `origine` indica la riga preventivo. Il valore `null` identifica un'aggiunta. Ripeti il riferimento per più righe originate dalla stessa proposta.
- Le righe di un DDT indicano `ordineRiga`. Le righe di fattura dei beni indicano anche `ddt` e `ddtRiga`. Usa il flag `trasporto` solo se i dati sono stati verificati. Le prestazioni si confrontano separatamente.
- Registra gli esiti con identificativi distinti, `fattura`, `canale` e stato. Per una copia di cortesia usa `email`. Non classificare come FE un allegato senza prova del canale. Il server evidenzia dati da verificare, senza interrogare sistemi nazionali.
- Le quantità ammettono tre decimali. I residui negativi segnalano eccessi. Gli elenchi vuoti rappresentano assenze accertate. Gestisci fuori da questa simulazione annullamenti, resi, rettifiche, cambi unità e documenti cumulativi di più ordini.

## Controlli prima di emettere o importare

Nel file `esempi/controlli.json` trovi tre esempi. Passa a ciascuno strumento il singolo oggetto sotto la chiave corrispondente. Non inviare il file completo ad ogni funzione.

**ff_ordine** confronta preventivo e ordine prima del DDT. Usa solo prezzi netti nella stessa valuta e quantità con identica unità di misura. La riga A1 passa da dieci a otto pezzi e da 3,20 a 3,10 per pezzo. Una riga scompare e una viene aggiunta. Mantieni i riferimenti per il controllo successivo con ff_traccia.

**ff_scadenze** richiede data di riferimento, rate e incassi della stessa azienda e valuta già riconciliati. Ogni incasso ha un ID, una data, una rata, un documento e un importo. Le date usano AAAA-MM-GG. L'esempio ha 70,00 € da incassare, di cui 30,00 € scaduti e 40,00 € in scadenza quel giorno. Il calcolo non addebita né sollecita pagamenti.

**ff_importazione** esamina un inventario normalizzato. Non caricare XML, firme o cartelle nel modello. Ricava localmente per ciascuna fattura un riferimento, azienda, verso, emittente pseudonimo stabile, tipo, data, numero come testo, byte e impronta SHA-256 dell'XML originale. Nell'esempio le impronte sono etichette dimostrative. La verifica del documento rimane a monte del calcolo. Imposta verificata solo dopo i controlli previsti. Se più file riguardano lo stesso documento riconcilia gli allegati separatamente. Una stessa identità con impronte diverse va controllata prima di qualsiasi importazione. La stima sui byte si riferisce ai file forniti, non allo spazio effettivo del server.

Il conteggio restituito è una previsione. Il saldo ufficiale dipende dai record accettati nel periodo in corso. Controlla sempre il risultato nel portale. Non ripetere una richiesta dall'esito incerto e non dismettere il precedente archivio senza verifica di recuperabilità e conservazione.

## Altri strumenti

**ff_documento** usa il modello di `esempi/preventivo.json`. Sostituisci il tipo con `proforma` per il secondo formato. Prezzi netti in unità di valuta a due decimali, aliquota esplicita, importi risultanti in centesimi. Non usare il calcolo semplice in presenza di oneri o sconti da calcolare.

**ff_catalogo** restituisce le voci aggiornate in una copia. Esempio di inserimento.

```json
{"sku":"A","azione":"inserisci","voci":[],"dati":{"descrizione":"Esempio","unita":"pz","tipo":"bene","prezzo":12.5,"modalita":"netto"}}
```

Per `disattiva` passa il catalogo aggiornato e `dati` vuoto. Per `rimuovi_da_copia` verifica prima assenza di dipendenze, voce inattiva, giacenza e prenotato a zero, elenco riferimenti vuoto. Solo con conferma esplicita usa il codice in `dati.conferma` e il booleano `dati.dipendenzeVerificateAssenti`. Le operazioni producono un nuovo risultato senza toccare la fonte.

**ff_magazzino** simula una riga di un movimento. Verifica prima la causale e che il gestionale non l'abbia già registrato. Usa inventario, carico, prenota, consegna, rilascia oppure reso.

```json
{"sku":"A","unita":"pz","giacenza":10,"prenotato":3,"azione":"consegna","q":2}
```

**ff_qr** genera un file HTML stampabile. Indica tipo azienda o prodotto. L'indirizzo deve essere pubblico e approvato. Controlla la destinazione prima di stampare.

```json
{"tipo":"azienda","titolo":"FatturaFluida","url":"https://fatturafluida.it/","descrizione":"Biglietto di esempio"}
```

**ff_spazio** stima il residuo in byte e GB decimali. Fornisci misure reali dello stesso archivio. Per foto e documenti considera anche versioni conservate e copie. Il risultato non costituisce una prenotazione di spazio.

```json
{"usati":950000000,"capienza":1000000000,"aggiunta":1500000}
```

La quota dei documenti fiscali è distinta dall'occupazione dell'archivio. I riferimenti fiscali per paese sono nella skill ff-fattura. Verifica sempre le fonti aggiornate per l'operazione.

## Provenienza

AVSOF · Bisco Enrico. Il generatore QR incluso è [qrcode-generator 1.4.4](https://www.npmjs.com/package/qrcode-generator/v/1.4.4) di Kazuhiko Arase. La licenza MIT è inclusa in QR-LICENSE.txt.
