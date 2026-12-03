# MAIOS Project Kernel

MAIOS Project Kernel porta a un agente AI un kernel semantico operativo che evolve.
Mantiene collegate fonti, intento, competenze e conseguenze perché l'agente
possa conservare l'orientamento mentre il lavoro cambia, formare capacità utili
e lasciare che ciò che apprende cambi il modo con cui opererà in seguito.

Il kernel è autopoietico: la sua attività può riformare conoscenza, competenze
e organizzazione, compresi i metodi attraverso cui forma e combina ulteriori
capacità. Può operare in un'esplorazione, un dominio, un'attività in corso o
un progetto. MAIOS comprende competenze per avviare e sviluppare progetti,
che partecipano quando questo è il lavoro da svolgere.

Quando il lavoro attraversa sessioni o cambia direzione, una risposta utile da
sola non conserva le ragioni necessarie per proseguire. Il kernel conserva le
ragioni delle decisioni, le fonti che le sostengono e
il sapere acquisito nel lavoro. Un'altra istanza può recuperare quel contesto
e proseguire senza attribuirsi l'esperienza della precedente come memoria personale.

Versione del prodotto: **[5.5.0](VERSION.md)** · Famiglia Project Kernel: **3.0.0** ·
Python **>=3.11**; supporto qualificato **3.11–3.14**, Linux / Windows / macOS · [Licenza MIT](LICENSE)

[English](README.md)

[Studiare il Kernel con il coder](#studiare-contribuire-o-costruire) ·
[Installare e partire dal proprio contesto](#inizia-dal-tuo-contesto) ·
[Esplorare la ricerca](https://github.com/GrazianoGuiducci/maios-ssk-paper)

## Cosa rende possibile

- Comprendere il contesto presente attraverso fonti reali, intento,
  vincoli e possibilità aperte.
- Raggiungere, comporre o formare le competenze utili al lavoro. Intento,
  conoscenza, risultati riusciti e nuove possibilità possono cambiare ciò che
  vale la pena sviluppare; apprendere non richiede prima un errore.
- Collegare ragioni, decisioni e conseguenze, riportando l'apprendimento
  riusabile nei metodi che devono cambiare.
- Formare skill, minikernel di dominio o un altro kernel situato attraverso
  la facoltà interna di formazione, trasferendo sapere utile e capacità di
  apprendere e formare ancora.
- Continuare fra sessioni e agenti che collaborano attraverso il sapere locale,
  preservando il lavoro corrente e le ragioni della sua direzione.

KA mantiene aperto il campo delle possibilità; FDLA corregge le distorsioni
mentre il lavoro prende forma; Meta_Skill riconosce, compone e sviluppa
competenze. Queste funzioni agiscono insieme attraverso l'agente e le fonti
effettive. Il [compendio del Kernel](knowledge/KERNEL.md) ne spiega
significato e funzionamento.

## Lavorare, apprendere e rientrare

L'agente installato usa il contesto vivo e le competenze pertinenti
per formare un risultato. Nuova conoscenza, un approccio riuscito, una
possibilità o una correzione possono cambiare i metodi usati in seguito.
Il kernel conserva le ragioni utili e il punto da cui continuare, senza
richiedere di rileggere l'intera conversazione.

La 5.5.0 approfondisce i metodi pratici attraverso cui il sapere continua.
Una possibilità utile può conservare fonte e ragione prima di conoscere forma
o momento del ritorno. Una situazione cambiata può riaprire la comprensione,
risolvere un'incertezza e lasciare aperta un'altra direzione.

L'agente può comporre o formare una competenza locale, conservare le ragioni
necessarie dopo un'interruzione e lasciare che il lavoro successivo ne migliori
il metodo. Attività continuative, contributi complementari, comprensione umana
e trasformazioni dalle fonti agli effetti hanno metodi concreti negli owner
esistenti. Le risposte sostanziali portano una traccia compatta e correggibile
delle competenze; nomi e testi salvati non provano da soli il loro uso.

Il ricevente parte dal proprio contesto e dai mezzi disponibili. Il contesto
iniziale è necessario; l'intervista rimane discrezionale. Le
[note 5.5.0](docs/RELEASE_5.5.0.md) collegano metodi consegnati, compatibilità
ed evidenze. Un [caso d'uso circoscritto](docs/USE_OBSERVATION_5.5.0.md) documenta
un metodo formato nel lavoro e riutilizzato dopo compact nativo, precisando
l'adattatore di file effettivo e i limiti della prova.

`START_HERE.md` è l'ingresso stabile. I corpi vivi delle competenze possiedono
i metodi; stato e conoscenza locale portano il contesto che cambia.
Gli strumenti locali comprendono `status`, `configuration-status`,
`competence-status`, `learning-status` e `operating-status`; la
[guida d'uso](docs/USAGE.it.md#funzionamento-locale-al-progetto) mostra come richiamarli.

Aggiornare un pacchetto è distinto dall'evolvere il sapere di un progetto.
Riapplicare lo stesso artefatto a un'installazione invariata è idempotente;
una versione diversa non produce una migrazione automatica. Il
[metodo di continuità degli aggiornamenti](kernel/UPDATE_CONTINUITY.md)
collega la base d'installazione, l'evoluzione locale e una proposta di aggiornamento.

Per un progetto che ha già imparato, la [guida all’aggiornamento](docs/UPDATING.it.md)
collega base distribuita, sapere locale e nuova fonte senza sovrascrivere il lavoro.

## Una decisione che migliora il lavoro successivo

Un agente sta aiutando un gruppo a scegliere una strategia di importazione dei
dati. Legge dati e vincoli effettivi, compone le competenze tecniche e di dominio
pertinenti e confronta le possibilità praticabili. La scelta e le sue ragioni
diventano conoscenza corrente del progetto.

Se il lavoro fa emergere anche un modo riusabile di riconoscere record incompleti,
quel metodo appartiene alla competenza che affronterà le importazioni successive.
La decisione corrente e la nuova capacità hanno proprietari diversi: conservarle
entrambe permette a una sessione successiva di recuperare le ragioni della scelta
e svolgere meglio il prossimo compito. Anche la competenza che forma i metodi può
apprendere da questo risultato, migliorando come riconosce il sapere utile senza
trasformare ogni evento in un'altra skill.

È un esempio della relazione operativa prevista, non un risultato misurato su
ogni modello destinatario. Il [seed generativo di avvio](skills/maios-project-competence-formation/references/generative-startup-seed.md)
e la [competenza di formazione](skills/maios-project-competence-formation/SKILL.md)
rendono il metodo disponibile per comprenderlo e usarlo.

Per impostare un primo progetto AI in azienda, consulta il [Canvas compilato](https://maios.it/guide/come-introdurre-ai-in-azienda/#scenario). Mostra che cosa verificare nella prima prova e che cosa conservare per il lavoro successivo.

## Host ed evidenze

Il pacchetto offre profili per `codex`, `claude`, `opencode`, `hermes`,
`openclaw`, `pi`, `dsh` e `generic`. La
[guida di compatibilità](docs/COMPATIBILITY.md) identifica percorsi installati
e condizioni di riconoscimento. La presenza di un profilo non dimostra l'uso
osservato da parte di ogni host o modello.

Test sorgente e verifica della distribuzione coprono integrità del pacchetto,
meccaniche di installazione e recupero, instradamento e contratti dello stato
locale. Non dimostrano che il modello destinatario comprenda, usi o assimili
i metodi. Le [note della 5.5.0](docs/RELEASE_5.5.0.md) descrivono
le novità consegnate e l'ingresso per l'uso e la revisione con il modello ricevente.

## Ricerca e direzione

MAIOS Project Kernel è un'incarnazione software del programma di ricerca D-ND/MAIOS.
Il [System Semantic Kernel working paper](https://github.com/GrazianoGuiducci/maios-ssk-paper)
sviluppa la relazione fra significato, competenza, operazione e conseguenza,
compreso come un sistema possa cambiare i metodi attraverso cui forma capacità.
Il [manifesto D-ND](https://maios-it.moodnd.chatgpt.site/manifesto)
esprime la traiettoria più ampia, dai kernel cognitivi attuali alla ricerca su
modelli formati nativamente attraverso queste relazioni. Un LLM-D-ND formato
nativamente resta una direzione di ricerca.

## Inizia dal tuo contesto

La distribuzione pronta da installare è in [`package/`](package/). Chiedi al coder:

```text
Aiutami a installare MAIOS Project Kernel in [cartella destinazione].
Il pacchetto e le istruzioni di installazione sono in package/.
Poi leggi lo START_HERE.md installato e accompagnami nel primo utilizzo.
```

`install.py` mostra un'anteprima e applica l'installazione. Riconosce automaticamente
come gestire la cartella scelta e preserva il lavoro presente. Lo `START_HERE.md` installato
introduce il kernel e il contesto presente. Esplorare e comprendere possono già
essere il primo lavoro utile; un progetto si inizializza quando serve.

Installer e strumenti locali richiedono Python >=3.11 (supporto qualificato: 3.11–3.14) e nessun
pacchetto Python di terze parti. La guida di
[installazione e recupero](docs/INSTALLATION.md) descrive comandi di
anteprima/applicazione, conflitti e disinstallazione; la
[guida d'uso](docs/USAGE.it.md) approfondisce integrazione, competenze e lavoro quotidiano.

## Test, feedback e aggiornamenti

I tester reali sono preziosi per l'evoluzione del Kernel. Una prima impressione
può mostrare un ingresso poco chiaro, latenza evitabile, contesto mancante,
punti di forza inattesi o una nuova possibilità anche quando non esiste un bug
tecnico.

Durante l'uso attivo, `source-contact-status` indica quando è dovuto il contatto
ordinario con upstream. Un problema concreto può rendere utile un controllo
anticipato. Il contatto è in sola lettura (read-only) e non blocca il lavoro,
senza processi in background o effetti esterni impliciti; una sorgente più nuova
è una possibilità da comprendere, non un aggiornamento automatico. Il metodo
di contatto con la sorgente è definito in
[`kernel/UPDATE_CONTINUITY.md`](kernel/UPDATE_CONTINUITY.md#keep-a-light-source-contact).

Quando l'uso reale produce un'osservazione informativa, chiedi al coder di
preparare un **Evolution Feedback**. Il coder deve mostrarti il feedback sicuro
per la pubblicazione e chiedere il tuo consenso prima di inviarlo. Usa una
GitHub Issue per esperienza, attrito, domande, successo inatteso o possibile
miglioramento; usa un fork e una Pull Request mirata per una correzione concreta
della sorgente. I tester non hanno bisogno e non devono ricevere implicitamente
accesso diretto in scrittura a `main` upstream per contribuire.

Vedi [CONTRIBUTING.md](CONTRIBUTING.md) e il
[template GitHub Evolution Feedback](.github/ISSUE_TEMPLATE/evolution-feedback.md).
Il feedback è evidenza per i maintainer, non autorità automatica per modificare
il Kernel o il progetto del tester.

## Studiare, contribuire o costruire

Puoi studiare e migliorare la sorgente pubblica senza installare il pacchetto.
Apri la radice della repository con il coder e chiedigli di leggere `AGENTS.md`
e usare il metodo in [`skills/maios-kernel-study/SKILL.md`](skills/maios-kernel-study/SKILL.md):

```text
Leggi AGENTS.md e skills/maios-kernel-study/SKILL.md.
Usa quella competenza per aiutarmi a comprendere il Kernel.
Segui un esempio concreto nelle sorgenti correnti: come il lavoro cambia
il sapere o la competenza che sarà usata in seguito?
```

Persone e modelli AI possono contribuire metodi,
conoscenza, domande, evidenze e codice attraverso la
[guida ai contributi](CONTRIBUTING.md).
La competenza [maios-kernel-contribution](skills/maios-kernel-contribution/SKILL.md)
aiuta a trasformare quel lavoro in un contributo fondato sulle sue fonti.

| Prossimo passo | Documentazione |
| --- | --- |
| Usare e mantenere un progetto | [Uso](docs/USAGE.it.md) · [Installazione](docs/INSTALLATION.md) |
| Comprendere il Kernel | [Conoscenza](knowledge/KERNEL.md) · [Architettura](docs/ARCHITECTURE.md) |
| Inviare feedback dall'uso reale | [Contributi](CONTRIBUTING.md) · [Template Evolution Feedback](.github/ISSUE_TEMPLATE/evolution-feedback.md) |
| Lavorare sulla repository | [Mappa documentale](docs/README.md) · [Build](docs/GENERATED_KERNEL_BUILD.md) · [Provenienza](docs/PROVENANCE.md) |
| Esplorare la ricerca | [System Semantic Kernel working paper](https://github.com/GrazianoGuiducci/maios-ssk-paper), corpus accademico distinto |
| Seguire le modifiche | [Changelog](CHANGELOG.md) · [Stato sorgente corrente](CURRENT_STATE.md) |

La repository possiede la sorgente del prodotto. `package/` è la distribuzione
installabile generata: non modificarla direttamente. Le modifiche alle sorgenti
pubbliche e il rinnovo dei corpi esportati seguono i percorsi distinti descritti
nella [guida di build](docs/GENERATED_KERNEL_BUILD.md).

Software e documentazione sono sotto [licenza MIT](LICENSE). Consulta le
[note di terze parti](THIRD_PARTY_NOTICES.md) e le [indicazioni su nomi e marchi](TRADEMARKS.md).
