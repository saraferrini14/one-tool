# User story

Le storie sono raggruppate per epic (una per modulo, più una trasversale) e ricavate dai bisogni del report ([03-strumenti-demo.md](03-strumenti-demo.md)). Ogni storia indica i bisogni, le decisioni e i gap da cui nasce, e i criteri di accettazione.

**Demo:** ● fa parte del flusso principale o dei flussi della demo · ○ da fare se c'è spazio · — fuori demo ma necessaria al modello.

Le storie segnate **[proposta]** non derivano direttamente dal report: sono idee di design da validare.

| Epic | Modulo | Strumento di origine |
|---|---|---|
| EP-01 | Persone | xMap People |
| EP-02 | Progetti e WBS | xMap Job WBS |
| EP-03 | Compliance | Project Kit |
| EP-04 | Allocazione | xMap Prealloc |
| EP-05 | Consuntivazione | xMap Preter |
| EP-06 | Visibilità e accesso | trasversale |

---

## EP-01 · Persone

**US-001 ● Creare un utente.** Come Admin di processo (RU-05), voglio creare un utente interno o esterno con un form adatto al tipo, e salvarlo in bozza se i dati sono incompleti, così da non perdere il lavoro e non bloccare chi attende l'abilitazione.
- Il form per gli interni e quello per gli esterni chiedono dati diversi.
- Un profilo incompleto si salva in bozza e non è abilitabile.
- Bisogni: B-P01, B-P08 · Flusso: FL-07

**US-002 ● Abilitare un utente.** Come Admin di processo, voglio inserire i dati organizzativi (ufficio, global competence, competence leader) e abilitare l'utente, così da renderlo visibile nei perimetri dei manager.
- L'abilitazione è bloccata finché mancano i dati organizzativi.
- Il sistema segnala se ufficio di collocamento e di assunzione sono incoerenti, perché incide su festività e allocazioni.
- Bisogni: B-P02, B-P05 · Flusso: FL-07

**US-003 ○ Marcare un Team Account.** Come Admin di processo, voglio contrassegnare un account fittizio con il flag "Team Account", così da distinguerlo dalle persone reali nelle allocazioni e nelle metriche.
- Gap in DEP (matrice di copertura di People). · Bisogno: B-P03

**US-004 ○ Tenere lo storico.** Come Admin di processo, voglio registrare promozioni e grade shift, e il passaggio da interno a esterno, mantenendo lo storico, così da avere la dimensione organizzativa separata da quella di costo.
- Lo storico dei livelli non contiene dati di costo.
- Bisogni: B-P04

**US-005 ● Consultare i profili del proprio perimetro.** Come Team Leader (RU-01) o Area Manager (RU-02), voglio vedere i profili delle persone del mio perimetro scegliendo le colonne da mostrare, così da decidere su organizzazione e allocazioni senza chiedere all'amministrazione.
- Si vedono solo le persone del proprio cono di visibilità (US-037).
- Le colonne visibili sono personalizzabili e la scelta si mantiene.
- Bisogni: B-P06 · Flussi: FL-01, FL-02

**US-006 ● Orientarsi nell'organigramma.** Come Team Leader o Area Manager, voglio navigare un organigramma ad albero e capire a quale team appartiene ciascuno, anche quando una persona ha più ruoli o i team hanno nomi non standard, così da non sbagliare perimetro.
- Org Chart di DEP come base (copertura parziale).
- Per ruoli fino a Team Leader il campo Team indica il team di appartenenza; oltre, il team guidato. Gestisce i ruoli multipli.
- Bisogni: B-P07 · Gap: campo Team calcolato · Q-008

---

## EP-02 · Progetti e WBS

**US-007 ● Creare la struttura di un progetto.** Come Area Manager (RU-02) o Competence Manager (RU-07), voglio creare progetto, anno fiscale, WBS e job nei quattro livelli, così da poter controllare l'economia fino al dettaglio del job.
- La gerarchia è Progetto → Anno fiscale → WBS → Job (D-003); ogni livello ha il proprio padre.
- Si scrive solo sulle WBS chargeable di cui si è accountable o deputy.
- Il dettaglio del Job non viene perso (R1, T1).
- Bisogni: B-J01 · Flusso: FL-01

**US-008 ○ Clonare un'entità.** Come Area Manager o Competence Manager, voglio clonare una WBS o un job con gli stessi dati e un nuovo codice, così da non ricompilare progetti simili.
- Il clone ha effetto immediato. · Bisogni: B-J01 · Gap: clonazione entità

**US-009 ● Assegnare owner e accountable.** Come Area Manager o Competence Manager, voglio indicare owner e accountable di job e WBS e far generare i permessi in automatico, così da non configurarli a mano.
- Indicare accountable o job owner genera i relativi permessi.
- Bisogni: B-J02 · Flusso: FL-01 · Gap: P3

**US-010 ○ Modificare per conto di un manager.** Come Supporter (RU-09), voglio modificare le anagrafiche nel perimetro che mi è stato delegato, così da alleggerire i manager.
- I supporter interni lavorano sull'intera area o competence; gli esterni su un set specifico di commesse.
- I perimetri di più supporter possono sovrapporsi sulle stesse WBS.
- Bisogni: B-J03 · Gap: P3

**US-011 ● Consultare un progetto in sola lettura.** Come Job Owner (RU-06), voglio vedere job, WBS e anno fiscale di mia competenza con i dati economici, così da verificare owner e accountable prima di approvare le ore.
- Nessuna modifica è possibile. · Bisogni: B-J04 · Flusso: FL-06

**US-012 — Intervenire su qualsiasi anagrafica.** Come Admin tecnico (RU-04), voglio leggere e scrivere tutte le entità, così da correggere anomalie e mantenere la coerenza dei dati.
- Bisogni: B-J05

**US-013 ● Una sola fonte di verità.** Come Area Manager, voglio che una modifica a una WBS o a un job sia visibile subito negli altri moduli, con traccia nell'audit log, così da evitare disallineamenti.
- La modifica si riflette in compliance, allocazione e consuntivazione.
- Ogni modifica resta tracciata.
- Bisogni: B-J06, B-K04 · Requisiti: R5

**US-014 ○ Consuntivare su commessa temporanea.** Come Team Member (RU-03), voglio consuntivare su una commessa temporanea quando manca il codice definitivo, e come Area Manager voglio indicare la commessa finale, così che le ore non restino senza collocazione.
- Dopo la review il consuntivo resta on hold, senza notifiche, finché l'Area Manager indica la commessa finale.
- Gap: T3 · Flusso: FL-01 passo 9

---

## EP-03 · Compliance

**US-015 ● Compilare la compliance di una WBS.** Come Accountable / Process Owner (RU-08), voglio compilare le 7 schede di compliance delle WBS di cui sono accountable, così da dimostrare la conformità GDBA e ISO 9001.
- Posso modificare solo le WBS di cui sono accountable.
- Le 7 schede hanno regole predefinite.
- D-006: da progettare nella sezione Project di DEP.
- Bisogni: B-K01 · Gap: F2 · Flusso: FL-05

**US-016 ● Individuare i progetti non conformi.** Come Area Manager, voglio una lista delle WBS con stato di conformità e filtri per codice, process owner e accountable, così da intervenire dove serve.
- Le WBS non conformi sono segnalate automaticamente.
- Bisogni: B-K02 · Gap: F2 · Flussi: FL-01, FL-05

**US-017 ● Non reinserire le WBS.** Come Accountable o Area Manager, voglio che una WBS creata una volta sia già disponibile in compliance, così da non reinserirla a mano.
- Non esiste una seconda creazione della stessa WBS.
- Bisogni: B-K04 · Requisiti: R5 · Flusso: FL-01 passo 4

**US-018 ○ Esportare per gli audit.** Come Admin tecnico, voglio modificare qualsiasi WBS ed esportare i dati di compliance, così da supportare audit esterni e stakeholder senza accesso alla piattaforma.
- Bisogni: B-K03

---

## EP-04 · Allocazione

**US-019 ● Staffare un progetto.** Come Delivery Manager (RU-10), voglio vedere solo i progetti di cui sono DM e aggiungere singole risorse, così da coprire la commessa.
- Bisogni: B-A01 · Flusso: FL-04

**US-020 ● Capire costi e scoperture.** Come Delivery Manager, voglio vedere chi è allocato, quanto costa e dove mancano persone, così da correggere lo staffing.
- Staffing ed economics sono nella stessa vista, con livelli di visibilità per ruolo (F4).
- Bisogni: B-A02 · Flusso: FL-04

**US-021 ● Pianificare ferie e assenze.** Come Team Leader, voglio vedere i miei member raggruppati per team e registrare ferie e assenze, così che la disponibilità rifletta quella reale.
- Bisogni: B-A03 · Flusso: FL-02

**US-022 ● Bilanciare il carico.** Come Team Leader, voglio vedere chargeability per persona e insaturazione per team, così da redistribuire il lavoro.
- Bisogni: B-A04 · Flusso: FL-02

**US-023 ● Cercare e allocare risorse.** Come Area Manager, voglio cercare persone disponibili per competenze, disponibilità e sede e allocare quelle della mia area sui job delle commesse di cui sono accountable, così da decidere in fretta.
- Bisogni: B-A05 · Flusso: FL-01 passo 6

**US-024 ● Vedere le ferie del team.** Come Area Manager, voglio ereditare la visibilità sulle ferie pianificate dai Team Leader, così da non allocare chi è assente.
- Bisogni: B-A06 · Flusso: FL-01 passo 7

**US-025 ● Percentuale e ore sullo stesso dato.** Come manager (Team Leader, Delivery Manager, Area Manager), voglio passare dalla vista in percentuale a quella in ore sulla stessa allocazione, così da lavorare con l'unità adatta al tipo di contratto del team.
- La percentuale serve ai team in Time & Material, le ore ai team a corpo.
- Il dato è uno; le viste sono due (D-004).
- Da definire: dato di riferimento e conversione (Q-006).
- Requisiti: R3

**US-026 ○ Vedere le proprie allocazioni.** Come Team Member, voglio vedere le mie allocazioni, ferie e chargeability e ricevere una notifica quando cambiano, così da non scoprire i cambi di piano a posteriori.
- Oggi il Team Member è solo soggetto dei dati. Da validare (Q-007).
- Bisogni: B-A07 · Flusso: FL-03

**US-027 ○ Filtrare, esportare e fissare.** Come manager, voglio esportare in Excel i dati filtrati secondo il mio cono di visibilità e fissare in cima i progetti che seguo di più, così da ritrovarli subito.
- Funzionalità secondarie di Prealloc.

---

## EP-05 · Consuntivazione

**US-028 ● Compilare e inviare la timesheet.** Come Team Member, voglio trovare la timesheet del mese già precompilata dalla pre-allocazione, correggerla e inviarla, così da ridurre l'inserimento manuale.
- Il consuntivo mensile è obbligatorio per tutti (D-005).
- Allocare in anticipo resta un aiuto per i manager, non un obbligo per il Team Member.
- Bisogni: B-T01 · Flusso: FL-03

**US-029 ● Consultare lo storico.** Come Team Member, voglio vedere stato e storico dei miei consuntivi, così da sapere a che punto è l'approvazione.
- Bisogni: B-T02 · Flusso: FL-03

**US-030 ● Pre-review del team.** Come Team Leader (incl. Deputy, Chapter Leader, Senior TL), voglio vedere lo stato delle timesheet del team e approvarle o modificarle in pre-review, così da chiudere il mese.
- Stato e storico per persona, mese e fase.
- Bisogni: B-T03, B-T04 · Flussi: FL-02, FL-03

**US-031 ● Job review.** Come Job Owner, voglio vedere le ore per commessa e approvarle, rigettarle o riallocarle, così da validare il consuntivo dei miei job.
- Se approvo senza modifiche, la third review viene saltata.
- Gap: P1 · Bisogni: B-T05 · Flusso: FL-06

**US-032 ● Third review.** Come Area Manager, voglio vedere solo le timesheet modificate o non approvate, comprese le ore eliminate, e intervenire in modo definitivo tra completed e closed, così da non rivedere ciò che è già a posto.
- La third review si chiude automaticamente a scadenza.
- Gap: P1 · Bisogni: B-T06 · Flusso: FL-01 passo 8

**US-033 ● Scadenze che fanno avanzare il processo.** Come utente di qualsiasi ruolo del flusso, voglio che a scadenza il processo avanzi anche in assenza di azioni, così che il mese si chiuda in tempo.
- Gap: P1 · Requisiti: R4 · Flusso: FL-03 passo 4

**US-034 ○ Correzioni retroattive controllate (PPA).** Come Area Manager, voglio correggere un consuntivo già chiuso con approvazione e verifica prima dell'invio a Oracle, così da evitare interventi manuali non controllabili.
- Riservata ad Area Manager (con approvazione), Developer e Super Admin.
- Gap: P2

**US-035 — Governare il periodo di valutazione.** Come Super Admin o Developer (RU-04), voglio governare il periodo di valutazione e, come Developer, forzare la chiusura dei consuntivi del mese, così da non bloccare il processo.
- Bisogni: B-T07

**US-036 — Un solo flusso verso Oracle.** Come amministrazione, voglio che le ore approvate confluiscano in un unico flusso verso Oracle, mappato sui livelli corretti della gerarchia, così da avere dati coerenti.
- Gap: T2 · Requisiti: R5

---

## EP-06 · Visibilità e accesso

**US-037 ● Vedere solo ciò che mi riguarda.** Come utente di qualsiasi ruolo, voglio vedere i dati del mio cono di visibilità, derivato dall'organigramma, così da non essere sommerso da dati non miei né vedere ciò che non devo.
- Preset di permessi per ruolo, personalizzabili per i casi particolari (direzione possibile per P3).
- Requisiti: R2 · Gap: P3

**US-038 ● Lavorare con un doppio ruolo.** Come persona che è Team Leader di un team e Area Manager di un altro, voglio lavorare nello stesso accesso con entrambi i perimetri, così da non cambiare profilo.
- Q-008 · Flusso: FL-02

**US-039 ○ Una home per ruolo [proposta].** Come utente, voglio una pagina iniziale con pochi indicatori e le azioni che mi aspettano (ad esempio una timesheet da approvare o una WBS non conforme), così da capire da dove partire.
- La Homepage di DEP prevede già quattro KPI configurabili per ruolo, quick actions e weekly reporting; andrebbero scalati al nuovo bacino di utenza.
- Risponde al problema di frammentazione: un solo punto di partenza al posto di cinque.

---

## Riepilogo

- **39 storie** in 6 epic. **26 con ●**, 10 con ○, 3 fuori demo (—).
- Le storie ● coprono tutti i flussi FL-01…FL-07 e tutti i 5 moduli.
- Per ogni storia c'è almeno un bisogno (B-xxx) o un requisito (R) di origine, tranne US-039, che è una proposta.
