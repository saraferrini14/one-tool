# Strumenti della demo

Per ogni strumento: scopo, utenti con i loro bisogni (B-xxx), funzionalità e copertura attuale in DEP. I bisogni sono ricavati dalle schede utente del report; dove il report è ambiguo si rimanda ai fogli dei workshop.

Convenzione: **B-P** People · **B-J** Job WBS · **B-K** Project Kit · **B-A** Prealloc (allocazione) · **B-T** Preter (timesheet).

---

## xMap People · anagrafica persone

Anagrafica centrale delle persone interne ed esterne: dati personali, organizzativi, di costo e di carriera, con il passaggio interno ↔ esterno e il relativo storico. È la base dell'organigramma da cui dipendono i coni di visibilità di tutti gli altri strumenti (R2, R5).

### Utenti e bisogni

| Tipo | Ruolo | ID | Bisogno |
|---|---|---|---|
| Primario | RU-05 Admin / Team Amministrazione | B-P01 | Creare un utente con form differenziati per interni ed esterni, salvando in bozza i profili incompleti |
| | | B-P02 | Inserire i dati organizzativi (ufficio, global competence, competence leader), senza i quali l'utente non è abilitabile |
| | | B-P03 | Marcare gli account fittizi con il flag "Team Account" |
| | | B-P04 | Tenere lo storico dei livelli (promozioni, grade shift) separato dai dati di costo |
| | | B-P05 | Garantire coerenza tra ufficio di collocamento e di assunzione, che incide su festività e allocazioni |
| Secondario | RU-01 Team Leader, RU-02 Area Manager | B-P06 | Consultare i profili del proprio perimetro per decisioni organizzative e di allocazione, con una vista personalizzabile |
| | | B-P07 | Orientarsi tra nomenclature di team arbitrarie e persone con più ruoli in più team |
| Edge-case | RU-12 Utente esterno | B-P08 | (Soggetto, non utilizzatore) I dati inseriti dall'Admin ne determinano visibilità, allocabilità e abilitazione |

### Funzionalità

| Tipo | Funzionalità |
|---|---|
| Core | Creazione utente · Dati organizzativi e abilitazione · Modifica utente · Appartenenza ai team (campo calcolato: fino a Team Leader indica il team di appartenenza, oltre indica il team guidato; gestisce i ruoli multipli) · Storico livelli |
| Secondaria | Column chooser · Gestione campi legacy |

### Copertura in DEP

- **Totale:** Employee (anagrafica, organizzazione, carriera).
- **Parziale:** Org Chart (albero interattivo, upgrade UX).
- **Gap:** campo Team calcolato; flag Team Account.

---

## xMap Job WBS · anagrafica progetti

Fonte delle anagrafiche progettuali e punto in cui le WBS vengono create. Gestisce tre entità (WBS, job, anno fiscale) nella gerarchia **Progetto → Anno fiscale → WBS → Job** (D-003). Indicando accountable e job owner assegna automaticamente i relativi permessi. I suoi dati alimentano pre-allocazione, review delle timesheet, reportistica per il management e calcolo degli MBO (R1, R5).

### Utenti e bisogni

| Tipo | Ruolo | ID | Bisogno |
|---|---|---|---|
| Primario | RU-02 Area Manager (incl. Deputy, COE Leader), RU-07 Competence Manager | B-J01 | Creare, modificare e clonare WBS, job e anno fiscale, con scrittura solo sulle WBS chargeable di cui sono accountable o deputy |
| | | B-J02 | Gestire owner e accountable, sapendo che generano permessi e hanno effetti sui processi a valle |
| Secondario | RU-09 Supporter (interni ed esterni) | B-J03 | Modificare le anagrafiche per conto dei manager: gli interni sull'intera area o competence, gli esterni su un set specifico di commesse |
| Secondario | RU-06 Job Owner | B-J04 | Consultare in sola lettura job, WBS e anno fiscale di competenza, per verificare owner, accountable e dati economici |
| Edge-case | RU-04 Admin tecnici (Job Admin, Super Admin, Developer) | B-J05 | Leggere e scrivere su tutte le entità per risolvere anomalie e garantire la coerenza dei dati |

Bisogno trasversale emerso nell'analisi: le modifiche sono istantanee e non richiedono approvazione; sono tracciate nell'audit log ma non si propagano agli altri sistemi (B-J06: ridurre il rischio di disallineamento).

### Funzionalità

| Tipo | Funzionalità |
|---|---|
| Core | Anagrafiche ed economics (campi modificabili direttamente in tabella) · Creazione, modifica e clonazione (il clone ha stessi dati e nuovo codice, con effetto immediato) · Owner e accountable (generano permessi) |
| Secondaria | Integrazioni (Project Kit, Logbook, Preter, PowerBI) · Export Excel filtrato · Commesse temporanee (senza codice definitivo il consuntivo resta on hold finché l'Area Manager indica la commessa finale) |

### Copertura in DEP

Nessun equivalente.

- **Gap:** gerarchia a 4 livelli (T1) · commesse temporanee con timesheet on hold (T3) · clonazione entità · supporter interni ed esterni (P3).
- DEP ha il modulo WBS con struttura parent/child e più job per WBS, ma manca l'anno fiscale.

---

## Project Kit · compliance documentale (sezione Project in DEP)

Raccolta e verifica della documentazione di compliance dei progetti secondo i criteri GDBA e ISO 9001. Importa da xMap l'elenco delle WBS e segnala automaticamente le commesse non conformi, eliminando le verifiche manuali su più sistemi (R7). Nella piattaforma unica vive nella sezione Project di DEP (vedi Q-001).

### Utenti e bisogni

| Tipo | Ruolo | ID | Bisogno |
|---|---|---|---|
| Primario | RU-08 Process Owner / Accountable | B-K01 | Compilare le 7 schede di compliance delle proprie WBS, potendo modificare solo quelle di cui è accountable |
| Secondario | RU-02 Area Manager (incl. Deputy, COE Leader) | B-K02 | Consultare la lista WBS con filtri per individuare i progetti non conformi e intervenire |
| Edge-case | RU-04 Admin tecnici | B-K03 | Modificare qualsiasi WBS ed esportare i dati per reportistica e audit esterni |

Bisogno trasversale: non reinserire a mano in xMap una WBS creata in Project Kit (B-K04: fonte unica, R5).

### Funzionalità

| Tipo | Funzionalità |
|---|---|
| Core | Lista WBS e compliance (stato di conformità, filtri per codice, process owner, accountable) · Modifica WBS (7 schede con regole predefinite) · Aggiunta WBS |
| Secondaria | Integrazione con Myracle · Export XLS per audit esterni |

### Copertura in DEP

Nessun equivalente.

- DEP ha solo la checklist di chiusura progetto e un'area per certificati generici (ISO).
- **Gap F2:** struttura GDBA e ISO 9001 (7 schede per WBS), segnalazione dei progetti non conformi, collegamento Myracle, modifica riservata all'accountable, export per gli audit.

---

## xMap Prealloc · pre-allocazione

Pianificazione annuale dell'allocazione delle persone sui progetti, limitata alle assegnazioni con certezza vicina al 100%. Due viste aggregate (per progetto e per team) a supporto del controllo di chargeability e costi (R3). Tre prospettive sugli stessi dati: commessa, persone, area.

### Utenti e bisogni

| Tipo | Ruolo | ID | Bisogno |
|---|---|---|---|
| Primario | RU-10 Delivery Manager | B-A01 | Vedere solo i progetti di cui è DM e staffarli aggiungendo singole risorse |
| | | B-A02 | Verificare chi è allocato, quanto costa e dove mancano persone |
| Primario | RU-01 Team Leader | B-A03 | Vedere i propri member raggruppati per team e pianificarne ferie e assenze |
| | | B-A04 | Monitorare chargeability e insaturazione per bilanciare il carico |
| Secondario | RU-02 Area Manager | B-A05 | Vedere tutti i job delle commesse di cui è accountable, cercare risorse disponibili e allocare le persone della propria area |
| | | B-A06 | Ereditare la visibilità sulle ferie pianificate dai Team Leader (può essere anche Team Leader di un altro team: Q-008) |
| Edge-case | RU-03 Team Member (implicito) | B-A07 | Non usa lo strumento ma ne è il soggetto: avrebbe bisogno di visibilità su allocazioni, ferie e chargeability, e di notifiche sui cambi di piano (Q-007) |

### Funzionalità

| Tipo | Funzionalità |
|---|---|
| Core | Gestione allocazioni · Ricerca risorse disponibili (competenze, disponibilità, sede) · Chargeability per persona · Insaturazione per team · Ferie e assenze (registrate dai Team Leader come progetti) |
| Secondaria | Aggregazione settimanale e mensile · Export Excel filtrato per cono di visibilità · Progetti in evidenza |

### Decisione di design (D-004)

Prealloc ragiona in **percentuale** su settimana o mese, Cassandra in **ore giornaliere**. Il tool unico mantiene entrambe come viste dello stesso dato. Cassandra unisce staffing ed economics in una vista; Prealloc li tiene separati (gap F4).

### Copertura in DEP

- **Totale:** Leave Request (ferie e assenze).
- **Parziale:** Timesheet (allocazione e balance ore) · KPI Dashboard (ore riportate e attese).
- **Gap:** granularità WBS xTech/Datwave · vista unificata staffing ed economics (F4).

---

## xMap Preter · timesheet e consuntivazione

Preconsuntivazione mensile delle ore con un flusso di approvazione a più livelli, scadenze definite e avanzamento automatico tra le fasi (R4). Il flusso ha quattro passaggi: invio del Team Member, pre-review del Team Leader, job review del Job Owner, third review dell'Area Manager sulle sole ore modificate o non approvate. Le ore approvate vanno a Oracle, dopo verifica del calcolatore PPA.

### Utenti e bisogni

| Tipo | Ruolo | ID | Bisogno |
|---|---|---|---|
| Primario | RU-03 Team Member | B-T01 | Compilare e inviare il consuntivo mensile (obbligatorio) |
| | | B-T02 | Consultare lo storico dei propri consuntivi |
| Secondario | RU-01 Team Leader (incl. Deputy, Chapter Leader, Senior TL) | B-T03 | Approvare o modificare la pre-review dei propri team member |
| | | B-T04 | Monitorare lo stato delle timesheet del team |
| Secondario | RU-06 Job Owner | B-T05 | Verificare le ore sui propri job: approvare, rigettare o riallocare |
| Edge-case | RU-02 Area Manager | B-T06 | Gestire la third review su timesheet modificati o non approvati e intervenire in modo definitivo tra gli stati completed e closed |
| Edge-case | RU-04 Admin tecnici (Super Admin, Developer) | B-T07 | Governare il periodo di valutazione e l'intero processo; forzare la chiusura dei consuntivi del mese (Developer) |

### Funzionalità

| Tipo | Funzionalità |
|---|---|
| Core | Compilazione e invio (a scadenza il processo avanza automaticamente) · Pre-review del Team Leader (stato e storico per persona, mese e fase) · Job review del Job Owner (vista per commessa; se approva senza modifiche, la third review viene saltata) |
| Secondaria | Third review dell'Area Manager (chiusura automatica a scadenza) · PPA e modifiche retroattive (riservate ad Area Manager, Developer, Super Admin) |

### Principio di design (D-005)

La piattaforma unica deve riprodurre fasi, ruoli e automatismi senza semplificazioni che compromettano la tenuta del processo. Compilazione assistita e approvazione fanno parte dello stesso percorso (oggi sono divise tra Cassandra e Preter).

### Copertura in DEP

- **Parziale:** Timesheet (compilazione TM, LM e DM prima di Preter), precompilata dalla pre-allocazione; Timesheet CR (approvazione reciproca DM e LM).
- **Gap:** flusso di approvazione multi-livello (P1) · scadenze automatiche · PPA (P2) · split delle ore per area di business · commesse temporanee e on hold (T3).
