# 13 LEZ UNIVERSITA' – Naive Bayes con smoothing di Laplace; clustering: algoritmi gerarchici (single link, complete link, group average), algoritmi euristici (Rocchio, K-means); la multi-cluster hypothesis

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 17/11/2026, videolezione ore 16:33 (circa 1 h 43 min, con una pausa di circa 13 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. **Smoothing di Laplace** nel classificatore Naive Bayes
2. **Clustering**: definizione, differenza dalla classificazione, usi nell'IR
3. Clustering **gerarchico agglomerativo** (HAC)
4. **Single link**, **complete link**, **group average**
5. Il problema della complessità
6. Algoritmi euristici: **one-pass**, **Rocchio**, **K-means**
7. La **multi-cluster hypothesis**: un esempio di piccola ricerca
8. Come funzionano gli *extra*

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 17/11)
- Nelle slide del prof: link a una demo interattiva di K-means e a un video di Victor Lavrenko

---

## 1. Lo smoothing di Laplace

**Richiamo.** Naive Bayes mette il documento nella classe con $P(C) \prod P(k_i \mid C)$ più alto. Un solo termine mai visto in una classe azzera tutto il prodotto (lezione 12).

**La soluzione (*add-one smoothing*).** Si regala un'occorrenza di ogni termine a ogni classe:

$$P(k_i \mid C) = \frac{\text{occorrenze di } k_i \text{ in } C + 1}{\text{occorrenze totali in } C + |V|}$$

$|V|$ = numero di termini del vocabolario: sommando 1 al numeratore per ogni termine, il totale deve crescere di $|V|$ perché le probabilità sommino ancora a 1.

**Con i numeri.** Nell'esempio Disney, Paperino passa da $0{,}3$ e $0$ a circa $0{,}2$ (Paperopoli) e $0{,}05$ (Topolinia). La storia con Pippo, Pluto, Gambadilegno e Paperino ora va correttamente a **Topolinia**: il valore piccolo la penalizza, ma non la cancella.

**Collegamenti.** È la stessa idea dei language model, e il BIM è un parente stretto: le due classi sono "rilevante" e "non rilevante". Oggi per classificare si usano metodi più efficaci: prima le **support vector machine**, ora il **deep learning**.

---

## 2. Il clustering

**L'idea.** Raggruppare elementi simili. Basta avere un insieme di oggetti e una misura di **similarità** (o distanza) fra loro.

| | **Classificazione** | **Clustering** |
|---|---|---|
| Classi | date in anticipo | **emergono** dal processo |
| Apprendimento | supervisionato | non supervisionato |

Si possono raggruppare anche i gruppi, ottenendo una gerarchia: più si sale, meno simili sono gli elementi nello stesso gruppo. Il **centroide** di un cluster è la media delle coordinate dei suoi elementi.

**A cosa serve nell'IR.**
- **Documenti**: confrontare la query con i centroidi invece che con ogni documento; navigare la collezione (*Scatter/Gather*); raggruppare i risultati (*Credino*).
- **Termini**: espandere la query.
- **Query**: trattare allo stesso modo richieste simili.

---

## 3. Clustering gerarchico agglomerativo (HAC)

**L'algoritmo.**
1. ogni elemento è un cluster da solo;
2. si uniscono i **due cluster più simili**;
3. si ripete finché ne resta uno.

Si ottiene un **albero**: foglie in basso, l'intera collezione alla radice. La similarità **diminuisce** salendo. **Tagliando** l'albero al livello di similarità voluto si ottengono i cluster. Esiste anche la versione dall'alto in basso (*top-down*), meno usata.

**Come si misura la similarità fra due cluster?** È l'unica differenza fra i tre algoritmi.

| Algoritmo | Similarità fra cluster | Cluster ottenuti |
|---|---|---|
| **Single link** | quella dei due elementi **più** simili (massimo) | lunghi e sparsi, "a catena" |
| **Complete link** | quella dei due elementi **meno** simili (minimo) | compatti |
| **Group average** | una media (per esempio fra i centroidi) | via di mezzo |

Nell'IR il single link di solito è la scelta peggiore; il complete link dà risultati migliori.

**Con i numeri.** Sei elementi, da A a F. La coppia più simile è A-F (0,9): primo cluster {A, F} in entrambi i casi. Ora serve la similarità fra {A, F} e B, conoscendo quelle di A-B e F-B, che sono 0,8 e 0,3:
- single link: massimo → **0,8**, quindi B sarà presto unito a {A, F};
- complete link: minimo → **0,3**; la coppia successiva diventa B-D (0,7).

Stessi dati, alberi **diversi**. Nel single link, tagliando a 0,7 restano {A, F, E, B}, {C}, {D}; tagliando a 0,4 c'è un solo cluster.

**In pratica.** Si usa la matrice delle similarità: a ogni passo si cerca il massimo, si eliminano le due righe e colonne e se ne aggiunge una per il nuovo cluster.

---

## 4. Il problema della complessità

Solo per calcolare le similarità fra tutte le coppie servono $O(n^2)$ operazioni.

**Con i numeri.** $n = 10^{10}$ documenti → $10^{20}$ coppie. A un nanosecondo l'una sono $10^{11}$ secondi: **migliaia di anni**, e il clustering non è ancora cominciato. Una sola passata, $O(n)$, richiederebbe **10 secondi**.

Gli algoritmi esatti vanno bene per insiemi piccoli (documenti recuperati, termini), non per l'intera collezione.

---

## 5. Algoritmi euristici

### One-pass

Si prende un documento alla volta: se è abbastanza simile a un cluster esistente ci entra, altrimenti ne crea uno nuovo. Conviene confrontarlo solo con i **centroidi**.

**Difetti.** Dipende dall'**ordine** dei documenti e dalla **soglia**: se è sbagliata si finisce con un solo cluster enorme o con un cluster per documento (e allora si torna a $O(n^2)$). Si può rimediare dividendo i cluster troppo grandi e unendo quelli troppo piccoli.

### Rocchio

Si basa sulla **densità**: se un documento non ancora assegnato ha abbastanza vicini, diventa il **seme** di un nuovo cluster che comprende anche i vicini.

### K-means

È lo standard di fatto.
1. si scelgono $K$ centroidi (per esempio a caso);
2. ogni elemento va al centroide **più vicino**;
3. si ricalcolano i centroidi veri dei gruppi ottenuti;
4. si ripetono 2 e 3 finché **nulla cambia più**.

Ogni passata è lineare. Se i centroidi iniziali sono scelti male servono più passi; gli spostamenti sono grandi all'inizio e poi sempre più piccoli.

**A cosa serve.** Nell'IR non serve la perfezione: sperimentalmente i cluster approssimati sono spesso buoni quanto quelli esatti.

---

## 6. La multi-cluster hypothesis

**Da dove si parte.** La **cluster hypothesis** dice che i documenti rilevanti per un bisogno stanno nella stessa zona dello spazio. Su di essa si reggono il relevance feedback e Scatter/Gather.

**La domanda del prof (1999, con Stephen Robertson).** È sempre vero? Se la query è ambigua, o chiede "questo **oppure** quello", o se uno stesso concetto ha immagini molto diverse (la *strategia*: due topi in un labirinto, oppure Napoleone), i rilevanti potrebbero formare **più gruppi**. Allora il relevance feedback sposterebbe la query nel vuoto fra i gruppi.

**Come misurarlo.** Si guarda la **distribuzione delle distanze** fra coppie di documenti rilevanti (idea dai grafici di van Rijsbergen).
- Un solo cluster: la curva ha **un picco**.
- Più cluster: **più picchi**, uno per la distanza interna a un gruppo e altri per le distanze fra gruppi.

Le simulazioni (in due dimensioni, con distanza euclidea) lo confermano.

**L'esperimento.** Raccolta di immagini Corel divise in cartelle: il nome della cartella fa da query, le immagini dentro sono le rilevanti.

| Query | Risultato |
|---|---|
| *sunsets* | un solo cluster, come previsto |
| *cars* | un solo cluster, coda un po' più lunga |
| *sunsets OR cars* | un solo cluster: **contro le attese** |
| *couples* | qualche piccola irregolarità |
| *Italy* | il segnale più forte di più gruppi |

**Conclusione.** Solo indizi, nessuna prova; due dimensioni e distanza euclidea sono semplificazioni forti. Conta soprattutto il **metodo**: idea → simulazione → esperimento.

---

## Esercizi proposti dal prof (da fare)

1. Rifare con lo smoothing di Laplace l'altro esempio problematico, cioè il documento che contiene un personaggio **mai visto** in nessuna delle due classi, e verificare a quale classe viene assegnato.

---

## Avvisi del prof

**Come si fa un *extra*.** Si propone un argomento al prof → si aspetta la sua conferma **per email** → si manda una scaletta di una pagina → si manda una bozza delle slide → si concorda la data → si fa una presentazione di circa **20 minuti**.

**Idee nuove**: ricerca per il fact checking ("relevance is not enough"), ricerca in domini specifici, librerie per la classificazione, DBSCAN / HDBSCAN, ricerca nelle email, LLM e futuro dei motori di ricerca.

**Prossimi passi**: tre lezioni sulla valutazione, poi la parte sul web.
