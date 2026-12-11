# 04 LEZ UNIVERSITA' – Search user interfaces (seconda parte): commenti al "Did you know"; interfacce per specificare la query (perché le query booleane sono difficili, comandi, form, STARS, VQuery, magic lenses, linguaggio naturale, zero-query e remembrance agent); presentazione dei risultati (punteggio di rilevanza, criteri diversi, TileBars, SeeSoft, InfoCrystal, VIEWER, Envision); riformulazione (relevance feedback esplicito e implicito, dwell time, suggerimenti di termini); scelta della collezione

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 09/10/2026, videolezione ore 12:33 (circa 1 h 42 min, con una pausa di circa 10 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Risultati del questionario e commenti al video **"Did you know"** (consumo energetico, pubblicazioni scientifiche, campi di ricerca stretti, qualità dell'informazione)
2. Interfacce per la **specifica della query** (cap. 4 di Hearst): perché le **query booleane** sono difficili
3. Dalla riga di comando ai **form**; la manipolazione diretta: **STARS** (tabella), **VQuery** (diagrammi di Venn), **magic lenses**
4. Query in **linguaggio naturale**, sistemi di risposta, **zero-query** / **just-in-time IR** e il **remembrance agent**
5. **Presentazione dei risultati** (cap. 5): punteggio di rilevanza, anteprime, criteri diversi dalla rilevanza (recency, **diversity**)
6. Rappresentazioni di un singolo documento: **TileBars** e **SeeSoft**
7. Rappresentazioni dell'insieme dei risultati: **InfoCrystal**, **VIEWER**, **Envision**
8. **Riformulazione della query** (cap. 6): **relevance feedback** e l'esperimento di Rutgers (control, opaque, transparent, penetrable)
9. Feedback **implicito**: **dwell time**, traiettorie, segnali cerebrali
10. **Suggerimenti di termini** (correzione, completamento, thesauri)
11. Supporto al processo di ricerca (cap. 7): **scelta della collezione** e l'errore dell'Office Assistant

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 09/10)
- Su e-learning (Moodle): slide aggiornate (stesso file della lezione 3, ricaricato); il prof consiglia il talk di circa un'ora di Marti Hearst a Google sul suo libro

---

## 1. Questionario e commenti al "Did you know"

**Questionario.** 11 risposte: studenti con lauree triennali molto diverse (solo due dal corso di laurea su data science / machine learning). Il prof chiede quindi di **interromperlo** se dà per scontate cose non viste alla triennale, o se spiega cose già note.

**Commenti degli studenti** (spunti di discussione, più problemi che soluzioni):
- **consumo di energia** dei motori di ricerca e oggi delle AI: una preoccupazione seria;
- **pubblicazioni scientifiche**: articoli sempre più numerosi, anche scritti da LLM, e revisori insufficienti; la battuta (con un fondo di verità) è che articoli scritti da LLM vengono revisionati da LLM e letti solo da LLM, per via del meccanismo **publish or perish**;
- **campi di ricerca stretti**: la strategia classica era diventare esperti di un tema molto specifico; ma con i risultati recenti degli LLM su problemi matematici difficili, il lavoro di una vita potrebbe essere risolto da una macchina;
- **rapporto quantità/qualità** dell'informazione: sappiamo misurare bene la quantità, la qualità molto meno (ci sono solo dei *proxy*).

---

## 2. Specificare la query: perché le booleane sono difficili

**Contesto.** Gli esempi sono di sistemi fino a metà anni '90, quando quasi tutti i sistemi erano **booleani** e arrivavano le prime interfacce grafiche: l'obiettivo era rendere più semplice scrivere query booleane. La storia: **riga di comando** → **form e menu** → **manipolazione diretta** (drag and drop) → tentativi con il **linguaggio naturale** → interrogazione **proattiva**.

**I problemi delle query booleane.**
- **AND** del linguaggio naturale ≈ **OR** logico: "mi interessano arte e scienza" vuol dire che va bene un libro di arte **o** uno di scienza.
- **OR** del linguaggio naturale è spesso un **OR esclusivo**: "caffè o tè?" → uno dei due, non entrambi; "un libro o un film" in biblioteca è chiaro, ma la query booleana `book OR movie` accetta entrambi.
- **NOT** ha un effetto troppo forte: `C++ NOT Java` esclude un libro su C++ che nomina Java magari solo per dire che non parla di Java, e quel libro è probabilmente rilevante.
- **Priorità** degli operatori: o le si ricorda o servono parentesi, scomode.
- Risultato tipico: **troppi** documenti (troppi OR, pochi AND) o **troppo pochi** (troppi AND e NOT).

---

## 3. Dalla riga di comando alla manipolazione diretta

**Riga di comando (sistema Melvyl, non più attivo).** Esempio: `find PA darwin and TW species or TW descent` → documenti con autore (*PA*, *personal author*) Darwin e nel titolo (*TW*, *title word*) "species" o "descent": il celebre libro di Darwin. Il bibliotecario la sapeva usare; un utente comune avrebbe dovuto ricordare sintassi e sigle. Tecnica tipica: affrontare il bisogno **un pezzo alla volta** con query separate, poi combinarle.

**Form e menu (nuova versione dello stesso sistema).** Niente più sigle: una casella per le parole, un menu per il campo (titolo, autore…), la scelta della collezione, una ricerca base e una avanzata con più campi. Dietro, i campi venivano combinati con AND: l'utente non vede la query booleana ma è guidato in una direzione precisa. Si poteva anche scegliere se trattare le parole come **frase** o come parole separate.

**Manipolazione diretta: tre esempi.**

- **STARS (tabella).** I termini sono disposti in una griglia: **una riga = AND**, **una colonna = OR**. *Esempio*: copy AND (backup OR save set) AND from AND tape AND … I termini si possono **attivare o disattivare** (disattivato significa solo "fuori dalla query", non NOT: il NOT non era previsto), per vedere subito l'effetto senza riscrivere nulla. In ogni casella c'era il **numero di documenti** che contengono il termine (es. *tape* 240, *scratch tape* 3), utile per decidere quali termini tenere. Anche chi non conosce la logica capisce la regola righe/colonne. La rappresentazione era ottenuta automaticamente da una query in **linguaggio naturale**, poi modificabile.
- **VQuery (diagrammi di Venn).** Ogni termine è un **cerchio** trascinabile. Sovrapporre due o più cerchi e cliccare l'intersezione = **AND**; gruppi separati nell'area attiva = **OR**; un cerchio marcato con quattro puntini neri = **NOT**; i termini messi fuori dall'area attiva restano lì per essere riusati (meno carico cognitivo). Il sistema riscrive la query in **linguaggio naturale**: *"documenti che contengono (query e boolean) oppure (graphical, searching e browsing), e non ranking"*.
- **Magic lenses.** La collezione è come un piano di punti; si sovrappongono delle "lenti" che filtrano i documenti, e la sovrapposizione di due lenti è un AND o un OR a seconda di un'impostazione. *Esempio dell'articolo originale* (non proprio IR): cercare casa con una lente "prezzo medio delle case" sotto una soglia scelta con uno slider e una lente "reddito medio annuo" sopra una soglia, combinate con OR; i punti che soddisfano diventano rossi.

---

## 4. Linguaggio naturale, risposte e query senza query

- **Linguaggio naturale**: l'utente scrive la richiesta e il sistema la traduce nel suo linguaggio (di solito booleano), come in STARS.
- **Sistemi di risposta** (*answer systems*): restituire una risposta invece di documenti. È più question answering, oggi chatbot (anche se c'è integrazione con l'IR).
- **Zero-query retrieval / context-aware retrieval**: la query esiste ma la costruisce il **sistema**, monitorando il comportamento dell'utente e capendo quando c'è un ASK. *Esempio* (su cui il gruppo del prof ha lavorato): il telefono, a seconda del luogo, mostra l'orario dei treni appena entri in stazione, dei voli in aeroporto, la descrizione di un museo davanti al museo.
- **Just-in-time IR e il remembrance agent** (anni '90): mentre lo scienziato scrive un articolo, il sistema usa le **ultime parole scritte** per lanciare in background una query e mostra sotto gli articoli più pertinenti, da citare con un clic (e di cui rileggere l'abstract).

---

## 5. Presentazione dei risultati (cap. 5)

**L'idea.** Da 30 anni il modo più comune è la lista verticale di 10 link con snippet. Anche lì ci sono scelte: quali termini nello snippet, quanto lungo, se evidenziare.

**Varianti possibili.**
- **Mostrare il punteggio di rilevanza** interno. *Con i numeri*: punteggi 100 e 90 → i primi due sono quasi equivalenti; 100 e 10 → guardo il primo e il secondo solo se serve. AltaVista lo fece per un po' ma la cosa sparì presto: dà un vantaggio ai concorrenti (aiuta a fare *reverse engineering* dell'algoritmo) e complica la vita agli utenti, che vogliono i 10 link semplici.
- **Anteprima** della pagina al passaggio del mouse (per ricordare se la si è già vista).
- **Documenti correlati** accanto a ogni snippet.
- **Criteri diversi dalla rilevanza**: **recency** (le notizie più recenti prima), **diversity** (per una query controversa, come l'aborto, documenti con punti di vista diversi). Combinare più criteri in un unico ordinamento è un problema "impossibile": molte soluzioni sensate, tutte in parte arbitrarie.

---

## 6. Rappresentare un singolo documento

**TileBars.**
- Query di esempio con tre termini, ognuno con un colore: *osteoporosis* (rosa), *prevention* (giallo), *research* (viola).
- Accanto al titolo di ogni documento recuperato c'è una **barra orizzontale** che rappresenta il documento (più lunga = documento più lungo), divisa in **tessere**, una per passaggio/paragrafo (il prof non ricorda il dettaglio).
- Per ogni termine, l'**intensità** del colore della tessera indica quante volte il termine compare in quel passaggio (bianco = mai, quasi nero = moltissimo).

*A cosa serve.* Dal solo titolo non si sa dove compaiono i termini. Se due termini compaiono uno solo all'inizio e l'altro solo alla fine, probabilmente il documento parla di cose scollegate; per il bisogno "ricerca sulla prevenzione dell'osteoporosi" si vogliono i tre termini **insieme nello stesso passaggio**. La **co-occorrenza** vicina è un buon indizio di rilevanza, e sarebbe scomoda da esprimere con operatori NEAR o di frase; qui la si vede a colpo d'occhio. Cliccando, il documento si apre con i termini evidenziati negli stessi colori.

**SeeSoft.** Rappresentazione a colori in colonne **verticali**, nata per il codice (dove compare una variabile o una chiamata di funzione in un lungo listato). *Esempio*: il **Libro della giungla**, una colonna per capitolo, un colore per personaggio (Mowgli, Bagheera, Baloo, Kaa…): si vede subito di chi parla ogni parte del libro. TileBars è più adatto a confrontare documenti; SeeSoft descrive un documento solo.

---

## 7. Rappresentare l'insieme dei risultati

**InfoCrystal.** Presuppone una query di (al più) **4 termini** A, B, C, D, posti ai vertici di un quadrato.
- Al **centro**: quanti documenti contengono **tutti e quattro** i termini.
- Spostandosi verso l'esterno il vincolo si allenta: **triangoli** = documenti con tre termini (es. 12 con A, B, D; 22 con B, C, D), **rettangoli** = coppie (es. 444 con A e B, 234 con B e D; le coppie sulle diagonali compaiono due volte per simmetria), **cerchi** = un solo termine (es. A in circa 2000 documenti).
- C'è un livello ancora più esterno di cui il prof non ricorda il significato; ipotesi: il numero totale di occorrenze del termine nella collezione (sempre ≥ numero di documenti).

L'ipotesi dei 4 termini è meno forte di quanto sembri: con 3 termini una parte resta vuota, e la maggior parte delle query ha al più 4 termini. Si può disegnare anche con carta e matita.

**VIEWER** (Fondazione Bordoni, Roma, anni '90; un **meta-motore** sopra AltaVista). Accanto alla lista dei risultati, una **barra per ogni combinazione di termini** con il numero di documenti, cliccabile. *Esempio*: query "scientific accuracy Bible prediction": *accuracy* in 29 documenti, *prediction* in 26, *accuracy + prediction* in 21, *Bible* solo in 6 → "Bible" è l'anello debole: si guardano quei 6 e, se non c'è nulla, si riformula. Introduce l'idea di **potere discriminante** di un termine (quanto aiuta a separare rilevanti e non rilevanti), su cui si tornerà.

**Envision.** I risultati sono icone in una **tabella di metadati** con assi configurabili (es. autore × anno/sede di pubblicazione). *Esempio*: query autore = Stuart Card, titolo contenente "human-computer interaction". Ogni icona è un documento, con forma diversa per **libro**, **articolo di rivista**, **articolo di conferenza**; un numero rimanda ai dettagli sotto; il **colore** indica la rilevanza stimata (arancione = più rilevante). Si vede subito, ad esempio, che un autore ha scritto molto sul tema o che un documento è vecchio (i lavori recenti sono spesso in conferenza, con tempi di pubblicazione più brevi). È più informativo dei 10 link per certi aspetti, meno per altri (niente snippet, niente ordinamento chiaro).

---

## 8. Riformulazione della query: relevance feedback (cap. 6)

**L'idea.** L'utente esamina i risultati e dice al sistema quali sono **rilevanti** (e magari quali no). Il sistema usa questa informazione, per esempio:
- prende i termini più frequenti nei documenti giudicati rilevanti, li **aggiunge alla query** e la riesegue (il metodo classico);
- oppure modifica i propri pesi interni perché il documento indicato salga in classifica.

**Una scelta non banale.** Il documento già giudicato rilevante va rimesso **in cima** (rassicura: il sistema ha capito) o **tolto** (l'utente l'ha già visto e vuole andare avanti)? Un compromesso: tenerlo ma marcarlo come già giudicato, o metterlo in un "cestino" di documenti raccolti (come nel berry-picking).

Molto studiato in passato; nei motori web (AltaVista) è comparso e poi sparito: gli utenti non vogliono perdere tempo a dare giudizi, e i risultati a volte confondono.

**L'esperimento di Rutgers** (università dove ha lavorato a lungo Nick Belkin; interfaccia sopra il sistema InQuery). Il dilemma generale: utente **al comando** o sistema che **guida** (come la modalità automatica e manuale di una macchina fotografica). Quattro configurazioni, in ordine di controllo crescente:

| Configurazione | Che cosa succede |
|---|---|
| **Control** | nessun relevance feedback, l'utente riformula a mano |
| **Opaque** | l'utente segna i rilevanti, il sistema espande la query ma **non mostra** i termini aggiunti, solo il nuovo ranking |
| **Transparent** | come sopra, ma i termini aggiunti **compaiono** nella query |
| **Penetrable** | i termini vengono proposti come **candidati** e l'utente sceglie quali aggiungere |

**Risultato (un po' strano).** Ordine di preferenza: penetrable > opaque > control > **transparent** (ultimo, significativamente peggio). Spiegazione: i termini del feedback sono spesso strani per l'utente (date, numeri, nomi che non conosce); vederli **confonde**, anche se aiutano a trovare documenti rilevanti. *Esempio*: chi non sa che Stuart Card ha scritto molto di interazione uomo-macchina si chiede "chi è Stuart Card?". Non è chiaro però perché la penetrable, in cui quel nome si può persino togliere, sia la migliore. Morale: le decisioni di progetto non sono facili.

---

## 9. Feedback implicito

**L'idea.** L'utente non dà giudizi espliciti, ma il sistema ne deduce dal suo comportamento.
- **Dwell time**: il tempo fra il clic su un risultato e il ritorno alla lista (più generale di "tempo di lettura", vale anche per video e foto). Ipotesi: **più lungo = più rilevante**. È un *proxy* imperfetto (posso riconoscere subito un documento rilevante che già conosco e tornare indietro), ma buono.
- Altri indizi: **clic**, stampare, salvare, inviare un documento.
- Indizi "fisici": con una ricerca da telefono, la **traiettoria** (in un centro commerciale cerco un negozio di abbigliamento e mi dirigo verso uno dei due → quello è più rilevante per me).
- **Segnali cerebrali** (fMRI): non esiste un "neurone della rilevanza", ma alcune aree si attivano diversamente davanti a documenti rilevanti e non rilevanti. Possibile tema per un **extra**.

---

## 10. Suggerimenti di termini

Il relevance feedback modifica la query **indirettamente** (l'utente lavora sui documenti). Si può invece agire direttamente sulla query, sia in **formulazione** sia in **riformulazione**:
- segnalare un **refuso** ("forse cercavi…");
- **completare** la query mentre la si scrive, in base a ciò che è stato scritto e a ciò che altri utenti hanno scritto;
- fonti: i **log delle query** passate, oppure **basi di conoscenza terminologiche** e **thesauri** (sinonimi, termini più generali o più specifici).

---

## 11. Supporto al processo di ricerca: la scelta della collezione (cap. 7)

**L'idea.** Il sistema può aiutare l'utente in vari momenti. Esempio semplice: scegliere **in quale collezione** cercare. Su Amazon o eBay si scrive la query e si può restringere a una **categoria**; questo aiuta a **disambiguare** termini che hanno significati diversi in categorie diverse.

**L'errore dell'Office Assistant di Microsoft.** L'assistente chiedeva **prima** la categoria (immagini, musica, video, documenti, tutti i file, persone…) e solo **dopo** la query. È sbagliato: la casella di ricerca va offerta **per prima**, perché per molte query la categoria non serve (e "tutti i file" non dice nulla). Anche il motore di ricerca dell'Università di Udine per un periodo chiedeva prima la categoria; il prof lo ha fatto notare e l'hanno cambiato. "Cose stupide, ma se nessuno te lo dice non lo sai".

**Gli assistenti in generale.** Visto che non c'è più l'intermediario, perché non un assistente automatico che al momento giusto suggerisca termini o chieda feedback? Se ne parlerà all'inizio della prossima lezione, con risultati di una ricerca del gruppo del prof; poi si chiude la parte sulle interfacce e si passa agli aspetti più tecnici.
