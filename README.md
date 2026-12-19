# alis-lab-updates

Canale pubblico degli aggiornamenti di **Ali's Lab per Claude Desktop** (l'estensione del Prof. Ali Rosa).

Il progetto vero è privato: lo vedono solo le persone invitate. Questo repository pubblico contiene un solo file, `latest.json`, che l'estensione legge una volta al giorno per sapere se è uscita una nuova versione. Così l'avviso del Prof. funziona per tutti, anche senza accedere al progetto privato.

## Cosa c'è in `latest.json`

Solo informazioni pubbliche: nessun codice, nessun dato personale.

| Campo | Significato |
|---|---|
| `version` | Ultima versione pubblicata, per esempio `1.2.0` |
| `tag` | Nome della Release (`ext-v1.2.0`) |
| `published_at` | Data di pubblicazione |
| `release_url` | Pagina della Release nel progetto privato |
| `download`, `skill_download` | Link diretti all'estensione (`.mcpb`) e alla Skill (`.zip`) |
| `private` | `true` se per scaricare serve un account GitHub invitato |
| `notes` | Le novità della versione |

## Come si aggiorna

Il file viene scritto in automatico dal workflow `.github/workflows/claude-extension.yml` del progetto `alis-lab` dopo ogni nuova Release, usando il secret `UPDATES_TOKEN`. Non serve modificarlo a mano.

## Per scaricare l'estensione

I link di download funzionano solo se il tuo account GitHub è stato invitato nel progetto `alis-lab` e hai fatto l'accesso a GitHub nel browser. Se non hai l'invito, chiedilo al proprietario.
