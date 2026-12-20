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

## Stato: pilota — 20 dicembre 2026

- Partite: 45, del 20, 21 e 22 dicembre 2026 (38 + 5 + 2)
  - Domestiche 20 dic (focus 10, una per campionato): Atalanta-Napoli,
    Arsenal-Manchester United, Deportivo La Coruña-Real Madrid,
    Friburgo-Stoccarda, Beşiktaş-Çaykur Rizespor, Feyenoord-FC Twente,
    Union Saint-Gilloise-Club Brugge, Aris Salonicco-AEK Atene,
    Santa Clara-Vitória Guimarães, Rangers-Hearts, con statistiche, forma,
    giocatori e probabili formazioni per le 20 squadre (probabile AEK Atene
    N/D). Gençlerbirliği-Çorum FK (11:30 CET) già iniziata alla
    rilevazione delle 12:00: quote N/D
  - Domestiche 21 dic: 5 (Trabzonspor-Kocaelispor, Rio Ave-Benfica,
    Chelsea-Aston Villa, Athletic Bilbao-Real Betis, Famalicão-Porto)
  - Domestiche 22 dic: 2 (Braga-Académico de Viseu, Sporting CP-Estoril
    Praia, Primeira Liga)
  - Posizioni prima dell'intera giornata in corso (anticipi esclusi e
    dichiarati in Note); Champions League ed Europa League ferme fino al
    19-21 gennaio 2027, Conference League fase campionato chiusa il 17 dic,
    Ligue 1 in pausa invernale fino al 2-3 gennaio 2027
  - Il dossier del 13 e del 14 dicembre non è stato prodotto per
    esaurimento dei crediti settimanali gratuiti; le rilevazioni di quei
    giorni mancano e non sono recuperabili (vedi `QUALITA_DATI`)
- Copertura complessiva: 60%
- Focus statistiche: le 10 partite del 20 dicembre, 20 squadre (11 complete
  e verificate, 9 complete con xG non riverificato; xG per entrambe le
  squadre in 10 partite su 10). Le altre 35 partite hanno calendario e
  quote (44/45 con quote 1X2).

## Fogli

- `CAMPIONATI` — campionati coperti, divisione, stagione, stato del progetto
- `PARTITE` — calendario 20-22 dicembre, stadio, posizioni e punti
  (domestiche prima dell'intera giornata in corso, anticipi esclusi e
  dichiarati in Note)
- `STATISTICHE` — statistiche per squadra focus, con xG (20/20 squadre) e
  colonna `Stato verifica statistiche`
- `FORMA` — 100 partite effettive, ultime 5 ufficiali per ciascuna delle
  20 squadre focus, con xG/xGA dove reperibili
- `SINTESI_FORMA` — 20 sintesi di forma separate dalle partite
- `GIOCATORI` — 898 record di giocatori: stato, infortuni e sostituti, dove
  reperibile (831 fino al 19 dic + 67 nuovi per le squadre focus del
  20 dic, 43 esistenti aggiornati; discrepanze tra fonti registrate)
- `PROBABILI_FORMAZIONI` — 20 probabili formazioni (squadre focus 20 dic):
  19 da fonti nominate, AEK Atene N/D; le formazioni ufficiali sono N/D,
  attese circa 1 ora prima del calcio d'inizio
- `QUOTE` — 852 righe per 44 partite. Nella versione completa
  (Telegram/locale): quota Back e Lay, importi disponibili, volume
  abbinato per selezione e spread da OddsPapi, Betfair Exchange
  internazionale (.com), in EUR. Nella versione pubblica di questo
  repository queste colonne sono `N/D` (vedi sotto). Il prezzo corrente
  Arbworld è `N/D` (nessuna lettura Arbworld il 20 dic), così come
  Moneyway. Overround 1X2 tra 100,21% e 102,13% (nessuna partita sopra
  105%). Mercati completi per 42 partite; solo 1X2 per 2 partite del
  22 dic. Gol squadra: presente solo per 11 partite (Premier League e
  La Liga). Gençlerbirliği-Çorum FK senza quote (già iniziata alla
  rilevazione). Il volume abbinato OddsPapi è per singola selezione: non
  va sommato sulle 3 selezioni 1X2
- `STORICO_QUOTE` — 1202 righe, solo 1X2 delle partite rilevate in due
  giorni consecutivi, non tutte le quote. Il 20 dicembre aggiunte 126
  righe (42 partite, rilevazione 1 del 19 dic e rilevazione 2 del 20 dic
  ore 12:00). Nella versione pubblica le rilevazioni OddsPapi sono `N/D`
  (correzione 20 dic: anche la rilevazione del 18 dic, rimasta nella
  versione pubblica del 19 dic, è ora `N/D`); le rilevazioni Arbworld
  dell'8 dic restano
- `FONTI` — fonti usate e periodo di riferimento
- `QUALITA_DATI` — dati mancanti, problemi e correzioni
- `COPERTURA` — copertura per competizione

## Limite noto sulle quote

Le quote Back/Lay, gli importi disponibili e il volume abbinato di questo
dossier vengono da OddsPapi e sono Betfair Exchange internazionale (.com),
NON Betfair Italia (.it) e NON eseguibili su .it. Gli importi sono in EUR.
La commissione Betfair .it di Arca (5% sulla vincita) non è nel dato API.
Il controllo diretto su betfair.it del 20 dic 2026 (tentativo 12:01 CET,
senza login, per Atalanta-Napoli, Arsenal-Manchester United e
Deportivo La Coruña-Real Madrid) non è stato possibile: il sito era
irraggiungibile dalla rotta di rete disponibile (pagina "Restricted"),
quindi i prezzi .it sono `N/D` e la divergenza .it/.com non è misurabile
per questa rilevazione. Dettagli nel foglio `QUALITA_DATI`.

Arbworld non espone quote Back e Lay separate, né importi disponibili, né
spread. Il prezzo Arbworld è un prezzo corrente unico, da non etichettare
come Back.

**Versione pubblica:** per decisione di Arca (8 dicembre 2026), le colonne
Back/Lay/volume abbinato da OddsPapi NON sono pubblicate in questo repository
pubblico: i termini di OddsPapi vietano la redistribuzione dei dati come
prodotto autonomo e la questione non è ancora chiarita. In `QUOTE` e
`STORICO_QUOTE` di questa versione pubblica quelle colonne sono `N/D`. Il
file completo con i dati OddsPapi viene consegnato solo ad Arca su Telegram
e resta in locale. Vedi il foglio `QUALITA_DATI`.

## Correzioni — 8 dicembre 2026

Questa sezione è un registro storico delle correzioni. Lo stato attuale del
dossier è quello descritto nella sezione Fogli sopra, che fa fede in caso di
differenze con le voci storiche qui sotto.

Prima correzione:

- `QUOTE` e `STORICO_QUOTE`: descrizioni allineate al limite noto sulle quote.
  Arbworld fornisce solo prezzo corrente unico e volume abbinato.
- `GIOCATORI`: le 20 probabili formazioni sono state separate dai 106 record
  dei giocatori in un foglio dedicato, `PROBABILI_FORMAZIONI`.
- `FORMA`: la descrizione data in questa prima correzione è stata sostituita
  dalla seconda correzione qui sotto. Non usare i numeri di questa voce per
  lo stato attuale.

Seconda correzione, sempre 8 dicembre 2026, che sostituisce la precedente
per `FORMA` e aggiunge il resto:

- `FORMA`: le 11 righe di riepilogo sono state spostate in un foglio dedicato,
  `SINTESI_FORMA`. `FORMA` contiene ora solo le 77 partite effettive, da 2 a 5
  per squadra. I dati non sono cambiati, solo la struttura.
- `STATISTICHE`: aggiunta la colonna `Stato verifica statistiche`, per
  distinguere complete e verificate, complete ma con xG UCL non riverificato,
  e parziali.
- `COPERTURA`: per la Champions League è ora dichiarato che, delle 10 partite
  con statistiche, solo 2 hanno entrambe le squadre verificate.
- `STORICO_QUOTE`: dichiarato esplicitamente che copre solo le 10 partite
  principali di Champions League, 1X2 per 10 e Over/Under per 4.
- `QUOTE`: aggiunto l'avvertimento a non sommare 3 volte il volume abbinato
  ripetuto sulle selezioni 1X2.

Aggiornamento ore 12:00, sempre 8 dicembre 2026:

- `GIOCATORI`: Raúl Asencio (Real Madrid) da "In dubbio" a "Infortunato",
  OUT per UEFA.com predicted line-ups giornata 6; aggiunti Xavi Espart
  (Barcellona, infortunato, caviglia) e Jonas Urbig (Bayern Monaco, in
  dubbio, commozione cerebrale, con discrepanza tra fonti). Record totali:
  da 106 a 108.
- `QUALITA_DATI`: registrati la correzione Asencio, le due aggiunte,
  l'overround 105,04% di Kairat-Craiova (mercato sottile, prezzi rilevati,
  nessuna correzione) e la nota su Lo Celso/Kean/Milla, fuori dall'ambito
  di `GIOCATORI` (solo le 20 squadre delle 10 partite principali).
- `FONTI`: aggiunta la pagina UEFA.com predicted line-ups giornata 6.

I CSV in `csv/` corrispondono ai fogli dell'xlsx dopo l'ultima correzione.

## Aggiornamento ore 12:00, 10 dicembre 2026

- Finestra spostata a 10-12 dicembre: 83 partite (18 UEL + 18 UECL del
  10 dic, 7 domestiche dell'11 dic, 40 domestiche del 12 dic). Le 9 gare
  UCL del 9 dic sono giocate e uscite da `PARTITE`; i loro risultati sono
  in `FORMA`. Classifica UCL dopo giornata 6 completa (standingstoday.com
  + 6 fonti concordanti; UEFA.com non leggibile in testo in sessione):
  Real Madrid 1º con 18 pt; AEK Atene 4 punti, 33ª (errore Inter.it: 3 pt).
- `PARTITE`: orari CET verificati contro fonti live (conversione UTC+1
  confermata su tutte le 40 gare del 12 dic). Correzione: "Olympique
  Lione" → "Lione" in `PARTITE`, per coerenza con gli altri fogli.
- `QUOTE`: seconda rilevazione Back/Lay via OddsPapi (Betfair .com, EUR):
  1183 righe per 83 partite; overround 1X2 tra 100,07% e 105,64%
  (3 partite sopra 105%, mercati sottili); 0 exchangeMeta nulli. Volume
  abbinato per selezione; 2 partite con volume zero su tutte le selezioni
  1X2. Solo 1X2 per 18 partite del 12 dic; gol squadra solo per
  Elche-Siviglia e Villarreal-Rayo.
- `STORICO_QUOTE`: 129 nuove righe 1X2 (rilevazione 1 OddsPapi 9 dic,
  rilevazione 2 OddsPapi 10 dic 12:00); totale 218 righe.
- `FORMA`: ora sulle 20 squadre focus del 10 dic (100 righe); le 20 del
  9 dic sono uscite dalla finestra.
- `STATISTICHE`: ora sulle 20 squadre focus del 10 dic (4 complete e
  verificate, 11 complete con xG UCL non riverificato, 5 parziali);
  10 partite con entrambe le squadre verificate.
- `GIOCATORI`: 132 nuovi record per le 20 squadre focus del 10 dic;
  record totali: da 180 a 312. 65 discrepanze di team news registrate;
  UEFA.com predicted line-ups N/D per UEL/UECL.
- `PROBABILI_FORMAZIONI`: 20 probabili formazioni delle gare del 10 dic
  (fonte primaria Sports Mole); le 18 del 9 dic sono uscite dalla finestra.
- `FONTI`: aggiunti standingstoday.com, xgEdge (TheStatsAPI), TNT Sports,
  Soccerway/Global Sports Archive.
- `QUALITA_DATI`: registrati il controllo .it vs .com del 10 dic, gli
  overround sopra 105%, i volumi zero, le discrepanze di team news e
  statistiche, la correzione Lione e i limiti di copertura dei mercati.
- Versione pubblica: colonne Back/Lay/volume OddsPapi a `N/D` in `QUOTE`
  e rilevazioni OddsPapi a `N/D` in `STORICO_QUOTE`, per decisione di Arca
  (8 dic 2026, termini OddsPapi).

## Aggiornamento ore 12:00, 9 dicembre 2026

- Finestra spostata a 9-11 dicembre: 53 partite (9 UCL del 9 dic, 18 UEL +
  18 UECL del 10 dic, 7 domestiche dell'11 dic). Le 9 gare dell'8 dic sono
  giocate e uscite da `PARTITE`; i loro risultati sono in `FORMA`.
- `PARTITE`: posizioni e punti UCL aggiornati dopo le 9 gare dell'8 dic
  (classifica da Khel Now + fonti concordanti; tabella UEFA.com non leggibile
  in testo in sessione). Nota la discrepanza su Inter.it: AEK 3 punti
  (errato), valore corretto 4 punti, 32ª posizione.
- `QUOTE`: prima rilevazione Back/Lay via OddsPapi (Betfair .com, EUR):
  950 righe per 52 partite; overround 1X2 tra 100,2% e 104,31%; 0
  exchangeMeta nulli. Volume abbinato per selezione. Rayo-Athletic senza
  quote (non nel feed). Çorum-Amedspor con volume abbinato zero.
- `STORICO_QUOTE`: 51 nuove righe 1X2 (rilevazione 1 Arbworld 8 dic,
  rilevazione 2 OddsPapi 9 dic 12:00).
- `FORMA`: aggiunti i risultati dell'8 dic (9 gare UCL); `SINTESI_FORMA`
  ora con 20 sintesi, ricalcolate dalle partite effettive.
- `GIOCATORI`: 72 nuovi record per le 18 squadre del 9 dic (team news
  UEFA.com predicted line-ups MD6); 8 aggiornamenti, tra cui Ødegaard da
  "In dubbio" a "Disponibile". Record totali: da 108 a 180.
- `PROBABILI_FORMAZIONI`: 18 probabili formazioni delle gare del 9 dic
  (fonte UEFA.com); le 20 dell'8 dic sono uscite dalla finestra.
- `FONTI`: aggiunti OddsPapi, Khel Now, Betfair Italia (.it) e le fonti
  per le domestiche dell'11 dic.
- `QUALITA_DATI`: registrati il controllo .it vs .com, le discrepanze di
  team news tra fonti (Mbappé, Konaté, Gakpo, Karetsas, Svensson e altre),
  le 3 discrepanze minori sulle posizioni domestiche (Udinese, Arouca,
  Genk) e i limiti di copertura dei mercati.
- Versione pubblica: colonne Back/Lay/volume OddsPapi a `N/D` in `QUOTE`
  e rilevazione 2 a `N/D` in `STORICO_QUOTE`, per decisione di Arca
  (8 dic 2026, termini OddsPapi).

## Aggiornamento

Ogni giorno alle 12:00 Europe/Rome: aggiornamento dell'xlsx, esportazione
dei CSV e nuovo commit con la data del dossier, e consegna su Telegram.

L'aggiornamento è eseguito da un lavoro programmato esterno al repository,
non da uno script o un workflow GitHub presente in questa repository. Questo
repository è l'archivio dei dati pubblicati, non il sistema di automazione.
