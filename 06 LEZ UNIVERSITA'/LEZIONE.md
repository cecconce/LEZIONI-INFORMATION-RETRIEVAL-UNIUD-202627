# 06 LEZ UNIVERSITA' – Fine dei modelli del testo (legge di Zipf sui dati, legge di Heaps, osservazione di Luhn sul potere risolutivo, esperimenti sul significato delle parole); modelli di IR: che cosa specifica un modello e quali esistono; il modello booleano; il modello vettoriale (vettori, similarità del coseno, query come vettore, pesi non binari: prime intuizioni su tf e idf)

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 16/10/2026, videolezione ore 12:35 (circa 1 h 43 min, con una pausa di circa 10 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Un post di Charlie Clarke: migliaia di caselle di ricerca, una sola funziona bene
2. **Legge di Zipf** sui dati: la collezione di *Finding Out About* (con e senza **stop word**) e la collezione **AP89** (prodotto rango × probabilità)
3. **Legge di Heaps**: crescita del vocabolario, formula, precisione sorprendente, nessun asintoto
4. **Luhn**: descrivere contro **discriminare**; termini troppo frequenti e troppo rari; la curva del **potere risolutivo**
5. Esperimenti sul **significato**: lettere rimescolate, solo stop word, poi aggiunte successive; l'importanza dei **nomi**
6. **Modelli di IR**: che cos'è un modello, che cosa deve specificare, la mappa dei modelli (classici ed estensioni)
7. L'indice con **pesi** fra 0 e 1
8. Il **modello booleano**: definizione, esempio dei tre documenti (gold, silver, truck), vantaggi e limiti
9. Il **modello vettoriale**: idea 1 (documenti come vettori, ipotesi di indipendenza dei termini), idea 2 (la query come vettore, **similarità del coseno**, prodotto scalare e normalizzazione)
10. Idea 3: **pesi** non binari e i due criteri (frequenza nel documento, rarità nella collezione), anticipo di tf e idf

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 16/10)
- Su e-learning (Moodle): slide sui modelli del testo (fonti: capitolo 4 del libro di Croft, Metzler e Strohman e due sezioni di *Modern Information Retrieval*) e nuove slide sui modelli di IR; un breve video consigliato dal prof

---

## 1. Legge di Zipf: i dati

**Richiamo.** Ordinando le parole per frequenza decrescente, la frequenza segue una **power law** $f(r) = C / r^{\alpha}$: decresce lentamente, con una **long tail** di parole rare che non si possono approssimare a zero senza perdere informazione; nella **testa** stanno parole come *the*, *a*, *is*, i verbi essere e avere, che portano poco significato. In scala log-log è una retta (intercetta $\log C$, pendenza $-\alpha$). Si rivedrà parlando del web.

**La collezione di *Finding Out About* (Richard Belew).** Una collezione giocattolo; le prime 20 voci (in realtà **stem**, parole troncate) sono *system, universe, base, network, knowledge, neural, process…* → si capisce che parla di intelligenza artificiale e sistemi basati sulla conoscenza. La parola più frequente compare circa 25 000 volte. Nella tabella mancano le **stop word** (articoli, preposizioni, congiunzioni: parole senza significato proprio, definite meglio più avanti); nella versione con le stop word, *of, and, a, to, in* superano anche *system*. Di solito, analizzando una collezione, le stop word si tolgono.

**La collezione AP89** (dal libro di Croft, Metzler, Strohman; probabilmente notizie dell'Associated Press del 1989).

| Grandezza | Valore |
|---|---|
| Documenti | circa 85 000 |
| Lunghezza totale | quasi 40 milioni di termini |
| Vocabolario (termini distinti) | circa 200 000 |
| Termini con più di 1000 occorrenze (testa) | circa 4 000 |
| Termini con 1 sola occorrenza (coda) | circa 70 000 (forse ID di documenti, numeri, date) |

**Con i numeri.** Se $P(r) \approx C/r$, allora $r \cdot P(r) \approx C$ deve essere circa costante. Nella tabella dei 50 termini più frequenti (quasi tutti stop word; i primi termini significativi sono cose come *percent*, *people*) il prodotto rango × probabilità vale circa **0,08–0,09** dopo i primi termini (nella trascrizione "0,9, 0,8", con ogni probabilità percentuali o un lapsus: trascrizione incerta). In scala log-log l'approssimazione è quasi perfetta fino a circa **10 000** termini; si discosta alle frequenze più alte e nella coda. Zipf **descrive** (non spiega) la distribuzione delle parole.

---

## 2. Legge di Heaps

**L'idea.** Il **vocabolario** è l'**insieme** dei termini distinti di una collezione (senza ripetizioni). Domanda: come cresce mentre la collezione cresce? All'inizio è vuoto; aggiungendo documenti può solo crescere (**monotono**). Ci si aspetta che rallenti, perché i termini si ripetono, e magari che arrivi a un **asintoto orizzontale** (prima o poi tutti i termini della lingua sono già comparsi).

**I simboli del prof.**
$$V = K \cdot n^{\beta}$$
- $V$ = dimensione del vocabolario, $n$ = numero di parole della collezione;
- $\beta$ fra 0 e 1, tipicamente circa **0,5** (cioè $V$ cresce circa come $\sqrt{n}$: una parabola "coricata");
- $K$ costante di adattamento, tipicamente fra **10 e 100**, dipende dalla collezione.

**Con i numeri.**
- **AP89**: best fit con $K = 63$ e $\beta = 0{,}45$; la curva sperimentale e quella di Heaps quasi coincidono. Dopo circa **11 milioni** di parole, la previsione di Heaps e il valore reale differiscono di circa 100 termini su circa 100 000: errore dello **0,1%**. Molto meglio dell'adattamento di Zipf.
- **GOV2** (collezione web enorme, dell'ordine di 25 miliardi di parole secondo la slide: quattro ordini di grandezza più di AP89): parametri un po' diversi, ma $\beta$ sempre circa 0,5 e adattamento ottimo.

**Sorpresa: non c'è asintoto.** Anche dopo decine di miliardi di parole si continuano a trovare termini nuovi. Spiegazioni plausibili: **neologismi**, **refusi**, numeri, date, indirizzi email, URL tutti diversi, collezioni **multilingue** (i vocabolari si sommano). La crescita è **sublineare** ma illimitata.

**Varianti.** Si può esprimere $n$ in **caratteri/byte** (lunghezza media di una parola circa **5** caratteri con le stop word, un po' di più senza, perché le stop word sono corte: è naturale che le parole più usate siano brevi, le lingue si sono evolute così) o in **numero di documenti** (dividendo per la lunghezza media di un documento): stessa legge, costanti diverse.

---

## 3. L'osservazione di Luhn (circa 1958)

**L'idea.** Alcuni termini **descrivono** un documento meglio di altri (togliendo tutti i *the* il testo si capisce ancora, togliendo *system* da documenti sull'AI si perde qualcosa). Ma Luhn osserva che nell'IR conta di più quanto un termine **discrimina** un documento dagli altri: se si perdesse lo stesso pezzo di significato da tutti i documenti, per le query su altro il sistema funzionerebbe come prima.

**Due conseguenze.**
- **Termini troppo frequenti** non discriminano: non solo le stop word, ma anche termini pieni di significato che compaiono in tutti i documenti. *Esempio*: se *system* fosse in tutti i documenti della collezione sull'AI, nella query "artificial intelligence systems" la parola *systems* non aiuterebbe affatto.
- **Termini troppo rari** sono di beneficio limitato: un termine presente in un solo documento è statisticamente spesso un **refuso** o un identificativo, ed è improbabile che qualcuno lo usi in una query (se lo fa, il sistema trova subito quel documento, ma è raro).

**La curva di Luhn.** Sopra la curva di Zipf (parole per rango, frequenza) si sovrappone la curva del **potere risolutivo** (*resolving power*): bassa per i termini molto frequenti, bassa per quelli molto rari, **massima nella parte centrale**, per i termini né troppo frequenti né troppo rari.

**Due modi di usarla.** Togliere dall'indice i termini agli estremi, oppure (più morbido) tenerli ma **pesarli meno**. Ci si tornerà con il modello vettoriale.

---

## 4. Esperimenti sul significato delle parole

**Lettere rimescolate.** Un testo in cui le lettere di ogni parola sono permutate a caso, tranne la **prima e l'ultima**, si legge quasi senza fatica dopo un po'; lo stesso sostituendo lettere con numeri simili (4 per A, 3 per E…). Gli errori di scrittura contano poco per noi: il significato non sta nelle lettere ma più nelle **parole**.

**Togliere e rimettere le parole** (inizio del capitolo 12 del *Pendolo di Foucault* di Umberto Eco, in inglese):
1. solo **stop word** (articoli, congiunzioni, preposizioni): nessuna idea del contenuto;
2. + **aggettivi, avverbi, pronomi**: ancora quasi nulla ("circolare", "legno", "industriale", "prudentemente"…);
3. + **verbi**: si intuiscono azioni, ma non di che cosa si parla;
4. + **punteggiatura e maiuscole**: si vede la struttura delle frasi, ma la scena resta oscura;
5. + numeri e segnaposto per le parole mancanti: mancano **solo i nomi** (una decina su una cinquantina di parole), e si capisce ancora pochissimo;
6. **solo i nomi** (*day, Garamond Press, number, via Sincero Renato, passage, courtyard, rope maker, elevator, archaeology exhibit, stairs*): chi conosce il libro riconosce subito la scena;
7. il testo **senza stop word** (ciò che "vede" un sistema di IR che le ignora): sgrammaticato ma comprensibile quasi del tutto.

**Collegamenti.** L'**indice analitico** in fondo a un libro contiene soprattutto **nomi** (ricorsione, macchine di Turing…); anche le slide del prof usano soprattutto nomi e verbi, senza articoli.

**In sintesi.** Senza arrivare al livello semantico/cognitivo: gli errori possono contare poco, alcuni termini si possono togliere preservando ciò che serve al retrieval, alcuni termini contano più di altri. C'è quindi la speranza che il **word crunching** basti ad avvicinarsi al significato di documenti, query e bisogni.

---

## 5. Che cos'è un modello di IR

**L'idea di modello.** Un modello è un approccio, una metafora per capire qualcosa: Java è *object-oriented*, Prolog è basato sulla *logica*, Scheme è *funzionale*, il linguaggio dei fogli di stile XML è *a regole/dichiarativo*. Non va confuso con ciò che modella (citazioni di George Box e Arthur Bloch; "la mappa non è il territorio").

**Un modello di IR deve specificare:**
1. dato una query e una collezione, **quali documenti** sono recuperati;
2. **come ordinarli**;
3. (anche implicitamente) quali **query** sono ammesse, cioè il linguaggio di interrogazione. In alcuni modelli certe query si possono scrivere ma sono inutili: il modello vettoriale ignora gli operatori booleani.

Si resta a livello di **specifica**, non di implementazione (strutture dati e algoritmi verranno dopo).

**Domande a cui un modello risponde.**
- Come si specifica la query (booleani, espressioni regolari, frasi, prossimità…)?
- Come si scelgono i documenti recuperati? *Esempi di strategie*: recuperare ogni documento che contiene **almeno uno** dei termini (non così stupida come sembra) oppure solo quelli che li contengono **tutti**.
- Come si ordinano? Di solito si assegna a ogni documento un **numero** e si ordina per numero decrescente; il problema è come calcolarlo (es. contando le occorrenze dei termini).
- Come si costruisce automaticamente l'indice e come lo si usa per rispondere?

**La mappa dei modelli.**

| Modello classico | Esistente già intorno al 1975 | Estensioni |
|---|---|---|
| **Booleano** | sì | booleano esteso, booleano fuzzy |
| **Vettoriale** | sì | **latent semantic indexing**, modelli a **reti neurali** |
| **Probabilistico** | sì | **BM25** (oggi la *baseline* dell'IR), **language model**, reti bayesiane |

Nel corso: i tre modelli classici, poi LSI, reti neurali, BM25 e language model (non le estensioni del booleano). Oggi booleano e vettoriale; il probabilistico la prossima volta.

---

## 6. L'indice con pesi

Richiamo: matrice documenti × termini, enorme e sparsa. Miglioramento: invece di 0/1, **numeri reali in $[0, 1]$**, più alti se il termine è più importante per il documento. *Esempio*: se $k_1$ = Java, $d_1$ è il manuale di Java e $d_2$ un manuale di C++ che cita Java in un capitolo, il peso di Java in $d_1$ deve essere maggiore che in $d_2$. Con 0/1 il calcolo è automatico e banale; con pesi reali bisogna decidere come sceglierli (si vedrà).

---

## 7. Il modello booleano

**L'idea.** Storicamente il primo (anni '50–'60). Basato sull'algebra di Boole, o equivalentemente sulla **teoria degli insiemi**. La query usa **AND, OR, NOT** (in realtà AND NOT):
- `Java OR C++` → documenti con Java, con C++ o con entrambi;
- `Java AND C++` → con entrambi;
- `Java AND NOT C++` → con Java e senza C++.

Un documento è recuperato se soddisfa la query: contiene **tutti** i termini in AND, **almeno uno** di quelli in OR e **nessuno** di quelli negati. I pesi sono solo 0/1; formalmente c'è una funzione di similarità $sim(d_j, q) \in \{0, 1\}$ (darne la definizione precisa è un esercizio, non interessante).

**Con i numeri** (esempio dal libro di Grossman e Frieder, riusato per gli altri modelli):
- $d_1$: *shipment of gold damaged in a fire*
- $d_2$: *delivery of silver arrived in a silver truck*
- $d_3$: *shipment of gold arrived in a truck*

| Query | Recuperati | Perché |
|---|---|---|
| gold AND silver AND truck | nessuno | nessun documento li ha tutti e tre |
| (gold OR silver) AND truck | $d_2$, $d_3$ | $d_2$ ha silver e truck, $d_3$ gold e truck; $d_1$ non ha truck |
| gold AND truck | $d_3$ | |
| gold AND truck AND NOT silver | $d_3$ | |

**Vantaggi.** Semplice, chiarissimo, criterio **binario**: la collezione si divide in recuperati e non recuperati.

**Limiti.**
- Difficile per l'utente comune: "scacchi e boxe" vuol dire OR; "filologia o statistica" è un OR esclusivo; `Java AND NOT C++` scarta un documento su entrambi che parla anche di Java.
- **Nessun modo naturale e non arbitrario di ordinare**: con "chess OR boxing" un documento che cita gli scacchi una volta vale quanto uno interamente sugli scacchi.
- Quindi spesso **troppi** o **troppo pochi** risultati; difficile esprimere la **specificità** di un documento.
- **Niente corrispondenza parziale**: con `gold AND silver AND truck` non si recupera nulla, eppure $d_2$ e $d_3$ hanno 2 termini su 3 e $d_1$ uno solo: è ragionevole che $d_2$ e $d_3$ siano "più rilevanti" di $d_1$, ma il modello lo ignora.

Per questi limiti sono stati proposti altri modelli; storicamente il probabilistico è venuto prima del vettoriale, ma il prof presenta prima il vettoriale perché più semplice.

---

## 8. Il modello vettoriale (anni '70)

**Obiettivo.** Superare pesi binari e corrispondenza binaria: permettere la **corrispondenza parziale**, un **grado di similarità** e quindi un **ranking**. Tre idee.

### Idea 1: i documenti come vettori

- Uno spazio vettoriale a $t$ dimensioni, **una dimensione per ogni termine** della collezione ($t$ enorme: si ordinano i termini, es. alfabeticamente, $t_1, \dots, t_{100\,000}$).
- *Esempio con 3 termini*: $d_1$ contiene $t_1$ e $t_2$ → vettore $(1, 1, 0)$; $d_2$ contiene $t_1$ e $t_3$ → vettore $(1, 0, 1)$. È la stessa informazione della matrice dell'indice: **ogni riga è un vettore**.
- Documenti simili (indicizzati con termini simili) finiscono nella **stessa zona** dello spazio.

**Ipotesi forte.** Usare i termini come **base ortonormale** significa supporre i termini **indipendenti**. È chiaramente falso: chi contiene *operating* contiene probabilmente *system*; *information* va con *retrieval*; *greatest common* con *divisor*. Ma non c'è prova che sia un problema serio: in pratica il modello **funziona**.

### Idea 2: anche la query è un vettore

- Due documenti sono simili se i loro vettori lo sono; misura usata: il **coseno dell'angolo** fra i vettori. Angolo 0 (stessa direzione) → coseno **1** (massima similarità); vettori **ortogonali** → coseno **0**. *Esempio*: un documento solo su $t_1$ e uno solo su $t_3$ formano un angolo di 90°, similarità 0; $d_1$ e $d_2$ di prima condividono $t_1$, l'angolo è minore di 90° e la similarità è positiva.
- La **query** è un documento (corto) come gli altri, un vettore nello stesso spazio: non c'è differenza concettuale. I termini della query assenti dalla collezione si ignorano.
- I documenti nella stessa zona della query sono "più recuperati"; non c'è un taglio netto come nel booleano, e quindi non si rischia di non recuperare nulla.

**I simboli del prof.**
$$sim(d_j, q) = \cos\theta = \frac{\vec{d_j} \cdot \vec{q}}{|\vec{d_j}|\,|\vec{q}|} = \frac{\sum_{i=1}^{t} w_{i,j}\, w_{i,q}}{\sqrt{\sum_{i} w_{i,j}^2}\;\sqrt{\sum_{i} w_{i,q}^2}}$$

- Il **numeratore** è il prodotto scalare, componente per componente: 1 e 1 fanno crescere la similarità; 0 e 0 (termine che non interessa né al documento né alla query), 1 nel documento e 0 nella query (termine che non conta per quella query), 0 nel documento e 1 nella query (termine chiesto ma assente) non aggiungono nulla.
- Il **denominatore** normalizza per la lunghezza dei vettori: conta la **direzione**, non la lunghezza del documento; così $0 \le sim \le 1$. La norma della query è uguale per tutti i documenti, quindi non cambia l'ordinamento (moltiplica tutto per una costante), ma è comodo avere valori fra 0 e 1.

**Con i numeri.** Con la query che contiene solo $t_3$: il documento solo su $t_1$ ha similarità 0, $d_1 = (1,1,0)$ ha similarità 0, $d_2 = (1,0,1)$ ha similarità positiva. La similarità sta in $[0, 1]$, quindi un documento può essere recuperato anche se soddisfa la query solo **in parte**. In pratica si aggiunge all'indice una "riga" in più, il vettore della query, e la si confronta con ogni documento.

### Idea 3: pesi non binari

**L'idea.** Tutte le formule funzionano identiche se i pesi, invece di 0/1, sono numeri in $[0, 1]$: nel prodotto scalare due pesi alti danno un contributo grande, due bassi piccolo, uno zero annulla. Quindi un termine più importante per il documento conterà di più. Un documento che parla molto di Java avrà peso, ad esempio, 0,8; uno che lo cita appena 0,2.

**Come scegliere i pesi.** Deve essere **automatico** (a mano sarebbe infinito su grandi collezioni, e arbitrario: perché 0,2 e non 0,25?). Due criteri:
1. **Frequenza nel documento**: più un termine compare in un documento, più pesa per quel documento. Si può essere lineari: contare le occorrenze e normalizzare per il massimo. *Esempio*: in $d_j$ *Java* compare 20 volte e *C++* una volta → peso di Java 20 volte quello di C++ (20 è una scelta; ciò che conta è che sia maggiore). È una proprietà **del documento**.
2. **Rarità nella collezione** (legata a Luhn): un termine che compare in quasi tutti i documenti deve pesare **meno**. È una proprietà **del termine nell'intera collezione**, uguale per tutti i documenti.

I due criteri si compensano: un termine presente in un solo documento sarebbe utilissimo per il secondo criterio, ma di solito compare poche volte in quel documento, e il primo criterio lo ridimensiona. Le formule (tf, idf) nella prossima lezione.
