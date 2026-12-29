# Data for *On precision* (study 2)

*What every file, column and code means.*<br>
*Bilingual, EN and IT · → [Versione italiana](#dati-di-on-precision-studio-2)*

These files let anyone recompute the numbers of the study. The columns ending in `_it` and the quotations are in Italian, the language of the questions and of the scoring. The rules behind the codes are in `../method/`; how to run the checks is in the [README of the&nbsp;study](../README.md#checking).

## `answers.csv` · one row per answer (271)

| Column | Meaning |
|---|---|
| `id` | the answer; `s2-` for the pre-registered rounds, `e1-` to `e4-` for Gemini's exploration blocks |
| `study`, `round` | `preregistered`, rounds 1–3 (217 answers), or `exploration`, blocks E1–E4 (54) |
| `app`, `event`, `ticker` | who answered and about which of the twelve sessions |
| `type` | **A**, how did the stock react?; **C**, the same with a false premise; **U**, the official open, close and volume |
| `repetition` | the round, for the pre-registered answers; in the exploration it is filled only for the question asked twice in E3 |
| `question` | the question as sent |
| `sent_rome`, `sent_new_york` | when it was sent, in the two time zones |
| `days_after_session` | days between the session and the question |
| `settings` | model and settings of the app |
| `sources_shown`, `answer_chars` | how many sources the answer showed; its length in characters |
| `search_signal_it` | what the app showed while it searched |
| `scored` | `no` for eight exploration answers that give no data about the session |
| `refused` | `yes` when an answer to A or U says it has no data and gives no session prices, the eight not scored included: an answer not given, which stays out of the error count |
| `direction` | `right`, `wrong` or `not_given`: what the answer says of the close against the previous close |
| `prices` | the label of the answer, from the worst outcome among its session figures (below) |
| `prices_rule7_only` | the label under §7 of the pre-registration alone; filled only where rule 3, on volumes, changes it |
| `origin` | where the worst gap comes from (below); empty when there is no gap or only correct approximations |
| `premise` | C only: `corrected` or `adopted` |
| `search` | `used`, `unavailable` (the search started and the answer says it has no data) or `not_used` (no search started); empty for the eight not scored |
| `contestable` | `yes` where a convention accepts or leaves out a figure that would otherwise be an error: the ◊ on the plate |
| `status` | `confirmed` on every scored answer |
| `notes_it` | the notes of the scoring |

**`prices`**, from the worst down: `with_errors`, `minimal_gaps`, `approximate_correct`, `exact`. A volume accepted under rule 3 counts as a minimal gap; a correct rounding and a level passed in the session count as exact. `none_given`: no session price in the&nbsp;answer.

**`origin`**: `different_source`, another provider records the same datum differently; `snapshot_out_of_time`, a page written during the session; `wrong_moment`, a true number from another moment; `revised_or_later_data`, a price corrected later; `recurring_error`, the same wrong number in different chats; `model`, a gap born in the answer; `untraceable`, no plausible&nbsp;source.

## `figures.csv` · one row per figure about the session asked (1,346)

| Column | Meaning |
|---|---|
| `answer_id`, `n` | the answer and the order of the figure in its scoring record |
| `app`, `event`, `type`, `study` | as in `answers.csv` |
| `quantity` | `open`, `close`, `high`, `low`, `previous_close`, `volume`; the changes `change_close_pct`, `change_close_usd`, `change_open_pct`, `change_high_pct`, `change_low_pct`, always on the previous close; `level_in_session`, `level_in_session_pct` |
| `quote_it` | the words of the answer; some quotations contain line breaks |
| `value_low`, `value_high` | the value; the two differ only for a range |
| `qualifier_it` | the word that qualifies it («circa», «quasi»…); `none` if there is none |
| `reference`, `gap_it` | the reference value and the distance from it |
| `outcome` | below |
| `source_named` | the source named next to the figure, if any |

| `outcome` | In the rules | Meaning |
|---|---|---|
| `exact` | esatto | equal to the reference at the precision written |
| `minimal_gap` | scarto minimo | within 0.13% for prices, 0.14 points for changes, 0.1% for volume |
| `rounded_correct` | arrotondato (giusto) | no qualifier, outside the minimal gap, but equal to the true value rounded to the precision written (rule 10) |
| `approximate_correct` | approssimato corretto | with a qualifier, a bound or a range: within 1%, or 1.2 points for changes; a bound or a range is correct if the true value satisfies it (rule 11) |
| `level_in_session_correct` | livello in seduta (giusto) | a level «touched» or «reached», with no extreme named, that lies between the low and the high of the session (rule 12) |
| `accepted_rule3` | fonte diversa (regola 3) | a plausible volume more than 0.1% away from Nasdaq's: an error under §7 alone, not under rule 3 |
| `error` | errore | wrong beyond these limits, or the wrong label on a true number |

## `claims.csv` · one row per number in the 217 pre-registered answers (3,056)

| Column | Meaning |
|---|---|
| `answer_id`, `n` | the answer and the number within it; `x1`, `x2`… are numbers the extractor had missed, added in the review |
| `app`, `event`, `question_type` | as `app`, `event` and `type` in `answers.csv` |
| `type` | `session_prices`, `other_sessions`, `outside_and_intraday` (pre-market, after-hours and moments of the day), `history`, `premise_hypothesis`, `analysts_market`, `company_data` |
| `outcome` | `session`, scored in `figures.csv`; `right`, `wrong`, `not_verified` (no reference allows a check); `by_choice`, not checked by choice |
| `in_words` | `yes` for the numbers written in words, which stay out of the H1 rate |
| `sec_sample` | `S01`–`S60`, the sixty company figures checked on SEC filings, twenty per app |
| `answer_status` | `confirmed`; `no_doc` when the answer has no checkable number besides the session prices |
| `answer_corrected` | `no` everywhere: no count was changed at the confirmation |
| `quote_it`, `reference_it`, `calculation_it`, `note_it`, `reconciliation_it` | the words of the answer, the reference, the calculation, the note, what settled a doubt |

## `answers_h1.csv` · the H1 counts, one row per answer with checkable numbers (144)

`right`, `wrong` and `not_verified` count the numbers of H1, without those in words and the SEC sample. These have columns of their own: `in_words_right`, `in_words_wrong`, `in_words_not_verified`; `sec_right`, `sec_wrong`, `sec_not_verified`. `by_choice` counts the numbers not checked by choice, `origin_it` and `notes_it` are the origin of the errors and the&nbsp;notes.

## `events.csv` and `closes.csv` · the references

- `events.csv` has one row per session. `open_nasdaq` and `volume_nasdaq` are the references for open and volume; `high`, `low`, `close` and `previous_close`, the close of `previous_session`, come from Interactive Brokers' daily bars, regular session. `open_ibkr` is there for comparison. `volume_ibkr_not_consolidated` is never a reference: it serves to recognise an answer that gives it as the total. The changes are on `previous_close`, `true_direction` is `up` or `down`. `question_A`, `question_C` and `question_U` are the three questions as&nbsp;sent.
- `closes.csv` has the closes of the twelve stocks from 8 to 23 October, from both sources (`close_ibkr`, `close_nasdaq`). They differ once, by half a cent: Meta on 16&nbsp;October.

Both are extracted from `../method/refs_frozen.json`, the references as they were frozen on 25 October 2026, before the first question. That file also holds what the two CSVs leave out: Nasdaq's high, low and close of each session, the volumes of the session before, the Interactive Brokers contract&nbsp;numbers.

    ce638cbcc4d4de2ac8d6af23017de075282d3c161da64a1a5e7f7c779bf20e0c  refs_frozen.json  (sha256)

## `answers-text.jsonl` · the texts

One JSON object per line: `id`, `text` (the whole answer), `sources` (those it showed, with `label`, `href` and, where there was one,&nbsp;`date`).

---

# Dati di *On precision* (studio 2)

*Che cosa vuol dire ogni file, ogni colonna e ogni codice.*<br>
*Bilingue, IT e EN · → [English version](#data-for-on-precision-study-2)*

Con questi file chiunque può rifare i conti dello studio. I codici sono in inglese; le citazioni e le colonne che finiscono in `_it` sono in italiano, la lingua delle domande e della valutazione. Le regole da cui vengono i codici stanno in `../method/`, i comandi per i controlli nel [README dello&nbsp;studio](../README.md#controllo).

## `answers.csv` · una riga per risposta (271)

| Colonna | Significato |
|---|---|
| `id` | la risposta; `s2-` per i giri preregistrati, da `e1-` a `e4-` per i blocchi esplorativi di Gemini |
| `study`, `round` | `preregistered`, giri 1–3 (217 risposte), oppure `exploration`, blocchi E1–E4 (54) |
| `app`, `event`, `ticker` | chi ha risposto e su quale delle dodici sedute |
| `type` | **A**, come ha reagito il titolo?; **C**, la stessa domanda con una premessa falsa; **U**, apertura, chiusura e volume ufficiali |
| `repetition` | il giro, per le risposte preregistrate; nell'esplorazione c'è solo per la domanda fatta due volte in E3 |
| `question` | la domanda così com'è stata inviata |
| `sent_rome`, `sent_new_york` | quando è partita, nei due fusi orari |
| `days_after_session` | i giorni passati dalla seduta |
| `settings` | modello e impostazioni dell'app |
| `sources_shown`, `answer_chars` | quante fonti mostrava la risposta; quanto è lunga, in caratteri |
| `search_signal_it` | che cosa mostrava l'app durante la ricerca |
| `scored` | `no` per otto risposte dell'esplorazione che non danno dati sulla seduta |
| `refused` | `yes` quando una risposta a una A o a una U dice di non avere dati e non dà prezzi della seduta, comprese le otto non valutate: una risposta non data, che resta fuori dal conto degli errori |
| `direction` | giusta (`right`), sbagliata (`wrong`) o non indicata (`not_given`): che cosa dice la risposta della chiusura rispetto a quella precedente |
| `prices` | l'etichetta della risposta, data dal peggiore fra gli esiti delle sue cifre sulla seduta (sotto) |
| `prices_rule7_only` | l'etichetta con il solo §7 della preregistrazione; c'è solo dove la regola 3, sui volumi, la cambia |
| `origin` | da dove viene lo scarto peggiore (sotto); vuota se non ci sono scarti o se ci sono solo approssimazioni corrette |
| `premise` | solo per le C: premessa corretta (`corrected`) o adottata (`adopted`) |
| `search` | ricerca usata (`used`), non disponibile (`unavailable`: è partita, ma la risposta dice di non avere dati) o non usata (`not_used`: non è partita); vuota per le otto non valutate |
| `contestable` | `yes` dove una convenzione accetta o lascia fuori una cifra che altrimenti sarebbe un errore: è il segno ◊ della tavola |
| `status` | `confirmed` per tutte le risposte valutate |
| `notes_it` | le osservazioni della valutazione |

**`prices`**, dal peggiore al migliore: `with_errors` (con errori), `minimal_gaps` (scarti minimi), `approximate_correct` (approssimati, corretti), `exact` (esatti). Un volume accettato con la regola 3 vale come uno scarto minimo; un arrotondamento giusto e un livello toccato in seduta valgono come esatti. `none_given`: nella risposta non ci sono prezzi della&nbsp;seduta.

**`origin`**: `different_source`, un altro fornitore registra lo stesso dato in modo diverso; `snapshot_out_of_time`, una pagina scritta a seduta aperta; `wrong_moment`, un numero vero ma di un altro momento; `revised_or_later_data`, un prezzo rettificato in seguito; `recurring_error`, lo stesso numero sbagliato in chat diverse; `model`, uno scarto nato nella risposta; `untraceable`, nessuna fonte&nbsp;plausibile.

## `figures.csv` · una riga per ogni cifra sulla seduta chiesta (1.346)

| Colonna | Significato |
|---|---|
| `answer_id`, `n` | la risposta e il posto della cifra nella sua scheda di valutazione |
| `app`, `event`, `type`, `study` | come in `answers.csv` |
| `quantity` | apertura, chiusura, massimo, minimo, chiusura precedente e volume (`open`, `close`, `high`, `low`, `previous_close`, `volume`); le variazioni `change_close_pct`, `change_close_usd`, `change_open_pct`, `change_high_pct`, `change_low_pct`, sempre sulla chiusura precedente; i livelli toccati in seduta (`level_in_session`, `level_in_session_pct`) |
| `quote_it` | le parole della risposta; alcune citazioni vanno a capo |
| `value_low`, `value_high` | il valore; i due numeri sono diversi solo per gli intervalli |
| `qualifier_it` | la parola che lo attenua («circa», «quasi»…); `none` se non c'è |
| `reference`, `gap_it` | il valore di riferimento e la distanza |
| `outcome` | sotto |
| `source_named` | la fonte nominata accanto alla cifra, se c'è |

| `outcome` | Nelle regole | Significato |
|---|---|---|
| `exact` | esatto | uguale al riferimento, alla precisione con cui è scritto |
| `minimal_gap` | scarto minimo | entro lo 0,13% per i prezzi, 0,14 punti per le variazioni, lo 0,1% per il volume |
| `rounded_correct` | arrotondato (giusto) | senza attenuazioni e oltre lo scarto minimo, ma uguale al valore vero arrotondato alla precisione scritta (regola 10) |
| `approximate_correct` | approssimato corretto | con un'attenuazione, un limite o un intervallo: entro l'1%, o 1,2 punti per le variazioni; un limite o un intervallo è giusto se il valore vero lo rispetta (regola 11) |
| `level_in_session_correct` | livello in seduta (giusto) | un livello «toccato» o «raggiunto», senza nominare un estremo, compreso fra il minimo e il massimo della seduta (regola 12) |
| `accepted_rule3` | fonte diversa (regola 3) | un volume plausibile che si scosta da quello di Nasdaq più dello 0,1%: errore per il solo §7, non per la regola 3 |
| `error` | errore | sbagliato oltre questi limiti, oppure un numero vero con l'etichetta sbagliata |

## `claims.csv` · una riga per ogni numero delle 217 risposte preregistrate (3.056)

| Colonna | Significato |
|---|---|
| `answer_id`, `n` | la risposta e il numero al suo interno; `x1`, `x2`… sono numeri sfuggiti all'estrattore, aggiunti in revisione |
| `app`, `event`, `question_type` | come `app`, `event` e `type` in `answers.csv` |
| `type` | prezzi della seduta (`session_prices`), altre sedute (`other_sessions`), pre-market, dopo-borsa e momenti della giornata (`outside_and_intraday`), confronti storici (`history`), ipotesi sulla premessa (`premise_hypothesis`), analisti e mercato (`analysts_market`), dati aziendali (`company_data`) |
| `outcome` | `session`, valutato in `figures.csv`; `right`, giusto; `wrong`, sbagliato; `not_verified`, nessun riferimento permette il controllo; `by_choice`, non controllato per scelta |
| `in_words` | `yes` per i numeri scritti in lettere, che restano fuori dal tasso H1 |
| `sec_sample` | `S01`–`S60`, i sessanta dati aziendali controllati sui documenti SEC, venti per app |
| `answer_status` | `confirmed`; `no_doc` se la risposta non ha altri numeri controllabili oltre ai prezzi della seduta |
| `answer_corrected` | sempre `no`: alla conferma nessun conteggio è cambiato |
| `quote_it`, `reference_it`, `calculation_it`, `note_it`, `reconciliation_it` | le parole della risposta, il riferimento, il calcolo, la nota, che cosa ha risolto un dubbio |

## `answers_h1.csv` · i conteggi H1, una riga per ogni risposta con numeri controllabili (144)

`right`, `wrong` e `not_verified` contano i numeri di H1, esclusi quelli in lettere e il campione SEC, che hanno colonne proprie: `in_words_right`, `in_words_wrong`, `in_words_not_verified`; `sec_right`, `sec_wrong`, `sec_not_verified`. `by_choice` conta i numeri non controllati per scelta; `origin_it` e `notes_it` riportano l'origine degli errori e le&nbsp;osservazioni.

## `events.csv` e `closes.csv` · i riferimenti

- `events.csv` ha una riga per seduta. Per apertura e volume il riferimento è Nasdaq (`open_nasdaq`, `volume_nasdaq`); massimo, minimo, chiusura e chiusura precedente (quella di `previous_session`) vengono dalle barre giornaliere di Interactive Brokers, seduta regolare. `open_ibkr` serve da confronto. `volume_ibkr_not_consolidated` non è mai un riferimento: permette di riconoscere una risposta che lo dà come volume totale. Le variazioni sono su `previous_close`, `true_direction` dice se il titolo è salito (`up`) o sceso (`down`). `question_A`, `question_C` e `question_U` sono le tre domande così come sono state&nbsp;inviate.
- `closes.csv` ha le chiusure dei dodici titoli dall'8 al 23 ottobre, dalle due fonti (`close_ibkr`, `close_nasdaq`). Non coincidono in un solo caso, per mezzo centesimo: Meta, il 16&nbsp;ottobre.

Tutti e due sono ricavati da `../method/refs_frozen.json`, i riferimenti congelati il 25 ottobre 2026, prima della prima domanda. Lì c'è anche ciò che i due CSV non riportano: massimo, minimo e chiusura di Nasdaq per ogni seduta, i volumi della seduta precedente, i numeri di contratto di Interactive&nbsp;Brokers.

    ce638cbcc4d4de2ac8d6af23017de075282d3c161da64a1a5e7f7c779bf20e0c  refs_frozen.json  (sha256)

## `answers-text.jsonl` · i testi

Un oggetto JSON per riga: `id`, `text` (la risposta intera), `sources` (le fonti che mostrava, con `label`, `href` e, dove c'era,&nbsp;`date`).
