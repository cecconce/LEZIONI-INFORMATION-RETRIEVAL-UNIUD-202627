# Lezioni di Information Retrieval – Università di Udine 2026/27

Appunti delle lezioni di Information Retrieval (prof. Mizzaro) che sto studiando (Pierluigi Ceccon).
Ogni lezione ha la sua cartella numerata: `01 LEZ UNIVERSITA'`, `02 LEZ UNIVERSITA'` e così via.

Gli appunti sono scritti con parole mie a partire dalle videolezioni del corso. Slide e materiali del docente non sono riprodotti qui.

## Lezioni
| N. | Data | Argomento | Cartella |
|---|---|---|---|
| 01 | 29/09/2026 | Presentazione del corso: che cos'è l'Information Retrieval, motivazioni, dati strutturati e non strutturati, programma, esame ed extra activity *(dalla videolezione, non ancora studiata)* | [01 LEZ UNIVERSITA'](<01%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 02 | 02/10/2026 | Il modello classico dell'IR e l'indexing; l'information need (topic, task, context, recall/precision, reale e percepito); che cosa non è IR (RAG); perché l'IR è difficile (intermediario, vocabulary problem, ASK, label effect) *(dalla videolezione, non ancora studiata)* | [02 LEZ UNIVERSITA'](<02%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 03 | 06/10/2026 | Fine della lezione 2 (endosistema/ectosistema, il web); search user interfaces (Hearst): valutazione, berry-picking e strategie di Bates; linguaggi di interrogazione (keyword-based, pattern matching con distanza di Levenshtein, strutturali, BM25F, query by example) *(dalla videolezione, non ancora studiata)* | [03 LEZ UNIVERSITA'](<03%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 04 | 09/10/2026 | Search user interfaces: query booleane e interfacce per specificarle (STARS, VQuery, magic lenses, remembrance agent); presentazione dei risultati (TileBars, SeeSoft, InfoCrystal, VIEWER, Envision); relevance feedback esplicito e implicito, dwell time; scelta della collezione *(dalla videolezione, non ancora studiata)* | [04 LEZ UNIVERSITA'](<04%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 05 | 13/10/2026 | Supporto alla ricerca (prototipi FIRE/SAM/ERA: azioni, situazioni, suggerimenti); clustering e navigazione (Scatter/Gather, mappe di Kohonen, Credino); visualizzazione; modelli del testo: indice invertito come matrice, modelli di Markov, legge di Zipf *(dalla videolezione, non ancora studiata)* | [05 LEZ UNIVERSITA'](<05%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 06 | 16/10/2026 | Legge di Zipf sui dati, legge di Heaps, osservazione di Luhn, esperimenti sul significato delle parole; modelli di IR: il modello booleano e il modello vettoriale (similarità del coseno, prime idee su tf e idf) *(dalla videolezione, non ancora studiata)* | [06 LEZ UNIVERSITA'](<06%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 07 | 20/10/2026 | Modello vettoriale: pesi tf-idf, esempio completo, pregi e limiti; teorema di Bayes; modello probabilistico (Probability Ranking Principle, derivazione del BIM, stime iniziali) *(dalla videolezione, non ancora studiata)* | [07 LEZ UNIVERSITA'](<07%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 08 | 23/10/2026 | Fine del modello probabilistico (stime dopo il relevance feedback, esempio); pivoted document length normalization, latent semantic indexing (SVD), modello a rete neurale *(dalla videolezione, non ancora studiata)* | [08 LEZ UNIVERSITA'](<08%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 09 | 27/10/2026 | BM25; language model (query likelihood, smoothing, divergenza KL); preprocessing: tokenizzazione, stop word, stemming e algoritmo di Porter *(dalla videolezione, non ancora studiata)* | [09 LEZ UNIVERSITA'](<09%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 10 | 30/10/2026 | Scelta dei termini e thesaurus; indice invertito: vocabolario e occorrenze, spazio occupato, block addressing, risposta alle query, costruzione con un trie *(dalla videolezione, non ancora studiata)* | [10 LEZ UNIVERSITA'](<10%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 11 | 03/11/2026 | Indici parziali e fusione, compressione (Huffman, differenze); riformulazione della query: relevance feedback, formula di Rocchio, local context analysis *(dalla videolezione, non ancora studiata)* | [11 LEZ UNIVERSITA'](<11%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 12 | 06/11/2026 | Local analysis (cluster di associazione, metrici, scalari) e global analysis; classificazione e Naive Bayes *(dalla videolezione, non ancora studiata)* | [12 LEZ UNIVERSITA'](<12%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 13 | 17/11/2026 | Smoothing di Laplace; clustering gerarchico (single link, complete link, group average) ed euristico (Rocchio, K-means); multi-cluster hypothesis *(dalla videolezione, non ancora studiata)* | [13 LEZ UNIVERSITA'](<13%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 14 | 20/11/2026 | Introduzione alla valutazione; la nozione di rilevanza (quattro dimensioni, topicality, mobile, e-commerce); crowdsourcing *(dalla videolezione, non ancora studiata)* | [14 LEZ UNIVERSITA'](<14%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 15 | 24/11/2026 | Metriche: precision e recall, dark matter problem, curva precision-recall (11 livelli di recall), fallout e generality factor, F-measure ed E-measure, normalized recall, expected search length, average precision e MAP, prime idee su GMAP *(dalla videolezione, non ancora studiata)* | [15 LEZ UNIVERSITA'](<15%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 16 | 27/11/2026 | GMAP, AP histogram, precision@n e R-precision, DCG e NDCG, sliding ratio, ADM; metodologie: test collection e user study, pooling, TREC (topic, run) *(dalla videolezione, non ancora studiata)* | [16 LEZ UNIVERSITA'](<16%20LEZ%20UNIVERSITA'/LEZIONE.md>) |
| 17 | 01/12/2026 | TREC: qrels, trec_eval, track e plateau; NTCIR, CLEF, INEX e paradigma di Cranfield; user study su FIRE, VIEWER, Credino e Credo Mobile *(dalla videolezione, non ancora studiata)* | [17 LEZ UNIVERSITA'](<17%20LEZ%20UNIVERSITA'/LEZIONE.md>) |

Ultimo aggiornamento: 2026-12-13
