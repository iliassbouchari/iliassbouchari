<div align="center">

<img src="assets/cscn-banner.svg" width="100%" alt="CSCN S5 Horaire - unofficial student timetable, FPSB. FR/EN, Today highlight, PNG export, ICS, course-material links">

# CSCN S5 · Horaire

**Unofficial student copy of the CSCN S5 timetable — Faculté Polydisciplinaire de Sidi Bennour (FPSB)**

Licence Cyber Security and Digital Trust (L-CSCN, S5) · Mon–Fri · 7 modules · 13 sessions

<a href="https://iliassbouchari.github.io/cscn/"><img src="https://img.shields.io/badge/LIVE%20SITE-ILIASSBOUCHARI.GITHUB.IO%2FCSCN-fbefd5?style=for-the-badge&labelColor=7d0000" alt="Live site"></a>
<img src="https://img.shields.io/badge/LANGUAGES-FR%20%2F%20EN-ffd98a?style=for-the-badge&labelColor=7d0000" alt="French and English">
<img src="https://img.shields.io/badge/PWA-OFFLINE%20READY-fbefd5?style=for-the-badge&labelColor=7d0000" alt="PWA offline ready">
<img src="https://img.shields.io/badge/EXPORT-PNG%20%2B%20ICS-ffd98a?style=for-the-badge&labelColor=7d0000" alt="PNG and ICS export">
<a href="https://github.com/iliassbouchari"><img src="https://img.shields.io/badge/PROFILE-ILIASSBOUCHARI-fbefd5?style=for-the-badge&labelColor=7d0000" alt="Profile"></a>

</div>

---

## About this repo

A single-page timetable for **CSCN S5 at FPSB** (Université Chouaib Doukkali), built as a student tool: open it on your phone, see what is **today**, export it, and jump straight to the course materials on Google Drive.

> **Unofficial copy.** This is a student-made timetable, not an official FPSB publication. Always confirm rooms and times with the faculty. Source post: [FPSB Facebook](https://www.facebook.com/faculte.fpsb/posts/pfbid0RRnf5MT5mJXM3UgJX2t6b7CLjnvLVx5qPft1eX9H4gDTQQCCt3yfHdqZpcCDC68ml).

**Live site:** [iliassbouchari.github.io/cscn](https://iliassbouchari.github.io/cscn/)

## Features

- **Today highlight** — the current day and the next class are computed from the timetable, so the page answers "what do I have now?" at a glance.
- **FR / EN toggle** — the whole UI switches between French and English.
- **Light / dark theme** — follows your system preference, remembers your choice.
- **PNG export** — download the timetable as an image for your wallpaper or notes.
- **ICS export** — add the semester to your calendar (recurrence until 28 Dec 2026).
- **Course-material links** — every module links to its Google Drive folder (Cours, TD, TP, presentations).
- **PWA / offline** — installable, works offline after the first load (`manifest.webmanifest`, `sw.js`).
- **Calendar + resources tabs** — timetable, calendar view and resources in one page.

## Modules (S5)

| Module | Professor | Materials |
|---|---|---|
| Intelligence artificielle | Pr. Eddaoudi | Cours, TP |
| Routage et commutation | Pr. Ghazouani | Cours, TD, TP |
| Administration système et réseaux | Pr. Fakih | Cours, TP, Présentations |
| Virtualisation et Cloud Computing | Pr. Bessate | Cours, TP |
| Introduction à la sécurité des SI | Pr. Lahmidi | Cours, TP |
| Droit et transformation digitale | Pr. Nourelain | Cours, TD, TP |
| Anglais (GA + CSCN) | Pr. Ouchlikh | Photos |

13 sessions per week (7 Cours, 6 TD). Rooms include Info 3, Info 4, Salle 6 and Amphi FLSH-Taouhidi.

## How it works

`data.js` is the single source of truth: modules, sessions, Drive links, semester dates (`TT_FROM`, `TT_LAST`, `SEM_START`, `ICS_UNTIL`) and the fixed "Mis à jour le" stamp. `app.js` renders the timetable, calendar and resources views; `events.js` handles exports and interactions. No build step — plain HTML, CSS and JavaScript.

## Drive links

- [CSCN Drive root](https://drive.google.com/drive/folders/1KQs31Ee63mKGNlSj9PHKeUM2EY2_bhWx)
- [Current S5 resources](https://drive.google.com/drive/folders/1xz6qdtJgDecjpajKlsqn8DGeACVyLaaY)

## Tech stack

Vanilla JavaScript · HTML · CSS · PWA (service worker + manifest) · Google Drive links

---

<div align="center">

<a href="https://github.com/iliassbouchari"><img src="https://img.shields.io/badge/MORE%20WORK-GITHUB.COM%2FILIASSBOUCHARI-fbefd5?style=for-the-badge&labelColor=7d0000" alt="More work on my profile"></a>

</div>
