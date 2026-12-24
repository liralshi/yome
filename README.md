# Yome

App mobile per il tracking delle letture.

> **Stato del progetto:** Attualmente il repository contiene lo scheletro architetturale di base (struttura delle cartelle e dei moduli principali) prima dell'implementazione delle funzionalità.

## Funzionalità principali

* **Shelves:** Salvataggio e organizzazione dei libri negli scaffali *Currently Reading*, *Want to Read*, *Finished* e *Did Not Finish* per tenere traccia dello stato di lettura.
* **Search:** Ricerca dei libri nel catalogo di Open Library, visualizzazione dei dettagli e aggiunta rapida ai propri scaffali.
* **Notes:** Salvataggio di note personali e citazioni collegate ai libri.
* **Profile:** Visualizzazione del profilo utente e delle statistiche di lettura.

## Stack tecnologico

* **Flutter & Dart:** Sviluppo dell'interfaccia e della logica frontend.
* **Provider:** Gestione dello stato (*state management*) tra le schermate.
* **Dio:** Client HTTP per le chiamate al backend.
* **SQLite:** Database locale per la persistenza di libri, scaffali e note.
* **Shared Preferences:** Persistenza locale chiave-valore per i dati leggeri del profilo e le preferenze.
* **Python FastAPI:** Implementazione del backend e integrazione con Open Library.

## Struttura del progetto

```text
yome/
├── backend/                     # Backend Python FastAPI
└── mobile/                      # Applicazione Flutter
    └── lib/
        ├── main.dart
        ├── domain/              # Modelli di dominio e contratti dei repository
        │   ├── models/
        │   └── repositories/
        ├── data/                # Implementazioni dei repository e servizi (API, DB, prefs)
        │   ├── services/
        │   └── repositories/
        └── ui/                  # Schermate (widgets) e logica di presentazione (view_models)
            ├── home/
            ├── search/
            ├── shelves/
            ├── notes/
            ├── profile/
            └── book_detail/
```