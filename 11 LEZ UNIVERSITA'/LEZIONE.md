# 11 LEZ UNIVERSITA' – Fine dell'indice invertito (indici parziali e fusione, aggiornamento, compressione, codice di Huffman, delta); riformulazione della query: relevance feedback, formula di Rocchio, local context analysis

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 03/11/2026, videolezione ore 16:34 (circa 1 h 35 min, con una pausa di circa 10 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Costruire l'indice quando la memoria non basta: **indici parziali** e fusione
2. Aggiornare l'indice
3. **Compressione**: perché oggi conviene e che cosa comprimere
4. **Codice di Huffman** sulle parole
5. Compressione delle occorrenze con le **differenze** (delta)
6. Alternative all'indice invertito e ricerca di stringhe
7. **Riformulazione** della query: manuale, semiautomatica, automatica
8. **Relevance feedback** nel modello vettoriale, **cluster hypothesis**, formula di **Rocchio** e varianti
9. Come valutare il feedback: la **residual collection**
10. **Local context analysis**

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 03/11)
- Fonti citate dal prof: *Modern Information Retrieval* cap. 9 (inizio); Witten, Moffat e Bell (compressione); Büttcher, Clarke e Cormack (dettagli di implementazione degli indici)

---

## 1. Indici parziali e fusione

**L'idea.** L'algoritmo della lezione 10 è giusto in teoria, ma le occorrenze riempiono la memoria. Allora:
1. si costruisce l'indice finché la memoria è piena;
2. si salva su disco l'**indice parziale** $I_1$ e si libera la memoria dalle occorrenze (il vocabolario, piccolo, resta);
3. si continua con $I_2$, $I_3$, …;
4. alla fine si **fondono a coppie**: $I_1 + I_2 \to I_{1\text{-}2}$, $I_3 + I_4 \to I_{3\text{-}4}$, poi di nuovo, fino a un solo indice.

Fondere è facile: per ogni termine si attacca la lista del secondo indice in coda a quella del primo, scrivendo direttamente su disco.

**I simboli del prof.** $n$ = dimensione della collezione, $M$ = memoria principale.
- Indici parziali: circa $n/M$. Livelli di fusione: $\log_2 (n/M)$.
- Costo totale: $O\!\left(n \log_2 \dfrac{n}{M}\right)$.

**Con i numeri** (esempio mio): una collezione 8 volte più grande della memoria dà 8 indici parziali e $\log_2 8 = 3$ livelli di fusione.

**Aggiornare l'indice.**
- **Documenti nuovi**: si indicizzano a parte e si fonde il nuovo indice parziale con il vecchio. Aggiornare i contatori è una somma, perché si memorizzano frequenze assolute.
- **Documenti cancellati**: si tolgono le loro voci dalle liste.
- **Documenti modificati**: cancellazione più inserimento.

---

## 2. La compressione

**L'idea.** Fino agli anni '90 comprimere faceva risparmiare spazio ma costava troppo tempo. Poi algoritmi e processori sono migliorati, e si è scoperto che si guadagna **anche tempo**: la parte lenta è trasferire i dati dal disco alla memoria, e i dati compressi sono meno.

| Che cosa | Conviene? | Come |
|---|---|---|
| **Collezione** | sì, è la parte più grande | codice di Huffman sulle parole |
| **Vocabolario** | no, è già piccolo | anzi cresce un po': vi si aggiunge la colonna dei codici |
| **Occorrenze** | sì, sono grandi quasi quanto la collezione | differenze e codici corti |

**Cercare senza decomprimere.** Se il vocabolario contiene il codice di ogni parola, si può cercare direttamente **il codice** nel blocco compresso. L'utente continua a scrivere la parola normale: la corrispondenza la fa il vocabolario.

---

## 3. Il codice di Huffman sulle parole

**L'idea.** Per la legge di Zipf poche parole sono frequentissime e molte sono rare. Si dà un codice **corto** alle frequenti e uno **lungo** alle rare: il codice lungo costa, ma si usa poco. Si lavora sulle parole e non sulle lettere perché la loro distribuzione è molto più sbilanciata, e perché le frequenze sono già nel vocabolario.

**L'algoritmo.**
1. mettere i simboli come foglie, ordinati per frequenza crescente;
2. unire i **due nodi con frequenza minore** in un nodo padre, con frequenza pari alla somma;
3. ripetere fino a un solo nodo;
4. etichettare i rami con 0 (sinistra) e 1 (destra): il codice è il cammino **dalla radice alla foglia**.

**Con i numeri.** Frequenze: B 2, E 2, A 3, C 5, D 6.
- B + E = 4; (BE) + A = 7; C + D = 11; totale 18.

| Simbolo | Frequenza | Codice | Costo (frequenza × lunghezza) |
|---|---|---|---|
| A | 3 | 01 | 6 |
| B | 2 | 000 | 6 |
| C | 5 | 10 | 10 |
| D | 6 | 11 | 12 |
| E | 2 | 001 | 6 |

Costo totale **40 bit**. Con un codice a lunghezza fissa di 3 bit servirebbero $18 \cdot 3 = 54$ bit.

**Proprietà chiave.** Nessun codice è **prefisso** di un altro: leggendo la sequenza si sa sempre dove finisce un simbolo. *Esempio*: 01000 si legge solo come A, B.

---

## 4. Comprimere le occorrenze

**Le differenze (delta).** Invece delle posizioni assolute si memorizza la **distanza dalla precedente**.

*Esempio*: *system* nel documento 345, posizioni 23, 35, 98 → 23, **12**, **63**. Per tornare indietro basta sommare, e le liste si scorrono comunque in ordine. Lo stesso vale per gli identificativi dei documenti: 345, 723 → 345, 378.

**Perché funziona.**
1. Numeri più piccoli, quindi meno bit.
2. I termini frequenti hanno le liste più lunghe, ma anche le **differenze più piccole**: si risparmia proprio dove serve.
3. Le differenze piccole sono le più comuni, quindi si può assegnare loro un **codice più corto**. Per questa distribuzione il codice di **Golomb** è un po' meglio di Huffman.

**Con i numeri.** Su una collezione di 2 GB l'indice scende sotto il **7%** della collezione.

---

## 5. Alternative e ricerca di stringhe

- **Suffix tree / suffix array** e tecniche basate su hashing: studiate, ma nei sistemi reali si usa l'**indice invertito**.
- Cercare una stringa in un blocco: il metodo ingenuo è circa quadratico; **Knuth-Morris-Pratt** e **Boyer-Moore** lavorano in tempo $O(n)$.

---

## 6. Riformulare la query

**L'idea.** Modificare la query aggiungendo, togliendo o sostituendo termini, oppure cambiandone i pesi.

| Tipo | Chi lavora |
|---|---|
| **Manuale** | solo l'utente |
| **Semiautomatica** (*interactive query expansion*) | il sistema suggerisce, l'utente sceglie |
| **Automatica** | il sistema cambia la query da solo, spesso senza mostrarla |

La semiautomatica ha un pregio (solo l'utente conosce il proprio bisogno) e un difetto (troppi suggerimenti sono ingestibili).

**Il messaggio del prof.** Sulla riformulazione si è lavorato moltissimo. Le idee ingenue di solito **non funzionano**; quelle che funzionano sono complicate.

Tecniche: relevance feedback, **local context analysis**, **local analysis** e **global analysis** (le ultime due nella lezione 12).

---

## 7. Relevance feedback e formula di Rocchio

**L'idea.** Nello spazio vettoriale i documenti rilevanti tendono a stare **vicini fra loro**, mentre i non rilevanti sono sparsi ovunque. Dopo il feedback si sposta il vettore della query $\vec q$ verso la zona dei rilevanti, ottenendo $\vec q\,'$.

**Cluster hypothesis** (van Rijsbergen, anni '70): documenti strettamente associati tendono a essere rilevanti per le stesse richieste. Se i rilevanti formano **due gruppi lontani**, spostare la query verso il centro comune la porta in un punto vuoto, e il metodo fallisce.

**I simboli del prof.** $D_r$ = documenti giudicati rilevanti, $D_n$ = giudicati non rilevanti.

**Rocchio:**
$$\vec q\,' = \alpha\, \vec q + \frac{\beta}{|D_r|} \sum_{\vec d \in D_r} \vec d \;-\; \frac{\gamma}{|D_n|} \sum_{\vec d \in D_n} \vec d$$

- secondo termine: ci si avvicina al **centroide** dei rilevanti;
- terzo termine: ci si allontana dai non rilevanti. Conta meno, perché sono sparsi e il loro centroide significa poco.

**Ide:** come Rocchio, ma **senza dividere** per il numero di documenti: più rilevanti ci sono, più forte è lo spostamento.

**Ide dec-hi:** ci si allontana solo dal **primo** non rilevante in classifica, cioè dall'errore più grave del sistema.

**In pratica.** Le tre formule hanno efficacia simile e migliorano la query. Parametri tutti a 1, oppure $\beta > \gamma$, anche $\gamma = 0$ (solo feedback positivo).

**Confronto con il BIM.** Il BIM usa il feedback per cambiare le probabilità, ma non **aggiunge termini** alla query; per questo è un po' meno efficace (esistono estensioni che lo fanno).

---

## 8. Valutare il feedback senza imbrogliare

**Il problema.** Se confronto $q$ e $q'$, la seconda sembra spettacolare: porta in cima i documenti che l'utente ha **appena detto** essere rilevanti. Il lavoro però l'ha fatto l'utente.

**La soluzione.** Si confrontano le due query sulla **residual collection**, cioè la collezione **senza** i documenti già giudicati. I valori assoluti risultano più bassi del vero, ma il confronto è corretto.

**Curiosità.** Il feedback è ancora più naturale nei **recommender system** (o *information filtering*): lì il bisogno è quasi fisso e cambiano i documenti. Spotify e Netflix aggiornano il profilo anche con segnali impliciti, come ascoltare un brano fino in fondo.

---

## 9. Local context analysis

**L'idea.** "Locale" significa che si lavora solo sui **documenti recuperati**. Non si assume che siano rilevanti (come nello pseudo-relevance feedback), ma che contengano **buoni concetti** da aggiungere. I concetti sono sintagmi nominali.

**I quattro passi.**
1. dividere i primi documenti recuperati in **passaggi** di lunghezza fissa (circa 300 parole);
2. ordinare i passaggi per similarità con la query e tenere i migliori;
3. estrarre i **concetti** e ordinarli per similarità con l'intera query;
4. aggiungere i primi $m$ alla query con **pesi decrescenti** (da quasi 1 in giù); i termini originali restano con peso **2**.

**Funziona?** Di solito sì, ma ha molti parametri (lunghezza dei passaggi, quanti documenti, quanti concetti) che dipendono dalla collezione e vanno regolati ogni volta.

---

## Avvisi del prof

- La settimana successiva (9-13 novembre) non c'è lezione; resta quella di venerdì 6.
- Idee per gli *extra*: misurare quanto tempo serve a indicizzare una collezione con una libreria esistente; altre tecniche di compressione e di implementazione dell'indice.
