# FatturaFluida per Codex

**AVSOF · Bisco Enrico** · 35 skill e 9 strumenti MCP locali · versione 1.1.3

**Il cliente ha ordinato 8 pezzi. Quanti sono ancora da consegnare e quanti da fatturare?** Il pacchetto segue le righe dalla proposta all'ordine confermato, ai documenti di trasporto (DDT), alla fattura accompagnatoria e alle ricevute della fattura elettronica (FE). Puoi provarlo sui dati di esempio senza account FatturaFluida.

[Scarica FatturaFluida 1.1.3](https://github.com/enrybisco/fatturafluida-skills/releases/download/v1.1.3/FatturaFluida-1.1.3.zip) · [Guida tecnica](GUIDA.md) · [Apri FatturaFluida](https://fatturafluida.it/)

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

## Privacy delle skill

Le skill singole sono istruzioni per l’assistente. Possono esaminare i dati che fornisci, tra cui nomi e recapiti riportati nei documenti. Usa alias e solo i campi indispensabili. Le skill non dispongono di un server, di credenziali o di un sistema di tracciamento. AVSOF non riceve né conserva i contenuti della conversazione tramite queste skill. L’assistente che usi e gli eventuali strumenti separati seguono le rispettive impostazioni e informative.

Le operazioni online sono distinte e richiedono un’azione dell’utente. Se scegli di registrare o inviare documenti dal gestionale, si applica l’[informativa di FatturaFluida](https://fatturafluida.it/privacy). Per supporto o segnalazioni di sicurezza scrivi a info@avsof.com indicando la funzione e un esempio fittizio. Non inviare password, fatture reali o codici di accesso.

## Prova le skill con dati fittizi

Scegli una richiesta dalla riga della skill. Per queste prove non servono un account nel gestionale né un collegamento aziendale. Se mancano dati, la skill deve indicare quali servono. Per una verifica tecnica degli strumenti aggiuntivi consulta la [guida](GUIDA.md).

| Skill | Esempio 1 | Esempio 2 | Esempio 3 |
|---|---|---|---|
| ff-accesso | Come accedo con una passkey? | Ho cambiato telefono. Come recupero l’accesso? | Dove controllo le notifiche? |
| ff-acconti | Stima il saldo su 500 € con 100 € di acconto. | Verifica due acconti da 60 € su 120 €. | Segnala gli acconti duplicati A1 e A1. |
| ff-acquisti | Quali dati mancano per un acquisto UE di beni? | Controlla un acquisto di servizi extra UE. | Distingui una fattura passiva da un’autofattura. |
| ff-amministrazione | Riepiloga 3 fatture e 2 pagamenti. | Evidenzia 200 € di incassi non abbinati. | Separa bozze e documenti emessi. |
| ff-anagrafiche | Quali dati servono per un cliente PA? | Confronta due schede con lo stesso identificativo. | Prepara una scheda fornitore con alias F1. |
| ff-archivio | Controlla i numeri 1, 2 e 4 della serie A. | Cerca duplicati tra A1, A1 e B1. | Quali registri servono per il riscontro? |
| ff-aruba | Prepara la lista prima del passaggio da Aruba. | Confronta 100 XML esportati e 98 importati. | Come tratto documenti già conservati? |
| ff-badge | Prepara i campi del QR per Azienda Demo. | Quali recapiti personali posso escludere? | Controlla una scheda senza telefono. |
| ff-commercialista | Quali permessi servono per la sola lettura? | Riepiloga una delega in scadenza domani. | Come controllo se la delega è revocata? |
| ff-conservazione | Distingui archivio e conservazione. | Come verifico l’adesione al servizio dell’Agenzia? | Quali periodi risultano scoperti tra due contratti? |
| ff-ddt | Prepara un DDT per 3 pezzi di X. | Quali dati del vettore mancano? | Controlla una consegna parziale di 4 pezzi su 7. |
| ff-differita | Raggruppa due DDT per cliente C1. | Separa consegne di clienti diversi. | Individua il DDT già fatturato. |
| ff-dpp | Prepara una scheda per il lotto L1. | Separa informazioni pubbliche e interne. | Quali prove servono per dichiarare il materiale? |
| ff-email | Scrivi una bozza per la fattura A1. | Prepara un promemoria cortese di scadenza. | Controlla destinatario e allegati senza inviare. |
| ff-esporta | Pianifica l’export delle fatture di marzo. | Verifica se mancano due file su venti. | Elenca i campi da escludere prima della condivisione. |
| ff-fattura | Cosa manca per una fattura a una PA italiana? | Che controlli richiede una fattura B2B in Germania? | Verifica una fattura accompagnatoria senza trasmetterla. |
| ff-incassi | Abbina 80 € a una rata di 100 €. | Distribuisci 150 € su due rate da 75 €. | Segnala due pagamenti con la stessa referenza. |
| ff-integrazioni | Quali permessi servono per leggere il catalogo? | Come verifico un ordine arrivato due volte? | Distingui test e produzione senza mostrare chiavi. |
| ff-listino | Controlla il codice duplicato X nel listino. | Confronta prezzo 12 € e prezzo 14 €. | Segnala le righe senza valuta. |
| ff-magazzino | Calcola la giacenza con 8 carichi e 3 scarichi. | Quali controlli precedono la rimozione di un articolo? | Confronta 5 pezzi fisici e 6 registrati. |
| ff-ordine | Confronta l’offerta per 10 pezzi con un ordine di 8. | Quali righe sono state aggiunte? | Prepara il riepilogo prima della conferma. |
| ff-passive | Confronta la fattura ricevuta con l’ordine O1. | Segnala due XML con la stessa chiave. | Controlla quantità ricevute e fatturate. |
| ff-preventivo | Stima 3 pezzi a 20 € prima delle imposte. | Modifica l’offerta da 3 a 5 pezzi. | Quali dati mancano per una validità di 30 giorni? |
| ff-professionisti | Prepara una parcella per 4 ore a 50 €. | Quali dati mancano per calcolare la cassa? | Separa compenso e rimborsi. |
| ff-profilo | Guidami nella configurazione di una nuova azienda. | Cosa devo verificare se cambio regime? | Elenca i dati che posso riusare. |
| ff-proforma | Prepara una pro forma da 150 € prima delle imposte. | Aggiungi una scadenza tra dieci giorni. | Cosa manca per passare alla fattura? |
| ff-quota | Calcola il residuo di 100 unità con 42 consumate. | Distingui un nuovo XML da un secondo tentativo. | Confronta due saldi prima e dopo l’import. |
| ff-resi | Registra in bozza un reso di 2 pezzi su 5. | Controlla un reso superiore al consegnato. | Abbina R1 alla consegna D1. |
| ff-rettifica | Quali dati servono per rettificare A1? | Confronta importo originario e importo corretto. | Distingui uno scarto da una fattura già accettata. |
| ff-ricevute | Riepiloga le ricevute di un giorno. | Separa storni e incassi. | Confronta il totale delle ricevute con la chiusura. |
| ff-scadenze | Ordina tre rate per data. | Separa scaduti e pagati. | Quali scadenze non hanno un importo? |
| ff-sdi | Come interpreto una mancata consegna? | Qual è il prossimo controllo dopo uno scarto? | Evita un secondo invio se manca l’esito. |
| ff-spazio | Quanto resta su 1000 byte con 700 usati? | Un file da 400 byte entra nei 300 rimasti? | Distingui spazio e quota di documenti. |
| ff-traccia | Segui 8 pezzi ordinati e 5 consegnati. | Rintraccia la prima quantità incoerente. | Confronta fatture e consegne per la riga R1. |
| ff-vida | Quali verifiche servono per il paese del destinatario? | Distingui canale e formato strutturato. | Quali dati servono per verificare la decorrenza di un obbligo? |
