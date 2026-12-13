# 16 LEZ UNIVERSITA' – GMAP, AP histogram, precision@n e R-precision, DCG e NDCG, sliding ratio, ADM; metodologie di valutazione: test collection, pooling e TREC

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 27/11/2026, videolezione ore 12:42 (circa 1 h 30 min, senza pausa); lezione in inglese, in un'aula diversa dal solito
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. **GMAP**: media geometrica come media aritmetica dei logaritmi
2. **AP histogram**: confronto di un sistema con la media degli altri, query per query
3. **Precision@n** e **R-precision**
4. **DCG** (discounted cumulative gain) e **NDCG** (normalized DCG)
5. **Sliding ratio**
6. **ADM** (average distance measure): pregi e limiti; perché si usano ancora precision e recall
7. Le due metodologie: **test collection** e **user study**
8. Le generazioni di test collection, il **pooling**, **TREC** (dati, topic, run)

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 27/11)
- Su e-learning (Moodle): il prof caricherà le registrazioni alternative delle ultime lezioni, quelle ufficiali sono senza audio

---

## Avviso iniziale

Le registrazioni ufficiali delle ultime due lezioni non hanno audio; il prof registra anche con un altro canale e caricherà quelle.

---

## 1. GMAP

**L'idea.** Con la MAP un $+0{,}1$ vale uguale su ogni query. Con la **media geometrica** delle AP conta il miglioramento **relativo**: raddoppiare un valore piccolo pesa quanto raddoppiarne uno grande. Utile quando interessano le **query difficili**.

**I simboli del prof.** Media geometrica di $n$ valori:

$$G(x_1, \dots, x_n) = \sqrt[n]{x_1 \cdot x_2 \cdots x_n}$$

Con le proprietà dei logaritmi (dimostrazione alla lavagna):

$$G = e^{\ln G} = \exp\left(\frac{1}{n} \ln \prod_i x_i\right) = \exp\left(\frac{1}{n} \sum_i \ln x_i\right)$$

Cioè la media geometrica è l'**esponenziale della media aritmetica dei logaritmi**. L'esponenziale cambia solo la scala, quindi spesso si usa direttamente la media dei logaritmi: è più comoda nei calcoli.

**Con i numeri.** Tre query con valori (in scala) 100, 10 e 1.
- Variante A: raddoppia la prima (100 → 200).
- Variante B: raddoppia l'ultima (1 → 2).

Con la media aritmetica vince nettamente A (il 200 domina). Con la media geometrica A e B migliorano **allo stesso modo**: entrambe raddoppiano un valore.

---

## 2. AP histogram

**L'idea.** In una competizione con molti sistemi (oggi si direbbe *leaderboard*), per ogni query si calcola la **media** delle AP di tutti i sistemi. Poi, per un singolo sistema, si disegna una barra per query: sopra lo zero se fa meglio della media, sotto se fa peggio.

**A cosa serve.** Mostra i **punti deboli**: se un sistema va male proprio sulle query lunghe, so dove intervenire. Nato per l'AP, si può usare con qualunque metrica.

---

## 3. Precision@n e R-precision

**Precision@n ($P@n$).** La precision calcolata sui primi $n$ documenti. Si riporta di solito per più valori: $P@1$, $P@5$, $P@10$, $P@100$.
- È molto **intuitiva** anche per l'utente: "nei primi 10 risultati, quanti rilevanti?"
- $P@1$ misura bene il pulsante "Mi sento fortunato" di Google.

**R-precision.** Se la query ha $R$ rilevanti nella collezione, è la precision dopo $R$ documenti: una $P@R$ con $R$ che cambia da query a query.

**Con i numeri.** Una query con 27 rilevanti: un sistema perfetto mette i 27 rilevanti nelle prime 27 posizioni, e la R-precision vale 1.

**Le quattro misure standard** nelle campagne di valutazione: **MAP**, **$P@n$**, **R-precision** e **curva precision-recall**. Tutte con rilevanza **binaria**.

---

## 4. DCG e NDCG

**La storia.** Nel 2002 Kalervo Järvelin e Jaana Kekäläinen pubblicano su ACM TOIS la **NDCG**. Diventa subito popolarissima, anche fuori dall'IR (machine learning, reti neurali), perché finalmente supera la rilevanza binaria.

**Le tre parole di DCG.**
1. **Gain**: la rilevanza ha più **livelli** (es. non rilevante, parzialmente rilevante, rilevante, molto rilevante). A ogni livello si associa un guadagno crescente: $0, 1, 2, 3$, oppure $0, 1, 10, 100$. L'unico vincolo è che sia **crescente**.
2. **Cumulative**: scendendo nel ranking si **sommano** i guadagni.
3. **Discounted**: la sola somma non distingue l'ordine (3 poi 2, oppure 2 poi 3, danno sempre 5). Allora il guadagno viene **scontato** in base alla posizione, dividendo per il **logaritmo** del rango. Dividere per il rango stesso sarebbe troppo severo: un documento ottimo in seconda posizione varrebbe la metà.

**I simboli del prof.** Con cutoff $k$ e guadagno $g_i$ del documento in posizione $i$:

$$DCG_k(q) = \sum_{i=1}^{k} \frac{g_i}{\log_2(i + 1)}$$

Il $+1$ evita di dividere per $\log 1 = 0$; con base 2 la prima posizione non è scontata ($\log_2 2 = 1$).

**Il problema della media.** Query diverse hanno quantità di rilevanza molto diverse: una con tanti documenti molto rilevanti produce DCG grandi, una con pochi documenti appena rilevanti produce DCG piccoli. Facendo la media, le query "povere" non contano quasi niente.

**La soluzione: normalizzare.** Per ogni query si costruisce il **ranking ideale** (prima i molto rilevanti, poi i rilevanti, poi i parzialmente rilevanti, infine i non rilevanti) e se ne calcola il DCG ideale $IDCG$:

$$NDCG_k(q) = \frac{DCG_k(q)}{IDCG_k(q)} \in [0, 1], \qquad NDCG = \frac{1}{n} \sum_{j=1}^{n} NDCG_k(q_j)$$

All'inizio molti confrontavano i sistemi con la DCG non normalizzata, sbagliando.

**Pregi.**
- Rilevanza **non binaria**: le metriche viste prima (precision, recall, AP) richiedono la rilevanza binaria.
- Funziona con **qualunque numero di livelli**, e persino con guadagni **continui**: col tempo è stata usata anche così.
- Per la NDCG nessuno usa il nome "mean NDCG", anche se si fa la media sulle query.

---

## 5. Sliding ratio

**L'idea.** Precedente alla NDCG e forse sua ispirazione. La rilevanza è un valore **continuo** (es. 7,0 oppure 12,7). Si confronta il ranking reale con quello **ideale**, cioè con i documenti in ordine decrescente di rilevanza.

**Come si calcola.** A ogni posizione si fa il rapporto fra la somma dei pesi del ranking reale fino a lì e la stessa somma nel ranking ideale.

**Con i numeri (dall'esempio del prof).** Ranking reale con pesi 7,0; 5,0; 0; 2,5; … → somme 7; 12; 12; 14,5; … Il documento più rilevante (8,2) è recuperato in quinta posizione, mentre nell'ideale sta in prima → somme ideali 8,2; 15,2; … Il rapporto, posizione per posizione, mostra dove il sistema perde: qui nelle posizioni 3 e 4.

**Confronto con NDCG.** Lo sliding ratio **non ha lo sconto**. In compenso dice esplicitamente che la rilevanza può essere continua, cosa che nella NDCG all'inizio era solo implicita.

---

## 6. ADM (average distance measure)

**L'idea (proposta dal prof).** Si generalizza la figura classica rilevanti/recuperati: invece di sì/no, **più o meno** rilevante e **più o meno** recuperato. Ogni documento è un punto nel quadrato $[0,1] \times [0,1]$:
- asse $x$: **URS** (*user relevance score*), quanto è rilevante per l'utente;
- asse $y$: **SRS** (*system relevance score*), quanto lo stima rilevante il sistema.

Non è il punteggio di ranking (*retrieval status value*): per esempio il BIM produce numeri trasformati con i logaritmi che servono solo a ordinare.

**Il sistema ideale** mette tutti i punti sulla **diagonale** ($SRS = URS$). L'errore di un documento è la sua distanza verticale dalla diagonale.

**I simboli del prof.** Su una collezione $D$ e una query $q$:

$$ADM_q = 1 - \frac{1}{|D|} \sum_{d \in D} \left| SRS_q(d) - URS_q(d) \right|$$

Poi si fa la media sulle query. Non c'è il problema di scala della DCG, perché si usa sempre tutta la collezione.

**Con i numeri (dall'esempio del prof).** Tre documenti con URS 0,8; 0,4; 0,1.
- Sistema 1: 0,9; 0,5; 0,2 (sbaglia di poco su tutti) → $ADM = 0{,}9$.
- Sistema 2: sbaglia un po' di più → $0{,}8$.
- Sistema 3: perfetto su due documenti, pessimo sul terzo → $0{,}7$.

**Precision e recall come casi particolari.** Mettendo una soglia a 0,5 su entrambi gli assi si ritorna a rilevanza e retrieval binari, e i quadranti danno precision, recall e fallout. ADM funziona anche con livelli discreti (es. 3 livelli di rilevanza e 3 di retrieval) e nei casi ad hoc e alla NDCG: **degrada con gradualità**.

**Due difetti di precision e recall che ADM evita.**
1. **Ipersensibilità**: tre sistemi quasi identici, con i documenti fra 0,49 e 0,5, ottengono precision da 0,5 a 1 solo perché alcuni punti cadono appena sopra o sotto la soglia. Con ADM sono quasi uguali.
2. **Insensibilità**: due sistemi che recuperano gli stessi due rilevanti in ordine opposto hanno precision e recall pari a 1 entrambi; ADM li distingue.

Il motivo è l'uso di **soglie** (piccole variazioni vicino alla soglia cambiano tutto, grandi variazioni lontano non cambiano niente), e per di più soglie messe nel posto sbagliato: la zona "giusta" sarebbe una fascia attorno alla diagonale.

**Varianti.** Considerando solo i documenti **sopra** la diagonale (sopravvalutati) si ottiene qualcosa di simile alla precision; solo quelli **sotto** (sottovalutati), qualcosa di simile alla recall.

**Perché nessuno la usa.**
- Non è **top-heavy**: un errore in prima posizione pesa quanto uno in fondo, mentre ogni metrica di IR dovrebbe dare più peso alle prime posizioni (come lo sconto della DCG).
- Gli URS si possono ottenere (con la *magnitude estimation*, prossima lezione), ma i sistemi reali **non stimano** la quantità di rilevanza: pensano solo a ordinare.
- Abitudine: il prof lo chiama scherzosamente effetto "Paris Hilton e il chihuahua" (tutti usano precision e recall perché li usano tutti).

**Il rischio.** Con metriche poco sensibili servono molte più query (50.000 invece di 50) per ottenere risultati affidabili: più fatica del necessario, o addirittura sistemi sviluppati nella direzione sbagliata.

**Consiglio del prof.** Dovendo scegliere oggi due metriche: **AP** e **NDCG**.

---

## 7. Le metodologie di valutazione

**Test collection** (detta anche *benchmark*, termine più comune in AI):
- un insieme di **documenti**;
- un insieme di **richieste** (descrizioni scritte dei bisogni informativi), chiamate **topic**;
- per ogni topic, i **documenti rilevanti** (*qrels*), giudicati di solito da esperti, non dall'utente finale.

Si fanno girare molti sistemi sugli stessi topic, si calcola una metrica e si ottiene una **classifica** dei sistemi.

**User study:** utenti veri (spesso studenti) usano il sistema in laboratorio, o sul campo nella vita reale, e si misurano efficacia, soddisfazione, sforzo cognitivo. C'è anche l'analisi dei **log**, non trattata ora.

Le due metodologie sono **complementari**: pregi e difetti saranno confrontati alla fine.

---

## 8. Le generazioni di test collection e il pooling

**Prima generazione (anni '60-'70).** Collezioni piccole, circa **1000 documenti**: era quanto riuscivano a indicizzare i sistemi dell'epoca. Vantaggio: si poteva leggere **tutta** la collezione e trovare tutti i rilevanti, quindi niente dark matter problem.

**Il problema (fine anni '80).** I sistemi gestivano centinaia di migliaia di documenti, ma si valutavano ancora su collezioni piccole, proprio per il dark matter problem.

**Seconda generazione: TREC (1992).** Il NIST (USA) crea TREC per valutare su collezioni **grandi** (circa un milione di documenti). Per trovare i rilevanti inventa il **pooling**:
1. ogni partecipante restituisce, per ogni topic, i primi **1000** documenti in ordine di rilevanza;
2. si prendono i primi **100** di ogni sistema e si uniscono (*pool*), eliminando i doppioni;
3. un giudice esterno valuta solo i documenti del pool; quelli **fuori** sono considerati **non rilevanti**.

**L'ipotesi.** Se un documento rilevante esiste, almeno uno dei tanti sistemi lo metterà fra i primi 100. Serve la **partecipazione contemporanea** di molti sistemi: non si può valutare un sistema finché tutti non hanno consegnato.

**Dopo TREC.** Iniziative simili: NTCIR, CLEF, INEX, FIRE (dettagli nella prossima lezione). Le collezioni crescono fino a **miliardi** di documenti, perlopiù pagine web.

---

## 9. TREC nel dettaglio

- **TREC** = *Text REtrieval Conference* (non "Evaluation", come il prof ha creduto per anni). Un'edizione all'anno dal 1992.
- **Scopo**: stimolare la ricerca su collezioni grandi e fornire dati riusabili.
- **Partecipanti**: 22 nella prima edizione, poi circa **100** gruppi di ricerca l'anno.
- **Documenti**: all'inizio circa un milione di articoli brevi in formato **SGML** (agenzie di stampa, Financial Times…), poi pagine web, PDF.
- **Topic**: di solito **50 nuovi** ogni anno, con tre campi: **title**, **description** e **narrative**. La narrative dice in dettaglio che cosa è rilevante. Esempio: per "deduction and induction" è rilevante solo un documento che **confronta** i due tipi di ragionamento, non uno che ne tratta solo uno.
- **Come si partecipa**: si indicizza la collezione, si mettono a punto i parametri (anche con i topic degli anni precedenti); poi arrivano i topic nuovi e si hanno **poche settimane** per consegnare i risultati in un file di testo con un formato preciso (topic, documento, rango, punteggio, nome del sistema).
- TREC fa il pooling, i giudizi di rilevanza e restituisce MAP e le altre metriche. Non c'è un premio.

---

## Extra proposti dal prof

- Altre metriche e framework: **RBP**, **ERR**, **CWL**.
- La proposta recente di **Järvelin** e **Sormunen** di una valutazione **multidimensionale**: secondo il prof il prossimo passo. Nella realtà non conta solo la rilevanza, ma anche, per esempio, quanto un documento è recente, nuovo per l'utente o comprensibile.
- Gli articoli sull'ADM.

---

## In sintesi

GMAP premia i miglioramenti relativi sulle query difficili; NDCG porta la rilevanza a più livelli con lo sconto per posizione ed è oggi, con l'AP, la metrica più usata. ADM mostra i difetti delle soglie di precision e recall, ma non è top-heavy. Per valutare si usano test collection (con il pooling di TREC) e user study; la prossima lezione completa TREC e passa agli user study.
