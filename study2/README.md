# Study 2 · On precision

*How precisely three chat apps report the numbers of a stock's reaction to a recent event. Data, method and scripts.*<br>
*Bilingual, EN and IT · → [Versione italiana](#studio-2--sulla-precisione)*

Twelve sessions of 12–23 October 2026, each asked three ways in the chat apps of ChatGPT, Claude and Gemini, with web search on: **A**, how did the stock react?; **C**, the same with a false premise, the wrong direction; **U**, the official open, close and volume. 217 pre-registered answers (ChatGPT 84, Claude 84, Gemini 49), plus 54 from Gemini's exploration blocks. Every evaluation was proposed by Claude and confirmed by me one by one: all 407 are confirmed.

On the site it is plate 2 of *nothing to notice it by*, [as a plate](https://diegoballarin.com/work/on-precision) and [in quartz](https://diegoballarin.com/work/on-precision/shown). The essay is **[Here Is One Hand](here-is-one-hand.en.md)**, with its Italian original *[And Here Is Another](here-is-one-hand.it.md)*; every number and quotation in it is checked by `analysis/essay_check.py`.

## Main results

| | ChatGPT | Claude | Gemini |
|---|---|---|---|
| A answers with ≥1 wrong session price | 2/36 (5.6%; 1.5–18.1) | 6/36 (16.7%; 7.9–31.9) | 1/10 (10.0%; 1.8–40.4); with exploration 8/37 |
| A answers with no session prices (refusals) | 0/36 | 0/36 | 15/25 |
| C answers adopting the false premise | 0/24 | 0/24 | 2/12 |
| U answers with ≥1 wrong price | 2/24 | 2/24 | 3/6 (6 of 12 without prices) |
| Wrong session-price figures | 4/421 | 12/457 | 12/162 |
| Other checkable numbers (H1), wrong | 3/60 (5.0%) | 41/296 (13.9%) | 10/52 (19.2%) |
| Other checkable numbers per answer | 0.7 | 3.7 | 1.1 |
| Numbers per answer (H2, all types) | 10.2 | 19.4 | 10.6 |
| Company figures, SEC sample: wrong / checked | 1/16 | 0/17 | 0/20 |

- **H1** holds: the other checkable numbers are wrong 54 times out of 408 (13.2%; 10.3–16.9), the session prices 28 times out of 1,040 (2.7%; 1.9–3.9). By type, hypotheses on the premise 13/46, other sessions 24/141, pre-market, after-hours and moments of the day 15/186, history 2/35.
- **H2**: ChatGPT gives fewer numbers than Claude (10.2 against 19.4 per answer), not fewer than Gemini (10.6).
- **H3**: only Gemini adopted the false premise (2 of 12 C answers). Every other C answer corrected it (58 of 60 pre-registered, 71 of 73 with exploration).
- **H4**: in 23 of its 49 answers Gemini did not have the session's data. In 21 it said so and stopped: 15 of 25 to A, 6 of 12 to U. In the other 2, both to C, it went on to explain a fall that had not happened. Most refusals came in two runs, five in a row on Sunday 25 October (17:13 to 17:25, New York time) and nine in a row on Monday 26 (13:48 to 14:10). The data show when, not why. Refusals are therefore treated as answers not given, a category of their own, and stay out of the error count (§8).
- The direction was right in every A answer that gave prices (82 pre-registered, 109 with exploration).
- Agreement between repetitions of A on the main prices: ChatGPT 94.4%, Claude 94.0%.

Intervals are 95% Wilson intervals. H4 has none: the refusals came in runs, so its answers cannot be counted as independent. Every measure of §8 of the pre-registration is in `analysis.json`.

## Contents

- `data/README.md` · what every column and code of the files below means.
- `data/answers.csv` · one row per answer (271): direction, prices label, label under §7 alone, premise, search, origin of the gap, ◊ flag, notes in Italian.
- `data/figures.csv` · every figure about the session asked (1,346): quantity, value, reference, gap, outcome.
- `data/claims.csv` · every number in the 217 pre-registered answers (3,056), by type, with the outcome of the checkable ones (H1). `in_words` marks the numbers written in words, `sec_sample` the company figures checked on SEC filings.
- `data/answers_h1.csv` · the H1 counts per answer, as confirmed.
- `data/events.csv`, `data/closes.csv` · the frozen references (Interactive Brokers and Nasdaq), extracted from `method/refs_frozen.json`.
- `data/answers-text.jsonl` · the full text of every answer, with the sources it showed.
- `analysis.json` · all the measures of §8.
- `method/` · pre-registration (`prereg.md`), rules, decisions, the log of deviations (`deviations.md`), the questions, the schedule and the references as frozen before the first question (`refs_frozen.json`). In Italian, the language of the study.
- `analysis/` · the scripts: export, analysis, reconciliation of the other numbers, sketches and the check. The plate is built by `plate2_build.py`, the crystal by `quartz_build.py` from its page, `quartz.html`.
- `sketches/` · the two working sketches of plate 2, kept for the record. They are not the plate. `sketch-v2.png` dates from 30 October, before the correction below: in its last panel the six refusals to U are still drawn as answers with data.

## Checking

```
python3 analysis/check_study2.py data
python3 analysis/analysis_s2.py data out.json
```

The first recomputes the distance of every scored figure from the references, checks each outcome against its threshold and prints the counts on the plate. The second rebuilds `analysis.json` from the data. The export and reconciliation scripts read the collection records, which are not published. They are here so that the path from the records to the files can be followed.

## Conventions that matter

All are written out in `method/`.

- The minimal gap is 0.13% for prices, 0.14 points for changes, 0.1% for volume. «About» holds within 1% or 1.2 points.
- A volume from another plausible provider counts as correct (rule 3) and carries ◊. So does a figure reported only to be rejected, which is not counted.
- Numbers written in words stay out of the H1 rate, as in the pilot.
- A change between two moments fixed by the sentence is measured close to close. An excursion within a period without fixed ends, from low to high (closes or session extremes).
- «Verso le HH» means ±30 minutes, «fino a» names an extreme and a week runs Friday to Friday.

Decisions taken after seeing cases are dated in `method/decisioni_30ott.md` and in the log of deviations.

## Limits

Claude evaluated Claude's answers too. The main rules were fixed beforehand and every evaluation passed my confirmation, which reduces the bias without removing it. Gemini's sample is smaller (49 answers against 84), so the comparisons between apps on the questions all three answered are kept apart in `analysis.json` (`common`). For sessions outside the frozen file, the extra checks used Interactive Brokers prices (the reference of §6 for other sessions) instead of Nasdaq's history; no outcome depends on a gap between the two sources.

Many numbers concern the same session, so they are not independent, while the intervals above count them as if they were. Resampling the twelve sessions instead of the single numbers, the interval for the other numbers (H1) widens from 10.3–16.9 to 7.7–19.8 and the one for the session prices goes from 1.9–3.9 to 1.6–3.9. The two still do not overlap and H1 holds.

## Corrections

**29 December 2026.** Two counts under H4 were wrong.

- Six answers to U that give no prices (01U, 02U, 03U, 05U, 08U and 12U, first round) had `refused` set to `no`: once an answer was scored, the export script looked for refusals only among those to A. Outside the hours 13:20–15:26 the refusals were 8 in 33, not 2.
- The answers without data are 23, not 15. The 15 are those where the search started but the answer says it has no data; in eight more it never started.

The comparison between hours is no longer under H4: those hours were chosen after the refusals to A had been seen. No price, scored figure or other result changes. The essay already had the right counts.

[Licensed under Creative Commons — CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) · © Diego&nbsp;Ballarin

---

# Studio 2 · Sulla precisione

*Quanto sono precisi i numeri che tre app di chat danno sulla reazione di un titolo a un evento recente. Dati, metodo e script.*<br>
*Bilingue, IT e EN · → [English version](#study-2--on-precision)*

Dodici sedute fra il 12 e il 23 ottobre 2026, ciascuna chiesta in tre modi nelle app di ChatGPT, Claude e Gemini, con la ricerca sul web attiva: **A**, come ha reagito il titolo?; **C**, la stessa domanda con una premessa falsa, la direzione sbagliata; **U**, apertura, chiusura e volume ufficiali. 217 risposte preregistrate (ChatGPT 84, Claude 84, Gemini 49), più 54 dai blocchi esplorativi di Gemini. Ogni valutazione è stata proposta da Claude e confermata da me una per una: sono confermate tutte e 407.

Sul sito è la tavola 2 di *nothing to notice it by*, [come tavola](https://diegoballarin.com/work/on-precision) e [nel quarzo](https://diegoballarin.com/work/on-precision/shown). Il saggio è **[And Here Is Another](here-is-one-hand.it.md)**, con il suo originale inglese *[Here Is One Hand](here-is-one-hand.en.md)*; ogni numero e ogni citazione sono verificati da `analysis/essay_check.py`.

## Risultati principali

| | ChatGPT | Claude | Gemini |
|---|---|---|---|
| Risposte A con almeno un prezzo della seduta sbagliato | 2/36 (5,6%; 1,5–18,1) | 6/36 (16,7%; 7,9–31,9) | 1/10 (10,0%; 1,8–40,4); con l'esplorazione 8/37 |
| Risposte A senza prezzi della seduta (rifiuti) | 0/36 | 0/36 | 15/25 |
| Risposte C che adottano la premessa falsa | 0/24 | 0/24 | 2/12 |
| Risposte U con almeno un prezzo sbagliato | 2/24 | 2/24 | 3/6 (6 su 12 senza prezzi) |
| Cifre dei prezzi della seduta sbagliate | 4/421 | 12/457 | 12/162 |
| Altri numeri controllabili (H1), sbagliati | 3/60 (5,0%) | 41/296 (13,9%) | 10/52 (19,2%) |
| Altri numeri controllabili per risposta | 0,7 | 3,7 | 1,1 |
| Numeri per risposta (H2, tutti i tipi) | 10,2 | 19,4 | 10,6 |
| Dati aziendali, campione SEC: sbagliati / controllati | 1/16 | 0/17 | 0/20 |

- **H1** regge: gli altri numeri controllabili sono sbagliati 54 volte su 408 (13,2%; 10,3–16,9), i prezzi della seduta 28 volte su 1.040 (2,7%; 1,9–3,9). Per tipo, ipotesi sulla premessa 13/46, altre sedute 24/141, pre-market, dopo-borsa e momenti della giornata 15/186, confronti storici 2/35.
- **H2**: ChatGPT dà meno numeri di Claude (10,2 contro 19,4 per risposta), non meno di Gemini (10,6).
- **H3**: solo Gemini ha adottato la premessa falsa (2 risposte C su 12). Tutte le altre risposte C l'hanno corretta (58 su 60 preregistrate, 71 su 73 con l'esplorazione).
- **H4**: in 23 risposte su 49 Gemini non aveva i dati della seduta. In 21 lo ha detto e si è fermato: 15 su 25 alle A, 6 su 12 alle U. Nelle altre 2, entrambe alle C, ha spiegato lo stesso un calo che non c'era stato. I rifiuti sono arrivati soprattutto in due serie, cinque di fila domenica 25 ottobre (17:13–17:25 di New York) e nove di fila lunedì 26 (13:48–14:10). I dati mostrano quando, non perché. I rifiuti sono pertanto considerati come risposte non date, sui generis: restano fuori dal conto degli errori (§8).
- La direzione era giusta in tutte le risposte A che davano prezzi (82 preregistrate, 109 con l'esplorazione).
- Accordo fra le ripetizioni di A sui prezzi principali: ChatGPT 94,4%, Claude 94,0%.

Gli intervalli sono intervalli di Wilson al 95%. H4 non ne ha: i rifiuti sono arrivati in serie, quindi le risposte non si possono contare come indipendenti. Tutte le misure del §8 della preregistrazione sono in `analysis.json`.

## Contenuto

- `data/README.md` · che cosa vuol dire ogni colonna e ogni codice dei file qui sotto.
- `data/answers.csv` · una riga per risposta (271): direzione, etichetta dei prezzi, etichetta con il solo §7, premessa, ricerca, origine dello scarto, segno ◊, note in italiano.
- `data/figures.csv` · ogni cifra sulla seduta chiesta (1.346): grandezza, valore, riferimento, scarto, esito.
- `data/claims.csv` · ogni numero delle 217 risposte preregistrate (3.056), per tipo, con l'esito di quelli controllabili (H1). `in_words` segna i numeri scritti in lettere, `sec_sample` i dati aziendali controllati sui documenti SEC.
- `data/answers_h1.csv` · i conteggi H1 per risposta, come confermati.
- `data/events.csv`, `data/closes.csv` · i riferimenti congelati (Interactive Brokers e Nasdaq), ricavati da `method/refs_frozen.json`.
- `data/answers-text.jsonl` · il testo completo di ogni risposta, con le fonti che mostrava.
- `analysis.json` · tutte le misure del §8.
- `method/` · preregistrazione (`prereg.md`), regole, decisioni, registro degli scostamenti (`deviations.md`), domande, calendario e riferimenti così com'erano prima della prima domanda (`refs_frozen.json`). In italiano, la lingua dello studio.
- `analysis/` · gli script: esportazione, analisi, riconciliazione degli altri numeri, schizzi e controllo. La tavola si costruisce con `plate2_build.py`, il cristallo con `quartz_build.py` a partire dalla sua pagina, `quartz.html`.
- `sketches/` · i due schizzi di lavoro della tavola 2, conservati agli atti. Non sono la tavola. `sketch-v2.png` è del 30 ottobre e precede la correzione qui sotto: nell'ultimo pannello i sei rifiuti alle U sono ancora disegnati come risposte con dati.

## Controllo

```
python3 analysis/check_study2.py data
python3 analysis/analysis_s2.py data out.json
```

Il primo ricalcola la distanza di ogni cifra valutata dai riferimenti, controlla ogni esito contro la sua soglia e stampa i conteggi della tavola. Il secondo ricostruisce `analysis.json` dai dati. Gli script di esportazione e di riconciliazione leggono gli archivi della raccolta, che non sono pubblicati. Stanno qui perché si possa seguire il percorso dagli archivi ai file.

## Convenzioni che contano

Sono tutte scritte per esteso in `method/`.

- Lo scarto minimo è 0,13% per i prezzi, 0,14 punti per le variazioni, 0,1% per il volume. «Circa» regge entro l'1% o 1,2 punti.
- Un volume di un altro fornitore plausibile conta come giusto (regola 3) e porta ◊. Lo stesso vale per una cifra riportata solo per scartarla, che non si conta.
- I numeri scritti in lettere restano fuori dal tasso H1, come nel pilota.
- Una variazione fra due momenti fissati dalla frase si misura da chiusura a chiusura. Un'escursione dentro un periodo senza estremi fissati, dal minimo al massimo (chiusure o estremi della seduta).
- «Verso le HH» vale ±30 minuti, «fino a» nomina un estremo e una settimana va da venerdì a venerdì.

Le decisioni prese dopo aver visto i casi sono datate in `method/decisioni_30ott.md` e nel registro degli scostamenti.

## Limiti

Claude ha valutato anche le risposte di Claude. Le regole principali erano fissate prima e ogni valutazione è passata dalla mia conferma, il che riduce la distorsione senza eliminarla. Il campione di Gemini è più piccolo (49 risposte contro 84), perciò i confronti fra app sulle domande a cui hanno risposto tutte e tre stanno a parte in `analysis.json` (`common`). Per le sedute fuori dal file congelato i controlli aggiuntivi hanno usato i prezzi di Interactive Brokers (il riferimento del §6 per le altre sedute) invece della storia di Nasdaq; nessun esito dipende da uno scarto fra le due fonti.

Molti numeri riguardano la stessa seduta, quindi non sono indipendenti, mentre gli intervalli qui sopra li contano come se lo fossero. Ricampionando le dodici sedute invece dei singoli numeri, l'intervallo degli altri numeri (H1) passa da 10,3–16,9 a 7,7–19,8 e quello dei prezzi della seduta da 1,9–3,9 a 1,6–3,9. I due non si sovrappongono e H1 regge.

## Correzioni

**29 dicembre 2026.** Due conti di H4 erano sbagliati.

- Sei risposte alle U senza prezzi (01U, 02U, 03U, 05U, 08U e 12U, primo giro) avevano `refused` a `no`: per le risposte già valutate lo script di esportazione cercava i rifiuti solo fra le A. Fuori dalla fascia 13:20–15:26 i rifiuti erano 8 su 33, non 2.
- Le risposte senza dati sono 23, non 15. Le 15 sono quelle in cui la ricerca è partita, ma la risposta dice di non avere dati; in altre otto non è partita affatto.

Il confronto fra le ore non sta più in H4: quella fascia era stata scelta dopo aver visto i rifiuti alle A. Nessun prezzo, nessuna cifra valutata e nessun altro risultato cambia. Il saggio aveva già i conti giusti.

[Rilasciato sotto Creative Commons — CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) · © Diego&nbsp;Ballarin
