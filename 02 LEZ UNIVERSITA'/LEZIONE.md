# 02 LEZ UNIVERSITA' – Collegamenti con altri corsi; il modello classico dell'IR (punto di vista dell'utente e del sistema, indexing); l'information need (topic, task, context, high recall e high precision, reale e percepito); che cosa non è IR (database, question answering, NLP, RAG); perché l'IR è difficile (intermediario, livelli del bisogno, livello cognitivo e sintattico, informazione, valutazione, vocabulary problem, ASK, label effect)

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 02/10/2026, videolezione ore 12:33 (circa 1 h 47 min); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Riepilogo della lezione 1 e **collegamenti con altri corsi**
2. Consigli: il TED talk sulla **filter bubble** e un video di Tim Berners-Lee sugli open data
3. Che cos'è l'IR dal punto di vista dell'**utente** e del **sistema**; l'**indexing**
4. Il **modello classico** dell'IR (documenti, indexing, information need, query, matching, reformulation)
5. L'**information need** attraverso esempi: topic, recency, **high recall** e **high precision**, documenti invece di risposte, bisogno **reale** contro **percepito**
6. **Topic, task, context**
7. Che cosa **non** è IR: database (dati/informazione), question answering, NLP e chatbot; approcci integrati e **RAG**
8. Perché l'IR non è perfetto: un modello più dettagliato e l'**intermediario**
9. I livelli del bisogno: RIN → PIN → richiesta → query
10. Livello **cognitivo/semantico** contro livello **sintattico** (evidence-based IR)
11. L'informazione non si "trasferisce" semplicemente dall'autore al lettore
12. Problemi aperti: nessuna teoria formale dell'informazione, **valutazione** (precision/recall, *dark matter*), terminologia, **vocabulary problem**, **ASK**, **label effect**

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 02/10)
- Su e-learning (Moodle): slide della lezione con la bibliografia usata; link ai video di Eli Pariser (TED, *filter bubble*) e di Tim Berners-Lee (open data)

---

## 1. Collegamenti con altri corsi

- **Algoritmi e strutture dati**: nell'implementazione di un sistema di IR serviranno ad esempio le **liste concatenate**.
- **Teoria dell'informazione**: alcuni modelli di IR si basano su nozioni di teoria dell'informazione; per **comprimere** i dati si usano codici ideati in quel campo; alcune metriche di valutazione usano il contenuto informativo alla Shannon.
- **Interazione uomo-macchina**: dalla prossima settimana, le tante interfacce provate per la ricerca di informazione (e perché alla fine si usano i "10 link blu").
- **Basi di dati**: dati strutturati contro non strutturati, ma anche integrazioni (database che ordinano le tuple, IR che sfrutta la struttura HTML: titolo, intestazioni, grassetti…).
- **Network science** (corsi dei proff. Franceschetti e Fasino): il web come grafo, importante nella seconda parte; qui con un taglio meno matematico e più applicativo.
- **Information filtering / recommender system** (corso del prof. Roitero): Belkin e Croft, *"due facce della stessa medaglia"*. Nel **retrieval** i documenti sono statici e la query cambia; nel **filtering** la "query" è permanente e i documenti arrivano in flusso (Spotify, Netflix, Facebook).
- **AI, machine learning, deep learning**: classificazione e clustering; il **re-ranking** con LLM; l'idea di Zhai che l'AGI ha bisogno dell'IR.
- **Informatica medica**: in medicina la terminologia è molto precisa; termini che a noi sembrano sinonimi (es. mal di testa / emicrania) per un medico possono essere diversi, e questo conta per un sistema di IR.
- **Sistemi informativi** in senso lato: data mining, knowledge management, IR, recommender, clustering, classificazione.

---

## 2. Consigli di visione

- Il TED talk di **Eli Pariser** che ha introdotto la nozione di **filter bubble** (oggi si parla più spesso di *echo chamber*): ci si tornerà nel corso.
- Un video di **Tim Berners-Lee** (inventore del web) sulla battaglia per gli **open data**.

---

## 3. Utente e sistema

**Dal punto di vista dell'utente.** C'è un sistema che lavora su un insieme di documenti (testi, ma anche immagini, articoli scientifici, luoghi geografici…), detto **collezione**. L'utente ha un **bisogno informativo**, scrive una **query** e la sottomette; il sistema restituisce documenti, di solito **ordinati per rilevanza decrescente** (non è l'unica possibilità: si possono anche presentare **raggruppati** per aspetto della query, come Google fa in parte). L'utente esamina i documenti; se non è soddisfatto **riformula** la query. La riformulazione non è solo correggere un refuso o usare un sinonimo: leggendo i documenti l'utente capisce meglio il bisogno, o il bisogno stesso **cambia** (un "buco" si riempie e magari se ne apre un altro).

**Dal punto di vista del sistema.** C'è una collezione; arriva una query, se ne estraggono i termini e si recuperano i documenti che li contengono. Alcuni termini pesano più di altri: gli articoli non dicono nulla (li contengono tutti i documenti), i nomi propri moltissimo (la query "Trump" fa capire subito l'argomento, la query "the" no).

**Indexing.** Per rispondere in modo **efficiente** (e anche più **efficace**) il sistema pre-elabora la collezione e costruisce strutture dati ausiliarie, l'**indice**: per esempio, per ogni termine, quali documenti lo contengono. Così non serve leggere ogni documento al momento della query come fa `grep`. Come l'**indice analitico** in fondo a un libro (termine → pagine). L'indice permette anche di conoscere i termini più frequenti, e quindi di accorgersi che un termine con un refuso non compare nella collezione e suggerire la correzione (come fa Google, che a volte cerca direttamente la query "corretta").

---

## 4. Il modello classico

**L'idea.** È lo schema presente in tutti i libri (la battuta del prof: cambia solo se la parte sinistra e destra sono scambiate).

- **Entità**: documenti, documenti indicizzati, information need, query, documenti recuperati.
- **Processi** (riquadri con angoli arrotondati): **indexing** (documenti → documenti indicizzati), **expression** (information need → query), **matching** (query ↔ documenti indicizzati → documenti recuperati), **reformulation** (l'utente esamina i risultati e modifica query o bisogno, e il ciclo ricomincia).

---

## 5. L'information need attraverso esempi

Nota: gli esempi sono **rappresentazioni scritte** di bisogni informativi; il bisogno in sé non si vede né si tocca, sta nella relazione fra la testa dell'utente, l'informazione disponibile e i suoi obiettivi.

1. **Java 1.4 contro Java 5** (il prof deve preparare in fretta una lezione per studenti del primo anno): servono pochi documenti, possibilmente un riassunto delle differenze, comprensibili dagli studenti. Il **topic** conta, ma non basta: un documento sull'implementazione della JVM sarebbe in tema ma inutile. Con informazione tecnica i sistemi funzionano bene (terminologia precisa).
2. **Hotel Hilton di Parigi** (prenotare la suite dopo aver vinto alla lotteria): la query "Paris Hilton" rischia di restituire notizie sulla celebrità omonima. Serve **un solo** documento: è il caso del pulsante "Mi sento fortunato" (se Google fosse perfetto, si cliccherebbe sempre quello).
3. **"Trump sta per essere arrestato"** (notizia inventata per l'esempio): non basta un documento qualsiasi su Trump, serve quella notizia specifica, e la **recency** è fondamentale (documenti di stamattina).
4. **Dottorando che vuole cambiare argomento** e studiare la valutazione in IR: vuole **tutti** i documenti sul tema, per non reinventare cose già fatte. È un bisogno ad **alto recall**: accetta documenti non rilevanti, ma non accetta di perderne di rilevanti.
5. **Ci saranno nuovi episodi di Black Mirror?** Una domanda sì/no: basta un buon documento, bisogno ad **alta precisione** (come l'Hilton).
6. **Fondare una nuova azienda di data science**, avrà successo? Servono informazioni su clienti, concorrenti, finanziatori, aspetti legali e di privacy, con molte query. Un sistema di IR classico **non dà risposte, dà documenti**, da cui l'utente costruisce la risposta. (Le risposte generate dall'AI in cima a Google vengono da un LLM integrato con il sistema di IR, che resta quello dei 10 link.)
7. **Turista in Giappone** con una mappa di carta in giapponese, mentre gli sta cadendo addosso un pianoforte: il bisogno **percepito** è orientarsi, quello **reale** è sapere di essere in pericolo. Il bisogno percepito può essere diverso da quello reale.

---

## 6. Topic, task, context

- **Topic**: di che cosa parla un documento; una query di solito dice di che cosa devono parlare i documenti cercati.
- **Task**: che cosa l'utente deve fare con i documenti trovati (per la lezione su Java, un documento in tema ma troppo tecnico, troppo lungo o nella lingua sbagliata è inutile).
- **Context**: tutto il resto, ad esempio ciò che l'utente già sa (non parlare giapponese), quanto tempo ha per leggere, dove si trova (cerco una farmacia **vicina** e magari **aperta** quando ci arrivo, non una a Roma).

**In sintesi.** Un information need non si afferra ma si può descrivere: ha componenti (topic, task, context), può essere ad alto recall o ad alta precisione, ben definito o mal definito (se non si conosce la terminologia), e il bisogno reale può differire da quello percepito; anche **esprimerlo** può essere difficile. Le stesse caratteristiche valgono per i documenti: un documento può essere rilevante per il topic ma non per il task o il contesto (se ne riparlerà con la valutazione).

---

## 7. Che cosa non è IR

- **Database**: si dice che i database trattano **dati** e l'IR **informazione**. Il dato è più oggettivo, l'informazione più soggettiva ("ciò che ottieni quando ricevi un dato": dalla mia data di nascita ricavi la mia età). L'IR punta alla **semantica** (documenti che soddisfano un bisogno, non solo che contengono un termine), il database a vincoli sintattici precisi. Per una persona è più naturale scrivere testi che informazioni strutturate.
- **Question answering**: riceve domande e dà **risposte**; l'IR dà documenti. Inoltre l'IR lavora tradizionalmente su collezioni enormi, il QA su scenari più piccoli.
- **NLP, chatbot, LLM**: Google è diverso da Gemini o ChatGPT.

**Ma nella pratica i confini sfumano**: motori che usano un LLM per capire meglio query in linguaggio naturale, AI overview generate insieme al motore di ricerca, database che ordinano i risultati. E soprattutto la **RAG** (*Retrieval-Augmented Generation*): un sistema generativo che risponde non solo con la conoscenza nei pesi della rete, ma interrogando un sistema di IR, leggendo i documenti trovati e usandone il contenuto. Qui l'**utente del sistema di IR è un'AI**, non una persona. Senza accesso a documenti successivi al "congelamento" dei pesi, un'AI non può rispondere bene su fatti appena accaduti (collegato all'idea di Zhai sull'AGI).

---

## 8. Perché l'IR non è perfetto: l'intermediario

**L'idea.** Nessun sistema di IR dà risultati perfetti (nessuna metrica arriva al 100%), non per incapacità di chi li costruisce (ci si lavora dagli anni '50) ma perché il problema è **difficile**.

**Un modello più dettagliato** (dalla tesi di dottorato del prof) aggiunge al modello classico:
- la **creazione del documento** da parte di un autore, prima dell'indexing;
- il **problema** o obiettivo dell'utente da cui nasce il bisogno, e la distinzione fra bisogno **reale** e **percepito**;
- l'**intermediario**: una persona esperta che aiuta l'utente a esprimere il bisogno, a scrivere la query nel linguaggio formale del sistema, ad analizzare i risultati e a riformulare.

**Non è un'invenzione.** Prima che Google rendesse l'IR una *commodity*, i sistemi erano pochi (biblioteche, centri di ricerca, archivi) e li usava un esperto: il **bibliotecario** o l'esperto d'archivio. Conosceva la terminologia (anche con thesauri, dizionari, liste di termini), sapeva grosso modo che cosa conteneva la collezione (se una ricerca avrebbe dato troppi o troppo pochi risultati), conosceva le **strategie di ricerca** (per il dottorando: prima un libro sul tema, poi un articolo di rassegna recente…) e faceva un po' da **psicologo**, ponendo le domande giuste ("intende proprio questo o le interessa altro?"). Serviva anche perché le interfacce di allora erano scarse.

Oggi gli intermediari non ci sono più: troppi utenti e troppi sistemi (ogni applicazione ha la sua casella di ricerca). I sistemi devono funzionare bene **senza** quella componente chiave: è un motivo di difficoltà.

---

## 9. I livelli del bisogno

Una possibile catena (non l'unica):

1. **RIN** – *real information need*: che cosa serve davvero all'utente;
2. **PIN** – *perceived information need*: che cosa l'utente crede di volere, cioè che cosa lo renderebbe soddisfatto (anche se il bisogno reale resta insoddisfatto);
3. **richiesta** espressa all'intermediario in linguaggio naturale: che cosa potrebbe sapere il sistema se capisse il linguaggio naturale;
4. **query** formalizzata nel linguaggio del sistema (virgolette, `+`, parentesi, AND…): ciò su cui il sistema lavora davvero.

Ogni passaggio può perdere qualcosa: se il bisogno reale riguarda X ma la query sono due termini su altro, il sistema non ha modo di soddisfarlo.

---

## 10. Livello cognitivo e livello sintattico

**L'idea.** Idealmente, a livello **cognitivo/semantico**, sistema e utente dialogherebbero capendosi (come se il sistema leggesse nella mente). Non sappiamo farlo, quindi in pratica si lavora a livello **sintattico** ("word crunching"): si confrontano i termini della query con quelli dei documenti. È un IR basato sulle **evidenze** disponibili, usate come approssimazione del livello semantico:
- termini della query, dei documenti, dell'intera collezione;
- query di altri utenti, relazioni fra termini;
- comportamento dell'utente (clic sui link, riformulazioni continue), ora del giorno, query più frequenti…

**Con un esempio.** Una strategia brutale ma che di solito funziona: scartare dalla query le parole che non portano informazione (articoli, preposizioni…). Fallisce però con "to be or not to be", fatta solo di quelle parole ma chiarissima (l'Amleto di Shakespeare). In decenni la comunità ha sviluppato strategie a livello sintattico che funzionano comunque bene.

---

## 11. Informazione: autore e lettore

**L'idea.** Nella visione classica l'autore "mette" informazione in un documento e il sistema lo recupera quando quell'informazione serve. Ma ciò che il lettore ricava non coincide con ciò che l'autore aveva in mente: un libro in giapponese non dà nulla a chi non conosce la lingua; per poesie e canzoni la soggettività è evidente; anche la dimostrazione di un teorema la capisce solo chi ha il background giusto. Per alcuni l'idea stessa di "immagazzinare" informazione in un documento è sbagliata.

**L'informazione non è solo un fenomeno tecnologico.** Oltre all'"era dell'informazione" (internet, information overload), nell'ultimo secolo la scienza ha prodotto molti risultati sull'informazione (Shannon, Chaitin, Kolmogorov, Solomonoff, Gödel, Turing, Bateson, la semiotica…), ma non ne abbiamo una comprensione paragonabile a quella di materia ed energia. Gli strumenti classici non funzionano: Galileo (vero o leggenda) poteva **astrarre** dal colore dei corpi lasciati cadere dalla torre di Pisa; con l'informazione, se astrai, perdi informazione. Bateson: anche **nessuna informazione è informazione** (la telefonata attesa che non arriva, il segnale che una spia non riceve: zero bit alla Shannon, ma un significato).

---

## 12. Problemi aperti

- **Nessuna teoria formale completa dell'informazione**: l'IR lavora senza una base formale, e anche concetti centrali come la **rilevanza** non sono definiti con chiarezza.
- **Valutazione difficile.** Nel cerchio della collezione, per una query, ci sono i documenti **rilevanti** (blu) e quelli **recuperati** dal sistema (rossi), che non coincidono mai. Restringendo l'insieme recuperato dentro quello rilevante si ottiene alta **precisione**; allargandolo fino a comprenderlo, alto **recall**. Non basta scegliere la misura in base al tipo di bisogno: è facilissimo ottenere il massimo in una delle due (per il recall basta restituire **tutta la collezione**, un sistema inutile). Anche la **media** delle due non va: restituendo tutto si ha recall 100% e precisione circa 0, quindi media 50% "senza fare niente" (come partire da metà dei punti a un esame solo perché ci si presenta). Esistono più di **100 metriche** e non è chiaro quale metodologia usare.
- **Dark matter** (espressione di Peter Ingwersen, dalla materia oscura della fisica): nelle grandi collezioni non si sa quanti documenti rilevanti esistano davvero; si conoscono quelli recuperati, ma recuperandone uno in più potrebbe saltarne fuori un altro rilevante. Ci sono rimedi, se ne parlerà più avanti.
- **Terminologia** dei ricercatori: "rilevanza" ha molti significati (il prof ricorda un'ora di discussione accesa fra Ingwersen e Belkin che stavano parlando di due nozioni diverse, finita con un bicchiere di vino).
- **Vocabulary problem**: mismatch fra i termini dell'autore e quelli di chi cerca (un libro di algebra lineare non viene trovato con "geometria" se quel termine non compare e il sistema non ha altri strumenti). Può dipendere da grafie diverse, sinonimi, termini ambigui, lingue diverse, e dal fatto che l'utente spesso non conosce la terminologia del campo.
- **ASK – Anomalous State of Knowledge** (Nick Belkin, circa 40 anni fa): chi cerca è in uno stato di conoscenza "anomalo", perché vuole trovare qualcosa ma non sa esattamente che cosa (altrimenti non dovrebbe cercarlo). Non è solo un problema di parole: non si può descrivere un buco nella propria testa. Proposte di nomi alternativi: stato *incompleto*, *incerto*… Steve Robertson, a SIGIR 2025, ha chiesto se un LLM possa avere un ASK; per il prof sì: quando **allucina**, avrebbe bisogno di capire che sta sbagliando e di cercare informazione (ad esempio con la RAG).
- **Label effect** (verificato sperimentalmente): anche davanti a un intermediario umano, gli utenti esprimono il bisogno in modo molto povero, con poche **etichette** sul topic ("documenti sulle differenze fra Java 1.4 e Java 5") invece della descrizione completa. Con una casella di ricerca e senza intermediario che faccia domande è anche peggio: la lunghezza media delle query su Google è di circa **2 termini**, anche con le query vocali. Un esperimento che allargava la casella di ricerca ha visto un certo effetto sulla lunghezza delle query (il prof non ricorda i dettagli).

**Riepilogo.** L'ideale sarebbe capire documenti, query e bisogni (reali, non solo percepiti) a livello semantico; in pratica i sistemi lavorano sulle evidenze disponibili. A questo si aggiungono la natura sfuggente dell'informazione, il vocabulary problem, l'ASK, il label effect e la difficoltà della valutazione: c'è molto spazio di miglioramento sia per i sistemi sia per l'interazione utente-sistema. (La parte finale sul web è stata saltata per mancanza di tempo.)

---

## Esercizi proposti dal prof (da fare)

- Completare i compiti della lezione 1 (questionario e Google Doc sul video "Did You Know").
- Trovare il termine inglese corrispondente a "emicrania" (oltre a *headache*) e dirlo alla prossima lezione.
- Facoltativo: guardare il TED talk di Eli Pariser sulla filter bubble e il video di Tim Berners-Lee sugli open data.
