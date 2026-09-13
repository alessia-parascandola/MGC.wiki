**Wiki del Progetto: Fuga dal Cassero**

**Funzionalità Implementate**

* **Esplorazione del Cassero**: Pescaggio sequenziale delle carte dal mazzo dei capitoli (mostri, boss ed eventi).
* **Combattimento Interattivo**: Gestione dei turni di attacco tramite lancio del dado del personaggio, eliminazione automatica dei simboli corrispondenti sul tracciato del mostro o del boss.
* **Gestione Dinamica dell'Inventario**: Visualizzazione grafica immediata degli oggetti pescati all'interno di un HBox (`containerMano`).
* **Interazione con Pop-up Grafici**: Sostituzione completa dei comandi da terminale con finestre di dialogo JavaFX (`Alert`) per la gestione delle scelte sugli eventi e sull'utilizzo preventivo delle pozioni per evitare danni.
* **Interfaccia Grafica Dedicata**: Navigazione fluida tra schermata di introduzione, selezione del personaggio e schermata di gioco principale gestita tramite controller dedicati.

**Responsabilità Individuate**

* **Gestione della Logica di Gioco (Backend)**: Modellazione delle regole del gioco di ruolo, gestione dello stato del personaggio, dei mazzi di carte, dei dadi e degli oggetti senza dipendenze dall'interfaccia grafica.
* **Gestione dell'Interfaccia Utente (Frontend/Controller)**: Responsabilità demandata ai controller JavaFX (`GiocoController`, `MenuController`, ecc.) per la cattura degli eventi utente, l'aggiornamento reattivo dei componenti visivi e la conversione dei flussi testuali in finestre di dialogo grafiche.
* **Avvio e Configurazione dell'Applicazione**: Separazione tra il launcher puro (`AppGUI` / `MainGUI`) e la logica di visualizzazione per rispettare i vincoli di runtime dei moduli JavaFX ed assicurare la compatibilità con l'esecuzione tramite Gradle.

**Classi ed Interfacce Principali**

* `AppGUI` / `MainGUI`: Classi di avvio responsabili dell'inizializzazione del ciclo di vita dell'applicazione JavaFX e del caricamento della prima schermata FXML.
* `GiocoController`: Controller principale della schermata di gioco; gestisce i pulsanti di pesca carta, lancio dadi, aggiornamento dell'HBox dell'inventario e attivazione dei pop-up di dialogo.
* `Personaggio`: Gestisce le statistiche del giocatore (HP, salute massima, nome, inventario e dadi associati).
* `Cassero` & `MazzoCapitoli`: Gestiscono il mazzo delle carte capitolo e l'avanzamento dell'esplorazione.
* `CartaCapitolo`, `CartaMostro`, `CartaBoss`, `CartaEvento`: Gerarchia delle carte di gioco e delle relative logiche di esecuzione.

**Organizzazione dei Dati e Persistenza**

* Lo stato corrente della partita (HP del personaggio, posizione nel mazzo, oggetti posseduti nell'inventario) viene mantenuto in memoria attraverso oggetti di dominio interconnessi.
* La persistenza dei dati strutturali si basa su risorse statiche e asset multimediali (immagini in formato PNG/JPG per carte, dadi e oggetti) caricati dinamicamente tramite flussi di risorse (`getResourceAsStream`).

**Meccanismi per l'Integrazione di Nuove Funzionalità**

* **Architettura Modulare**: Separazione netta tra la logica di business e la presentazione grafica, facilitando l'aggiunta di nuove tipologie di carte o oggetti nel backend senza alterare la struttura dei controller.
* **Estensibilità dei Controller**: Progettazione orientata agli eventi tramite FXML che permette l'aggiunta di nuovi elementi visivi o sezioni dell'interfaccia semplicemente aggiornando i file di layout e associando i relativi metodi di gestione.

---

**Dichiarazione dettagliata di uso di strumenti di AI**

## 1. Utilizzo di Gemini come Assistente di Sviluppo
**Gemini** è stato utilizzato come assistente di programmazione a tuttotondo per tutto ciò che riguarda la logica e la struttura del software:
- **Supporto all'architettura e logica GUI:** Assistenza nella connessione tra il backend esistente e i controller JavaFX, gestione dei thread grafici (`Platform.runLater`), implementazione dinamica dell'inventario e creazione dei popup di dialogo (Alert) per sostituire i vecchi flussi testuali.
- **Risoluzione dei problemi (Debugging) e Configurazione:** Supporto nella risoluzione degli errori di compilazione ed esecuzione, stesura e correzione del file `build.gradle` per l'integrazione del plugin JavaFX e dei comandi Gradle.
- **Refactoring e pulizia:** Ottimizzazione dei metodi all'interno dei controller per garantire una separazione pulita delle responsabilità senza alterare il backend.

## 2. Utilizzo di ChatGPT per la Grafica
**ChatGPT** è stato impiegato esclusivamente come supporto creativo per la generazione di risorse visive e asset grafici fondamentali per l'interfaccia utente del gioco, tra cui:
- Le illustrazioni delle carte capitolo, mostri e boss.
- Le icone degli oggetti di gioco (es. pozioni, scudi) e delle facce dei dadi.
- Sfondi e elementi decorativi integrati nelle schermate FXML.

## 3. Livello di intervento personale e consapevolezza
Prima di scrivere qualsiasi riga di codice o di ricorrere all'assistenza dell'AI, il lavoro è stato impostato tramite una fase di pianificazione autonoma:
- **Mappa concettuale e appunti scritti:** È stata redatta una mappa strutturata su carta e appunti dettagliati per definire chiaramente i requisiti del gioco, il flusso delle schermate JavaFX, le interazioni utente (es. la gestione dei popup al posto del terminale) e le responsabilità delle classi.
- Questo approccio ha permesso di avere una visione d'insieme pulita dell'architettura e di guidare l'assistente AI con richieste mirate e coerenti con gli obiettivi del progetto.
Nonostante il supporto tecnico di Gemini nella scrittura del codice e l'ausilio di ChatGPT per la parte grafica, il livello di intervento personale è stato totale e fondamentale per:
- **Revisione e Comprensione:** Ogni riga di codice suggerita è stata analizzata, compresa nei suoi meccanismi interni e adattata manualmente alle esigenze del progetto.
- **Testing e Validazione:** L'esecuzione dei comandi di build e run (`./gradlew build` e `./gradlew run`) è stata verificata personalmente per assicurare la stabilità dell'applicazione.
- **Responsabilità finale:** La logica complessiva, le scelte progettuali e l'assemblaggio finale dell'applicativo rispecchiano il lavoro, il controllo e la supervisione diretta dello studente.