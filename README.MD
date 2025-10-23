#  DevTask Manager - Kanban Board

Un'applicazione web interattiva creata per il progetto **TPI**, che permette di gestire le attività di sviluppo tramite una **Kanban Board** moderna e completamente dinamica.

---

## Obiettivo del progetto

Realizzare una **web app** che consenta di:
- Creare nuove issue tramite un form;
- Visualizzare le issue in una **Kanban board** con le colonne:
  - Backlog
  - In Progress
  - Review
  - Done
- Salvare automaticamente i dati nel **LocalStorage** del browser;
- Spostare o eliminare le issue in tempo reale;
- Ricaricare i dati all’avvio;
- Offrire un’interfaccia **grafica moderna** con **modalità chiara/scura**.

---

## Analisi dei requisiti

### Requisiti funzionali
- L’utente può creare una nuova issue con:
  - Titolo
  - Descrizione
  - Priorità (low, medium, high, critical)
  - Assegnatario
- L’utente può spostare le issue da una colonna all’altra.
- L’utente può eliminare le issue completate.
- Le modifiche vengono salvate automaticamente nel LocalStorage.
- All’avvio, la board viene ricostruita con i dati precedenti.

### Requisiti non funzionali
- Interfaccia responsive e moderna.
- Libreria grafica: **TailwindCSS + DaisyUI**.
- Persistenza dati con **LocalStorage**.
- Struttura del progetto pulita e ben commentata.
- Modalità **dark/light** selezionabile.

---

##  User Stories (esempi inclusi nella board)

| ID | Come utente... | Voglio... | In modo da... |
|----|----------------|------------|---------------|
| 1  | Come utente | Aggiungere una nuova issue | Gestire i miei task facilmente |
| 2  | Come utente | Spostare una issue tra le colonne | Tenere traccia dello stato di avanzamento |
| 3  | Come utente | Eliminare un task completato | Mantenere pulita la board |
| 4  | Come utente | Attivare la modalità scura | Lavorare anche di notte senza affaticare la vista |
| 5  | Come utente | Vedere le mie modifiche salvate | Non perdere i dati al riavvio |

---

##  Tecnologie utilizzate

- **HTML5** → Struttura del layout  
- **CSS (Tailwind + DaisyUI)** → Stile moderno, responsive e con effetto "glassmorphism"  
- **JavaScript (Vanilla)** → Logica dell’app, gestione eventi e LocalStorage  
- **GitHub** → Versionamento e hosting con GitHub Pages  



