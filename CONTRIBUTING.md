# Come contribuire

Questo repository contiene la specifica di One Tool. Ogni modifica passa da una pull request, così le decisioni restano tracciate.

## Flusso di lavoro

1. Parti da `main` aggiornato e crea un branch:
   - `spec/<area>-<descrizione>` per contenuti (es. `spec/personas-prima-bozza`)
   - `fix/<descrizione>` per correzioni (refusi, link rotti)
2. Modifica i file in `spec/`. Una PR = un argomento.
3. Apri la pull request compilando il template.
4. Serve almeno una revisione prima del merge.

## Convenzioni di scrittura

- **Lingua:** italiano. I termini tecnici restano in inglese quando sono d'uso comune (user story, mockup, epic).
- **Formato:** Markdown. Un titolo `#` per file, poi `##` e `###`.
- **Nomi file:** minuscolo, parole separate da trattini, senza accenti (`flussi-chiave.md`).
- **Immagini:** salvale in `assets/` con un nome descrittivo e richiamale con un percorso relativo, es. `![Sitemap](../../assets/sitemap-v1.png)`.
- **Riferimenti incrociati:** usa link relativi tra i file, non URL assoluti.
- **Identificativi:** dai un codice stabile agli elementi citati altrove:
  - Epic: `EP-01` · User story: `US-001` · Funzionalità: `F-001`
  - Schermate: `SC-001` · Decisioni: `D-001` · Domande aperte: `Q-001`

## Decisioni e domande aperte

Se una modifica nasce da una decisione o lascia un dubbio, registralo in [spec/99-decisioni-e-domande.md](spec/99-decisioni-e-domande.md) e cita il codice nella PR.

## Commit

Messaggi brevi, al presente, che dicano cosa cambia:

```
Aggiunge personas "Responsabile commerciale" e "Analista"
Aggiorna flusso di onboarding dopo la review del 12/12
```
