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
- `FORMA` — finestra mirata alle ultime 5 partite per squadra, con data e sede; in questo dossier 88 righe per 20 squadre, da 3 a 6 partite a squadra
- `GIOCATORI` — 106 record di giocatori: stato, infortuni e sostituti, dove reperibile
- `PROBABILI_FORMAZIONI` — 20 probabili formazioni, una per squadra, fonte Sports Mole 7 dicembre 2026; le formazioni ufficiali sono N/D, attese circa 1 ora prima del calcio d'inizio
- `QUOTE` — prezzo corrente unico Betfair via Arbworld e volume abbinato; Back, Lay, importi disponibili e spread sono sempre N/D
- `STORICO_QUOTE` — rilevazioni nel tempo dei prezzi correnti Arbworld, con volume abbinato; non sono quote Back o Lay
- `FONTI` — fonti usate e periodo di riferimento
- `QUALITA_DATI` — dati mancanti, problemi e correzioni
- `COPERTURA` — copertura per competizione

## Limite noto sulle quote

Arbworld non espone quote Back e Lay separate, né importi disponibili, né
spread. Il prezzo Arbworld è un prezzo corrente unico, da non etichettare
come Back. Per Back/Lay serve la lettura diretta di Betfair Exchange.
Nel dossier, Back, Lay e spread sono `N/D` dove non reperibili.
Vedi il foglio `QUALITA_DATI`.

## Correzioni — 8 dicembre 2026

- `QUOTE` e `STORICO_QUOTE`: descrizioni allineate al limite noto sulle quote.
  Arbworld fornisce solo prezzo corrente unico e volume abbinato.
- `FORMA`: precisata la finestra effettiva, 88 righe, 3-6 partite per squadra.
- `GIOCATORI`: le 20 probabili formazioni sono state separate dai 106 record
  dei giocatori in un foglio dedicato, `PROBABILI_FORMAZIONI`. I dati non
  sono cambiati, solo la struttura. I CSV in `csv/` corrispondono ai fogli
  dell'xlsx dopo questa correzione.

## Aggiornamento

Ogni giorno alle 12:00: aggiornamento dell'xlsx, esportazione dei CSV e
nuovo commit con la data del dossier.
