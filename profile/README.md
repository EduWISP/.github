<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/EduWISP/.github/main/branding/eduwisp-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/EduWISP/.github/main/branding/eduwisp-logo.svg" alt="EduWISP" height="90">
  </picture>
</p>

<p align="center">
  <b>Dispositivi della scuola e controllo familiare, open source</b><br>
  <i>Open-source school device management and family control</i>
</p>

EduWISP sono **due progetti distinti** che condividono principi e codice comune, ispirati alla filosofia di [OpenWISP](https://openwisp.org/):

- 🏫 **EduWISP Scuola**: uno strumento aperto, modulare e indipendente per gestire i tablet usati nella didattica (MDM, gestione scolastica, prevenzione del cyberbullismo).
- 👪 **EduWISP Famiglia**: un controllo familiare facoltativo per i dispositivi del figlio (telefono, tablet, computer), deciso dai genitori. La scuola non vede mai posizione e mappe.

> 🚧 **Progettazione e primo prototipo.** Il software non è ancora pronto per le scuole. Puoi vedere l'ambiente di prova su **[demo.eduwisp.org](https://demo.eduwisp.org)** (solo dati fittizi): accedi con utente **`demo`** e password **`demo`**, in sola lettura.

### 🌐 [eduwisp.org](https://eduwisp.org) · 📖 [Documentazione](https://eduwisp.org/docs/) · 🇬🇧 [English](https://eduwisp.org/docs/en/)

## In breve

| | |
|---|---|
| 🏫 **Scuola** | Gestione centralizzata di dispositivi, app e regole per istituto, plesso, classe e studente |
| 👪 **Famiglia** | Regole aggiuntive per l'uso domestico, senza poter scavalcare sicurezza e didattica |
| 🛡️ **Tutela** | Segnalazione e gestione del cyberbullismo, senza sorveglianza degli studenti |
| ⚖️ **Conformità** | GDPR e normativa italiana su privacy e minori come vincolo bloccante |
| 🆓 **Libero** | Solo software open source e gratuito: dove serve un servizio proprietario, costruiamo l'alternativa |
| ☁️ **Hosting** | Cloud-first ma sempre self-hostable, server di riferimento Debian 13 |

## Partecipa

In questa fase servono soprattutto: casi d'uso delle scuole, analisi di Android Enterprise, revisione legale e privacy (DPO, giuristi), revisione della documentazione e traduzioni.

- 🌱 [Buone prime issue](https://github.com/search?q=org%3AEduWISP+label%3A%22good+first+issue%22+state%3Aopen&type=issues): compiti adatti a chi inizia, in tutti i repository
- 💬 [Discussions](https://github.com/EduWISP/docs/discussions): idee e domande
- ✉️ [eduwisp-sviluppo](https://groups.google.com/g/eduwisp-sviluppo): gruppo di discussione sullo sviluppo
- 📱 [eduwisp-tester](https://groups.google.com/g/eduwisp-tester): diventa tester delle app Android (iscrizione su richiesta)
- 📝 [Issue](https://github.com/EduWISP/docs/issues/new/choose): requisiti, verifiche Android, privacy
- 🤝 [Come contribuire](https://github.com/EduWISP/.github/blob/main/CONTRIBUTING.md) · [Codice di condotta](https://github.com/EduWISP/.github/blob/main/CODE_OF_CONDUCT.md)

## Repository

Ogni modulo ha un **proprio repository**, così che chiunque possa prenderne in carico uno in modo indipendente (sul modello di OpenWISP).

> **Stato:** prototipo e versioni alpha, **solo con dati di esempio**. Nessun repository è pronto per l'uso in produzione.

### 🏫 Scuola

| Area | Repository | Stato |
|---|---|---|
| 🧱 Base | [eduwisp-utils](https://github.com/EduWISP/eduwisp-utils) · [eduwisp-users](https://github.com/EduWISP/eduwisp-users) · [eduwisp-audit](https://github.com/EduWISP/eduwisp-audit) | primo codice (utils in progettazione) |
| 🏫 Moduli | [eduwisp-school](https://github.com/EduWISP/eduwisp-school) · [eduwisp-devices](https://github.com/EduWISP/eduwisp-devices) · [eduwisp-portal](https://github.com/EduWISP/eduwisp-portal) · [eduwisp-api](https://github.com/EduWISP/eduwisp-api) | primo codice |
| 🧩 In progettazione | [eduwisp-apps](https://github.com/EduWISP/eduwisp-apps) · [eduwisp-policy](https://github.com/EduWISP/eduwisp-policy) · [eduwisp-wellbeing](https://github.com/EduWISP/eduwisp-wellbeing) | progettazione |
| 📱 Dispositivi e app | [eduwisp-protocol](https://github.com/EduWISP/eduwisp-protocol) · [eduwisp-android-dpc](https://github.com/EduWISP/eduwisp-android-dpc) · [eduwisp-app-scuola](https://github.com/EduWISP/eduwisp-app-scuola) (personale) · [eduwisp-app-studente](https://github.com/EduWISP/eduwisp-app-studente) | alpha, provati su emulatore e tablet di prova |

### 👪 Famiglia

| Area | Repository | Stato |
|---|---|---|
| 🖥️ Server | [eduwisp-family](https://github.com/EduWISP/eduwisp-family) | alpha |
| 📱 App del genitore | [eduwisp-app-famiglia](https://github.com/EduWISP/eduwisp-app-famiglia) | alpha, in test chiuso su Google Play |
| 🧒 Telefono e tablet del figlio | [eduwisp-family-android](https://github.com/EduWISP/eduwisp-family-android) | alpha, aggiornamenti firmati |
| 💻 Computer del figlio | [eduwisp-family-desktop](https://github.com/EduWISP/eduwisp-family-desktop): Windows, Linux (Ubuntu/Debian GNOME), Mac | alpha (Mac in prova, non firmato da Apple) |
| 💿 Installazione | [eduwisp-iso](https://github.com/EduWISP/eduwisp-iso): ISO unica, scelta dei componenti (Scuola/Famiglia/Proxy/Backup) | beta |

### 🚀 Installazione e infrastruttura (comuni)

| Area | Repository |
|---|---|
| Ansible | [ansible-eduwisp](https://github.com/EduWISP/ansible-eduwisp) (installa anche la [demo](https://demo.eduwisp.org)) · [ansible-eduwisp-proxy](https://github.com/EduWISP/ansible-eduwisp-proxy) · [ansible-eduwisp-backup](https://github.com/EduWISP/ansible-eduwisp-backup) |
| ISO e container | [eduwisp-backup-iso](https://github.com/EduWISP/eduwisp-backup-iso) · [docker-eduwisp](https://github.com/EduWISP/docker-eduwisp) (progettazione) |
| 📖 Progetto | [docs](https://github.com/EduWISP/docs) · [eduwisp.github.io](https://github.com/EduWISP/eduwisp.github.io) (sito) · [.github](https://github.com/EduWISP/.github) |

Vuoi occuparti di un modulo? [Proponiti in Discussions](https://github.com/EduWISP/docs/discussions).

---

*🇬🇧 EduWISP is two separate open-source projects at prototype/alpha stage (example data only; demo at demo.eduwisp.org, user `demo`, password `demo`, read-only): **School**, to manage school-owned tablets with MDM, school management and cyberbullying prevention, and **Family**, an optional parental control for the child's phone, tablet and computer (Android, Windows, Linux, Mac), with full compliance with EU and Italian law on data protection and minors. Documentation is in Italian (default) and English.*
