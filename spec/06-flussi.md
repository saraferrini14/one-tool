# Flussi

Ogni flusso segue un ruolo attraverso i moduli di One Tool. I passaggi rimandano ai bisogni ([03-strumenti-demo.md](03-strumenti-demo.md)), alle user story ([07-user-story.md](07-user-story.md)), alle decisioni e ai gap ([05-requisiti-e-gap.md](05-requisiti-e-gap.md)).

Il punto di vista è quello dell'utente: l'obiettivo è che ciascun flusso si svolga **in un unico tool, senza cambiare strumento né reinserire dati**. Dove oggi serve passare da uno strumento a un altro, è indicato nella colonna "Oggi".

Moduli: **PE** Persone · **PR** Progetti e WBS · **CO** Compliance · **AL** Allocazione · **CN** Consuntivazione.

---

## FL-01 · Area Manager: dal progetto al consuntivo (flusso principale della demo)

Attraversa tutti e 5 i moduli, ed è il percorso che oggi richiede 5 strumenti. È il candidato naturale per la storia della demo.

| # | Modulo | Passo | Oggi | Storie | Bisogni | Note |
|---|---|---|---|---|---|---|
| 1 | PE | Consulta le persone del proprio perimetro nell'organigramma e individua chi può lavorare al progetto | xMap People | US-005, US-006 | B-P06, B-P07 | Org Chart di DEP come base |
| 2 | PR | Crea il progetto e la sua struttura: anno fiscale → WBS → job | xMap Job WBS | US-007 | B-J01 | D-003: 4 livelli |
| 3 | PR | Assegna accountable e job owner: i permessi si generano da soli | xMap Job WBS | US-009 | B-J02 | P3 |
| 4 | CO | La WBS è già disponibile per la compliance, senza reinserirla | Project Kit (reinserimento manuale in xMap) | US-017, US-013 | B-K04, B-J06 | Fonte unica (R5) |
| 5 | CO | Controlla quali WBS della propria area non sono conformi e interviene | Project Kit | US-016 | B-K02 | |
| 6 | AL | Alloca le persone dell'area sui job, cercandole per competenze, disponibilità e sede | xMap Prealloc | US-023 | B-A05 | D-004: percentuale e ore (US-025) |
| 7 | AL | Controlla le ferie già pianificate dai Team Leader | xMap Prealloc | US-024 | B-A06 | |
| 8 | CN | A fine mese gestisce solo le ore modificate o non approvate (third review) | xMap Preter | US-032 | B-T06 | P1 |
| 9 | CN | Se un consuntivo è su commessa temporanea, indica la commessa finale e le ore escono dall'on hold | Job WBS + Preter | US-014 | — | T3 |

**Cosa cambia per l'utente:** un solo accesso, un solo anagrafico di progetti (nessuna duplicazione al passo 4), e le ore del passo 8 arrivano già legate alla struttura creata al passo 2.

---

## FL-02 · Team Leader: il ciclo mensile del team

Pianificare il team, approvarne le ore, seguirne la crescita sono per il Team Leader la stessa attività. Qui la parte pianificazione e approvazione (la crescita è fuori demo, vedi CertifyMe e Skillmap).

| # | Modulo | Passo | Oggi | Storie | Bisogni | Note |
|---|---|---|---|---|---|---|
| 1 | PE | Vede i profili dei propri member con la vista che preferisce | xMap People | US-005 | B-P06 | |
| 2 | AL | Vede i member raggruppati per team e registra ferie e assenze | xMap Prealloc | US-021 | B-A03 | Leave Request di DEP |
| 3 | AL | Controlla chargeability e insaturazione per bilanciare il carico | xMap Prealloc | US-022 | B-A04 | KPI Dashboard di DEP |
| 4 | CN | Controlla lo stato delle timesheet del team durante il mese | xMap Preter | US-030 | B-T04 | |
| 5 | CN | A chiusura mese, approva o modifica le timesheet dei member (pre-review) | xMap Preter | US-030 | B-T03 | P1 |

**Caso limite (Q-008):** un Team Leader che è anche Area Manager di un altro team vede nello stesso accesso entrambi i perimetri (US-038).

---

## FL-03 · Team Member: dalla timesheet precompilata all'invio

È l'utente più numeroso di Preter e il soggetto (○) di People e Prealloc.

| # | Modulo | Passo | Oggi | Storie | Bisogni | Note |
|---|---|---|---|---|---|---|
| 1 | AL | Consulta le proprie allocazioni e ferie e riceve notifica se cambiano | non disponibile | US-026 | B-A07 | Q-007, da validare |
| 2 | CN | Apre la timesheet del mese già precompilata dalla pre-allocazione | xMap Preter (compilazione da zero) | US-028 | B-T01 | Pattern di DEP, riusabile |
| 3 | CN | Corregge e completa le ore, poi la invia | xMap Preter | US-028 | B-T01 | D-005: l'invio è obbligatorio |
| 4 | CN | Se non invia entro la scadenza, il processo avanza comunque | xMap Preter | US-033 | — | P1 |
| 5 | CN | Consulta stato e storico dei propri consuntivi | xMap Preter | US-029 | B-T02 | |

---

## FL-04 · Delivery Manager: staffare un progetto

| # | Modulo | Passo | Oggi | Storie | Bisogni | Note |
|---|---|---|---|---|---|---|
| 1 | AL | Vede solo i progetti di cui è DM | xMap Prealloc | US-019 | B-A01 | R2 |
| 2 | AL | Aggiunge singole risorse al progetto, in percentuale o in ore | xMap Prealloc | US-019, US-025 | B-A01 | D-004 |
| 3 | AL | Verifica chi è allocato, quanto costa e dove mancano persone | xMap Prealloc | US-020 | B-A02 | F4: staffing ed economics |

---

## FL-05 · Accountable / Process Owner: la compliance di una WBS

| # | Modulo | Passo | Oggi | Storie | Bisogni | Note |
|---|---|---|---|---|---|---|
| 1 | CO | Trova le proprie WBS e il loro stato di conformità | Project Kit | US-016 | B-K01 | |
| 2 | CO | Compila le 7 schede (GDBA e ISO 9001) con le regole predefinite | Project Kit | US-015 | B-K01 | D-006: da progettare in DEP (F2) |
| 3 | CO | Può modificare solo le WBS di cui è accountable | Project Kit | US-015 | B-K01 | P3 |

---

## FL-06 · Job Owner: la job review

| # | Modulo | Passo | Oggi | Storie | Bisogni | Note |
|---|---|---|---|---|---|---|
| 1 | PR | Consulta in sola lettura job, WBS e anno fiscale di sua competenza | xMap Job WBS | US-011 | B-J04 | |
| 2 | CN | Esamina le ore sui propri job, per commessa | xMap Preter | US-031 | B-T05 | |
| 3 | CN | Approva, rigetta o rialloca. Se approva senza modifiche, la third review viene saltata | xMap Preter | US-031 | B-T05 | P1 |

---

## FL-07 · Admin Team Amministrazione: dal nuovo utente all'abilitazione

| # | Modulo | Passo | Oggi | Storie | Bisogni | Note |
|---|---|---|---|---|---|---|
| 1 | PE | Crea l'utente con il form per interno o esterno; se i dati sono incompleti salva in bozza | xMap People | US-001 | B-P01 | |
| 2 | PE | Inserisce i dati organizzativi: ufficio, global competence, competence leader | xMap People | US-002 | B-P02 | Senza questi l'utente non è abilitabile |
| 3 | PE | Controlla la coerenza tra ufficio di collocamento e di assunzione | xMap People | US-002 | B-P05 | Incide su festività e allocazioni |
| 4 | PE | Abilita l'utente: da qui compare nei perimetri di Team Leader e Area Manager | xMap People | US-002 | B-P02 | Dipendenza di tutti gli altri flussi |

---

**Regola trasversale (US-037):** in ogni flusso ciascun ruolo vede solo il proprio cono di visibilità, derivato dall'organigramma.

---

## Dipendenze tra flussi

- **FL-07 → tutti.** Un utente non abilitato non appare nei perimetri, quindi non può essere allocato né consuntivare.
- **FL-01 passo 2 → FL-05, FL-04, FL-03.** La WBS creata dall'Area Manager è il punto di partenza di compliance, allocazione e ore.
- **FL-04 e FL-01 passo 6 → FL-03 passo 2.** La pre-allocazione alimenta la timesheet precompilata.
- **FL-03 → FL-02 passo 5 → FL-06 → FL-01 passo 8.** Il consuntivo percorre i 4 livelli di approvazione di Preter (D-005, P1).
