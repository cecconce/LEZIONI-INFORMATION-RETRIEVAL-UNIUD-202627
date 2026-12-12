# 08 LEZ UNIVERSITA' – Fine del modello probabilistico (stime dopo il relevance feedback, esempio completo, pregi e limiti); evoluzioni del modello vettoriale: pivoted document length normalization, latent semantic indexing, reti neurali

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 23/10/2026, videolezione ore 12:34 (circa 1 h 29 min); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Le stime delle probabilità **dopo il relevance feedback** e la correzione 0,5 / 1
2. **Pseudo-relevance feedback**
3. Esempio completo del BIM: ranking iniziale e due giri di feedback
4. Pregi e limiti del modello probabilistico
5. **Pivoted document length normalization**
6. **Latent semantic indexing** (LSI) e decomposizione ai valori singolari (SVD)
7. Un modello a **rete neurale** e il suo legame con il vettoriale

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 23/10)
- Fonti citate dal prof: *Modern Information Retrieval*, capitolo 3; Grossman e Frieder (l'esempio); articolo *Indexing by Latent Semantic Analysis* (Deerwester, Dumais, Furnas, Landauer e altri)

---

## 1. Stime dopo il relevance feedback

**L'idea.** All'inizio si usano $P(k_i \mid R) = 0{,}5$ e $P(k_i \mid \bar R) = n_i/N$. Quando l'utente giudica alcuni documenti, si contano le presenze del termine fra i giudicati.

**I simboli del prof.**
- $V$ = documenti giudicati dall'utente; $V_r$ = quelli giudicati rilevanti;
- $V_i$ = documenti giudicati che contengono $k_i$; $V_{r,i}$ = giudicati rilevanti che contengono $k_i$.

$$P(k_i \mid R) = \frac{V_{r,i} + 0{,}5}{V_r + 1} \qquad P(k_i \mid \bar R) = \frac{V_i - V_{r,i} + 0{,}5}{V - V_r + 1}$$

**Perché 0,5 e 1.** Se nessun documento giudicato è rilevante (o se lo sono tutti), uno dei denominatori sarebbe zero. Con la correzione, in quel caso la frazione vale $0{,}5/1$.

**Nota.** Si ricalcola ogni volta da tutti i giudizi raccolti: non è un aggiornamento della stima precedente. E si contano i **documenti**, non le occorrenze.

**Pseudo-relevance feedback.** Il sistema finge che i primi documenti trovati siano rilevanti e gli altri no, ristima e riordina, senza chiedere nulla all'utente. Per alcune query migliora i risultati, per altre li peggiora.

---

## 2. Esempio completo

Collezione solita ($d_1$ gold; $d_2$ silver, truck; $d_3$ gold, truck), query **gold silver truck**. L'utente considera rilevanti $d_2$ e $d_3$. Logaritmi in base 10.

**Inizio.**

| Termine | $P(k \mid R)$ | $P(k \mid \bar R) = n_i/N$ |
|---|---|---|
| gold | 1/2 | 2/3 |
| silver | 1/2 | 1/3 |
| truck | 1/2 | 2/3 |

- $sim(d_1) = \log \dfrac{0{,}5 \cdot 1/3}{2/3 \cdot 0{,}5} = \log 0{,}5 \approx -0{,}3$
- $sim(d_2) = +0{,}3 - 0{,}3 = 0$
- $sim(d_3) = -0{,}3 - 0{,}3 = -0{,}6$

Ranking: $d_2, d_1, d_3$. I valori sono negativi: **non sono probabilità**, servono solo a ordinare.

**Primo feedback: $d_2$ rilevante.** $V = V_r = 1$.
- gold (assente da $d_2$): $(0 + 0{,}5)/2 = 0{,}25$, scende;
- silver e truck: $(1 + 0{,}5)/2 = 0{,}75$, salgono;
- tutte le $P(k \mid \bar R) = 0{,}5/1 = 0{,}5$.

Nuovi valori: $d_1 \approx -0{,}48$; $d_2 \approx 0{,}95$; $d_3 = 0$. Ranking: $d_2, d_3, d_1$. Ora $d_3$ supera $d_1$ grazie a *truck*.

**Secondo feedback: anche $d_3$ rilevante, $d_1$ non rilevante.** $V = 3$, $V_r = 2$.

| Termine | $P(k \mid R)$ | $P(k \mid \bar R)$ |
|---|---|---|
| gold | $1{,}5/3 = 1/2$ | $1{,}5/2 = 3/4$ |
| silver | $1{,}5/3 = 1/2$ (vedi nota) | $0{,}5/2 = 1/4$ |
| truck | $2{,}5/3 = 5/6$ | $0{,}5/2 = 1/4$ |

Il ranking resta $d_2, d_3, d_1$, con valori diversi.

*Nota.* A lezione per *silver* fra i rilevanti il prof legge 3/4 e avvisa che le slide di questo passaggio sono confuse. Il valore 1/2 in tabella è quello che si ottiene applicando la formula: da verificare sulle slide corrette.

**La cosa interessante è gold**: le sue probabilità crescono **entrambe**, perché compare in un rilevante ($d_3$) e in un non rilevante ($d_1$). Non è una contraddizione: $P(k \mid R)$ e $P(k \mid \bar R)$ **non sono complementari**; lo sono $P(k \mid R)$ e $P(\bar k \mid R)$.

---

## 3. Bilancio del modello probabilistico (BIM)

**Pregi.** Base matematica solida, con ipotesi esplicite; il **relevance feedback** fa parte del modello; efficacia confrontabile con il vettoriale e migliore del booleano.

**Limiti.** Stima iniziale molto grossolana (0,5); **nessun tf**; ipotesi di indipendenza, falsa ma senza danni dimostrati.

Esistono altri modelli probabilistici (se ne vedranno due: BM25 e language model), quindi è meglio chiamare questo **BIM**. Verso il 1975 i tre modelli classici erano già tutti noti e implementati.

**Le evoluzioni.** Vettoriale → pivoted normalization, LSI, reti neurali (oggi). Probabilistico → BM25, oggi lo standard di fatto, e language model (prossima lezione).

---

## 4. Pivoted document length normalization

**L'idea.** Sperimentalmente i documenti lunghi sono più spesso rilevanti: parlano di più cose. Anche la similarità vettoriale cresce con la lunghezza, ma con una pendenza diversa dalla rilevanza reale:
- documenti **corti**: il modello **sovrastima** la rilevanza;
- documenti **lunghi**: la **sottostima**.

**La soluzione.** Approssimando le due curve con due rette, esse si incrociano in un punto di lunghezza $L_p$, il **pivot**. Si "ruota" la funzione di similarità attorno al pivot: valori un po' più bassi per i corti, un po' più alti per i lunghi. La versione corretta è risultata più efficace.

È il lavoro di dottorato di Amit Singhal (poi a lungo a capo della ricerca di Google) con Gerard Salton, il principale sostenitore del modello vettoriale.

---

## 5. Latent semantic indexing (LSI)

**L'idea.** Sostituire lo spazio con una dimensione per **termine** (centinaia di migliaia) con uno spazio di poche centinaia di dimensioni, che si spera corrispondano a **concetti**.

**La SVD** (*singular value decomposition*). La matrice dell'indice $M$ (documenti × termini) si scompone in tre:

$$M = K \, S \, D^T$$

- $S$ è **diagonale**, con valori **decrescenti** lungo la diagonale;
- $K$ e $D$ contengono gli autovettori di $M M^T$ e $M^T M$.

**L'approssimazione.** Si tengono solo gli $s$ valori più grandi di $S$ e si azzerano gli altri, già vicini a zero. Rimoltiplicando si ottiene $M_s$, che fra le matrici di quel tipo è la **migliore approssimazione** possibile di $M$ (rispetto alla distanza di Frobenius). Ogni documento diventa un vettore di $s$ componenti.

**Con i numeri.** Da circa 100 000 colonne a 100 nell'articolo originale; esperienze successive indicano che 500 è un valore più ragionevole.

**Vantaggi (sperati).**
- **Efficienza**: molte meno colonne. Attenzione però: $M$ è **sparsa** (quasi tutti zeri), mentre la matrice ridotta è **densa**, e questo riduce il guadagno.
- **Semantica**: due **sinonimi**, che prima stavano su due assi diversi, tendono a fondersi; per le parole con più significati (*tiger*: animale, sistema operativo, golfista) lo spazio per concetti dovrebbe essere più adatto. Possono anche nascere concetti nuovi: da *weight* e *height* può emergere un asse "dimensione dell'oggetto".

**Come si usa con una query.**
1. $M M^T$ è una matrice documenti × documenti. L'elemento $(i, j)$ è il prodotto scalare delle righe $i$ e $j$: con pesi 0/1 **conta i termini in comune**. È quindi una matrice di **similarità fra documenti**.
2. Lo stesso vale per $M_s M_s^T$, ma la similarità è calcolata sui concetti.
3. La query si tratta come un documento in più, una riga aggiunta **prima** della scomposizione; la sua riga nel risultato dà la similarità con tutti i documenti. In pratica rifare tutto a ogni query è impossibile: esistono algoritmi efficienti.

**Limiti.** Costo di calcolo, scelta del numero di concetti, vantaggio sul vettoriale classico non del tutto chiaro. Probabilmente è usata come uno dei tanti segnali nei motori reali. L'idea moderna più vicina è il **dense retrieval**: uno spazio denso e semantico, costruito però con reti neurali.

---

## 6. Un modello a rete neurale

**L'idea.** Una curiosità, non usata in pratica in questa forma (le reti neurali nei motori di oggi ci sono, ma diverse). La rete ha tre strati: **termini della query → termini della collezione → documenti**.
- C'è un arco fra il termine $k_a$ e il documento $d_2$ se $k_a$ compare in $d_2$; il peso è il **tf-idf** (leggermente normalizzato).
- Si attivano i termini della query, che attivano i termini corrispondenti, che attivano i documenti. L'intensità dell'attivazione dà il ranking.

Fin qui il risultato è **lo stesso del modello vettoriale**.

**Il colpo di scena: archi bidirezionali.** Un documento attivato può a sua volta attivare gli **altri** termini che contiene, anche se non erano nella query, e questi attivano altri documenti, finché la rete si stabilizza.

*Esempio*: la query contiene $k_a$; si attiva $d_2$, che contiene anche $k_1$; $k_1$ attiva $d_1$. Così si recupera $d_1$ **anche se non contiene nessun termine della query**.

**A cosa serve.** È uno pseudo-relevance feedback che nasce in modo naturale; anche il feedback vero si inserisce facilmente, rafforzando i documenti giudicati rilevanti. Secondo esperimenti preliminari è un po' più efficace del vettoriale.

---

## Esercizi proposti dal prof (da fare)

1. Estendere l'esempio del BIM alla collezione più grande delle slide, con due documenti in più ($d_4$, $d_5$): stessa query, scegliere i rilevanti indicati, stimare le probabilità e calcolare i ranking, a mano o con un piccolo programma.
