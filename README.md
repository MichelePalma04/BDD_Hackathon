# 🏆 Hackathon Management Database

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![PL/pgSQL](https://img.shields.io/badge/PL%2FpgSQL-Triggers%20%26%20Functions-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

Database relazionale progettato e implementato in **PostgreSQL** per la gestione completa del ciclo di vita di eventi **Hackathon**: dalla creazione dell'evento e gestione dei ruoli, fino alla formazione dei team, consegna dei documenti di avanzamento, valutazione da parte dei giudici e calcolo della classifica finale.

Progetto sviluppato per il corso di **Basi di Dati** (A.A. 2024–2025) presso l'**Università degli Studi di Napoli Federico II**.

---

## 🎯 Funzionalità Principali

* **Gestione flessibile dei ruoli:** Un singolo `Utente` può assumere ruoli diversi (`Organizzatore`, `Giudice`, `Partecipante`) in eventi differenti, mantenendo i dati anagrafici centralizzati ed evitando ridondanze.
* **Ciclo di vita dell'evento:** Gestione di finestre temporali rigorose per registrazioni, creazione dei team, pubblicazione della traccia del problema, caricamento dei documenti e votazione finale.
* **Workflow inviti e giudici:** Sistema di inviti tracciati (`Accettato`, `Rifiutato`, in attesa) con designazione di un unico giudice con ruolo `Autore Problema` per evento.
* **Gestione Team e Auto-assegnazione:** Creazione team con limiti di capienza e funzione dedicata per assegnare automaticamente in team mono-membro i partecipanti rimasti senza squadra prima dell'inizio dell'evento.
* **Valutazione e Classifica:** Commenti dei giudici sui documenti caricati durante l'evento, votazione post-evento (scala 0–10) e generazione automatica della classifica finale ordinata per punteggio medio.

---

## 🗄️ Architettura e Modellazione

Il database è composto da **13 tabelle** relazionali, progettate partendo dallo schema concettuale ER, ristrutturato per risolvere le gerarchie di specializzazione tramite associazioni e tradotto in schema logico e fisico.

### Schema Concettuale Ristrutturato (ER)
<!-- Esporta lo schema ER dal PDF in formato PNG/SVG e salvalo in docs/img/schema_er.png -->
![Schema ER Ristrutturato](docs/img/schema_ER.jpg)

### Schema UML
<!-- Esporta lo schema UML dal PDF in formato PNG/SVG e salvalo in docs/img/schema_uml.png -->
![Schema UML](docs/img/schema_UML.jpg)

> 📄 La documentazione tecnica completa (analisi delle chiavi, dizionari delle classi, associazioni e vincoli) è disponibile in [`docs/documentazioneHackathon.pdf`](docs/documentazioneHackathon.pdf).

---

## ⚙️ Logica di Business (PL/pgSQL)

L'integrità dei dati e le regole di dominio sono garantite direttamente a livello di DBMS tramite **vincoli `CHECK` / `UNIQUE`**, **21 Trigger** e **26 Funzioni PL/pgSQL**.

### Highlight dei Trigger
| Categoria | Regole applicate |
| :--- | :--- |
| **Anagrafica & Ruoli** | Età minima 14 anni per la registrazione; maggiore età (18+) obbligatoria per Organizzatori e Giudici. |
| **Prevenzione Conflitti** | Impossibilità di essere contemporaneamente Organizzatore, Giudice o Partecipante nello stesso evento; divieto di auto-invito. |
| **Vincoli Temporali** | Iscrizioni consentite solo tra `inizioReg` e `fineReg` (chiusura 2 giorni prima dell'evento); upload documenti solo a evento attivo e problema pubblicato; votazioni solo post-evento. |
| **Integrità Team & Giudici** | Rispetto della capienza massima di iscritti e membri per team; un solo `Autore Problema` per evento; obbligo di invito accettato per giudicare. |

### Principali Funzioni Implementate
* **Gestione Utenti ed Eventi:** `registra_utente()`, `crea_evento_e_organizzatore()`, `iscrivi_utente_evento()`
* **Gestione Giudici:** `crea_invito_giudice()`, `accetta_invito_giudice()`, `rifiuta_invito_giudice()`, `setta_ruolo_autore_problema()`, `setta_problema_evento()`, `get_potenziali_giudici()`
* **Gestione Team e Documenti:** `crea_team()`, `iscrivi_team()`, `team_con_autoassegnazione()`, `carica_documento_team()`
* **Valutazione e Reportistica:** `commenta_documento()`, `assegna_voto_team_unico()`, `get_media_voti_team()`, `get_classifica_finale_evento()`, `get_storico_utente()`

---
## 🔒 Nota sulla Sicurezza (Contesto Didattico)

Per finalità accademiche e per dimostrare l'uso dei vincoli intrarelazionali in PostgreSQL, la validazione della robustezza delle password nella tabella utente è implementata tramite vincolo `CHECK` con espressione regolare su una colonna `VARCHAR(30)`.

**In un ambiente di produzione reale:**
* **Le password non vengono mai memorizzate in chiaro** nel database.
* La validazione della complessità viene eseguita lato applicativo prima del salvataggio.
* La persistenza avviene esclusivamente tramite **hashing crittografico con salt**(es. `bcrypt` o `Argon2`) gestito dal backend o, a livello di DBMS, tramite l'estensione PostgreSQL `pgcrypto` (utilizzando una colonna `TEXT` o `VARCHAR(255)`).

---
## 👥 Autori
* **Michele Palma**(MichelePalma04) -[GitHub](https://github.com/MichelePalma04)
* **Sara Villano**(saretta0789) -[GitHub](https://github.com/saretta0789)
