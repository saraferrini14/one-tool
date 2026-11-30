# Contesto

## Il problema

In xTech convivono numerosi strumenti che frammentano l'esperienza degli utenti e, nella maggior parte dei casi, hanno una bassa adoption. La frammentazione pesa soprattutto su chi coordina persone: un Team Leader e un Area Manager lavorano oggi su 5 strumenti diversi per attività che appartengono allo stesso ciclo (pianificare il team, approvarne le ore, seguirne la crescita). È questa discontinuità, più del numero di strumenti, il costo che One Tool deve ridurre.

## Obiettivo

Un **unico tool** che unisca le funzionalità degli strumenti attuali. La demo ne copre 5; il tool deve però tendere a coprirli tutti, quindi il modello è modulare ed estendibile (vedi D-001).

## Punto di partenza: DEP

Durante l'audit è emersa DEP, la piattaforma interna di Datwave: è l'unico strumento presente in 5 domini funzionali su 6 e ha un'architettura modulare. L'ipotesi di lavoro è **estendere DEP** fino a coprire le esigenze di xTech e TVA, sostituendo progressivamente gli strumenti analizzati. DEP nasce per Datwave, con processi e dati più semplici: l'adattamento richiede interventi su modello dati, permessi e processi.

## Ecosistema attuale

- 9 strumenti analizzati, 6 domini funzionali: anagrafica persone, anagrafica progetti, pre-allocazione, timesheet e consuntivazione, competenze e certificazioni, compliance documentale.
- Flussi: **xMap Job WBS** è la fonte delle anagrafiche progetto e alimenta pre-allocazione, consuntivazione e compliance; **xMap People** fornisce l'anagrafica persone a pianificazione e competenze. L'unico passaggio manuale è il reinserimento in xMap delle WBS create in Project Kit.
- Sistemi esterni collegati: Oracle (consuntivi e codici commessa), PowerBI, Hubspot, Logbook, Myracle.

## Perimetro della demo

| Strumento | Dominio | In demo |
|---|---|---|
| xMap Job WBS | Anagrafica progetti | Sì |
| Project Kit (sezione Project in DEP) | Compliance documentale | Sì |
| xMap Prealloc | Pre-allocazione | Sì |
| xMap Preter | Timesheet e consuntivazione | Sì |
| xMap People | Anagrafica persone | Sì |
| CertifyMe, xMap Skillmap | Competenze e certificazioni | No (fase successiva) |
| Cassandra (TVA) | Pre-allocazione, timesheet | No, ma le sue logiche vanno preservate (D-004) |

**Filo narrativo suggerito per la demo:** People → Job WBS → Project Kit → Prealloc → Preter, cioè il percorso dei dati dall'anagrafica persone al consuntivo mensile.

## Output

Prototipo Figma. In una fase successiva arriveranno libreria, skill e CSS del design system da usare come riferimento.
