# 07 LEZ UNIVERSITA' – Fine del modello vettoriale (tf-idf, esempio completo, pregi e limiti); teorema di Bayes; il modello probabilistico (Probability Ranking Principle, derivazione della formula, stima iniziale delle probabilità)

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 20/10/2026, videolezione ore 16:34 (circa 1 h 44 min, con una pausa di circa 10 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. I due criteri per i pesi e la formula **tf-idf**
2. Esempio completo con la collezione gold / silver / truck
3. Modello vettoriale: pregi, limiti, **curse of dimensionality**, legame con Luhn, perché non si usa la distanza
4. **Teorema di Bayes**: probabilità a priori e a posteriori, l'esempio del test
5. **Modello probabilistico**: l'idea e il **Probability Ranking Principle**
6. Derivazione della formula: odds, Bayes, feature binarie e indipendenti (**BIM**), logaritmo
7. Stima delle probabilità: il momento iniziale e (anticipo) dopo il relevance feedback

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 20/10)
- Fonti citate dal prof: *Modern Information Retrieval* (capitolo sui modelli); libro di Grossman e Frieder (l'esempio dei tre documenti); un libro divulgativo di Hans Christian von Baeyer per la presentazione di Bayes

---

## 1. I pesi tf-idf

**L'idea.** Il peso di un termine in un documento deve crescere se il termine **compare spesso in quel documento**, e calare se il termine **compare in molti documenti** della collezione. *Esempio*: se Java sta in 100 documenti e C++ in 2, trovare C++ è più informativo. Perdere un documento su 100 costa l'1% dei risultati, perderne uno su 2 costa il 50%.

**I simboli del prof.**

$$tf_{i,j} = \frac{freq_{i,j}}{\max_l freq_{l,j}} \qquad idf_i = \log \frac{N}{n_i} \qquad w_{i,j} = tf_{i,j} \cdot idf_i$$

- $freq_{i,j}$ = occorrenze del termine $k_i$ nel documento $d_j$; il massimo è preso sui termini dello stesso documento, quindi il termine più frequente ha $tf = 1$;
- $N$ = numero di documenti della collezione, $n_i$ = documenti che contengono $k_i$;
- **tf** dipende da termine **e** documento; **idf** dipende solo dal termine;
- il **logaritmo** (proposto da Karen Spärck Jones negli anni '70) addolcisce la crescita dell'idf: sperimentalmente funziona meglio.

**Per la query** si usa una versione "smussata", per ragioni solo pratiche: $w_{i,q} = (0{,}5 + 0{,}5\, tf_{i,q}) \cdot idf_i$. Anche un termine assente dalla query parte da 0,5 e non da 0.

**A cosa serve.** Il calcolo è del tutto automatico: basta contare.

---

## 2. Esempio completo

Collezione: $d_1$ *shipment of gold damaged in a fire*; $d_2$ *delivery of silver arrived in a silver truck*; $d_3$ *shipment of gold arrived in a truck*. Query: **gold silver truck**. $N = 3$.

**idf** (logaritmo in base 10): solo tre valori possibili.

| Il termine compare in | idf | Termini |
|---|---|---|
| 3 documenti | $\log(3/3) = 0$ | a, in, of |
| 2 documenti | $\log(3/2) \approx 0{,}176$ | gold, truck, shipment, arrived |
| 1 documento | $\log(3/1) \approx 0{,}477$ | silver, damaged, fire, delivery |

**tf.** In $d_1$ e $d_3$ ogni termine presente compare una volta: $tf = 1$. In $d_2$ *silver* compare due volte, quindi ha $tf = 1$ e tutti gli altri $tf = 0{,}5$.

**Similarità (coseno)** con la query smussata:

| Documento | sim |
|---|---|
| $d_2$ | circa 0,8 |
| $d_1$ | circa 0,5 |
| $d_3$ | circa 0,38 |

Ranking: $d_2, d_1, d_3$.

**Che cosa si osserva.**
- *a* ha tf alto, ma l'idf lo porta a **zero**: un termine presente ovunque non conta.
- *silver* ha tf alto (due volte in $d_2$) e idf alto (un solo documento): è il termine più importante, e infatti vince $d_2$.

---

## 3. Bilancio del modello vettoriale

**Pregi.** Rappresentazione più ricca di 0/1; **corrispondenza parziale** e ranking; degrado graduale (il booleano scarta di colpo un documento a cui manca un termine). Già negli esperimenti degli anni '70 risultava migliore del booleano. Gli **embedding** degli LLM sono anch'essi uno spazio vettoriale, dove però le dimensioni non sono termini.

**Limiti.**
- **Indipendenza dei termini**: falsa in teoria, ma non c'è prova che in pratica sia un problema.
- **Curse of dimensionality**: in spazi con moltissime dimensioni la nostra intuizione non vale più. Punti messi a caso tendono ad avere distanze tutte simili e a essere fra loro ortogonali. Anche qui, nessuna conseguenza pratica chiara.
- **Gli operatori logici sono ignorati**: "Java OR C++" e "Java AND C++" danno lo stesso risultato.

**Legame con Luhn.** Il prodotto è grande quando **entrambi** i fattori sono discreti: $10 \cdot 1 = 10$, $1 \cdot 10 = 10$, ma $5 \cdot 5 = 25$. I termini molto frequenti hanno idf basso, quelli rarissimi di solito tf basso: vincono i termini centrali, proprio la zona di massimo potere risolutivo.

**Errore da non fare: usare la distanza fra i vettori.** La query è corta e i documenti sono lunghi. Un documento nella stessa direzione della query può essere lontanissimo, e uno corto quasi ortogonale può essere vicino. Si usa il **coseno** (o il prodotto scalare), non la distanza.

---

## 4. Teorema di Bayes

**L'idea.** La probabilità **a priori** $P(C)$ è ciò che so prima di avere informazioni; la probabilità **a posteriori** $P(C \mid I)$ è la stima aggiornata dopo l'informazione $I$.

$$P(C \mid I) = P(C) \cdot \frac{P(I \mid C)}{P(I)}$$

Il fattore che moltiplica aumenta la probabilità se è maggiore di 1 e la diminuisce se è minore di 1. Attenzione a non scambiare $P(I)$ e $P(C)$: il prof dice che è un errore tipico all'esame.

**Con i numeri: il test.** Si ammala 1 persona su 100: $P(C) = 0{,}01$. Un test è accurato al 99% e risulta positivo. Quanto devo preoccuparmi?
- $P(+ \mid C) \approx 1$;
- $P(+) \approx 2/100$: su 100 persone, una è il malato vero e circa una delle altre 99 è un **falso positivo**;
- $P(C \mid +) \approx 0{,}01 \cdot \dfrac{1}{0{,}02} = 50\%$.

Usando 0,99 al posto di 1 viene 49,5%: il risultato è robusto. Un test "al 99%" lascia quindi solo una probabilità su due, perché la malattia è rara.

---

## 5. Il modello probabilistico: l'idea

Fissata una query $q$, si stima per ogni documento la **probabilità che sia rilevante**, usando tutta l'evidenza disponibile (termini dei documenti, della query, relevance feedback). Poi si ordina.

**Probability Ranking Principle.** Se lo scopo è ordinare i documenti, il meglio che si può fare è ordinarli per **probabilità di rilevanza decrescente**.

**Due conseguenze.**
- Non serve il valore esatto della probabilità: ogni **trasformazione monotona** (quadrato, logaritmo…) dà lo stesso ordine.
- La rilevanza è considerata **binaria**: un documento è rilevante o non lo è. Il ranking ideale mette tutti i rilevanti prima di tutti gli altri.

---

## 6. La derivazione della formula

**Le probabilità in gioco** (metafora dell'urna con tutti i documenti, a query fissata):

| Simbolo | Significato |
|---|---|
| $P(R)$ | pesco a caso un documento ed è rilevante |
| $P(R \mid d_j)$ | dato $d_j$, è rilevante (quella che vorrei) |
| $P(d_j)$ | pesco proprio $d_j$ |
| $P(d_j \mid R)$ | pescando fra i rilevanti, esce $d_j$ |

Le stesse con $\bar R$ (non rilevante), con $P(\bar R) = 1 - P(R)$.

**Passo 1: gli odds.** Si parte dal rapporto

$$sim(d_j, q) = \frac{P(R \mid d_j)}{P(\bar R \mid d_j)}$$

Il prof preferirebbe il nome **retrieval status value**: è un numero per ordinare, non una vera similarità.

**Passo 2: Bayes** sopra e sotto. $P(d_j)$ si semplifica (è lo stesso documento al numeratore e al denominatore). $P(R)/P(\bar R)$ si può togliere perché è uguale per tutti i documenti. Resta

$$sim(d_j, q) \sim \frac{P(d_j \mid R)}{P(d_j \mid \bar R)}$$

**Passo 3: aprire la scatola nera.** Sapere che $d_{37}$ è rilevante non dice nulla sugli altri documenti, se ogni documento è un blocco unico. Lo si rappresenta allora con le sue **feature** (i termini), con due ipotesi:
- feature **binarie**: il termine c'è o non c'è;
- feature **indipendenti**: la presenza di una non cambia la probabilità delle altre. Serve a evitare la lunga catena di probabilità condizionate e a scrivere un semplice prodotto.

Da qui il nome **BIM**, *Binary Independence Model*. Ora il feedback su un documento aiuta anche gli altri, perché hanno termini in comune.

**Passo 4: solo i termini della query.** Per i termini fuori dalla query si assume la stessa probabilità fra rilevanti e non rilevanti: si semplificano. Con qualche passaggio algebrico (separare termini presenti e assenti, moltiplicare e dividere per la stessa quantità) resta un prodotto sui soli termini presenti **sia nella query sia nel documento**.

**Passo 5: il logaritmo.** Moltiplicare tante probabilità piccole è numericamente fragile; il logaritmo è monotono e trasforma il prodotto in somma:

$$sim(d_j, q) \sim \sum_{k_i \in q \cap d_j} \log \frac{P(k_i \mid R)\; P(\bar k_i \mid \bar R)}{P(k_i \mid \bar R)\; P(\bar k_i \mid R)}$$

**Come si legge.** Il valore cresce se il termine è probabile fra i rilevanti e se la sua assenza è probabile fra i non rilevanti; cala nei casi opposti. Sarebbe sensata anche presa così com'è, ma qui è **derivata** da ipotesi esplicite.

---

## 7. Stimare le probabilità

Bastano due probabilità per termine, perché $P(\bar k_i \mid R) = 1 - P(k_i \mid R)$ e lo stesso per $\bar R$. Si stimano in due momenti.

**All'inizio** (c'è solo la query):

$$P(k_i \mid R) = 0{,}5 \qquad P(k_i \mid \bar R) = \frac{n_i}{N}$$

- 0,5 perché non si sa nulla;
- per i non rilevanti si usa l'**intera collezione**: di solito i rilevanti sono molto meno dell'1%, quindi l'approssimazione è buona.

$n_i / N$ sta al denominatore e c'è il logaritmo: in pratica è un'idea molto vicina all'**idf**.

**Dopo il relevance feedback** le stime si correggono: se $k_i$ ricorre nei documenti giudicati rilevanti il suo 0,5 sale, se ricorre nei non rilevanti cresce $P(k_i \mid \bar R)$. Le formule sono nella lezione 08.

**Limite importante.** Nella formula non c'è il **tf**: aggiungerlo sarà il grande miglioramento delle prossime lezioni.

---

## Avvisi del prof

- Nessuna lezione nella settimana dal 9 al 13 novembre; saranno recuperate.
- Idee per gli *extra*: versioni più semantiche del modello vettoriale, curse of dimensionality, un capitolo del libro di Ryen White sull'interazione con i sistemi di ricerca, BM25 per documenti con campi, conversational search, mobile search, segnali cerebrali e rilevanza.
