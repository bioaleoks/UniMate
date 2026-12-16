<div align="center">
  <img src="assets/logo_unimate.png" alt="Logo UniMate" width="320" />
  <h1>UniMate</h1>
  <p>
    <b>La piattaforma per conoscere altri studenti universitari verificati, formare gruppi di studio e collaborare.</b>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Java-17-orange" alt="Java 17" />
    <img src="https://img.shields.io/badge/Jakarta%20EE-Servlet%20%26%20JSP-blue" alt="Jakarta EE" />
    <img src="https://img.shields.io/badge/Tomcat-10-yellow" alt="Apache Tomcat 10" />
    <img src="https://img.shields.io/badge/Database-MySQL%208-blue" alt="MySQL 8" />
    <img src="https://img.shields.io/badge/Build-Maven-C71A36" alt="Maven" />
    <img src="https://img.shields.io/badge/Test-JUnit%205%20%7C%20Mockito%20%7C%20Selenium-25A162" alt="JUnit 5, Mockito, Selenium" />
  </p>

  <p><i>Progetto del corso di Ingegneria del Software – Laurea Triennale in Informatica, Università di Salerno (Prof. Andrea De Lucia)</i></p>
</div>

---

## 📖 Il progetto

Per molti studenti – matricole, fuori sede, iscritti a corsi molto numerosi – trovare colleghi con cui studiare non è semplice. I gruppi WhatsApp, Telegram o Discord servono a comunicare, ma non aiutano a cercare persone vicine, dello stesso corso o con interessi simili, né garantiscono che l'interlocutore sia davvero uno studente.

**UniMate** è una piattaforma riservata a **studenti universitari verificati** tramite email istituzionale. Permette di trovare altri studenti con una mappa basata sulla posizione e con un sistema di suggerimenti di profili compatibili, di entrare in contatto con richieste di amicizia e chat private e di creare o cercare **gruppi di studio**.

> UniMate non è un'applicazione di incontri: è uno strumento di socializzazione, collaborazione accademica e supporto tra pari.

---

## ✨ Funzionalità previste

### 🎓 Per gli studenti
- **Account verificato**: registrazione con email istituzionale, conferma dell'indirizzo e approvazione del gestore utenti.
- **Mappa degli studenti 📍**: ricerca per vicinanza, età, corso di laurea (anche di altri atenei) e interessi; la posizione è mostrata solo in forma approssimata e solo con il consenso dello studente.
- **Profili suggeriti 🤝**: proposte di studenti compatibili per corso e interessi.
- **Connessioni e chat 💬**: richieste di amicizia, connessioni e chat private.
- **Gruppi di studio 📚**: creazione, ricerca per corso, esame o ateneo, adesione e abbandono, senza mai superare la capienza del gruppo, anche con richieste contemporanee.
- **Sicurezza 🛡**: blocco di un altro studente e segnalazione di profili o contenuti.

### 🧑‍💼 Per il gestore utenti
- **Area riservata** con credenziali distinte.
- **Verifica delle registrazioni** e **moderazione**: gestione delle segnalazioni, sospensione o ban degli account, rimozione dei contenuti.

---

## 🏗 Architettura

Il sistema segue un'architettura **three-tier** chiusa, descritta nel System Design Document:

| Livello | Contenuto |
|---|---|
| **Presentazione** | Interfaccia studente e area riservata del gestore: servlet e pagine JSP (pattern MVC) |
| **Logica applicativa** | ControlloAccessi (sessioni, ruoli e stato dell'account a ogni richiesta) e i sottosistemi per area funzionale – GestioneAccount, RicercaMatching, Comunicazione, GruppiDiStudio, Moderazione, Notifiche, IntegrazioneServizi – ciascuno esposto tramite una facade |
| **Persistenza** | DAO che realizzano i registri del modello di analisi, connessioni e transazioni JDBC su MySQL |

Il primo sottosistema scelto per l'implementazione è **GruppiDiStudio** (casi d'uso UC16–UC19), specificato nell'Object Design Document con contratti OCL.

---

## 📂 Documentazione

I documenti di progetto, redatti secondo i template OOSE di Bruegge & Dutoit, sono nella cartella [`Deliverables`](Deliverables).

| Documento | Contenuto | Stato |
|---|---|---|
| [Problem Statement](Deliverables/PS_UniMate.pdf) | Dominio del problema, scenari, requisiti, ambiente e scadenze | ✅ v0.5 |
| [Requirements Analysis Document](Deliverables/RAD_UniMate.pdf) | Requisiti, casi d'uso, object model, dynamic model, mock-up | ✅ v1.5 |
| [System Design Document](Deliverables/SDD_UniMate.pdf) | Design goals, decomposizione in sottosistemi, persistenza, sicurezza, controllo globale | ✅ v0.4 |
| Object Design Document | Packages, class diagram di progettazione, specifica delle interfacce (OCL), sequence diagram di object design | 📝 consegna del 17/12/2026 |
| Test Plan | Strategia di test di unità, integrazione e sistema | 📝 consegna del 17/12/2026 |
| Test Case Specification | Category partition e casi di test di sistema di UC16–UC19 | 📝 consegna del 17/12/2026 |
| Test Execution Report e Test Incident Report | Esecuzione dei test di sistema | ⏳ dopo l'implementazione |

---

## 🗺 Stato del progetto

- [x] Problem Statement
- [x] Analisi dei requisiti (RAD)
- [x] System design (SDD)
- [ ] Object design (ODD), Test Plan e Test Case Specification
- [ ] Implementazione del sottosistema GruppiDiStudio
- [ ] Test di unità e di integrazione (JUnit 5, Mockito, JaCoCo)
- [ ] Test di sistema (Selenium WebDriver) e report

---

## 👥 Team

| Nome |
|---|
| Andrea Junior De Rosa |
| Alessia Plaitano |
| Roberto Pucci |
| Vincenzo Riccio |

<div align="center">
  <sub>UniMate Team – Corso di Ingegneria del Software, Università di Salerno</sub>
</div>
