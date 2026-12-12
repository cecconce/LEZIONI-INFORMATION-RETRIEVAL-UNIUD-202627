# 10 LEZ UNIVERSITA' – Scelta dei termini e thesaurus; l'indice invertito: vocabolario e occorrenze, dimensioni, block addressing, uso per rispondere alle query, costruzione con un trie

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 30/10/2026, videolezione ore 12:33 (circa 1 h 43 min, con una pausa di circa 11 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Fine del preprocessing: **scelta dei termini** e **thesaurus**
2. Perché un indice: **grep** contro indice
3. Perché la matrice non basta: dimensioni, zeri, posizioni mancanti
4. **Indice invertito**: vocabolario e occorrenze (*posting list*)
5. Come si ricavano tf e idf; spazio occupato
6. **Block addressing**
7. Rispondere a una query in tre passi
8. Il **trie** e la costruzione dell'indice

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 30/10)
- Fonti citate dal prof: Croft-Metzler-Strohman cap. 4 (preprocessing); Frakes e Baeza-Yates (Porter); l'esempio dell'indice è quello di Baeza-Yates e Ribeiro-Neto

---

## 1. Ultimi due passi del preprocessing

### Scelta dei termini

Nelle vecchie biblioteche li sceglieva a mano uno specialista. Un sistema degli anni '90, **INQUERY** (gruppo di Bruce Croft), indicizzava solo i **sintagmi nominali** (*information retrieval*, *computer science*). Oggi di solito si indicizzano **tutte le parole, singolarmente**.

### Thesaurus

**L'idea.** Un grafo: i nodi sono termini, gli archi sono relazioni fra termini. Si può costruire mentre si legge la collezione, che va comunque letta.

**Relazioni tipiche.** Sinonimia; termine **più specifico** / **più generale** (*programming languages* / *computer science*); termine genericamente **correlato** (*artificial intelligence* / *machine learning*).

**Come costruirlo in automatico.**
- **Co-occorrenza**: si collegano i termini che compaiono negli stessi documenti. Rozzo, ma utile.
- **Generale/specifico**: se dove c'è A c'è quasi sempre anche B, ma non viceversa, allora B è probabilmente **più generale** di A.

**A cosa serve.** A suggerire termini quando l'utente formula la query, o ad aggiungerli (anche automaticamente) quando la si riformula. In medicina un thesaurus come **MeSH** guida verso la terminologia corretta. L'efficacia non è garantita: le tecniche semplici in genere non bastano.

**In sintesi.** Dei cinque passi la tokenizzazione è obbligatoria, gli altri sono facoltativi. Stop word e stemming sono i primi rimedi quando si vogliono risparmiare risorse.

---

## 2. Grep o indice?

| | **Grep** (leggere tutto a ogni query) | **Indice** |
|---|---|---|
| Velocità | lenta su collezioni grandi | molto veloce |
| Collezione | deve essere accessibile | serve solo l'indice |
| Ideale per | collezioni che cambiano di continuo | collezioni di ogni dimensione, se non troppo dinamiche |

L'indice è una **fotografia** della collezione: sul web, dove le pagine cambiano, può essere non aggiornato.

---

## 3. Perché la matrice non basta

**Quanto è grande il web?** Google dichiarava circa 8 miliardi di pagine nel 2005; le stime successive, fino al 2021, stanno attorno a **40-50 miliardi**.

**Con i numeri.**
- $10^{10}$ documenti × $10^5$ termini × 4 byte: **migliaia di terabyte**.
- Un documento di 5 KB ha circa 1000 parole: su 100 000 colonne almeno il **99%** è zero. Con 1 KB (200 parole) si arriva al **99,8%**.

**Manca un'informazione.** La matrice non dice **in che posizione** compare un termine: non può rispondere alle query con frasi o con vincoli di vicinanza. Resta utile per ragionare (per esempio sull'LSI), non per implementare.

---

## 4. L'indice invertito

**L'idea.** Invertire il punto di vista: non "il documento 1 contiene questi termini", ma "**questo termine compare in questi documenti**". Due parti:
1. **Vocabolario**: i termini indicizzati;
2. **Occorrenze** (*posting list*): dove compare ciascuno.

**Esempio minimo.** Testo: *This is a text. A text has many words. Words are made from letters.* Senza stop word, con posizioni contate in caratteri:

| Termine | Occorrenze |
|---|---|
| letters | 60 |
| made | 50 |
| many | 28 |
| text | 11, 19 |
| words | 33, 40 |

**La struttura vera.**
- Ogni voce del **vocabolario** contiene: termine, numero di documenti che lo contengono, numero totale di occorrenze, puntatore alla lista.
- Ogni elemento della **lista dei documenti** contiene: identificativo del documento, numero di occorrenze in quel documento, puntatore alla lista delle posizioni, puntatore al documento successivo.

*Esempio*: **system** → 10 documenti, 20 occorrenze → documento 345 (3 occorrenze: posizioni 23, 35, 98) → documento 723 → …

**Scelte importanti.**
- **Tutto è ordinato**: il vocabolario alfabeticamente (ricerca binaria, tempo $O(\log t)$), le liste per documento e posizione crescenti.
- **Posizioni in parole**, non in caratteri: servono meno bit e le query di vicinanza sono immediate.
- **Frequenze assolute**, non tf-idf già calcolati. $idf = \log(N/10)$ si ricava con una divisione e un logaritmo; per il tf basta conoscere la frequenza massima nel documento. Gli interi occupano meno dei decimali e, se si aggiunge un documento, non si deve ricalcolare tutto (cambierebbe $N$ e quindi ogni idf).
- **Liste concatenate**: più facili da aggiornare degli array.

---

## 5. Quanto spazio occupa

| Parte | Ordine di grandezza | Esempio su una collezione TREC da 1 GB |
|---|---|---|
| Vocabolario | cresce come $\sqrt{n}$ (legge di Heaps) | circa 5 MB |
| Occorrenze | lineare, $O(n)$ | circa 300-400 MB |

- Il vocabolario è piccolo e **sta in memoria principale**: ottimo, perché ogni query parte da lì. Conviene tenerlo in un file separato.
- In pratica l'indice occupa **circa il 50% della collezione o meno**. È più piccolo del testo perché ogni occorrenza è un numero, non la parola intera.
- Se non si tolgono le stop word e non si fa stemming, dall'indice si potrebbe **ricostruire** la collezione.

---

## 6. Block addressing

**L'idea.** Dividere il testo in **blocchi** e memorizzare solo in quale blocco compare il termine, non la posizione esatta.

*Nell'esempio di prima, con 4 blocchi*: letters → 4; made → 4; many → 2; text → 1, 2; words → 3 (una volta sola: le due occorrenze sono nello stesso blocco).

**Vantaggi.** Puntatori più piccoli (4 blocchi invece di 67 posizioni) e liste più corte. Si può scendere dal 50% a circa il **5%** della collezione.

**Svantaggi.**
- Per le query di frase o vicinanza bisogna **leggere il blocco**, quindi la collezione deve essere accessibile.
- Due termini vicini possono stare a cavallo di due blocchi.
- Con blocchi fissi, un blocco può contenere la fine di un documento e l'inizio del successivo: falsa corrispondenza.

**Blocchi fissi o variabili?** Con un blocco per documento le query AND sono semplici. Però i documenti lunghi corrispondono più spesso, e sono proprio quelli più lenti da scorrere. Con blocchi fissi si cerca un compromesso: più grandi sono, più spazio si risparmia, più tempo serve a leggerli.

---

## 7. Rispondere a una query

1. **Cercare i termini nel vocabolario**, ciascuno per conto suo. Con array ordinato o alberi il tempo è logaritmico; con una tabella hash è costante, ma si perde l'ordine e le ricerche per prefisso diventano difficili.
2. **Recuperare le liste** delle occorrenze.
3. **Combinarle**: unione per OR, intersezione per AND, confronto delle posizioni per frasi e vicinanza. È il passo più costoso.

**Il trucco.** Le liste sono ordinate, quindi si scorrono **in parallelo**. Per un AND si confrontano i due documenti correnti: se sono uguali è un risultato, altrimenti si avanza nella lista con l'identificativo più piccolo. Una sola passata, tempo lineare nella lunghezza delle liste. Conviene eseguire prima gli AND, che accorciano le liste.

**A cosa serve.** Metterci un giorno a costruire l'indice è accettabile, far aspettare 3 secondi l'utente no. Il tempo di risposta cresce **meno che linearmente** con la collezione, circa come la sua radice quadrata.

---

## 8. Costruire l'indice con un trie

**Il trie.** Un albero in cui la parola non sta nella foglia ma nel **cammino** dalla radice: un livello per lettera, più un simbolo di fine parola. *ABBI* e *ABBIA* condividono i primi quattro passi. Cercare una parola di $m$ lettere richiede $m$ passi, **qualunque sia** la dimensione del vocabolario.

**L'algoritmo.**
1. leggere la prossima parola della collezione;
2. cercarla nel trie; se non c'è, aggiungerla con una lista vuota;
3. aggiungere la posizione alla lista (aggiornando i contatori);
4. alla fine, salvare vocabolario e occorrenze in due file.

**Piccolo trucco.** Per aggiungere in fondo a una lista serve un puntatore alla fine. Più elegante: leggere la collezione **dall'ultima parola alla prima** e inserire sempre in testa.

**Complessità.** $O(n)$, con $n$ dimensione della collezione: meno non si può, perché va letta tutta.

**Il problema.** Le occorrenze sono grandi quasi quanto la collezione e a un certo punto **non stanno più in memoria principale**. Affidarsi alla memoria virtuale rallenta tutto. La soluzione è nella prossima lezione.
