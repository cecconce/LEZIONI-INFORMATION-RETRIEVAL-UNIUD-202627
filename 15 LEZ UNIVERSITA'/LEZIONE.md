# 15 LEZ UNIVERSITA' – Metriche di valutazione: precision e recall, curva precision-recall, fallout, F-measure, normalized recall, expected search length, average precision (MAP) e prime idee su GMAP

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 24/11/2026, videolezione ore 16:34 (circa 1 h 40 min, con una pausa di circa 8 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. **Precision** e **recall**: definizioni, esempio delle palline, il *dark matter problem*
2. Limiti: due numeri invece di uno, nessuna attenzione al **ranking**
3. Dalla binary retrieval al **ranked retrieval** (*ad hoc retrieval*)
4. La **curva precision-recall**: costruzione, interpolazione a gradini, media sugli **11 livelli di recall**
5. Confronto fra sistemi con le curve (curve che si incrociano)
6. **Fallout** e **generality factor**
7. Critiche a precision e recall; media aritmetica vs **media armonica**: **F-measure** ed **E-measure**
8. **Normalized recall**
9. **Expected search length**
10. **Average precision** e **MAP**: definizione, formula, area sotto la curva
11. Introduzione a **GMAP** (geometric mean average precision)

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 24/11)
- Su e-learning (Moodle): il foglio Excel del prof sulla curva precision-recall e sull'average precision

---

## Avvisi iniziali

- La registrazione della lezione 14 è risultata **senza audio**: il prof prova a recuperarlo da un'altra registrazione.
- Le slide di questa lezione riportavano per errore il numero 14: è la **15**.

---

## 1. Precision e recall

**L'idea.** Due tentativi ingenui non funzionano:
- contare i **rilevanti recuperati**: basta restituire tutta la collezione per vincere;
- contare i **non rilevanti recuperati** (da minimizzare): basta non restituire niente.

Servono **entrambi** gli aspetti.

**Con i numeri (le palline).** In una scatola ci sono 10 palline nere (quelle da trovare) e 1000 bianche.
- **Alice** prende 9 nere e 12 bianche.
- **Bob** prende 5 nere e 2 bianche.

Chi ha fatto meglio? Dipende: Alice trova quasi tutte le nere (9 su 10), Bob sbaglia meno (5 su 7 sono nere).

**I simboli del prof.**

$$P = \frac{|\text{Rel} \cap \text{Ret}|}{|\text{Ret}|} \qquad R = \frac{|\text{Rel} \cap \text{Ret}|}{|\text{Rel}|}$$

Con la tabella a quattro celle: $a$ = recuperati e rilevanti, $b$ = non recuperati e rilevanti, $c$ = recuperati e non rilevanti, $d$ = né l'uno né l'altro; $n_1$ = rilevanti, $n_2$ = recuperati. Allora $P = a/n_2$ e $R = a/n_1$.

- **Precision**: fra i recuperati, quanti sono rilevanti (non voglio errori).
- **Recall**: fra i rilevanti della collezione, quanti ho recuperato (non voglio perderne).

**Il dark matter problem (Ingwersen).** In teoria sono simmetriche, in pratica no: la precision si calcola guardando solo i recuperati, la recall richiede di sapere **quanti rilevanti ci sono in tutta la collezione**. Su miliardi di documenti è impossibile: come la materia oscura, ci sono rilevanti che non vediamo. Senza saperlo si ottiene solo una **sovrastima** della recall. Una soluzione parziale si vedrà con il *pooling* (lezione 16).

**Con i numeri (confronto fra sistemi).** Su $N$ query: $S_1$ ha $P = 0{,}4$ e $R = 0{,}6$; $S_2$ ha $P = 0{,}6$ e $R = 0{,}5$. $S_2$ migliora la precision ma peggiora la recall: con due misure complementari è facile migliorarne una a spese dell'altra.

**Il limite più grave.** Precision e recall **ignorano il ranking**: due sistemi che recuperano gli stessi documenti in ordine opposto hanno gli stessi valori. Sono nate con i sistemi **booleani**, quando il ranking non c'era.

---

## 2. Ranked retrieval e curva precision-recall

**Ad hoc retrieval.** Lo scenario classico della valutazione: rilevanza **binaria** (rilevante / non rilevante) e retrieval **con ranking**. Diverso dalla *binary retrieval* booleana (recuperato / non recuperato).

**Costruzione per una query.** Scorro il ranking e calcolo $P$ e $R$ considerando i primi 1, 2, 3… documenti.

**Con i numeri.** Supponiamo 4 rilevanti nella collezione e ranking R, R, N, …

| Posizione | Rilevante? | Precision | Recall |
|:-:|:-:|:-:|:-:|
| 1 | sì | $1/1 = 1$ | $1/4 = 0{,}25$ |
| 2 | sì | $2/2 = 1$ | $2/4 = 0{,}5$ |
| 3 | no | $2/3 \approx 0{,}67$ | $2/4 = 0{,}5$ |

- Un documento **non rilevante** lascia ferma la recall e fa scendere la precision: la curva cala.
- Quando la recall arriva a 1, resta a 1 e la precision può solo diminuire.

**Il grafico.** Recall sull'asse $x$, precision sull'asse $y$. Un buon sistema sta verso l'angolo **in alto a destra**.
- Unendo i punti si ottiene una curva **a dente di sega**, instabile: non si usa.
- Si usa la curva **a gradini** (interpolata). Il numero di gradini è pari al numero di documenti rilevanti.

**Osservazione (con il foglio Excel).** Cambiare la rilevanza del **primo** documento stravolge la curva, cambiare quella di un documento in fondo la tocca poco. È una buona proprietà: i primi risultati sono quelli che l'utente vede.

**Media su più query.** Una sola query non basta (un sistema può essere fortunato). Si fa la media delle curve a gradini su **11 livelli di recall** fissi: $0;\ 0{,}1;\ 0{,}2;\ \dots;\ 1$. Per ogni livello si media la precision delle varie curve e poi si uniscono i punti. Funziona anche se le query hanno un numero diverso di rilevanti (curve con un numero diverso di gradini).

**Confrontare due sistemi.**
- Se una curva sta tutta sopra l'altra, è facile.
- Spesso le curve **si incrociano**: una è migliore a bassa recall (ricerca precisa), l'altra ad alta recall.
  - Dominio **medico** o **legale**: conta la recall.
  - **Mobile** o **web**, utente di fretta: conta la precision.

**Un caso reale** (valutazione del 1999, sistemi di Fondazione Ugo Bordoni, AT&T, MIT, Okapi…): le curve sono vicinissime e si incrociano; le differenze fra sistemi sono di solito **piccole**.

**Limite.** La curva **non è un numero**: confrontare i sistemi richiede di guardare i grafici.

---

## 3. Fallout e generality factor

Il prof avverte che le metriche in IR sono **più di 100** (una *tag cloud* di un tutorial ne mostra circa 80). Usa *measure* e *metric* come sinonimi.

**Fallout.** Proporzione dei non rilevanti della collezione che vengono recuperati per errore:

$$F = \frac{|\text{NonRel} \cap \text{Ret}|}{|\text{NonRel}|}$$

- Va **minimizzata** (ideale 0), al contrario di $P$ e $R$; c'è chi propone di usare $1 - F$.
- Vantaggio teorico: dipende meno dal dark matter problem, perché il numero di non rilevanti è enorme e stabile.
- In medicina si usano coppie equivalenti (sensibilità e specificità). In IR si è rimasti con precision e recall soprattutto **per abitudine storica**.

**Generality factor.** Proporzione dei rilevanti nella collezione: $G = |\text{Rel}| / N$.
- Non misura l'efficacia (non dipende da cosa è stato recuperato), dipende solo dalla query.
- Dà un'idea della **difficoltà**: di solito le query facili hanno molti rilevanti.
- Fra $P$, $R$, $F$ e $G$ c'è una relazione: noti tre valori, si ricava il quarto.

---

## 4. Critiche a precision e recall, F-measure ed E-measure

**Critiche.**
1. Dark matter problem: la recall si può solo stimare.
2. Migliorare l'una peggiora l'altra: bisogna sapere che cosa preferisce l'utente.
3. Uno studio di due ricercatori australiani (nomi: trascrizione incerta) ha trovato che il legame fra precision/recall e **soddisfazione dell'utente** non è chiaro.
4. Rilevanza solo **binaria**.
5. Sono **due numeri**, non uno.

**Perché non la media aritmetica.** È facile da imbrogliare: restituendo **tutta la collezione** si ha $R = 1$, $P \approx 0$ e media $\approx 0{,}5$; restituendo **un solo** documento rilevante si ha $P = 1$, $R \approx 0$ e di nuovo media $\approx 0{,}5$.

**Media armonica.** Sta più vicina al **più piccolo** dei due valori: la media armonica di 0 e 1 è vicina a 0.

$$F_1 = \frac{2}{\frac{1}{R} + \frac{1}{P}} = \frac{2PR}{P + R}$$

- Si chiama **F-measure** o **F1**; si usa anche in classificazione.
- Attenzione: non c'entra niente con il **fallout**, anche se la lettera è la stessa.

**E-measure.** Variante con due modifiche: è $1 -$ (una F pesata) e ha un **parametro** $b$ che sposta il peso fra precision e recall (media armonica pesata). Il prof non ricorda perché sia stato messo il "$1 -$".

Anche la F-measure ignora il ranking, e infatti in IR è poco usata.

---

## 5. Normalized recall

**L'idea.** Si immagina di ordinare **tutta** la collezione. Sull'asse $x$ la posizione nel ranking, sull'asse $y$ la recall raggiunta fino a quella posizione: ogni documento rilevante è un **gradino** in su, alto $1/|\text{Rel}|$.

- **Caso migliore**: tutti i rilevanti in testa, i gradini salgono subito.
- **Caso peggiore**: tutti i rilevanti in fondo.
- **Caso reale**: una curva in mezzo.

**Come diventa un numero.** Si misura l'**area** fra la curva reale e quella ideale: più è piccola, meglio è. Esiste anche una *normalized precision*, più complicata, che il prof non tratta.

**A cosa serve.** Poco usata, ma introduce l'idea di misurare un'**area**, che ritorna nell'average precision.

---

## 6. Expected search length

**L'idea.** Quanti documenti devo scorrere per trovarne $n$ rilevanti? Non è un singolo numero ma una **funzione** di $n$.

**Con i numeri.** In un ranking di 25 posizioni: per 1 rilevante basta leggere 1 documento, per 2 ne bastano 2, per 3 ne servono 4, per 5 bisogna arrivare alla posizione 25.

**Perché "expected".**
- Si può mediare su più query e prevedere quanto leggerà l'utente con una query nuova.
- Funziona anche con un ranking **parziale**: se il sistema restituisce gruppi di 5 documenti equivalenti (come una griglia di immagini), si calcola il numero **atteso** di documenti da leggere con un ordine casuale dentro il gruppo.

Idea interessante, ma non usata.

---

## 7. Average precision e MAP

**L'idea.** È **la** metrica dell'IR, lo standard di fatto.
- **AP (average precision)**: un valore per **una** query.
- **MAP (mean average precision)**: la media delle AP su più query.

C'è un acceso dibattito su quale nome usare.

**Come si calcola per una query.**
1. Calcolo la precision a ogni posizione del ranking.
2. Tengo solo le precision nelle posizioni dove c'è un documento **rilevante**.
3. Le sommo e divido per il **numero totale di rilevanti nella collezione** (non per quelli recuperati).

**Con i numeri.** Ranking R, R, N, R e 4 rilevanti nella collezione, di cui solo 3 recuperati. Precision nelle posizioni rilevanti: $1$, $1$, $3/4$. Il quarto rilevante non è recuperato e conta $0$:

$$AP = \frac{1 + 1 + 0{,}75 + 0}{4} \approx 0{,}69$$

(esempio costruito per questi appunti, sulla base della procedura del prof)

**I simboli del prof.** Con cutoff $k$ (si guardano solo le prime $k$ posizioni):

$$AP_k(q) = \frac{1}{|\text{Rel}_q|} \sum_{i=1}^{k} P@i \cdot \text{rel}(i), \qquad \text{rel}(i) \in \{0, 1\}$$

$$MAP = \frac{1}{n} \sum_{j=1}^{n} AP(q_j)$$

- Dividere per $k$ invece che per $|\text{Rel}_q|$ è un errore commesso nei primi anni: così un sistema che recupera meno rilevanti non viene penalizzato.
- Le query si chiamano anche **topic**.

**Proprietà.**
- Cresce se recupero un rilevante in più o lo sposto più in alto; cala se ci sono rilevanti non recuperati.
- È l'**area sotto la curva precision-recall** a gradini: le precision che si mediano sono le altezze dei gradini.
- Vale fra 0 e 1.
- **Non** è la media delle precision agli 11 livelli di recall.

Esiste anche una *interpolated MAP*, che non si usa.

---

## 8. Verso GMAP

**Il problema.** Con la MAP passare da $0{,}1$ a $0{,}2$ su una query vale quanto passare da $0{,}5$ a $0{,}6$ su un'altra: entrambi aggiungono $0{,}1$. Ma il primo è un miglioramento del **100%**, il secondo del **20%**. E una query con AP bassa è probabilmente **difficile**: migliorare lì può contare di più.

**La proposta (Robertson, con Chris Buckley).** Mediare le AP delle query con la **media geometrica** invece che con quella aritmetica: **GMAP**. Per una singola query l'AP si calcola come prima. È nata in un contesto di ricerca sulle query difficili (vedi lezione 16).

I dettagli matematici sono rimandati alla lezione successiva.

---

## Extra proposti dal prof

Il prof ha proposto alcuni temi per l'extra activity:
- crowdsourcing (tema generale);
- uso dei **LLM come giudici** di rilevanza (articolo, e una bozza di libro di Laura Dietz, nome: trascrizione incerta);
- validità della valutazione;
- survey sui sistemi di IR per domini specifici;
- **PyTerrier** (Terrier in Python);
- un'intervista a Damiano Spina sull'impossibilità di evitare le risposte AI in cima ai risultati (da sola troppo breve, va ampliata);
- l'articolo citato sul rapporto fra precision/recall e soddisfazione dell'utente.

---

## In sintesi

Precision e recall sono il punto di partenza, ma soffrono del dark matter problem e ignorano il ranking. La curva precision-recall tiene conto del ranking ma non è un numero; l'average precision la riassume in un unico valore (l'area sotto la curva) ed è oggi lo standard. Prossimo passo: GMAP, poi metriche con rilevanza non binaria.
