# Fractal Architecture Framework (FAF)

[![Creative Commons License](https://i.creativecommons.org/l/by/4.0/88x31.png)](./LICENSE)

Benvenuti nel repository ufficiale del _Fractal Architecture Framework_ (_FAF_): un insieme di convenzioni e tassonomie per la progettazione e l'organizzazione di codebase TypeScript.

Ispirato ai frattali naturali, FAF mappa la scomposizione logica di un sistema software sulla gerarchia di file e directory: creare una directory e denominare un file sono al contempo decisioni architetturali e atti di codifica (_Architecture is Code_). FAF non è una libreria né un runtime, bensì una specifica.

## Il Problema: la Big Ball of Mud

Molti progetti software, anche quelli iniziati con le migliori intenzioni, tendono a degenerare in quello che Brian Foote e Joseph Yoder hanno definito una _Big Ball of Mud_: sistemi la cui struttura è cresciuta in modo disordinato, fino a diventare un groviglio di codice rigido, fragile e difficile da far evolvere.

Per approfondire cause e conseguenze del fenomeno:

- [Il Problema: Big Ball of Mud di Brian Foote e Joseph Yoder](./BIG_BALL_OF_MUD.md)

## La Risposta: il Fractal Architecture Framework

FAF accoglie la crescita incrementale che rende la Big Ball of Mud così diffusa, ma la vincola a un modello di accrescimento autosimile:

- **Contro il codice rigido**: ogni unità logica (_Fragment_) espone un'unica interfaccia pubblica (_Access Node_), mentre i dettagli implementativi restano incapsulati in _Private Categories_ e _Fractal Branches_. Le dipendenze formano un grafo aciclico e sono interdette tra pari, salvo ove disciplinate da una _Horizontal Hierarchy_ o dalle regole di visibilità dei singoli _Logical Domains_.
- **Contro il codice fragile**: ogni Fragment implementa un'unità coesa e ogni file qualifica la propria competenza tramite un _Role_ riconoscibile dal nome (es. `button.component.tsx`); i file con Role esplicito definiscono al più un _Symbol_, salvo i Roles per cui una _Declaration_ ne ammette di più.
- **Per un'evoluzione controllata**: la struttura non è fissata a priori, ma converge progressivamente attraverso tre operazioni (_Estrazione_, _Promozione_, _Contrazione_), con un grado di scomposizione commisurato alla complessità del problema.

La specifica completa, con principi, leggi del _Dependency Graph_, tassonomia dei Logical Domains ed esempi di riferimento, è disponibile qui:

- [Fractal Architecture Framework (FAF)](./FAF.md)

## Istruzioni per Coding Agents

Per agevolare l'adozione di FAF con agenti di codifica basati su LLM, il repository mette a disposizione nella directory [`agents/`](./agents/) un set modulare di istruzioni in lingua inglese compatibile con i limiti di dimensione degli agent harness (es. il limite di 24.000 byte di Antigravity e 32 KiB di Codex), utilizzabile a discrezione nelle proprie codebase accanto alle Declarations di progetto (`FAF.md` resta l'unica fonte normativa):

- [`agents/AGENTS.md`](./agents/AGENTS.md): nucleo sempre attivo aperto da _Thinking in FAF_ e criteri di progettazione, seguito da principi, fondamenti, leggi del grafo e indice di consultazione on-demand;
- [`agents/.agents/rules/faf-taxonomy.md`](./agents/.agents/rules/faf-taxonomy.md): tassonomia dei Logical Domains (`Fragments`, `Root Fragments`, `Categories`, `Layers`, `Fractal Branches`, `Foreign Domains`) e dettagli di catalogo e tassonomia (`Role Catalog Design`, `Role Reference Model`, `Sub-Category Reference Models`, `Mimetic Path Structure`, dipendenze dei `Root Fragments`);
- [`agents/.agents/rules/faf-frontier-and-config.md`](./agents/.agents/rules/faf-frontier-and-config.md): frontiere del Fractal Tree (`Public Surface`, relazioni inter-tree, file locali esterni, `Path Aliases`) e regole di verifica statica per `@morriconeluca/eslint-plugin-faf` (`faf.config.ts`).

Per installarle in una codebase target, copiare l'intero contenuto di `agents/` (inclusa la directory nascosta `.agents/`) nella root del progetto destinatario (es. `cp -R agents/. <project-root>/`).

## Stato del Progetto

### Working Draft

La specifica è una bozza in evoluzione (_Working Draft - 16 Dicembre 2026_). La conformità a FAF richiede il rispetto di tutte le norme della specifica e di tutte le Declarations dell'architetto, indipendentemente dagli strumenti di verifica adottati (es. analisi statica, _fitness functions_): il repository non fornisce strumenti di verifica automatica.

Lo storico delle Working Draft e delle modifiche al repository è disponibile in lingua inglese:

- [Changelog](./CHANGELOG.md)

### Lingua della Specifica

Al momento, la specifica completa (`FAF.md`) è disponibile esclusivamente in lingua italiana. È in lavorazione la traduzione completa in inglese, che verrà rilasciata non appena sarà pronta.

### Contribuire al Progetto

I contributi sono benvenuti: segnalazioni di refusi ed errata, chiarimenti, proposte di modifica della specifica e traduzione in inglese. Issue e pull request possono essere redatte in italiano o in inglese.

Prima di contribuire, consultare le linee guida:

- [Contributing to the Fractal Architecture Framework (FAF)](./CONTRIBUTING.md)

## Licenza

La documentazione è rilasciata sotto licenza Creative Commons Attribuzione 4.0 Internazionale. Le eventuali porzioni incorporate nel codice sorgente (incluso l'inserimento di `AGENTS.md` in una codebase) sono invece rilasciate sotto licenza BSD 3-Clause.

Per i dettagli completi, consultare il file:

- [LICENSE](./LICENSE)
