# 14 LEZ UNIVERSITA' – Introduzione alla valutazione; la nozione di rilevanza: le quattro dimensioni, oltre la topicality, rilevanza nel mobile e nell'e-commerce; il crowdsourcing

- **Docente:** prof. Stefano Mizzaro – Information Retrieval / Web Information Retrieval, laurea magistrale, Università di Udine, a.a. 2026/27
- **Data della lezione:** 20/11/2026, videolezione ore 12:33 (circa 1 h 45 min, con una pausa di circa 8 minuti); lezione in inglese
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. La **valutazione** nell'IR: perché, che cosa, come, quando, dove
2. Tre approcci: test collection, user study, analisi dei log
3. **Rilevanza**: perché è difficile definirla; lo schema di Saracevic
4. Il modello a **quattro dimensioni**: risorse informative, problema dell'utente, tempo, componenti
5. **Topicality** e criteri **oltre** la topicality
6. Conseguenze per il relevance feedback e le interfacce
7. Rilevanza nel **mobile IR**
8. **Human computation** e **crowdsourcing**; esperimento sull'**e-commerce**

## Materiali su Drive (solo link)

- [Cartella del corso su Drive](https://drive.google.com/drive/folders/174tWioyUqDb74zOR3qtXbj_sOt9hcT8e) – contiene la trascrizione della videolezione (lezione del 20/11)
- Su e-learning (Moodle): il prof ha annunciato che caricherà gli articoli sulla rilevanza (classificazione delle rilevanze, mobile, e-commerce con Omar Alonso)

---

## 1. La valutazione

**L'idea.** Nell'IR si valuta da sempre, fin dagli anni '60: un collega del prof definisce l'IR "la scienza della valutazione". Di solito si valuta l'**efficacia** (trova i documenti rilevanti?) e non l'**efficienza** (è veloce?).

**Le cinque domande.**

| Domanda | Risposta |
|---|---|
| **Perché** | capire se un sistema è buono, o quale fra due versioni è migliore (modelli, parametri di BM25…) |
| **Che cosa** | solo il sistema (*endosistema*) o il sistema con l'utente |
| **Come** | con o senza utenti, e con quale misura: ne esistono **più di 100** e possono dare verdetti opposti |
| **Quando** | il prima e il più spesso possibile, ma valutare costa |
| **Dove** | in laboratorio (più controllo) o sul campo (più realismo) |

**I metodi.**
1. **Test collection** (in altri campi *benchmark*): senza utenti, ripetibile, economica. È una valutazione "in vitro".
2. **User study**: con utenti veri, più costosa, più vicina alla realtà.
3. **Analisi dei log**: tipica del web. Se gli utenti cliccano sul primo risultato, è un buon segno.

**Il programma.** Rilevanza (oggi), misure, metodologie.

---

## 2. Che cos'è la rilevanza?

**Perché conta.** Un sistema di IR si può definire così: recupera documenti **rilevanti** per il bisogno dell'utente. Ma rilevante che cosa vuol dire?

In letteratura si trova di tutto: essere sullo stesso argomento, essere **utile**, soddisfare l'utente, dipendere dalla **situazione**, essere un concetto primitivo da non definire. Inoltre è **soggettiva**: i giudici (*relevance assessor*) possono non essere d'accordo fra loro. La domanda vera è se lo siano abbastanza da non falsare i risultati.

**Saracevic (1975).** Invece di una definizione, uno schema che le genera tutte:

> la rilevanza è la **A** di una **B** che esiste fra un **C** e un **D**, secondo un **E**

- A: misura, stima, giudizio…; B: utilità, corrispondenza, soddisfazione…; C: documento, sua rappresentazione…; D: domanda, bisogno…; E: chi giudica.

**Il messaggio.** Non c'è **una** rilevanza, ce ne sono **molte**. Limite dello schema: non dice **come sono legate** fra loro.

---

## 3. Le quattro dimensioni (Mizzaro, anni '90)

**L'idea.** Ogni tipo di rilevanza è un **punto in uno spazio a quattro dimensioni**. Per sapere di quale si parla vanno specificate tutte e quattro.

| Dimensione | Valori |
|---|---|
| **1. Risorse informative** | surrogato < documento < informazione |
| **2. Problema dell'utente** | query < richiesta < bisogno percepito < bisogno reale |
| **3. Tempo** | dalla nascita del bisogno alla query finale, e anche dopo |
| **4. Componenti** | topic, task, context |

- **Surrogato**: una rappresentazione parziale (titolo, abstract). **Informazione**: ciò che l'utente ricava leggendo.
- Fra bisogno reale e percepito agisce l'**ASK**; fra percepito e richiesta il *label effect* e il *vocabulary problem*; fra richiesta e query la formalizzazione (l'"o" dell'utente spesso è un OR **esclusivo**).

**L'ordine.** Le prime due dimensioni sono ordinate, quindi le rilevanze formano un **ordine parziale**:
- in basso, *surrogato rispetto alla query*: vicina al **sistema**, facile da misurare;
- in alto, *informazione rispetto al bisogno reale*: quella che interessa all'**utente**, quasi impossibile da misurare.

**Il tempo.** In biblioteca un libro sembra rilevante; a casa scopro che è troppo matematico. Stesso libro, stesso bisogno, momento diverso, rilevanza diversa.

**Le componenti.**
- **Topic**: di che cosa parla. Ben rappresentato dai termini.
- **Task**: a che cosa mi serve. Se devo preparare una lezione in due ore, un manuale di 1000 pagine sull'argomento giusto è inutile. Meglio rappresentato dai **metadati** (lunghezza, data, lingua, tipo).
- **Context**: tutto il resto, come le mie conoscenze di base. Richiede un modello dell'utente.

**Esempio di confronto.**
- *Rilevanza del surrogato rispetto alla query, al momento della query, per il solo topic*: quella dei primi sistemi.
- *Rilevanza dell'informazione rispetto al bisogno reale, alla fine, per tutte le componenti*: l'obiettivo vero.

Un sistema può essere migliore di un altro secondo la prima e peggiore secondo la seconda.

---

## 4. Oltre la topicality

**Topicality** = essere sullo stesso argomento. Due errori comuni:
- confonderla con la rilevanza **di sistema**: anche l'utente vuole documenti in argomento;
- pensare che **basti**: un documento può essere in argomento ma troppo lungo, nella lingua sbagliata o già noto.

**Studi sperimentali (anni '90).** Chiedendo agli utenti **perché** un documento fosse rilevante sono emersi decine di criteri: affidabilità, novità, accessibilità, formato grafico, dati numerici, chiarezza… Negli ultimi studi non ne comparivano quasi più di nuovi: l'elenco sembra completo e stabile.

**Conseguenze pratiche (poco sfruttate nei sistemi reali).**
- Un feedback più ricco: "rilevante per il **topic**" → si usano i **termini** del documento; "rilevante per il **task**" → si usano i suoi **metadati**.
- Nell'interfaccia: pulsanti separati per componente, cursori al posto di sì/no, un cestino dei documenti utili distinto dal feedback.

---

## 5. La rilevanza nel mobile IR

**Che cosa cambia** cercando dal telefono:
- spesso si vuole una **cosa** (un negozio, un biglietto), non un'informazione: si aggiungono "cosa" e "bisogno di una cosa" alle prime due dimensioni;
- c'è **urgenza**, e nel mondo fisico le cose finiscono: se qualcuno compra l'ultima camicia, non c'è più;
- task e context contano **ancora di più**, ma in parte si ricavano **da soli** con i sensori: posizione, direzione, se sto guidando.

**Esempi.**
- Un negozio 5 minuti **avanti** sul mio percorso è meglio di uno 3 minuti **indietro**, che ho già superato. In autostrada interessa solo il traffico davanti.
- Davanti all'autoritratto di Van Gogh con l'orecchio bendato voglio la **storia**, non una foto del quadro.

Chi si ferma al solo topic, qui, dà quasi sempre la risposta sbagliata.

---

## 6. Crowdsourcing

**Human computation.** Far eseguire a persone i passi di un calcolo in cui sono più brave dei computer. *Esempio*: **reCAPTCHA** (Luis von Ahn) mostrava due parole prese da libri digitalizzati. Una era nota al sistema e serviva a **verificare** che l'utente fosse umano; l'altra era ignota e l'utente, scrivendola, la **digitalizzava**. Si incrociavano le risposte di più persone.

**Crowdsourcing.** Affidare a una **folla** di non esperti, con un invito aperto, un lavoro di solito fatto da un esperto, e aggregare le risposte. *Esempi*: Wikipedia; la partita di Kasparov contro il resto del mondo.

**Amazon Mechanical Turk.** Piattaforma di piccoli lavori pagati pochi centesimi (il prof dice che è stata chiusa da poco). Il nome viene dall'automa scacchista che nascondeva una persona.

---

## 7. Esperimento: la rilevanza nell'e-commerce

**La domanda (con Omar Alonso, circa 2008-2009).** Chi vuole **comprare** usa criteri diversi da chi cerca informazioni?

**Il metodo.** Su Mechanical Turk ogni partecipante riceve un bisogno e sceglie i criteri importanti.
- Bisogni **e-commerce**: PlayStation, polo nera, anello di fidanzamento. Criteri: marca, prezzo, disponibilità, recensioni…
- Bisogni **classici**: aumento di peso, Paul McCartney, cucina italiana. Criteri: accuratezza, attualità, affidabilità…

**I risultati.**
- Per i bisogni e-commerce i criteri e-commerce sono scelti nel **27%** dei casi, gli altri nel **21%**.
- Guardando i singoli criteri, quelli classici sono scelti più spesso per i bisogni classici, e quelli e-commerce quasi sempre più spesso per gli acquisti.

**Due conclusioni.**
1. La rilevanza **dipende dal dominio**: i criteri cambiano, e cambia la loro importanza.
2. Il **crowdsourcing funziona**: dati utili in un paio di giorni, per circa **5 dollari**.

---

## In sintesi

Dire "rilevante" non basta: bisogna sempre chiedersi **quale** rilevanza. Quelle facili da misurare sono lontane dall'utente, quelle che gli interessano sono difficili da misurare. Precision, recall e la curva precision-recall, previste per oggi, passano alla prossima lezione.
