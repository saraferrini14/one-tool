# Requisiti e gap

Codici e testi sono quelli del report originale. Qui sono riportati solo i requisiti e i gap che toccano i 5 strumenti della demo. Quelli su certificazioni (R6, F1) e migrazione clienti e lead (R8, F3) restano fuori dalla demo.

## Requisiti della baseline

La piattaforma unica deve…

| ID | Requisito | Origine | Copertura DEP | Strumenti demo | Decisione |
|---|---|---|---|---|---|
| R1 | **Gerarchia progettuale.** Rappresentare la struttura dei progetti di xTech (Progetto, Anno fiscale, WBS, Job) senza perdere il dettaglio del Job | Job WBS, Cassandra | Parziale: manca l'anno fiscale (T1) | Job WBS | D-003 |
| R2 | **Coni di visibilità.** Gestire i coni basati sull'organigramma, incluse deleghe, supporter e persone con più ruoli | People, Prealloc, Preter, Job WBS | Parziale: mancano supporter, deleghe, ruoli non standard (P3) | tutti | Q-008 |
| R3 | **Allocazioni e metriche di carico.** Pianificare in percentuale e in ore, con chargeability, utilization e insaturazione | Prealloc, Cassandra | Parziale: manca la vista unificata (F4) | Prealloc | D-004 |
| R4 | **Ciclo completo delle ore.** Compilazione, approvazione a più livelli con scadenze automatiche, modifiche retroattive e commesse temporanee | Preter, Cassandra | Parziale (P1, P2, T3) | Preter, Job WBS | D-005 |
| R5 | **Fonte unica delle anagrafiche.** Una fonte unica per persone e progetti, allineata con Oracle | People, Job WBS, Project Kit, Cassandra | Parziale: manca l'integrazione con Oracle (T2) | People, Job WBS, Project Kit | |
| R7 | **Compliance documentale.** Gestire la compliance di progetto (GDBA, ISO 9001) sulle stesse WBS | Project Kit | Assente (F2) | Project Kit | Q-001 |

## Gap

### Funzionali

- **F2 · Compliance documentale.** DEP gestisce la compliance lungo lo stream di progetto, ma non ha le 7 schede per WBS con regole GDBA e ISO 9001, né la segnalazione dei progetti non conformi, il collegamento Myracle, la modifica riservata all'accountable, l'export per gli audit.
- **F4 · Vista unificata staffing ed economics.** Cassandra riunisce in una schermata staffing, timesheet e metriche; DEP separa staffing ed economics in moduli distinti. La sfida è gestire i livelli di visibilità perché ogni ruolo trovi subito ciò che gli serve.

### Tecnici

- **T1 · Architettura dati WBS.** La gerarchia a 4 livelli di xTech non ha corrispondenza nel modello a 2 livelli di DEP. Ridurla alle sole WBS farebbe perdere la visibilità su quale stream assorbe più risorse. Proposta emersa: un modello a relazioni (vedi D-003, Q-005).
- **T2 · Riconciliazione con Oracle.** Oggi tre strumenti dialogano con Oracle (Cassandra, Preter, Job WBS). Nella piattaforma unica le ore approvate devono confluire in un flusso unico, mappato sui livelli gerarchici corretti.
- **T3 · Commesse temporanee.** Senza codice commessa definitivo si consuntiva su una commessa temporanea; a fine review il consuntivo resta on hold, senza notifiche, finché l'Area Manager indica la commessa finale. DEP non ha né le commesse temporanee né l'on hold.

### Di processo

- **P1 · Workflow approvativo delle timesheet.** Mancano in DEP: job review per commessa (con rigetto e riallocazione), third review dell'Area Manager sulle sole ore modificate o non approvate, avanzamento automatico a scadenza, finestra di modifiche definitive tra completed e closed.
- **P2 · PPA e modifiche retroattive.** Riservate ad Area Manager (con approvazione), Developer e Super Admin, verificate da un calcolatore prima dell'export verso Oracle.
- **P3 · Permessi granulari multi-ruolo.** Ogni strumento deriva i coni di visibilità dall'organigramma con regole diverse (Prealloc: 3 ruoli; Preter: 7 ruoli; Job WBS: scrittura per ruolo, deleghe a supporter, sola lettura per Job Owner; doppi ruoli). Direzione possibile: ruoli equivalenti tra le organizzazioni, con preset di permessi personalizzabili. Secondo prerequisito della migrazione, insieme al modello dati.

## Punti di forza di DEP da riusare

- **Employee** (copre quasi interamente xMap People) e **Org Chart** (albero navigabile, base dei coni di visibilità).
- **Timesheet precompilata dalla pre-allocazione**: Team Member, Line Manager e Delivery Manager lavorano sullo stesso dato. Il pattern riduce il data entry ed è riutilizzabile in altri flussi.
- **Team Calendar**: novità per xTech, utile anche per l'adoption.
- **Architettura modulare**: ogni modulo si estende in modo indipendente; è ciò che permette di aggiungere strumenti uno alla volta (D-001).
