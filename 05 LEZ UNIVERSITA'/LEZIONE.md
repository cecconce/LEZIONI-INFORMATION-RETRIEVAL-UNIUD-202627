# 05 LEZ UNIVERSITA' – Fine delle search user interfaces: supporto al processo di ricerca (wizard, i prototipi FIRE/SAM/ERA di Udine, azioni-situazioni-suggerimenti), integrare navigazione e ricerca (clustering: Scatter/Gather, mappe di Kohonen, Credino e CloudCredo), visualizzazione (DLITE, Cat-a-Cone, interfacce di Cugini); inizio dei modelli del testo: indice invertito come matrice, frequenza delle lettere e modelli di Markov, legge di Zipf e long tail

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 13/10/2026, videolezione ore 16:33 (circa 1 h 43 min, con una pausa di circa 10 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Avviso: niente lezioni il 10 e il 13 novembre (il prof è a una conferenza)
2. **Supporto al processo di ricerca** (cap. 7 di Hearst): wizard e suggerimenti "tattici"; manca un supporto **strategico**
3. La ricerca di Udine: i prototipi **FIRE**, **SAM**, **ERA** (aiuto terminologico e strategico, thesauri) e il modello **azioni → stati → situazioni → suggerimenti** con un sistema esperto
4. Il prototipo su **arXiv** e l'idea ripresa da **AssFox**; i suggerimenti di Google oggi
5. **Integrare navigazione e ricerca** (cap. 8): la lista ordinata come "QWERTY dell'IR"; **clustering**: Scatter/Gather, **mappe di Kohonen**, paesaggi 3D, cluster gerarchici e termini ambigui; **Credino** e **CloudCredo**
6. **Visualizzazione dell'informazione** (cap. 10): DLITE, Cat-a-Cone (thesaurus MeSH), le tre interfacce di Cugini e colleghi; i trend emergenti
7. Messaggio conclusivo sulle interfacce
8. **Modelli del testo**: perché il testo; prima definizione dell'**indice invertito** come matrice documenti × termini
9. Statistiche a livello di **lettere**; generazione casuale e **modelli di Markov** di ordine k (lettere e parole; legame con gli LLM)
10. La **legge di Zipf**: forma, formula, **long tail**, confronto con l'esponenziale, scala **log-log**, verifica sperimentale

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 13/10)
- Su e-learning (Moodle): slide sulle interfacce (con i riferimenti: libro e video di Marti Hearst, sezione sui linguaggi di query di *Modern Information Retrieval*) e nuove slide sui modelli del testo

---

## 1. Supporto al processo di ricerca

**L'idea.** Sostituire in qualche modo l'**intermediario** che non c'è più. Già visto: chiedere prima la query e poi (facoltativamente) la collezione.

Negli anni '90, visto che il linguaggio booleano era difficile, si provò ad affiancare all'utente degli assistenti alla maniera dell'Office Assistant, chiamati anche **wizard**. Erano però suggerimenti limitati e **tattici**: completamento della query, correzione dei refusi (Google oggi cerca direttamente la query corretta, e per tornare all'originale bisogna chiederlo esplicitamente), ricerche simili di altri utenti. Mancava un supporto **strategico** nel senso di Bates: come organizzare l'intera ricerca (prima qualche termine, poi leggere, capire meglio il bisogno, riformulare…).

---

## 2. La ricerca di Udine: FIRE, SAM, ERA

**La storia** (circa 30 anni fa, "quando ero giovane, coraggioso e stupido", dice il prof). Una serie di prototipi, finanziati da progetti nazionali ed europei, sviluppati in quasi dieci anni con molte tesi di studenti: si costruisce un prototipo, lo si valuta, si corregge ciò che non va nel successivo. (La valutazione di FIRE verrà ripresa quando si parlerà di valutazione.)

**FIRE.**
- Un'interfaccia "intelligente" sopra un sistema booleano, con **aiuto terminologico**: suggerire sinonimi, termini più generali o più specifici.
- Le relazioni fra termini venivano da un **thesaurus semantico costruito a mano**: un grafo con un nodo per termine e archi per le relazioni (sinonimia, più generale, più specifico). Piccolo, ma sufficiente per la collezione usata.
- Valutazione con **50 partecipanti** (studenti): l'aiuto terminologico era utile in parte. Ma la scoperta importante fu un'altra: gli utenti avevano **problemi strategici**. Per esempio, con troppi AND o NOT ottenevano **zero documenti**, anche ripetutamente, e senza documenti non si capisce meglio il bisogno.
- Inoltre spesso non si accorgevano che il problema era strategico e continuavano a ritoccare i termini: il sistema deve essere **proattivo** e interromperli ("guarda che hai un problema, prova a fare questo").

**SAM ed ERA.** Stessa idea: monitorare l'utente e, quando serve, dare suggerimenti proattivi sia **terminologici** sia **strategici**; in più, ricerche in **background** di cui mostrare i risultati. In ERA:
- i thesauri erano generati **dinamicamente** (c'è una tesi di circa 500 pagine sul metodo);
- la ricerca nel thesaurus partiva da **tutti i termini della query insieme** e non da ciascuno separatamente: un termine collegato a più termini della query è un candidato migliore. La valutazione mostrò un aiuto terminologico migliore.

**Il modello della sessione.**
- **Azione**: qualunque cosa l'utente faccia sull'interfaccia (clic, scroll, aggiungere un termine…).
- **Stato** della ricerca: un insieme di parametri (es. "non ha ancora cliccato *search*").
- La sequenza azioni–stati forma la **storia** della sessione; dalla storia si deducono le **situazioni** (anche più di una alla volta, che evolvono); dalle situazioni i **suggerimenti** (anche ordinati).
- L'inferenza era fatta da un **sistema esperto a regole** scritto a mano (erano gli anni '90, l'epoca dei sistemi esperti): regole del tipo "se l'azione è questa e la situazione è questa, allora suggerisci quest'altro".

**Esempi di azioni** (circa 30): termine aggiunto (anche con *low posting count* = pochi documenti lo contengono, o *zero posting count* = probabilmente un refuso), termine rimosso, documento letto (titolo e metadati), abstract espanso (contenuto letto), relevance feedback dato, *search* cliccato, navigazione manuale del thesaurus.

**Esempi di situazioni** (un numero simile), divise in:
- **critiche** (l'utente è bloccato): giudica ripetutamente **solo documenti non rilevanti**; sottomette ripetutamente **la stessa query**; la query contiene **molti termini con zero posting count** (refusi, argomento assente dalla collezione o terminologia sbagliata); la query recupera **zero documenti** (forse troppi AND/NOT); cambia continuamente la query **senza leggere** i documenti;
- **notevoli** (problema più lieve, si può fare meglio): giudica *quasi* solo non rilevanti; **pochi termini** nella query; termini con *low* posting count; **troppi** documenti recuperati.

**Esempi di suggerimenti**, divisi in:
- **hint** (rapidi): "leggi i documenti recuperati"; "smetti di leggere e modifica la query"; "hai pochi termini nella query";
- **advice** (attività cooperativa sistema–utente): "sfogliamo insieme il thesaurus e aggiungiamo termini"; "hai giudicato rilevante un documento di questo autore: facciamo insieme una **ricerca per autore**" (o per rivista). Si ispiravano a strategie, tattiche e stratagemmi di Bates, che fu contenta di vederne un'implementazione.

**Esempi di regole.**
- *Storia → situazione* (circa 20 regole): molte ricerche senza nessun documento letto → "documenti non letti"; ultima azione *search* e pochi risultati (sotto una soglia fissata) → "pochi documenti recuperati"; insieme recuperato simile a quello precedente → "insieme recuperato non cambiato"; solo giudizi negativi → "classificazione di soli non rilevanti".
- *Situazione → suggerimento*: soli non rilevanti → "smetti di leggere"; un giudizio positivo → "prova una ricerca per autore o per rivista"; insieme non cambiato → aiuto terminologico, oppure leggere i documenti per dare relevance feedback.

**Su arXiv.** Con un altro progetto europeo, in collaborazione con la **SISSA** di Trieste, un prototipo funzionante come involucro di **arXiv** (allora soprattutto fisica delle alte energie): casella della query, area dei suggerimenti (es. con una query di un solo termine: "aggiungi termini", "leggi qualche documento", lista di termini correlati candidati), risultati con relevance feedback; con una buona query e giudizi positivi il sistema "si arrendeva": nessun altro suggerimento.

**Dopo.** Anni dopo, alcuni ricercatori tedeschi hanno ripreso idee simili in **AssFox** (nome come risulta dalla trascrizione, incerto), un'estensione di Firefox sopra Google, oggi dismessa. Anche i suggerimenti di Google sono, in piccolo, la stessa cosa: un modello (molto più semplice) della sessione da cui derivano suggerimenti, studiati su larga scala.

---

## 3. Integrare navigazione e ricerca (cap. 8)

**L'idea.** Con un motore di ricerca si fa sia **ricerca** sia **navigazione** (si clicca un link, si seguono i link della pagina, si torna alla lista…). Alcuni, come **Matt Jones**, pensano che la lista ordinata sia il **"QWERTY dell'IR"**: come la tastiera QWERTY, non è la soluzione più efficiente (la Dvorak lo sarebbe), ma è lo standard per ragioni sociali. Ha senso quindi pensare ad alternative; la più ricorrente nella storia dell'IR è il **clustering/categorizzazione**.

**Scatter/Gather.** I documenti (recuperati, o anche tutta la collezione) vengono raggruppati in **cluster** di documenti simili; l'utente sceglie un cluster, che viene **ri-raggruppato** ("sparpagliato" e "raccolto" di nuovo), e così via. *Esempio*: da una collezione di informatica → cluster AI → cluster robotica → si leggono i documenti. Nell'interfaccia, per ogni cluster: numero di documenti, termini più caratteristici, titoli. Nell'esempio delle slide i cluster sembrano ruotare attorno a "star" (guerra e canzoni, film, astronomia, fiori…): guardandoli si capisce quale significato interessa.

**Mappe di Kohonen (self-organizing map).** Una rappresentazione bidimensionale "a macchie" basata su una rete neurale (il prof non ricorda i dettagli): ogni regione colorata contiene documenti correlati (musica, film, radio, persone…), regioni affini stanno **vicine** (es. *live* e *live music*), l'area è legata al numero di documenti. Si può mostrare così l'insieme dei risultati invece della lista. C'è anche una versione **3D** a paesaggio: ogni picco è un cluster (es. "molecole", "editoriali"), più alto e più chiaro = più documenti.

**Cluster gerarchici e termini ambigui.** Risultati organizzati in cartelle e sottocartelle per argomento. Utili soprattutto per le **query ambigue**: "tiger" può essere l'animale, Tiger Woods, una vecchia versione del sistema operativo del Mac, un cartone animato… quattro cartelle permettono di guardare solo quella giusta. Google fa al più un raggruppamento molto limitato.

**Credino e CloudCredo** (Fondazione Bordoni, Roma; versioni per i primi iPhone e poi per iPad).
- **Credino**: query "Rome", risultati come gerarchia di cluster (Italy, travel, city, guide, hotels, tours…, ciascuno con sottocluster), generati ed **etichettati automaticamente** (con i termini più comuni dei documenti) e con il numero di documenti. Pensato per **schermi piccoli**: in una schermata si "vedono" un centinaio di documenti, poi si apre la categoria per vedere gli snippet.
- **CloudCredo**: le stesse informazioni in una **tag cloud**: la dimensione del carattere è proporzionale al numero di documenti (es. Italy 28, guide 16, tour 9), un "+" accanto a ogni termine espande le sottocategorie. Meno ordinata ma più **compatta**.
- Esperimento al variare della dimensione dello schermo (dettagli quando si parlerà di valutazione). Anticipazione: le due rappresentazioni erano simili per soddisfazione e preferenze, e confrontabili con i 10 link (meglio per alcuni aspetti). Ma la gente usa comunque i 10 link.

---

## 4. Visualizzazione dell'informazione per le interfacce di ricerca (cap. 10)

**L'idea.** Applicare le tecniche della comunità di *information visualization* a termini, query, documenti, insiemi di documenti. In principio ha senso, in pratica è difficile perché sono concetti astratti: per una serie di numeri il grafico è perfetto, per un termine o un documento non c'è molto di meglio del termine o del documento stesso.

- **DLITE**: integra scelta della collezione, formulazione della query e presentazione. Si crea un "oggetto" query (es. i nomi di due autori) e lo si **trascina su una collezione** per eseguirla (al posto del pulsante *search*); i risultati sono disposti **in cerchio** attorno alla query; i documenti si possono trascinare in una cartella dei rilevanti; si conserva la storia delle query.
- **Cat-a-Cone** (nome come lo si ricostruisce dalla trascrizione): visualizzazione **3D** con animazioni per il dominio **medico**, dove la terminologia è cruciale. In alto il thesaurus **MeSH** (*Medical Subject Headings*) come albero da percorrere (es. MeSH → disturbi psichiatrici → comportamento → emozioni → *fear*, termini sempre più specifici verso le foglie); in basso i documenti recuperati come un **libro** da sfogliare ("documento 11 di 36"). Interfaccia definita dal prof "alla Star Wars".
- **Le tre interfacce di Cugini e colleghi**: ogni documento è una piccola icona-**istogramma**, con una barra colorata per ciascun termine della query (stessa idea di TileBars e SeeSoft):
  - a **spirale** (i documenti in ordine di rilevanza lungo la spirale; il prof non ricorda se si parte dal centro o dal bordo);
  - in uno **spazio 3D** i cui assi sono tre termini della query (es. *retire*, *commute*, *trains*, troncati): la posizione dice di quale termine parla di più il documento;
  - in un **cerchio** con i documenti simili raggruppati che sporgono insieme.

**Trend emergenti.** Il capitolo del libro è datato. Oggi il trend è la **conversational search** (sistemi che parlano come un umano e usano l'AI per riordinare i documenti); la ricerca **mobile**, allora emergente, è ormai lo standard (molti studi su come cambia il comportamento rispetto al desktop); anche la **social search** è stata molto studiata.

---

## 5. Messaggio conclusivo sulle interfacce

- Sono stati fatti **moltissimi tentativi**, alcuni valutati, altri no; la classificazione di Hearst non è perfetta (alcuni sistemi potrebbero stare in più categorie).
- È stato anche un primo sguardo alla **letteratura scientifica**.
- Lo scopo era capire **che cosa** un sistema di IR può dover implementare; nessuno implementa tutto. Dalle prossime lezioni: le principali tecniche per implementarne una parte.

---

## 6. Modelli del testo: l'indice invertito come matrice

**Perché il testo.** Il corso si occupa soprattutto di **text retrieval**: collezioni di documenti testuali (immagini, suoni, video richiederebbero tecniche completamente diverse). Si analizzano le proprietà del testo utili nella fase di **indexing**.

**Prima definizione di indice invertito** (provvisoria). Una matrice con:
- **una riga per documento** ($N$ righe: per il web decine di miliardi);
- **una colonna per termine** dell'indice (anche un milione: una lingua ha dell'ordine di 100 000 parole, ma ci possono essere più lingue, numeri, date…);
- in ogni cella **1** se il documento è indicizzato con quel termine, **0** altrimenti.

**Attenzione: "indicizzato con" non è "contiene".**
- Un termine come *the* compare in tutti i documenti ma non dice nulla: si può decidere di mettere tutta la colonna a 0, e a quel punto eliminarla dall'indice.
- Un documento può **non contenere** un termine ma essere linkato con quel termine nell'**anchor text** (la home page di IBM e *computer*): si può decidere di mettere 1, perché si vuole recuperarlo per quella query.

**Perché non si usa così.** La matrice è **sparsissima**. *Con i numeri*: un documento di circa 1000 termini, con un vocabolario di un milione di termini, ha circa 1000 uni e 999 000 zeri nella sua riga: solo un valore su mille è 1. Si spreca spazio per rappresentare zeri.

**Pesi invece di 0/1.** Si può generalizzare: 0 = termine non legato al documento, valori più alti = documento "più su" quel termine (in un libro su Java, *Java* compare molte più volte di *object oriented*). Come scegliere i pesi si vedrà fra qualche lezione.

---

## 7. Statistiche del testo: le lettere e i modelli di Markov

**Le lettere.** Le lettere non hanno tutte la stessa frequenza: in inglese sono molto frequenti E, T, A, O, I, N…, la meno frequente è la Z; in italiano la distribuzione è un po' diversa (più vocali), ma comunque **non uniforme**. Più è lungo il testo analizzato, più la distribuzione si stabilizza.

**Generare testo a caso.**
- **Ordine zero**: si genera ogni lettera con probabilità pari alla sua frequenza (es. probabilità circa 0,11 per la A o la E, circa 0,006 per la Q, secondo i numeri della slide come risultano dalla trascrizione). Il risultato non ha senso.
- **Modello di Markov di ordine superiore**: la probabilità di una lettera dipende dalla lettera (o dalle lettere) precedenti; servono tabelle per ogni coppia, terna… *Esempio in italiano*: dopo una *t* una *p* è quasi impossibile; dopo una *r*, e ancor più dopo *tr*, è molto probabile una vocale. Il testo generato diventa più "credibile".
- Per l'IR le lettere sono **inutili** (non portano significato); al più servono per giocare a Wordle.

**Le parole.** Lo stesso si può fare con le parole: ordine zero (frequenza di ogni parola) o ordine $k$ (ogni parola dipende dalle precedenti). Con ordini alti (es. 5) e testi molto lunghi si ottengono frasi quasi sintatticamente corrette. È l'antenato dell'addestramento degli **LLM**, che imparano i pesi della rete cercando di predire la parola successiva (e poi sanno fare anche cose sorprendenti).

---

## 8. La legge di Zipf

**Chi era Zipf.** Professore di linguistica, esperto sia di **filologia** sia di **statistica**: un ponte fra le "due culture" di Snow.

**L'idea.** Si ordinano le parole di una collezione per **frequenza decrescente** (rango 1 = la più frequente, probabilmente *the*; rango 2 la seconda, ecc.) e si mette in ordinata la frequenza (o probabilità) di ciascuna. La curva è discreta e ovviamente decrescente, ma ha una forma particolare:
- **testa** (*head*): pochissime parole con frequenza altissima (le prime 10 coprono gran parte della probabilità);
- **coda** (*tail*): moltissime parole rare, ma la coda **non va mai a zero**: è una **long tail**. Se la coda si azzerasse dopo 100 parole, scriveremmo usando solo 100 parole, il che non ha senso.

**I simboli del prof.** La legge di Zipf è una **power law**:
$$f(r) = \frac{C}{r^{\alpha}}$$
dove $r$ è il **rango**, $\alpha$ una costante (spesso vicina a **1**) e $C$ una **costante di normalizzazione** (le probabilità devono sommare a 1; nella trascrizione "zero", evidentemente un lapsus).

**Con i numeri.** Con $\alpha = 1$ e $C = 1$: $f(r) = 1/r$, cioè la seconda parola ha frequenza metà della prima, la terza un terzo, ecc. Nell'esempio della slide la parola più frequente ha frequenza circa 0,1 e la seconda circa 0,09 (valori come risultano dalla trascrizione).

**Confronto con l'esponenziale.** Se invece fosse $f(r) = C / 2^{r}$, la coda sarebbe **cortissima**: $2^{r}$ cresce molto più in fretta di $r^{\alpha}$, quindi $f$ crolla quasi subito a zero. Nel grafico del prof la curva $1/x$ scende lentamente, quella esponenziale dopo poco è praticamente zero. Ed è sensato: in una collezione si usano ben più di 100 parole, almeno migliaia.

**La scala log-log** (già vista da chi ha seguito *social computing*). Prendendo il logaritmo di entrambi i membri:
$$\log f(r) = \log C - \alpha \log r$$
Con $x = \log r$ e $y = \log f(r)$ è una **retta** con intercetta $\log C$ e pendenza $-\alpha$. Quindi: **una power law in scala log-log è una retta** (con $\alpha = 0{,}5$ la retta è meno inclinata), mentre l'esponenziale è una curva concava che precipita verso $-\infty$. È un modo semplice per riconoscere una power law.

**È quasi universale.** Vale per testi, autori e lingue diversi, sia per i termini sia per gli **stem** (la parte iniziale delle parole); compare anche nel **grafo del web** (seconda parte del corso) e nella dinamica delle popolazioni.

**Verifica sperimentale** (collezione **AP89**, dettagli più avanti). In scala log-log, ranghi fino a circa un milione: la retta di best fit approssima bene i dati fino a circa **10 000** termini; oltre circa 50 000 l'approssimazione peggiora e la coda reale è un po' **più corta** di quanto Zipf prevedrebbe (i termini a un certo punto finiscono). Resta comunque una buona approssimazione della distribuzione dei termini in una collezione.

**Prossima lezione:** altri dati sperimentali, la **legge di Heaps** e il risultato di **Luhn**.
