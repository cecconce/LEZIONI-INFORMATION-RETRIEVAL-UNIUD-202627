# 09 LEZ UNIVERSITA' – BM25; i language model (query likelihood, smoothing, divergenza KL); dal documento all'indice: tokenizzazione, stop word, stemming e algoritmo di Porter

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 27/10/2026, videolezione ore 16:34 (circa 1 h 40 min, con una pausa di circa 9 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. **BM25**: la formula letta pezzo per pezzo
2. **Language model**: che cosa sono e tre modi di usarli
3. **Query likelihood** e **smoothing**
4. Confronto fra distribuzioni con la **divergenza di Kullback-Leibler**
5. Considerazioni finali sui modelli di IR
6. Le cinque fasi di **preprocessing** prima dell'indice
7. **Tokenizzazione**: numeri, trattini, punti, maiuscole
8. Eliminazione delle **stop word**
9. **Stemming** e algoritmo di **Porter**

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 27/10)
- Su e-learning (Moodle): articolo originale sul latent semantic indexing; due pagine sull'algoritmo di Porter (dal libro di Frakes e Baeza-Yates)
- Fonti citate dal prof per i modelli: *Modern Information Retrieval* cap. 3, *Finding Out About* cap. 5, Grossman-Frieder, Croft-Metzler-Strohman, Manning-Raghavan-Schütze

---

## 1. BM25

**L'idea.** BM sta per *best match*; 25 è, più o meno, il numero del tentativo. Lo sviluppò negli anni '90 il gruppo di Stephen Robertson. È il BIM con i due pezzi che gli mancavano: la **frequenza dei termini** (nel documento e nella query) e la **normalizzazione per la lunghezza** del documento.

**I simboli del prof.**

$$sim(d_j, q) \sim \sum_{k_i \in q \cap d_j} \underbrace{\log \frac{P(k_i \mid R)\,P(\bar k_i \mid \bar R)}{P(k_i \mid \bar R)\,P(\bar k_i \mid R)}}_{\text{BIM}} \cdot \underbrace{\frac{(\alpha + 1) f_i}{\gamma + f_i}}_{\text{documento}} \cdot \underbrace{\frac{(\beta + 1)\, qf_i}{\beta + qf_i}}_{\text{query}}$$

$$\gamma = \alpha \left( (1 - b) + b \cdot \frac{dl}{avdl} \right)$$

- $f_i$ = frequenza di $k_i$ nel documento; $qf_i$ = frequenza di $k_i$ nella query;
- $dl$ = lunghezza del documento; $avdl$ = lunghezza media nella collezione;
- valori tipici, trovati sperimentalmente: $\alpha \approx 1{,}2$, $\beta \approx 100$, $b \approx 0{,}75$.

(La formula non si sente dettata per intero: è ricostruita dalla descrizione del prof e dalla forma standard di BM25.)

**Come si legge.**
- **Fattore di frequenza**: cresce con $f_i$ (o $qf_i$), all'inizio quasi linearmente, poi sempre più lentamente, in modo simile a un logaritmo. La seconda occorrenza conta molto, la ventesima quasi nulla.
- **Lunghezza**: $b$ è un cursore fra 0 e 1. Con $b = 0$ si ha $\gamma = \alpha$ e la lunghezza non conta. Con $b > 0$ un documento più lungo della media ha $\gamma$ più grande, che sta al denominatore: la similarità **diminuisce**. Motivo: un documento lungo contiene più facilmente i termini della query per puro caso.

**A cosa serve.** È la **baseline** dell'IR dal 1994: chi propone un modello nuovo deve batterlo, e ancora oggi è difficile anche con le reti neurali. È già implementato in tutte le librerie.

---

## 2. Language model

**L'idea.** Qui non si parla di *large* language model. Un language model è una **distribuzione di probabilità sui termini**. Da ogni documento se ne ricava uno: la probabilità di un termine è la sua frequenza nel documento.

**Con i numeri.** Un documento con *white* 0,2 e *house* 0,19 (e più sotto *USA*, *golf*…) parla evidentemente della Casa Bianca. Il testo originale non si ricostruisce, ma l'argomento si capisce. Dal modello si può anche **generare** testo, estraendo parole a caso secondo quelle probabilità.

**Tre modi di usarlo per ordinare i documenti.**

| Approccio | Che cosa si fa |
|---|---|
| **Query likelihood** | probabilità che il modello del **documento** generi la query |
| **Relevance model** | probabilità che il modello della **query** generi il documento (solo accennato) |
| **Distanza** | si confrontano i due modelli, della query e del documento |

---

## 3. Query likelihood e smoothing

**I simboli del prof.** Con la solita ipotesi di indipendenza:

$$P(q \mid d) = \prod_i P(q_i \mid d) \quad\longrightarrow\quad \sum_i \log P(q_i \mid d), \qquad P(q_i \mid d) = \frac{freq(q_i, d)}{|d|}$$

**Con i numeri.**
- Query "white house": $0{,}2 \cdot 0{,}19 \approx 0{,}04$.
- *white* compare 10 volte in un documento di 100 parole: $P = 10/100 = 0{,}1$.

**Il problema dello zero.** Query di 10 termini; un documento ne contiene 9, molte volte, ma non *white* (magari usa un sinonimo). Il prodotto è **zero** e il logaritmo va a $-\infty$: il documento finisce in fondo anche se probabilmente è rilevante.

**La soluzione: smoothing.** Si combina la frequenza nel documento con quella nell'intera collezione $C$, vista come un unico lunghissimo documento:

$$P(q_i \mid d) = (1 - \alpha)\, \frac{freq(q_i, d)}{|d|} + \alpha\, \frac{freq(q_i, C)}{|C|}$$

È come regalare a ogni documento qualche occorrenza di ogni termine: nessuna probabilità è più esattamente zero.

**Scelta di $\alpha$.** Costante (smoothing di **Jelinek-Mercer**); dipendente dalla lunghezza della query (più la query è lunga, più è probabile incontrare uno zero); smoothing di **Dirichlet**, che tiene conto anche della lunghezza del documento.

---

## 4. Confrontare due distribuzioni: la divergenza KL

$$KL(P \,\|\, Q) = \sum_x P(x) \log \frac{P(x)}{Q(x)}$$

- Se $P = Q$ ogni rapporto vale 1, ogni logaritmo 0: la divergenza è **zero**.
- Non è una vera distanza, perché **non è simmetrica**.
- Il fattore $P(x)$ fa pesare di più le differenze sui termini **importanti** del documento: sbagliare su un termine centrale è peggio che sbagliare su uno nominato di sfuggita.

I documenti si ordinano per divergenza **crescente**.

---

## 5. Uno sguardo d'insieme sui modelli

- Le idee di partenza sono molto diverse (insiemi, vettori, probabilità, reti), ma alla fine le **differenze di efficacia sono piccole**.
- Nessun modello "capisce" il testo: si elaborano termini, in modo efficiente, sperando di avvicinarsi alla semantica. Funziona sorprendentemente bene.
- In teoria vettoriale e probabilistico ordinano **tutta** la collezione. In pratica si mette una soglia: un numero massimo di documenti, una similarità minima, oppure si scartano quelli senza alcun termine della query.

---

## 6. Dal documento all'indice: il preprocessing

Cinque passi, in parte opzionali: **(1)** tokenizzazione, **(2)** eliminazione delle stop word, **(3)** stemming, **(4)** scelta dei termini da indicizzare, **(5)** costruzione di un thesaurus. I primi tre oggi, gli altri nella lezione 10.

### Tokenizzazione

Trasformare la sequenza di caratteri in parole. Nessuna grande difficoltà, ma molti casi da trattare con attenzione.

| Caso | Problema | Esempio |
|---|---|---|
| **Numeri** | ambigui senza contesto; gli identificativi fanno crescere il vocabolario a ogni documento; le date richiedono ricerche per intervallo | 68 è un anno, un peso, un numero di persone? |
| **Numeri e lettere** | vanno tenuti insieme | B-52 (aereo o cocktail) |
| **Trattini** | lo stesso concetto si scrive in più modi | *case-based reasoning* |
| **Punti** | fine frase, abbreviazioni, decimali, codice | `person.getName` |
| **Maiuscole** | abbassarle tutte fa perdere informazione | *page* e *Page* (Larry); *who*, *Who*, *WHO* |

Ogni scelta ha effetti visibili all'utente. Oggi si tende a **normalizzare poco o nulla**.

### Stop word

**L'idea.** Per il principio di Luhn, le parole presenti in quasi tutti i documenti non discriminano. Attenzione alla definizione: una stop word è frequente in **qualsiasi** collezione di quella lingua. *System* può essere in tutti i documenti di una collezione sull'AI, ma non è una stop word.

**Con i numeri.** Toglierle può ridurre l'indice fino al **40%**: sono le colonne piene di valori non nulli, quelle che occupano spazio.

**Il rischio.** "To be or not to be" e il gruppo "The Who" sono fatti **solo** di stop word.

**Curiosità utile.** Le parole più frequenti di un testo rivelano la lingua (stop word); quelle più frequenti che non sono stop word rivelano l'argomento.

---

## 7. Stemming e algoritmo di Porter

**L'idea.** Ridurre ogni parola alla sua **radice** (*stem*), togliendo il suffisso: *process, processes, processing* → *process*.

**Vantaggi.** Query e documenti si incontrano anche con forme diverse della stessa parola; l'indice è più piccolo, perché più colonne diventano una sola.

**Svantaggi.** Aumenta la **recall** ma in genere riduce la **precision**; se è troppo aggressivo l'utente non capisce perché un documento è stato trovato. In collezioni molto tecniche (legge, medicina) può essere dannoso. I motori per il pubblico spesso non lo usano, o usano un *light stemming* (solo singolare/plurale).

**Tre famiglie di algoritmi.**
1. **Tabella** termine → radice: costosa e da compilare a mano;
2. **Analisi linguistica**: troppo complessa per l'IR;
3. **Regole di riscrittura empiriche**: semplici e le più usate (Lovins, Paice, **Porter**).

**La misura di Porter.** Ogni parola ha la forma

$$[C]\,(VC)^m\,[V]$$

dove $C$ è una **sequenza** di consonanti, $V$ una sequenza di vocali, le parentesi quadre indicano parti facoltative, e *y* è vocale se preceduta da consonante. Il numero $m$ è la **misura**:
- $m = 0$: *tree* (tr-ee), *by*;
- $m = 1$: *trouble* (tr-ou-bl-e);
- $m = 2$: *troubles* (tr-ou-bl-e-s).

**Le regole.** Coppie condizione → azione, organizzate in passi; in ogni passo si applica **una sola** regola. Alcuni esempi:

| Regola | Condizione | Esempio | Controesempio |
|---|---|---|---|
| sses → ss | nessuna | *caresses* → *caress* | |
| ies → i | nessuna | *ponies* → *poni* | |
| s → (nulla) | nessuna | *cats* → *cat* | *caress* resta (regola ss → ss) |
| eed → ee | $m > 0$ | *agreed* → *agree* | *feed* resta |
| ed → (nulla) | la radice contiene una vocale | *plastered* → *plaster* | *bled* resta |
| ing → (nulla) | la radice contiene una vocale | *motoring* → *motor* | *sing* resta |
| consonante doppia → singola | non l, s, z | *hopping* → *hop* | *falling* → *fall* |
| y → i | la radice contiene una vocale | *happy* → *happi* | *sky* resta |

I passi successivi trattano suffissi più lunghi: *relational* → *relate*, *triplicate* → *triplic*, *hopeful* → *hope*, *dependent* → *depend*. La radice **non deve essere una parola vera**: basta che forme imparentate finiscano nella stessa.

**Funziona?** Difficile dirlo in generale: dipende dalla collezione. L'efficienza invece migliora di sicuro.

---

## Avvisi del prof

- Idee per gli *extra*: dense retrieval, learning to rank, BM25F (documenti con campi), il probability ranking principle esteso alle interfacce utente (Norbert Fuhr).
