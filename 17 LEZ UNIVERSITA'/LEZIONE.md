# 17 LEZ UNIVERSITA' – TREC: qrels, run, trec_eval e le track; i dati di TREC e le iniziative simili (NTCIR, CLEF, INEX); user study: FIRE, VIEWER, Credino e Credo Mobile

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 01/12/2026, videolezione ore 16:37 (circa 1 h 34 min, con una pausa di circa 8 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Programma delle prossime lezioni: si passa al **web**
2. Ripasso della test collection: topic, **qrels**, assessor
3. **Run** e **trec_eval**: le misure calcolate, l'esempio di TREC-8
4. Le **track** di TREC: filtering/routing, web, terabyte, robust, fino a RAG e product search
5. L'esperimento del **plateau** (sistema SMART 1992-1999)
6. TREC come miniera di **dati**: il riesame di Sormunen ("liberal relevance")
7. Iniziative nate da TREC: **NTCIR**, **CLEF**, **INEX** (e FIRE); il **paradigma di Cranfield**
8. **User study**: l'esperimento su **FIRE** (1995)
9. L'esperimento su **VIEWER** (sopra AltaVista)
10. Gli esperimenti su **Credo**, **Credino**, **Credo Mobile** e la versione a nuvola su iPad e iPhone

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione dell'01/12)
- Su e-learning (Moodle): il prof ha caricato le registrazioni alternative (fatte con Teams) delle ultime tre lezioni
- Sito di TREC (NIST): schema storico di tutte le track fino al 2023

---

## Programma

Questa è l'**ultima lezione sulla valutazione**. Dalla prossima si passa al **web information retrieval**: introduzione, forma del grafo del web, analisi dei link per il ranking (PageRank e altro), crawling, lezione di chiusura. In mezzo, le presentazioni degli extra.

---

## 1. Ripasso: com'è fatta una test collection TREC

- **Topic**: descrizioni **dettagliate** del bisogno informativo, con istruzioni precise su che cosa è rilevante (es. "Vikings in Scotland"). Servono perché la rilevanza la giudica un **assessor** esterno, non l'utente: istruzioni chiare tengono alto l'accordo fra giudici.
- **Qrels**: un file con, per ogni riga, topic, un campo non usato, identificativo del documento (es. un articolo dell'Associated Press) e $0/1$.
- Gli **assessor** di TREC sono, dice il prof, ex analisti (statunitensi medi, in sostanza). Un altro tipo di giudice potrebbe valutare diversamente, ma i qrels sono presi come **verità di riferimento** (*gold standard*).

**Come si partecipa.** Si ricevono documenti e topic, si ha circa **un mese** per consegnare i risultati; alla scadenza TREC fa il **pooling** sui primi 100 documenti di ogni sistema e fa giudicare il pool.

---

## 2. Run e trec_eval

**Run.** L'output di un sistema: per ogni topic un ranking di **1000** documenti, con topic, campo non usato, documento, rango, punteggio (es. il valore BM25) e nome del sistema. I primi 100 entrano sicuramente nel pool; dal 101 al 1000 vengono giudicati solo se un altro sistema li ha messi fra i suoi primi 100.

**trec_eval.** Il programma che prende run e qrels e calcola le misure. Nelle prime edizioni:
- precision agli **11 livelli di recall** (curva precision-recall);
- **MAP**, per anni il numero principale;
- **precision** a più soglie (da 5 a 1000);
- **R-precision**;
- **AP histogram**.

**L'esempio di TREC-8 (1999).** Per ogni sistema una pagina con: 50 topic, 50.000 documenti recuperati (1000 per topic), la tabella per la curva precision-recall, $P@n$, AP, R-precision e l'istogramma. I topic sono numerati di seguito fra le edizioni (TREC-8: dal 401 al 450). Una barra sotto lo zero nell'istogramma vuol dire che su quel topic il sistema fa peggio della media degli altri (circa 100) partecipanti.

Oggi trec_eval calcola molte più metriche, fra cui NDCG (che nel 1999 non esisteva).

---

## 3. Le track di TREC

**L'idea.** Oltre all'**ad hoc retrieval** classico, ogni anno si propongono **task** diversi, organizzati in **track**. Ogni track può avere collezione, topic, metriche e formato dei qrels propri (per esempio, con rilevanza non binaria serve la NDCG).

**Esempi.**
- **Filtering / routing**: interesse **fisso**, collezione che **cambia** (le notizie che arrivano). È l'antenato dei **recommender system**. Si simulava riusando i topic degli anni precedenti su una collezione nuova.
- **Question answering**: risposte invece di documenti.
- **Web track**, preceduta dalla *very large collection* track.
- **Terabyte track**: con collezioni così grandi anche il pooling non trova più quasi tutti i rilevanti; sono servite nuove metriche.
- **Robust track** (dal 2003): circa 250 topic **difficili** degli anni precedenti, su cui tutti andavano male. Nella sua preparazione è nata la **GMAP**.
- Altre: cross-lingual, video, genomica, novelty, diversity, health misinformation, neural IR (re-ranking con reti neurali).
- **TREC 2024**: 14 track, fra cui **product search** (un sistema alla Amazon) e **RAG** (un LLM che interroga un sistema di IR e usa i risultati per rispondere).

**Chi decide.** Chiunque può proporre una track; un comitato sceglie. Una track accettata dura di solito **almeno due anni**: il primo c'è sempre qualcosa che non va.

---

## 4. Il plateau dell'ad hoc retrieval

**L'esperimento.** Il sistema **SMART** ha partecipato a tutte le prime otto edizioni (1992-1999), migliorando ogni anno (pesi, normalizzazione della lunghezza, parametri). Si sono fatte girare **tutte le otto versioni** su **tutte le otto collezioni**.

**Risultato.**
- Nei primi tre anni le prestazioni circa **raddoppiano** (per esempio MAP da circa 0,1 a 0,2).
- Dopo la versione del 1996 **non migliorano più**: un **plateau**.

Per questo nel 1999 la track ad hoc fu interrotta, per concentrarsi su altro (robust e varianti).

---

## 5. Perché TREC è importante

**I dati.** TREC produce moltissimi dati pubblici, una **miniera** per altri esperimenti.

*Esempio*: **Eero Sormunen** (2002, SIGIR) prese alcuni topic delle ultime due edizioni e fece **rigiudicare** i documenti del pool su una scala a **4 livelli** (0 = non rilevante, 3 = molto rilevante). Molti documenti considerati rilevanti da TREC risultarono solo **marginalmente** rilevanti: TREC usa una nozione di rilevanza "**liberale**". Con i nuovi giudizi si può anche vedere se un sistema è bravo proprio a trovare i documenti molto rilevanti.

**Le iniziative simili.**

| Iniziativa | Dove / quando | Caratteristiche |
|---|---|---|
| **NTCIR** | Giappone (NII), dal 1998, ogni 18 mesi | lingue asiatiche e cross-lingual; parla di *task* invece che di track; rilevanza a 4 livelli fin dall'inizio |
| **CLEF** | Europa, dal 2000, ogni anno | *Cross-Language Evaluation Forum* (*clef* = chiave in francese); multilinguismo, immagini, laboratori collaborativi |
| **INEX** | 2002-2014 | valutazione dell'**XML retrieval** (documenti strutturati) |
| **FIRE** | India | lingue indiane |

- **NTCIR prima della NDCG.** Avevano 4 livelli (S, A, B, C) ma nessuna metrica per usarli. Allora tagliavano la scala in due: versione **rigid** (rilevanti solo S e A) e versione **relaxed** (rilevante tutto tranne C). Risultati raddoppiati e complicati; poi hanno proposto metriche proprie e infine adottato la NDCG.
- **INEX.** Rilevanza **bidimensionale**: un documento deve essere **esaustivo** (tratta tutti gli aspetti del topic) e **specifico** (tratta solo quello). Come confrontare un documento abbastanza esaustivo e abbastanza specifico con uno poco esaustivo ma molto specifico? Le soluzioni proposte hanno generato lunghe discussioni.

**Il paradigma di Cranfield.** La valutazione con test collection si chiama anche così, dal progetto inglese di Cranfield che la introdusse.

**Pregi:** dati riusabili, metodo **oggettivo** e **ripetibile** (stesso sistema, stessi topic, stessi risultati), confronto con altri sistemi. Il BM25 è diventato lo standard perché vinceva le track ad hoc anno dopo anno.

**Limite:** l'utente reale **non c'è**. È solo emulato dall'assessor e dalle metriche top-heavy. Per il prof le test collection non spariranno mai, ma vanno completate con gli **user study**.

---

## 6. User study: l'esperimento su FIRE (1995)

Il prof non fa una trattazione sistematica (gli user study si studiano nei corsi di interazione uomo-macchina) ma racconta esperimenti fatti dal suo gruppo.

**Il sistema.** **FIRE** (*Flexible Information Retrieval Environment*): un'interfaccia grafica sopra un sistema **booleano**, su una collezione bibliografica di circa **20.000** documenti (titolo, autori, abstract).
- La query è divisa in **faccette**: termini in OR dentro una faccetta, faccette in AND fra loro (es. *neural networks* AND (*aerospace control* OR *flight control*)).
- Un *reformulation helper* esplora un **thesaurus** e suggerisce termini da aggiungere.

**Gli scopi.** Capire se l'aiuto terminologico serve, e avere indicazioni per le versioni successive (**SAM** ed **ERA**, viste nella lezione 3).

**Il disegno (con psicologi dell'Università di Trieste).**
- **45** partecipanti, studenti del 3° e 4° anno, assegnati a caso a tre gruppi.
- **Prima sessione** con FIRE senza aiuto terminologico, sostituito a seconda del gruppo da: un thesaurus **di carta**; un **esperto umano terminologico** (sinonimi, termini più generali o più specifici); un **esperto umano strategico** (es. "zero risultati? troppi termini in AND, mettili in OR"). Gli esperti erano **passivi**: rispondevano solo se interpellati.
- **Seconda sessione** con FIRE completo.
- Addestramento e questionari prima, fra e dopo le sessioni: circa un'ora per partecipante.
- **Bisogni indotti** (simulati): per esempio documentazione su sistemi di raffreddamento dei reattori a fissione, circa 20 documenti attesi; oppure un seminario introduttivo sui fattori umani nelle interfacce di monitoraggio, circa 15 articoli.

**Che cosa si è misurato.**
- Precision, recall e una E-measure (calcolata, per errore, con la media aritmetica invece che armonica; il risultato non cambiava molto). I rilevanti erano noti perché la collezione era piccola e già esplorata a fondo.
- Soddisfazione (questionari), **video** delle sessioni, **log** di ogni azione (ricerche, termini aggiunti, documenti letti, durata…).

**Risultati.**
- FIRE completo migliora un po', ma **non in modo statisticamente significativo**.
- Il secondo bisogno era molto più **difficile** del primo, anche se i partecipanti li giudicavano uguali.
- Gli utenti si bloccavano soprattutto su problemi **strategici**, non terminologici, e **non chiedevano aiuto** perché non se ne accorgevano. Conclusione: l'aiuto strategico deve essere **proattivo**.
- Gli utenti migliori non facevano **più** azioni, ma azioni più **varie**.

**Lezione appresa.** Uno sforzo enorme (tre tesi di laurea, una di psicologia e due di informatica, sei mesi a tempo pieno, più i ricercatori), ma ne è valsa la pena: un esperimento più piccolo non avrebbe rivelato tanto.

---

## 7. L'esperimento su VIEWER

**Il sistema.** **VIEWER**, un guscio sopra il motore **AltaVista**, che mostrava quanti documenti contengono le varie **combinazioni** dei termini della query. Il gruppo di Roma che l'aveva sviluppato chiamò il prof per ripetere un esperimento simile a quello su FIRE.

**Risultati.**
- Un grafico nuovo per l'epoca: **precision in funzione del tempo** di sessione. Sale con un picco fra 5 e 10 minuti, poi cala gradualmente. Dopo i primi minuti VIEWER sta **sopra** AltaVista.
- VIEWER è percepito come più **utile** e più **soddisfacente**.

---

## 8. Gli esperimenti su Credo, Credino e Credo Mobile

**I sistemi.** **Credo** (Fondazione Ugo Bordoni): motore a **clustering** con categorie etichettate generate automaticamente. **Credino** (tesi di Andrea Della Pietra, Udine): versione per **PDA**, ridisegnata perché i palmari non reggevano JavaScript e lo schermo era piccolo. Schermate separate: query, categorie espandibili, snippet condensati.

**Le domande.**
1. Il clustering è più efficace della ricerca classica, sia su desktop sia su PDA?
2. È vero che su schermo piccolo cercare è più difficile?
3. Il clustering aiuta **di più** su schermo piccolo?

**Il disegno.** Quattro prototipi: Credo, Credino, Credo **senza** cluster (simile ad AltaVista), Credino senza cluster. Si misurano le **differenze** (delta) fra coppie: cluster vs ricerca su PDA e su desktop, PDA vs desktop con e senza cluster. Solo **4 bisogni**.

**Risultati.**
- Lo schermo **grande aiuta**: con la ricerca classica la differenza è statisticamente significativa, con il clustering no. Il clustering **attenua** lo svantaggio dello schermo piccolo.
- Il clustering è **più efficace** e aiuta di più sul PDA (significativo).
- Su desktop, per alcuni bisogni, la ricerca classica batteva il clustering. L'ipotesi del gruppo: se i cluster sono **cattivi**, sul PDA l'utente è bloccato (vede solo i cluster); su desktop ha anche la lista dei risultati. Se i cluster sono **buoni**, sul PDA non ci sono distrazioni. Quindi cluster buoni → meglio lo schermo piccolo; cluster cattivi → meglio quello grande.

**Credo Mobile** (tesi di Matteo Snidero, circa 2005): per i telefoni dell'epoca, con il compito ancora più spezzato (categorie di primo livello, di secondo livello, documenti). Confronto telefono / PDA / desktop, con e senza cluster: confermati i risultati precedenti.

**iPad e iPhone.** Versioni con categorie e versioni a **nuvola** (tag cloud: più compatta, meno ordinata). Qui l'unica variabile è davvero la **dimensione dello schermo** (prima cambiava anche la tastiera). Le barre favoriscono lo schermo grande e la versione a nuvola, ma di solito **senza significatività statistica**.

Oggi Credo e i sistemi costruiti sopra non funzionano più.

---

## In sintesi

TREC ha dato all'IR metodo, dati e un modo di lavorare (anche NTCIR, CLEF, INEX), ma senza utenti reali; gli user study li rimettono al centro, al prezzo di uno sforzo enorme e di pochi bisogni testati. Il confronto fra le due metodologie, rimandato, apre la prossima lezione, insieme all'inizio della parte sul web.
