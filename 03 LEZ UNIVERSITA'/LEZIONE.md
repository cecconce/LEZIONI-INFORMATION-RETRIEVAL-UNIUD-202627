# 03 LEZ UNIVERSITA' – Fine della lezione 2 (endosistema ed ectosistema, due culture, il web); search user interfaces (libro di Marti Hearst): principi di progettazione, valutazione, il modello berry-picking e strategie/tattiche/stratagemmi di Bates; query specification: statistiche sulle query e linguaggi di interrogazione (keyword-based, pattern matching, strutturali)

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 06/10/2026, videolezione ore 16:34 (circa 1 h 44 min, con una pausa di circa 9 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Avvisi: questionario e Google Doc "Did you know"
2. Chiusura della lezione 2: perché l'IR è difficile (rilevanza, **endosistema** ed **ectosistema**, le **due culture** di Snow)
3. Il **web**: che cosa cambia (qualità, adversarial retrieval, query corte) e che cosa offre (anchor text, link, query log e click log, dwell time)
4. La ricerca "ubiqua" secondo Bruce Croft (query lunghe, desktop search)
5. **Search user interfaces**: la casella di ricerca, i "10 blue links", gli snippet, le AI overview, le query correlate, il knowledge graph
6. Il libro di **Marti Hearst** e il piano delle due lezioni
7. Cap. 1: principi di progettazione; cap. 2: **valutazione** delle interfacce (studi in laboratorio, sul campo, longitudinali, log e A/B test)
8. Cap. 3: critiche al modello classico, il modello **berry-picking** e **strategie, tattiche, stratagemmi** (Marcia Bates)
9. Cap. 4 (con il libro di Baeza-Yates e Ribeiro-Neto): **query specification**, lunghezza delle query, classificazione dei **linguaggi di interrogazione**
10. Query **keyword-based**: parole singole, frasi e prossimità, booleane, linguaggio naturale
11. Query di **pattern matching**: prefissi, suffissi, sottostringhe, intervalli, errori (**distanza di Levenshtein**), espressioni regolari
12. Query **strutturali**: struttura fissa (campi, BM25F), gerarchica, ipertestuale; la **query by example**

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 06/10)
- Su e-learning (Moodle): slide di questa lezione e della prossima (un unico file); il libro di Marti Hearst *Search User Interfaces* è scaricabile gratuitamente in PDF dal sito dell'autrice

---

## 1. Chiusura della lezione 2: perché l'IR è difficile

**L'idea.** Riassunto della seconda parte della lezione precedente: manca l'intermediario, si lavora a livello sintattico invece che semantico, la catena RIN → PIN → richiesta → query può perdere pezzi a ogni passo (percezione sbagliata, terminologia, vocabulary problem, formalizzazione), ci sono l'ASK e il label effect, la rilevanza è difficile da definire e ci sono più di 100 metriche di valutazione (la valutazione avrà lezioni dedicate).

**Endosistema ed ectosistema.** Si può guardare il sistema di IR **senza** l'utente (endosistema): la valutazione è più facile e oggettiva, ma riguarda una parte incompleta. Se si include l'utente (ectosistema) la valutazione è completa ma **soggettiva** (un sistema va bene per un utente e non per un altro) e difficile da ripetere. È una situazione quasi paradossale: oggettività contro completezza.

**Le due culture.** Il libro di C. P. Snow (anni '50) sulla separazione fra cultura umanistica e scientifica, che si guardano con sufficienza a vicenda. Nell'IR servono entrambe: senza l'utente la valutazione è incompleta, ma con l'utente servono metodi rigorosi. Secondo il prof questi sono anche buoni motivi per trovare l'IR interessante.

---

## 2. Il web: più difficile, ma con più risorse

**Che cosa cambia.** Niente intermediario (chiunque è utente, spesso non esperto); qualità media dei documenti più bassa che in biblioteca; **adversarial retrieval** (c'è chi cerca di ingannare il motore per far salire la propria pagina, per interessi economici); query di circa **2 parole**, quindi molto sottospecificate; numeri enormi (decine di miliardi di pagine); eterogeneità di utenti (lingue, culture, età) e di documenti.

**Che cosa offre.**
- **Anchor text**: il testo cliccabile di un link descrive bene la pagina *di destinazione*. Esempio storico: la home page di IBM non conteneva la parola "computer", ma compariva tra i primi risultati per quella query perché molte pagine la linkavano con "computer" nell'anchor text. Lo stesso meccanismo è stato sfruttato per il **Google bombing** ("miserable failure" → home page della Casa Bianca; in Italia l'equivalente verso il sito del governo): sintatticamente è identico, cambia solo l'intenzione.
- **Link** e **PageRank** (seconda parte del corso) per ordinare meglio le pagine.
- **Query log** e **click log**: quali risultati vengono cliccati e il **dwell time** (quanto si resta sulla pagina prima di tornare ai risultati) come indizio di interesse; anche i tag degli utenti.
- Per anni, dice Croft, la web search è stata l'applicazione che usava più dati di qualunque altra. Si è anche proposto di aggiungere al modello classico un riquadro per i termini di indicizzazione generati dagli utenti (anchor text, tag).

**In sintesi.** Web IR = IR + qualcos'altro; non è ovvio se sia più facile o più difficile. Ma il web non è tutta l'IR.

**Bruce Croft e la ricerca ubiqua** (talk del 2009): in futuro serviranno sistemi adatti anche a **query lunghe** (oggi arrivano anche per via degli LLM, che Croft non aveva previsto); il caso della **desktop search** è difficile perché mancano i dati (per privacy non si vuole dare a terzi le statistiche dei propri file, mentre il web è aperto a tutti).

---

## 3. Search user interfaces: c'è di più dei 10 blue links

**L'idea.** In queste due lezioni si guarda l'ectosistema, con l'utente dentro, attraverso l'interfaccia; dalla lezione successiva si passa "dietro" l'interfaccia. Molte interfacce proposte dai ricercatori non sono state adottate (alla fine si usa Google con i 10 link), ma servono a capire che cosa un sistema deve implementare e ad aprire temi di ricerca.

**I due pezzi di base.**
- **Espressione della query**: la piccola casella di ricerca, quasi uguale da più di 15 anni.
- **Presentazione dei risultati**: lista ordinata per rilevanza decrescente; per ogni risultato un link blu e uno **snippet**, cioè una breve descrizione del documento che deve dipendere dalla query. Esempio della desktop search del Mac: risultati **raggruppati** per tipo di file (applicazioni, documenti, cartelle, eventi del calendario).

**Perché non è così semplice.**
- **Come costruire lo snippet**: uno statico, generato solo dal documento, funziona male, perché lo stesso documento può essere rilevante per query diverse grazie a parti diverse (documento su banane e mele: per "banane" lo snippet deve parlare di banane).
- **Evidenziare i termini della query** (es. "darter habitat" in giallo) sembra utile, ma se la query è una domanda ("quanti abitanti ha il Pakistan?") va evidenziata la **risposta**, cioè il numero, non la parola Pakistan.
- Oggi spesso compare in cima un'**AI overview**: la query, soprattutto se è una domanda, viene passata anche a un chatbot (Gemini). Il corso si concentra sulla parte sottostante.
- Anche quella parte non è una semplice lista: risultati raggruppati (si potrebbero mostrare "10 blue folders", cartelle di documenti simili per autore, anno o argomento), **ricerche correlate** di altri utenti (aiutano con la terminologia), **domande correlate**, e per le domande il **knowledge graph** (query "quante persone vivono in Ucraina": il numero direttamente, la pagina Wikipedia, un grafico dell'andamento).

**Il libro di riferimento.** Marti Hearst, esperta di search user interfaces, scrisse il capitolo sulle interfacce nel libro di Baeza-Yates e Ribeiro-Neto (*Modern Information Retrieval*, il testo più diffuso di IR) e poi un libro intero sul tema. È un po' datato ma valido, e cerca di classificare le soluzioni. Dei 12 capitoli il prof tratterà soprattutto i capitoli 3, 4 e 5 (modelli del processo, specifica della query, presentazione dei risultati), poi riformulazione, supporto all'utente, integrazione con la navigazione, un po' di visualizzazione; la **personalizzazione** no (più vicina ai recommender system).

---

## 4. Principi di progettazione e valutazione (capp. 1–2)

**Principi** (dall'interazione uomo-macchina, trattata in altri corsi):
- **feedback informativo** (evidenziare i termini per far capire perché un documento è stato recuperato);
- **ridurre il carico cognitivo** (deve essere il sistema a ricordare le query precedenti, con un clic per tornarci, non l'utente);
- interfaccia **semplice** e **avanzata** (principiante/esperto, come fa Google);
- attenzione: molte tecniche di **visualizzazione** funzionano per i dati (un andamento → un grafico) ma male per il testo (una storia si racconta meglio con il testo stesso);
- anche l'estetica conta.

**Valutazione delle interfacce.**
- **Studio in laboratorio**: si portano potenziali utenti a usare il sistema (magari due versioni A e B).
- **Studio sul campo**: persone che usano il sistema per bisogni propri, misurando soddisfazione e prestazioni percepite.
- **Studio longitudinale**: come cambia il confronto nel tempo.
- **Studio sui log**: si guardano le interazioni registrate. È ciò che fa Google con l'**A/B testing**: una parte casuale degli utenti riceve la versione B. *Esempio semplificato*: se con la versione A gli utenti cliccano in media il secondo risultato e con la B il primo, la B mette prima il documento rilevante, quindi è migliore.
- Si possono anche combinare studi in laboratorio e sui log.

Nota del prof: nel libro la valutazione è al capitolo **2**, non in fondo: segno della sua importanza. Nel corso arriverà più avanti, dopo la tecnologia.

---

## 5. Modelli del processo di ricerca (cap. 3)

**Critiche al modello classico.** Il modello classico presuppone che:
- il bisogno informativo sia **statico**;
- la ricerca sia una successione di **raffinamenti** della query fino a quella "perfetta" che recupera tutti e soli i documenti rilevanti.

Ma: mentre legge e riformula, l'utente capisce cose nuove e il bisogno **cambia**; di solito è **impossibile** scrivere un'unica query che recuperi tutti e soli i rilevanti; e i documenti rilevanti già trovati non vanno buttati (l'utente li ha già salvati, non importa se le query successive li recuperano ancora).

**Il modello berry-picking (Marcia Bates).**

*L'idea.* Come quando si raccolgono i mirtilli: non si trova un secchio pieno, ma un cespuglio con qualche bacca, le si raccoglie una per una e si passa al cespuglio successivo. Allo stesso modo i documenti rilevanti si trovano **pochi alla volta**, lungo un percorso a zig-zag nello spazio delle query: una query dà qualche documento, la successiva altri, una non ne dà nessuno (non importa), si cambia ancora…

*Che cosa spiega.*
- Il bisogno può **spostarsi** durante la sessione, e anche il bisogno iniziale può diventare irrilevante.
- Anche **zero risultati** sono informazione: cerco un libro per titolo in biblioteca e non trovo nulla → o la biblioteca non lo ha o ricordo male il titolo, e il bisogno cambia (cambio biblioteca o libro).
- Lo stato di conoscenza dell'utente cambia (impara termini nuovi).

**Strategie, tattiche, stratagemmi (Bates; il prof colloca questo lavoro e il berry-picking più o meno intorno al 1980).**
- **Strategia**: il piano generale della ricerca. *Esempio*: se mi aspetto molti documenti, uso AND invece di OR per restringere; oppure una ricerca **a faccette**: cerco prima un aspetto del bisogno, poi l'altro, e poi li combino quando conosco meglio il dominio.
- **Tattica**: un'azione specifica in un punto della ricerca. *Esempio*: trovato un documento rilevante, cerco altri lavori dello **stesso autore** (gli autori tendono a scrivere sugli stessi temi).
- **Stratagemma** (nella trascrizione a tratti confuso con "strategia" – trascrizione incerta): piccoli trucchi, come aggiungere sinonimi, per trovare **un altro** documento rilevante, non la query perfetta.

Il prof ha usato queste idee in un'implementazione che mostrerà nella prossima lezione.

---

## 6. Query specification: statistiche (cap. 4)

**Con i numeri.** Dalla distribuzione della lunghezza delle query dei motori web riportata da Hearst: circa il **75%** delle query ha da **1 a 3 termini**, e solo circa il **10%** usa operatori booleani o altri operatori offerti dal motore. Sono dati che possono cambiare nel tempo, ma le query restano corte.

---

## 7. I linguaggi di interrogazione

**L'idea.** Il linguaggio di interrogazione è la sintassi offerta all'utente: quali query può sottomettere (non ancora *come* il sistema risponde). La classificazione segue la sezione 7.1 di *Modern Information Retrieval* (Baeza-Yates, Ribeiro-Neto), generale anche se non completa. Tre gruppi:

| Gruppo | Sottotipi |
|---|---|
| **Keyword-based** | parole singole; contestuali (frase, prossimità); booleane (pure, fuzzy, coordination level); linguaggio naturale |
| **Pattern matching** | parole, prefissi, suffissi, sottostringhe, intervalli, con errori, espressioni regolari, pattern estesi |
| **Strutturali** | struttura fissa, gerarchica, ipertestuale |

La scelta è una **decisione di progetto** (dipende dagli utenti) ma anche dal modello sottostante: per esempio un sistema puramente **vettoriale** (modello che si vedrà più avanti) non supporta le query booleane.

### 7.1 Keyword-based

- **Parole singole**: quasi tutti i sistemi le accettano; si recuperano i documenti che contengono la parola. Problemi: **che cos'è una parola** (*online* e *on-line* dovrebbero coincidere, *knowledge-based* sono forse due parole: il separatore è arbitrario) e **non tutte le parole valgono uguale**. "the" è inutile perché sta in tutti i documenti; all'estremo opposto, una parola che compare in **un solo documento** può essere importantissima per quel documento, ma più spesso è un **refuso** dell'autore, che nessuno cercherà. Se ne riparlerà.
- **Contestuali**:
  - **frase**: di solito con le virgolette, `"web search"` → *web* e *search* vicine, non in capitoli diversi; si potrebbe implementare in modo più flessibile (un operatore che accetti anche "enhance their retrieval" per la frase *enhance retrieval*), ma tutti usano la versione semplice;
  - **prossimità**: `enhance NEAR/4 retrieval` → al più 4 parole in mezzo (es. "enhance the power of retrieval").
- **Booleane**: atomi collegati da AND, OR, NOT (`information AND retrieval` richiede entrambi i termini; con OR ne basta uno). Fino agli anni '90 circa (prima del web) la maggior parte dei sistemi era booleana. Problemi:
  - per i non esperti è difficile: "mi interessano scacchi e boxe" detto a un bibliotecario significa un libro sugli scacchi e uno sulla boxe, mentre AND chiede documenti che parlino di **entrambi** (il prof nota ridendo che esistono documenti sullo scacchiboxe, quindi l'esempio non è perfetto). AND e OR del linguaggio naturale non coincidono con quelli della logica;
  - un documento o è recuperato o no, quindi è difficile **ordinare**: da qui i tentativi con la **logica fuzzy** e il **coordination level** (ordinare per quanti termini della query contiene il documento, soluzione grossolana).
- **Linguaggio naturale**: l'utente scrive ciò che vuole; i primi sistemi lo convertivano in una formula booleana. Chiedere di **pronunciare** la query invece di scriverla può attenuare il label effect.

### 7.2 Pattern matching

- **Prefisso**: `info*` → information, informative, informatics (qui sensato); ma `comp*` recupera computer e computation e anche compare, companion: il significato non sta sempre nel prefisso.
- **Suffisso**: poco utile, il suffisso di solito non porta significato: `*ter` → computer, painter, smarter; `*relevant` → relevant **e** irrelevant, cioè una cosa e il suo contrario.
- **Sottostringa**: tronca inizio e fine; poco interessante (ancora peggio se applicata a frasi intere).
- **Intervallo**: per le parole ha poco senso (fra *held* e *hold* in ordine lessicografico ci sono parole scollegate); utilissimo per **numeri e date** (case con prezzo fra x e y, guerre fra due date, pesi, altezze, cifre).
- **Con errori** (refusi, OCR imperfetto, varianti): si definisce una **distanza fra parole**, la più nota è la **distanza di Levenshtein** (*edit distance*): il numero minimo di operazioni (inserimento, cancellazione, sostituzione di un carattere) per trasformare una parola nell'altra.

  *Con i numeri.* Da *color*, a distanza 1: *colour* (grafia britannica, inserendo la u) e *colors* (plurale) – di solito vanno bene. *Colours* è a distanza 2. A distanza 2 però si trovano anche parole non più pertinenti (nella trascrizione un esempio come *cooler* – trascrizione incerta). Il prof ha provato a cercare il proprio cognome con due r e Google ha proposto la grafia corretta "Mizzaro". La tecnica si usa anche nelle banche dati di **DNA e proteine**, dove gli errori sono comuni.
- **Espressioni regolari**: stringa vuota, unione, concatenazione, ripetizione (dal corso di fondamenti di informatica); il prof ironizza: "buona fortuna" a trovare utenti capaci di usarle. Si possono offrire versioni semplificate: maiuscole/minuscole indifferenti, intervalli (una cifra 0–9), complementi (non-cifra), enumerazioni (le vocali), wildcard, e combinazioni con la distanza di Levenshtein.

**Attenzione: più potenza = più complessità.** Tutto si può combinare (booleane + prossimità + pattern), ma l'ordinamento diventa più difficile non solo da calcolare, anche da **decidere**: con una query di due termini, è meglio un documento con un errore in ciascun termine o uno con due errori in un termine e zero nell'altro? Non c'è una risposta concettualmente fondata; qualunque scelta è un po' arbitraria e incide sulla soddisfazione dell'utente.

### 7.3 Query strutturali

**L'idea.** La struttura è la differenza principale fra database e IR, ma anche i documenti hanno una loro struttura, ancora di più con HTML e XML, e la si può usare per specificare meglio il bisogno.

- **Struttura fissa**: un'email ha mittente, destinatari, oggetto, corpo, allegati; cercare un termine nell'oggetto è diverso da cercarlo nel corpo. La ricerca avanzata di **Google Scholar** permette di cercare parole ovunque o solo nel **titolo**, articoli di un certo **autore**, pubblicati in una certa **rivista** o in un certo **intervallo di anni**: sono i **metadati** del documento.

  *Il problema*: come combinare l'importanza dei termini nei diversi campi. Query "Java": meglio un documento con Java **una volta nel titolo** e mai nel corpo, o uno con Java **due volte nel corpo** e mai nel titolo? Il titolo pesa di più, ma quanto? E con 10 o 100 occorrenze nel corpo? Il punto in cui si cambia scelta è arbitrario. Inoltre, come mostrato da un articolo di **Hugo Zaragoza e Steve Robertson**, sommare in modo intuitivo i pesi dei vari campi non funziona; hanno proposto una modifica della formula di ranking **BM25** (formula famosissima dell'IR), detta **BM25F** (F = *fields*).
- **Struttura gerarchica**: un libro come **albero** (libro → capitoli → sezioni → sottosezioni → paragrafi, figure, tabelle). Permette query come "il libro con una figura nel terzo o quarto capitolo la cui didascalia conteneva *Java*", che una semplice ricerca della parola non distinguerebbe.
- **Struttura ipertestuale**: un testo non lineare, un grafo di nodi collegati da link (il web è l'esempio più noto; c'erano ipertesti anche prima, e un romanzo di Italo Calvino ha una struttura quasi ipertestuale). Si può cercare, ad esempio, nell'intorno di un nodo. Se ne parlerà nell'ultima parte del corso.

**Che cosa manca alla classificazione: la query by example.** Si usa un **documento come query**: "trovami cose simili a questo". Naturale per le **immagini** (fin dall'inizio uno dei modi principali di cercarle), per modelli 3D, per la **musica** (app in cui si canticchia una melodia o si fa ascoltare un pezzo, come Shazam), ma anche per i testi ("libri simili a questo"). Collegato alle query lunghe di Croft.

**In sintesi.** Dietro "una casella di ricerca" ci sono molte alternative possibili. Nella prossima lezione: una rassegna di interfacce grafiche concrete, a partire dalla formulazione della query. (Il prof ha accennato a un possibile *extra talk* su BM25F, ma deve verificare se si può ancora fare.)

---

## Esercizi proposti dal prof (da fare)

- Compilare il questionario del corso (se non già fatto) entro la lezione successiva.
- Completare i commenti nel Google Doc "Did you know" entro mercoledì.
