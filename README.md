# FatturaFluida per Codex

**AVSOF · Bisco Enrico** · 35 skill e 9 strumenti MCP locali · versione 1.1.0

**Il cliente ha ordinato 8 pezzi. Quanti sono ancora da consegnare e quanti da fatturare?** Il pacchetto segue le righe dalla proposta all'ordine confermato, ai documenti di trasporto (DDT), alla fattura accompagnatoria e alle ricevute della fattura elettronica (FE). Puoi provarlo sui dati di esempio senza account FatturaFluida.

[Scarica FatturaFluida 1.1.0](https://github.com/enrybisco/fatturafluida-skills/raw/refs/heads/main/FatturaFluida-1.1.0.zip) · [Guida tecnica](GUIDA.md) · [Apri FatturaFluida](https://fatturafluida.it/)

## Cosa puoi fare gratis

Puoi usare le skill anche nel tuo lavoro e consegnare ai clienti i documenti preparati. Per esempio, puoi creare un preventivo, confrontarlo con l’ordine confermato e calcolare le quantità ancora da fatturare. La [licenza AVSOF](LICENSE) riserva la rivendita del software al titolare. I componenti di terzi mantengono le proprie licenze.

## Quando serve il servizio online

La preparazione locale è gratuita. Per trasmettere una fattura elettronica al Sistema di Interscambio (SdI) con [FatturaFluida](https://fatturafluida.it/) servono un’azienda abilitata, i permessi di invio e un servizio a pagamento. Controlla il piano e i documenti disponibili prima di confermare. Installare una skill non abilita l’accesso agli archivi aziendali. Gli strumenti locali non inviano fatture.

## Installa una sola skill

[Sfoglia le 35 skill su Skills.sh](https://www.skills.sh/enrybisco/fatturafluida-skills) oppure cerca su AgentSkill.sh [preventivo](https://agentskill.sh/q/preventivo), [fattura elettronica](https://agentskill.sh/q/fattura%20elettronica) o [magazzino](https://agentskill.sh/q/magazzino).

Per preparare un **preventivo**, controllare una **fattura elettronica** o riconciliare il **magazzino**, scegli la singola procedura dalla tabella. Apri il suo file per leggere quali dati chiede e quali verifiche esegue. Puoi usare dati di esempio.

Con la CLI Skills e Node.js, dalla cartella del progetto, ad esempio per Codex:

```sh
npx skills add enrybisco/fatturafluida-skills --skill ff-preventivo -a codex
```

Per Claude Code sostituisci `codex` con `claude-code`. Puoi anche usare il catalogo di questo repository direttamente in Claude Code:

```text
/plugin marketplace add enrybisco/fatturafluida-skills
/plugin install ff-preventivo@fatturafluida
```

Sostituisci `ff-preventivo` con il nome che ti serve. Scegli un solo metodo. La singola skill contiene le istruzioni. Il [pacchetto completo](#installazione) aggiunge i nove strumenti di calcolo e gli esempi. Le procedure guidate non inviano documenti fiscali.

| Operazione | Nome per l’installazione | English |
|---|---|---|
| [Account e impostazioni](skills/ff-accesso/SKILL.md) | `ff-accesso` | FatturaFluida account settings and sign-in help |
| [Acconti e saldo](skills/ff-acconti/SKILL.md) | `ff-acconti` | Invoice deposits and outstanding balance |
| [Integrazioni e autofatture](skills/ff-acquisti/SKILL.md) | `ff-acquisti` | Cross-border purchase invoices and self-billing checks |
| [Riepiloga la gestione](skills/ff-amministrazione/SKILL.md) | `ff-amministrazione` | FatturaFluida account administration report |
| [Clienti e fornitori](skills/ff-anagrafiche/SKILL.md) | `ff-anagrafiche` | Customer and supplier contact import |
| [Verifica lo storico fiscale](skills/ff-archivio/SKILL.md) | `ff-archivio` | Invoice archive and duplicate XML detection |
| [Passa da Aruba](skills/ff-aruba/SKILL.md) | `ff-aruba` | Aruba invoice migration checklist |
| [Crea il QR aziendale](skills/ff-badge/SKILL.md) | `ff-badge` | QR business card |
| [Gestisci la delega](skills/ff-commercialista/SKILL.md) | `ff-commercialista` | Temporary accountant access |
| [Conserva le fatture](skills/ff-conservazione/SKILL.md) | `ff-conservazione` | Electronic invoice preservation in Italy |
| [Prepara il DDT](skills/ff-ddt/SKILL.md) | `ff-ddt` | Delivery note for a partial shipment |
| [Raggruppa le consegne](skills/ff-differita/SKILL.md) | `ff-differita` | Deferred invoicing from delivery notes |
| [Prepara una scheda prodotto](skills/ff-dpp/SKILL.md) | `ff-dpp` | Digital Product Passport and QR |
| [Prepara l’email della fattura](skills/ff-email/SKILL.md) | `ff-email` | Invoice cover email |
| [Esporta i documenti](skills/ff-esporta/SKILL.md) | `ff-esporta` | Invoice and receipt export checklist |
| [Verifica fattura e canale FE](skills/ff-fattura/SKILL.md) | `ff-fattura` | Electronic invoicing and shipment invoice checks |
| [Abbina incassi e rate](skills/ff-incassi/SKILL.md) | `ff-incassi` | Invoice payment matching |
| [Controlla le integrazioni](skills/ff-integrazioni/SKILL.md) | `ff-integrazioni` | Billing API and ecommerce integration review |
| [Importa il listino](skills/ff-listino/SKILL.md) | `ff-listino` | CSV and Excel price list import |
| [Gestisci articoli e giacenze](skills/ff-magazzino/SKILL.md) | `ff-magazzino` | Inventory management and stock movements |
| [Conferma e confronta l’ordine](skills/ff-ordine/SKILL.md) | `ff-ordine` | Sales order confirmation and quote changes |
| [Verifica le fatture ricevute](skills/ff-passive/SKILL.md) | `ff-passive` | Supplier invoice matching |
| [Prepara un preventivo](skills/ff-preventivo/SKILL.md) | `ff-preventivo` | Sales quote and cost estimate |
| [Prepara una parcella](skills/ff-professionisti/SKILL.md) | `ff-professionisti` | Professional fee invoice review |
| [Configura l’azienda](skills/ff-profilo/SKILL.md) | `ff-profilo` | FatturaFluida company onboarding |
| [Prepara una pro forma](skills/ff-proforma/SKILL.md) | `ff-proforma` | Pro forma invoice draft |
| [Controlla la quota documenti](skills/ff-quota/SKILL.md) | `ff-quota` | FatturaFluida subscription and document allowance |
| [Riconcilia un reso](skills/ff-resi/SKILL.md) | `ff-resi` | Stock returns and reservation reconciliation |
| [Correggi una fattura](skills/ff-rettifica/SKILL.md) | `ff-rettifica` | Invoice correction and credit note |
| [Ricevute e corrispettivi](skills/ff-ricevute/SKILL.md) | `ff-ricevute` | Retail receipt checks |
| [Controlla le scadenze](skills/ff-scadenze/SKILL.md) | `ff-scadenze` | Accounts receivable aging and payment reminders |
| [Leggi gli esiti SdI](skills/ff-sdi/SKILL.md) | `ff-sdi` | Italian e-invoice delivery status |
| [Stima spazio e quota](skills/ff-spazio/SKILL.md) | `ff-spazio` | Invoice storage capacity planning |
| [Exec Trace della vendita](skills/ff-traccia/SKILL.md) | `ff-traccia` | Quote to order and invoice reconciliation |
| [Controlla standard e paesi](skills/ff-vida/SKILL.md) | `ff-vida` | European e-invoicing standards review |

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
| `$ff-ordine` | Quali modifiche devo confermare rispetto al preventivo? |
| `$ff-ddt` | Quanti pezzi posso inserire nel prossimo DDT? |
| `$ff-differita` | Quali DDT sono ancora da fatturare insieme? |
| `$ff-acconti` | Ho già fatturato un acconto. Quanto resta sul saldo? |
| `$ff-professionisti` | Prepara il riepilogo di una parcella dal mio profilo. |
| `$ff-incassi` | Abbina gli incassi alle rate e mostra le differenze. |
| `$ff-scadenze` | Quali importi sono scaduti e quali scadono oggi? |
| `$ff-sdi` | Leggi questa ricevuta SdI e dimmi il prossimo controllo. |
| `$ff-rettifica` | Devo correggere questa fattura o fare una nota di credito? |
| `$ff-passive` | Trova le fatture ricevute da controllare. |
| `$ff-aruba` | Prepariamo il passaggio da Aruba senza perdere lo storico. |
| `$ff-anagrafiche` | Verifica i duplicati nella rubrica clienti e fornitori. |
| `$ff-listino` | Controlla se questo catalogo è pronto per il listino. |
| `$ff-archivio` | Quali fatture mancano nello storico e quali sono doppie? |
| `$ff-conservazione` | Come verifico la conservazione delle mie fatture italiane? |
| `$ff-esporta` | Prepara l’elenco dei documenti da esportare per il trimestre. |
| `$ff-commercialista` | Quali permessi servono al commercialista per consultare i documenti? |
| `$ff-resi` | Come registro questo reso senza raddoppiare la giacenza? |
| `$ff-spazio` | Qual è lo spazio residuo dopo questo import? |
| `$ff-ricevute` | Controlliamo una ricevuta e il suo eventuale annullo. |
| `$ff-acquisti` | Quali dati mancano per esaminare questa fattura estera? |
| `$ff-accesso` | Aiutami a distinguere il QR di accesso da quello della mia azienda. |
| `$ff-quota` | Perché è scesa la quota dei documenti? |
| `$ff-integrazioni` | Verifica perché un ordine e-commerce non ha generato la fattura. |
| `$ff-vida` | Questo formato è davvero attivo per il paese dell’azienda? |
| `$ff-amministrazione` | Prepara un riepilogo aggregato delle organizzazioni abilitate. |

## Passaggio da Aruba e conservazione

La simulazione verifica l'inventario dei documenti forniti e segnala doppioni e conflitti. Per il trasferimento operativo la skill richiede un account aziendale con piano a pagamento attivo e permessi di importazione. Verifica prima l'azienda, il periodo e la quota disponibile. Lo storico importato non viene ritrasmesso. Un PDF di cortesia non aggiunge una seconda fattura.

Per l'Italia puoi verificare l'adesione alla conservazione gratuita su [Fatture e Corrispettivi](https://ivaservizi.agenziaentrate.gov.it/portale/). Consulta la [guida dell'Agenzia delle Entrate](https://agenziaentrate.gov.it/portale/web/guest/aree-tematiche/fatturazione-elettronica/guida-fatturazione-elettronica/come-predisporre-inviare-ricevere-fe/come-si-conservano-fe). Il salvataggio dei file nello storico resta distinto dalla conservazione a norma.

## Cosa resta locale

Le skill e i calcoli forniti sono gratuiti. Restano valide le condizioni del client AI scelto. Il server MCP incluso usa i dati passati alla singola operazione. Non richiede chiavi, non contatta il gestionale e non registra dati sul sito. Il client può elaborare i dati della conversazione secondo le proprie impostazioni. Usa codici di esempio, esportazioni ridotte e dati autorizzati.

Per salvare nel gestionale, pubblicare un passaporto, inviare email, emettere una fattura o controllare le ricevute ufficiali occorrono il portale, il profilo e i permessi appropriati. Questo pacchetto non abilita la trasmissione fiscale. I percorsi per Italia, Francia, Germania e Spagna sono verifiche guidate. Gli strumenti non certificano la conformità di un DPP e non determinano il regime fiscale.

[Configurazione](https://fatturafluida.it/onboarding) · [Informazioni sul servizio](https://fatturafluida.it/#prezzi) · [Privacy](https://fatturafluida.it/privacy) · [Exec Trace per sviluppatori](https://github.com/enrybisco/avsof-bisco-enrico-exec-tracing)
