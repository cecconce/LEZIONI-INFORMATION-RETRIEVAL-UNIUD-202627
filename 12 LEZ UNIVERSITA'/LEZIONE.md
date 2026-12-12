# 12 LEZ UNIVERSITA' – Riformulazione della query: local analysis (cluster di associazione, metrici, scalari) e global analysis; introduzione alla classificazione e al classificatore Naive Bayes

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 06/11/2026, videolezione ore 12:39 (circa 1 h 24 min, senza pausa); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. A che cosa serve questo corso
2. La matrice $M^T M$: associazione **fra termini**
3. Perché il contesto **locale** batte quello globale
4. **Local analysis**: cluster di associazione, metrici, scalari
5. **Global analysis**: similarity thesaurus e statistical thesaurus
6. **Classificazione**: definizione, varianti, esempi
7. **Naive Bayes**: formula, stime, esempio Paperopoli / Topolinia
8. I due problemi degli zeri

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 06/11)
- Fonte citata dal prof per la riformulazione: *Modern Information Retrieval*, cap. 5

---

## 1. Il senso del corso

Non è un corso su come usare un motore di ricerca, né su come programmarlo. Il titolo giusto, dice il prof, sarebbe "**le idee** dell'information retrieval": concetti, modelli e tecniche, comprese quelle che non hanno funzionato. Finora temi classici da libro; d'ora in poi anche argomenti avanzati e articoli di ricerca.

---

## 2. Due prodotti, due significati

$M$ è la matrice documenti × termini.

| Prodotto | Dimensioni | L'elemento $(i, j)$ dice |
|---|---|---|
| $M M^T$ | documenti × documenti | quanti **termini in comune** hanno due documenti |
| $M^T M$ | termini × termini | in quanti **documenti compaiono insieme** due termini |

**Co-occorrenza.** Sulla diagonale di $M^T M$ (con pesi 0/1) c'è il numero di documenti che contengono il termine, cioè la sua document frequency. Con i tf-idf al posto di 0/1 le co-occorrenze sono pesate per importanza.

**L'ipotesi.** Due termini che compaiono spesso negli stessi documenti sono probabilmente **collegati**: *Java* e *C++*, *Microsoft* e *Office*. Se uno è nella query, l'altro è un buon suggerimento. Tutto automatico.

---

## 3. Locale o globale?

- **Global analysis**: $M^T M$ calcolata sull'**intera collezione**, in fase di indicizzazione.
- **Local analysis**: calcolata solo sui **documenti recuperati** dalla query.

**L'esempio decisivo.** Query: *Java, Eiffel, C++*. Si parla chiaramente di linguaggi di programmazione. Ma sull'intero web *Java* co-occorre anche con *coffee* e *island*, ed *Eiffel* con *Paris*. Guardando i termini uno per uno si suggeriscono parole sbagliate. I documenti recuperati dalla query intera, invece, parlano quasi tutti di programmazione: il contesto locale **disambigua**.

Storicamente si provò prima il globale, che non funzionava, e poi il locale.

---

## 4. Local analysis: tre tipi di cluster

Per ogni termine della query si costruisce un gruppo (*cluster*) di termini collegati, usando solo i documenti recuperati, e si aggiungono alla query quelli con i valori più alti.

### Cluster di associazione

$c_{u,v}$ = co-occorrenze dei termini $k_u$ e $k_v$ nei documenti recuperati.

**Il problema.** I valori più alti li avrebbero le stop word, che co-occorrono con tutto.

**La soluzione: normalizzare.**

$$s_{u,v} = \frac{c_{u,v}}{c_{u,u} + c_{v,v} - c_{u,v}}$$

Il denominatore conta le occorrenze dell'uno **o** dell'altro. Il valore è alto solo se i due termini stanno **soprattutto insieme**.

*Con i numeri* (esempio mio): se $k_u$ è in 10 documenti, $k_v$ in 10 e insieme in 8, si ha $8/12 \approx 0{,}67$. Se invece $k_v$ è una stop word presente in 100 documenti e insieme compaiono in 10, si ha $10/100 = 0{,}1$.

**Efficienza.** Si calcola mentre l'utente aspetta, ma su pochi documenti, e bastano le **righe** dei termini della query.

### Cluster metrici

**L'idea.** Due termini vicini nel testo sono più collegati di uno nell'introduzione e uno nelle conclusioni.

$$c_{u,v} = \sum \frac{1}{r(k_u, k_v)}$$

dove la somma è sulle coppie di occorrenze e $r$ è la distanza in parole (parole in mezzo + 1, quindi almeno 1). Se non compaiono nello stesso documento $r = \infty$ e il contributo è zero.

### Cluster scalari

**L'idea.** Due **sinonimi** spesso non compaiono mai insieme, perché un autore sceglie una forma e tiene quella (*online* / *on-line*). La loro co-occorrenza è zero, ma hanno gli **stessi vicini**.

Si confrontano le **righe** $\vec s_u$ e $\vec s_v$ della matrice con un prodotto scalare: se i due termini co-occorrono con gli stessi altri termini, il valore è alto.

### Risultati

- Tutti e tre migliorano la query.
- I **metrici** sono un po' meglio di quelli di associazione: la vicinanza conta.
- Suggeriscono termini diversi, quindi conviene **combinarli**.
- In pratica si lavora sulle **radici** (stem), non sulle parole.

---

## 5. Global analysis

Con le idee ingenue non funziona. Funziona con due accorgimenti.

**Similarity thesaurus.**
- Si scambiano i ruoli: ogni **documento** è una dimensione e ogni **termine** è un vettore. Un documento fa grossomodo da "concetto". I pesi sono *tf-itf* (*inverse term frequency*).
- Soprattutto, non si cercano i termini simili a **ciascun** termine della query, ma quelli simili al **centroide dell'intera query**. Così *coffee* è vicino a *Java* ma lontano dall'insieme *Java, Eiffel, C++*. È il modo per recuperare il contesto locale.

**Statistical thesaurus.** Serve per i termini **rari**, su cui ci sono pochissimi dati.
1. si raggruppano i **documenti** simili;
2. nei gruppi piccoli e compatti si prendono i termini con **idf alto** (cioè rari);
3. quei termini si considerano collegati fra loro.

Funziona, ma richiede molte soglie da regolare sulla singola collezione.

**Bilancio.** Il lavoro pesante si fa quando si indicizza, non durante la query. Le tecniche globali moderne (anni '90) sono efficaci e si combinano bene con quelle locali.

---

## 6. La classificazione

**L'idea.** Sono date in anticipo delle **classi**; ogni nuovo elemento va assegnato alla classe giusta. È apprendimento **supervisionato**: si impara da un *training set* già classificato da persone (*ground truth*) e si verifica su un *test set*.

**Esempi.** Spam / non spam; notizie vere / false; recensioni positive / negative (*sentiment analysis*); email di lavoro, famiglia, amici.

**Varianti.** Binaria o a più classi; migliaia di classi; gerarchie; più classi per lo stesso elemento; classi ordinate (scambiare "falso" per "a metà" è un errore minore che scambiarlo per "vero"). Qui: poche classi, senza relazioni fra loro.

**Legame con l'IR.** Decidere rilevante / non rilevante è una classificazione, ma manca il **ranking**.

---

## 7. Il classificatore Naive Bayes

**L'idea.** Stimare $P(C \mid d)$ per ogni classe e scegliere la **più alta**. Ci si arriva per gradi:
1. **A caso**: 50% e 50%. Non si guarda nulla.
2. **Probabilità a priori**: se finora 9 documenti su 10 erano in $C_1$, si dice sempre $C_1$. Non si guarda il documento.
3. **Naive Bayes**: si usa anche il contenuto.

**I simboli del prof.** Con Bayes, togliendo $P(d)$ che è uguale per tutte le classi, e con l'ipotesi di indipendenza dei termini (come nel BIM):

$$P(C \mid d) \propto P(C) \prod_{k_i \in d} P(k_i \mid C)$$

$$P(C) = \frac{\text{documenti in } C}{\text{documenti totali}} \qquad P(k_i \mid C) = \frac{\text{occorrenze di } k_i \text{ in } C}{\text{occorrenze totali in } C}$$

Attenzione: la prima si stima contando **documenti**, la seconda contando **occorrenze di termini**.

**Con i numeri.** Storie Disney: $C_1$ = Paperopoli, $C_2$ = Topolinia, "termini" = personaggi. Cinque storie già classificate, 2 in $C_1$ e 3 in $C_2$: $P(C_1) = 2/5$, $P(C_2) = 3/5$.
- Nuova storia con Pippo, Pluto e Gambadilegno: per $C_1$ il prodotto è **zero**, per $C_2$ è positivo → Topolinia. Giusto.

---

## 8. I due problemi degli zeri

1. **Un intruso azzera tutto.** Storia con Pippo, Pluto, Gambadilegno **e Paperino**: Paperino non è mai comparso a Topolinia, gli altri mai a Paperopoli. Entrambi i prodotti sono **zero**, anche se la storia è chiaramente di Topolinia. Basterebbe un solo intruso su cinquanta personaggi.
2. **Un termine mai visto.** Un personaggio nuovo ha probabilità zero in **tutte** le classi.

La causa è la **scarsità dei dati** (*sparseness*), molto comune.

**La soluzione (anticipo): smoothing**, come nei language model. Si regala a ogni termine qualche occorrenza in ogni classe: gli zeri diventano valori piccoli, e un solo valore piccolo pesa molto meno di tanti. I dettagli nella lezione 13.

---

## Avvisi del prof

- Nessuna lezione nella settimana successiva; si riprende martedì 17/11.
- Idee per gli *extra*: costruzione dell'indice, BM25F, reti bayesiane, librerie di ricerca (es. Anserini), esperimenti sui tempi di indicizzazione, dense retrieval, learning to rank, retrieval augmented generation, differenze fra utenti umani e agenti LLM nella ricerca, multimedia retrieval, conversational retrieval.
