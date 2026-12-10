# 01 LEZ UNIVERSITA' – Presentazione del corso: che cos'è l'Information Retrieval, motivazioni, dati strutturati e non strutturati, programma, esame ed extra activity, testi di riferimento

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 29/09/2026, videolezione ore 16:32 (circa 1 h 31 min); lezione in inglese (con qualche passaggio trascritto in italiano)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Organizzazione: lingua del corso, slide e registrazioni su e-learning
2. Chi è il docente (l'"astro-informatico")
3. **Definizione** di Information Retrieval (IR) e confronto con Google e con `grep`
4. Perché cercare non è banale: il **paradosso di Menone** e l'eccesso di informazione
5. I due obiettivi del corso: insegnare la disciplina e avvicinarsi alla **letteratura scientifica**
6. **Motivazioni**: storia (Memex di Vannevar Bush, bibliotecari, Google), disciplina pratica, *ubiquitous search*, problemi concettuali (informazione, information need, rilevanza), campo di ricerca "caldo"
7. Il web esiste così perché esistono i motori di ricerca (e viceversa)
8. IR e AI: due articoli recenti
9. Dati **strutturati** e **non strutturati**: database contro IR
10. Programma: parte 1 (IR classico), parte 2 (web), argomenti speciali
11. Esame orale, **extra activity** (presentazione di un articolo), laboratorio
12. Testi di riferimento e compiti per casa

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 29/09)
- Su e-learning: slide della lezione, registrazioni, questionario iniziale, Google Doc per i commenti al video "Did You Know"

---

## 1. Organizzazione

Il corso si tiene in **inglese** se in aula ci sono studenti che non parlano italiano (o che avvisano di voler seguire le registrazioni), altrimenti il prof passa all'italiano. Slide e videoregistrazioni sono su **e-learning** (con Teams come backup). Il corso ha due nomi, *Information Retrieval* e *Web Information Retrieval*, a seconda del corso di laurea: il contenuto è lo stesso.

---

## 2. Il docente

Stefano Mizzaro fa ricerca in IR da oltre 30 anni (dal 1993), oltre che su crowdsourcing, AI, rilevazione della disinformazione, dispositivi mobili; sia con studi sperimentali (costruire e valutare sistemi) sia teorici (sta scrivendo un libro sulla teoria della misura con alcuni colleghi). Insegna IR da circa 20 anni.

Si definisce un "informatico fallito" (riprendendo un sociologo che si definiva sociologo fallito): non lavora nel nucleo dell'informatica ma alla **frontiera** con il resto del mondo. Paragone con la fisica: c'è chi studia le particelle e chi l'universo; lui si sente più un **"astro-informatico"**.

---

## 3. Che cos'è l'Information Retrieval

**La definizione (Manning e colleghi).** L'IR consiste nel trovare materiale (di solito **documenti**) di natura **non strutturata** (di solito **testo**) che soddisfa un **bisogno informativo** (*information need*), all'interno di **grandi collezioni** (su server locali o su internet).

**Con un esempio.** L'IR studia **che cosa c'è dentro Google** e come funziona. `grep` (Unix) invece non è IR:
- legge i file in tempo reale, quindi su un disco da un terabyte impiega un'eternità; Google risponde in una frazione di secondo indicizzando decine di miliardi di pagine;
- `grep` restituisce i risultati in ordine alfabetico dei file; Google dà una **lista ordinata per rilevanza** (il primo risultato dovrebbe essere più rilevante del secondo…);
- le collezioni sono grandi e spesso **distribuite** (le pagine web vanno recuperate per poterle analizzare);
- i linguaggi di interrogazione variano (anche Google ha una ricerca base e una avanzata).

Questo scenario classico (una query, una lista ordinata di documenti rilevanti) si chiama **ad hoc retrieval**.

---

## 4. Perché cercare non è banale

**Il paradosso di Menone (Platone).** Nella versione di Socrate: non si può cercare né ciò che si sa (non serve cercarlo) né ciò che non si sa (non si saprebbe che cosa cercare). È un'esagerazione, ma coglie un problema reale: cercando un argomento che non si conosce (calcolo quantistico, un problema medico…) spesso non si ha nemmeno la **terminologia** giusta per scrivere la query; magari la si acquisisce interagendo con il sistema.

**Troppa informazione.** Sul web ci sono decine di miliardi di pagine: senza filtri è impossibile gestirle, e i sistemi di IR sono uno di questi filtri.

**Il video "Did You Know" (2010).** Fra i messaggi: la quantità di informazione a cui è esposto ogni essere umano è cresciuta in modo esponenziale (nel video: una persona del Settecento incontrava in tutta la vita tanta informazione quanta se ne trova oggi in una settimana di un quotidiano); anche la tecnologia è esplosa, fino all'ondata dell'AI generativa degli ultimi anni. Più informazione rende gli strumenti di IR più importanti e più difficili da progettare. Il prof lascia il resto come riflessione (vedi compiti).

---

## 5. Gli obiettivi del corso

1. **Descrivere la disciplina**: ciò che si trova nei libri di testo, per capire almeno in parte che cosa c'è dentro i motori di ricerca.
2. **Entrare in contatto con la letteratura scientifica**: i libri sono già un po' vecchi, e in un'epoca di sviluppo rapido saper leggere e capire gli articoli di ricerca è essenziale per restare aggiornati. Il prof sceglierà articoli comprensibili anche per non esperti.

Questi due obiettivi (didattica e ricerca) si riflettono anche nell'organizzazione dell'esame.

---

## 6. Le motivazioni

**Storia.**
- Tradizionalmente l'IR nasce attorno al **1950**.
- Già nel **1945** Vannevar Bush, in *As We May Think*, immagina il **Memex** (il prof lo interpreta come *memory extension*): una scrivania meccanizzata con schermi, pulsanti e leve in cui un individuo conserva libri, foto, comunicazioni e li consulta velocemente, "un supplemento intimo della memoria". Sono gli anni in cui ci si chiede che cosa permetteranno i computer (Turing, *Can machines think?*, 1950).
- Ancora prima: il **bibliotecario** umano (fino alla biblioteca di Alessandria) è una prima versione di motore di ricerca.
- Dal 1995 circa, **Google**. Ma molta ricerca in IR è precedente a Google, che ha aggiunto alcune idee.

**Disciplina pratica.** Si costruiscono e si valutano sperimentalmente sistemi con un impatto reale.

**IR non è solo ricerca sul web.** Charlie Clarke: ci sono tantissime caselle di ricerca, ma solo quella di Google funziona davvero bene (si provi il motore interno di un sito universitario…). Bruce Croft parla di **ubiquitous search**: cerchiamo notizie, video su YouTube, contatti, mail, tweet, cose nel mondo reale…

**Problemi concettuali.**
- Che cos'è l'**informazione**? Le definizioni classiche dell'informatica (Shannon, Kolmogorov) misurano la *quantità* di informazione in un messaggio, non il suo *contenuto*, che è ciò che interessa all'utente (non voglio sapere quanti bit riceverò, ma dov'è la farmacia più vicina).
- Che cos'è un **information need**? Una specie di "buco" nella mente dell'utente da riempire?
- Che cos'è la **rilevanza**?
- Croft: l'IR è "la scienza dietro i motori di ricerca"; per il prof è un po' scienza e un po' ingegneria. È fortemente **interdisciplinare**.

**Campo di ricerca caldo.** Dopo Google tutti usano un sistema di IR (prima solo bibliotecari ed esperti), e Google è stato a lungo la porta d'accesso al web; oggi le risposte arrivano anche da LLM (Gemini integrato in Google). Ci sono molti soldi in gioco: attorno al 2000 si temeva che la ricerca universitaria in IR morisse perché fondi e dati andavano alle aziende, esattamente come oggi si dice dell'AI. Ci sono molte conferenze (anche un'edizione italiana, tenuta a Udine qualche anno fa) e riviste, alcune nuove o rinnovate (es. IRRJ, Information Retrieval Research Journal).

---

## 7. Il web e i motori di ricerca

**L'idea.** Perché il web è com'è? Non solo perché alla gente piace scrivere pagine e collegarle: **senza motori di ricerca** sarebbe impossibile trovarvi qualcosa, e il web non sarebbe cresciuto così. Google esiste perché c'è il web, ma vale anche il **viceversa**.

---

## 8. IR e AI

Due articoli presentati alla conferenza SIGIR 2025 (Padova):
- un articolo con 12 autori (fra cui il prof) che sostiene che la comunità **AI di oggi ha molto da imparare dalla comunità IR di 30 anni fa**;
- un articolo di ChengXiang Zhai con due tesi: c'è una **convergenza** fra IR e AI che va oltre il mescolare risultati di Google e Gemini, e per arrivare all'**AGI** l'IR è una componente **necessaria** (un sistema intelligente deve saper cercare e usare informazione in tempo reale).

Torneranno nelle prossime lezioni.

---

## 9. Dati strutturati e non strutturati

**L'idea.** Una tabella (nome, cognome, età…) è **strutturata**: righe e colonne permettono interrogazioni precise come `SELECT name FROM employees WHERE salary > ...` (dominio dei **database**). Il testo in linguaggio naturale, ma anche immagini, video, audio, sono **non strutturati** e richiedono tecniche diverse (dominio dell'IR, ma anche di recommender system, clustering, classificazione).

**È uno spettro.** Una mail è in parte strutturata (mittente, destinatario, oggetto, allegati) ma il corpo è testo libero. Secondo un grafico del 2013, i dati non strutturati sono molti più di quelli nei database.

**Il confronto (database contro IR).**

| | Dati strutturati (DB) | Informazione non strutturata (IR) |
|---|---|---|
| Corrispondenza | esatta | parziale, "fuzzy" (meglio di…) |
| Modello | deterministico | probabilistico |
| Linguaggio di query | artificiale (SQL) | naturale (una casella di testo) |
| Query | completa | incompleta, riformulata più volte |
| Si cercano | gli elementi che corrispondono | quelli **rilevanti** |
| Risultati | un insieme | una lista **ordinata** (i "10 link blu") |

**Storia delle due comunità.** Fino a Google quella dei database era grande e ricca, l'IR una nicchia; dopo Google i soldi si sono spostati e le due comunità dialogano alla pari. Oggi i confini sono sfumati (database che ordinano i risultati, IR su dati semi-strutturati), ma didatticamente la distinzione resta utile. Anche in IR il bisogno a volte è preciso (ritrovare una foto o una figura di un libro con una certa didascalia).

---

## 10. Programma del corso

- **Parte 1 (circa 20 ore): IR classico**, cioè fino a Google, valido per qualsiasi sistema di ricerca. Modelli concettuali della ricerca dal punto di vista dell'utente; interfacce utente provate nei decenni (fino alla casella di ricerca con i dieci link); **modelli formali** dei sistemi di IR (booleano, vettoriale, binary independence… detti "old-fashioned" ma usati anche dentro Google), senza codice ma con i concetti che servono per implementare, configurare o scegliere un sistema; strutture dati; niente multimedia (richiederebbe un corso a parte). Ampio spazio alla **valutazione**: secondo alcuni colleghi l'IR è "la scienza della valutazione", e la valutazione è anche un vantaggio competitivo (un dirigente di Google, anni fa, mostrò grafici senza dire che cosa c'era sugli assi).
- **Parte 2 (circa 20 ore): web**, studiato "per differenza": il web come grande grafo (quanti nodi, quanti link…), come sfruttare gli **hyperlink**, il **crawling** (scaricare le pagine per indicizzarle), l'**adversarial search** (chi cerca di ingannare il motore per far salire le proprie pagine).
- **Argomenti speciali (circa 8 ore)**: che cos'è l'informazione o la rilevanza, clustering e classificazione, mobile search, information filtering / recommender system (c'è un corso apposito), IR e AI (es. il **re-ranking** con deep learning dei risultati di un sistema classico), presentazioni degli studenti.

**Perché prima l'IR classico.** È più stabile e indipendente da tecnologia, società ed economia; dà una base solida per capire il web, più recente, meno assestato e con interessi economici. Lo svantaggio: la prima parte è più noiosa ("le prime pagine di un libro, più difficili, per poter apprezzare il resto"). Il messaggio di fondo: il web aggiunge complicazioni, ma anche **opportunità** che i motori di ricerca hanno saputo sfruttare.

---

## 11. Esame e attività

- Corso da 6 CFU, 48 ore; ricevimento il mercoledì 14:30–16:30 (o su appuntamento via mail). Lezioni alle 16:30 e alle 12:30 in punto.
- **Esame orale su appuntamento**: si scrive al prof almeno un paio di settimane prima del periodo desiderato.
- **Extra activity** (facoltativa, dà punti in più): presentare in circa **20 minuti** un articolo scientifico ai colleghi (lavoro stimato in 2–3 giorni: 1–2 per leggere e capire, 1 per la presentazione). Senza extra activity il voto massimo è circa **27–28**, con l'extra activity **30**. Di norma 3 punti se la si fa in aula durante il corso (fortemente consigliato), 2 punti se dopo. Le presentazioni dei colleghi possono essere oggetto di domande all'esame.
- In alternativa il **laboratorio avanzato / tirocinio** collegato al corso, che include già l'extra activity.
- Esempi di presentazioni degli anni scorsi: Retrieval-Enhanced Machine Learning, il legame IR–AGI di Zhai, dense retrieval, il fenomeno *lost in the middle*, LLM per giudicare la rilevanza, metriche di valutazione, l'algoritmo SALSA (simile a PageRank), email search, ricerca collaborativa, IR nelle emergenze, visual retrieval.
- Anche organizzare una wiki del corso può essere un'extra activity ragionevole.

---

## 12. Testi di riferimento

- **Baeza-Yates e Ribeiro-Neto**, *Modern Information Retrieval* (usare la **seconda** edizione).
- **Manning, Raghavan e Schütze**, *Introduction to Information Retrieval* (PDF disponibile sul web).
- **Croft e colleghi**, libro più introduttivo e "web first".
- Per la parte sul web: articoli scientifici forniti più avanti.

Alla fine di ogni lezione il prof indica capitoli e sezioni dei libri corrispondenti.

---

## Esercizi proposti dal prof (da fare)

- Compilare il questionario iniziale (link nelle slide).
- Riguardare il video "Did You Know" e scrivere, in forma anonima, qualche riga di riflessioni nel Google Doc condiviso (se ne discuterà a lezione).
- Leggere la pagina di consigli per gli studenti indicata nelle slide (in italiano).
