# Dossier calcio Europa

Raccolta quotidiana di dati calcistici per i campionati europei e le coppe UEFA.
Il sistema non formula pronostici e non piazza scommesse: prepara un dossier
verificabile per un secondo analista.

## File ufficiale

`DOSSIER_CALCIO_EUROPA.xlsx` è il file ufficiale del dossier. Viene aggiornato
ogni giorno alle 12:00 Europe/Rome e consegnato su Telegram.

Questo repository contiene, oltre all'xlsx, una copia in testo dei dati, in
`csv/`, così le versioni sono confrontabili su GitHub. I CSV sono un'esportazione
fedele dei fogli dell'xlsx; dove un dato manca è indicato `N/D`, mai una stima
presentata come reale.

## Stato: pilota — 8 dicembre 2026

- Partite: 55, dell'8, 9 e 10 dicembre 2026
  - UEFA Champions League: 18
  - UEFA Europa League: 18
  - UEFA Conference League: 18
  - La Liga: 1 recupero
- Copertura complessiva: 33%
  - Champions League: 55%
  - Europa League: 22%
  - Conference League: 11%
- Statistiche complete solo per le 20 squadre delle 10 partite principali di
  Champions League.

## Fogli

- `CAMPIONATI` — campionati coperti, divisione, stagione, stato del progetto
- `PARTITE` — calendario 8-10 dicembre, stadio, posizioni e punti in coppa
- `STATISTICHE` — statistiche per squadra, con xG dove reperibile
- `FORMA` — ultime 5 partite per squadra, con data e sede
- `GIOCATORI` — stato, infortuni e sostituti, dove reperibile
- `QUOTE` — quote Betfair via Arbworld, con Back, Lay, liquidità e volume
- `STORICO_QUOTE` — rilevazioni delle quote nel tempo
- `FONTI` — fonti usate e periodo di riferimento
- `QUALITA_DATI` — dati mancanti, problemi e correzioni
- `COPERTURA` — copertura per competizione

## Limite noto sulle quote

Arbworld non espone quote Back e Lay separate, né importi disponibili, né
spread. Il prezzo Arbworld è un prezzo corrente unico, da non etichettare
come Back. Per Back/Lay serve la lettura diretta di Betfair Exchange.
Nel dossier, Back, Lay e spread sono `N/D` dove non reperibili.
Vedi il foglio `QUALITA_DATI`.

## Aggiornamento

Ogni giorno alle 12:00: aggiornamento dell'xlsx, esportazione dei CSV e
nuovo commit con la data del dossier.
