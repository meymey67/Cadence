# Cadence — Music Teacher Companion

A Progressive Web App (PWA) for school music teachers managing Pre-Primary to Grade 5 classes, dynamic event-based school timings, an inline-editable weekly class log, and dual Google Tasks + Google Calendar rehearsal planning.

## Features
- **Day, Week, & Month Views:** Color-coded by grade band (*Pre-Primary*, *Grades 1–2*, *Grades 3–5*, *Club Activities*) with Free/Prep periods clearly visible.
- **2026–2027 Dynamic School Timings:** Switch any date or date range between *Daily*, *Zero Period (Auto-Wednesdays)*, *AEP*, *Review*, *Annual Day*, *Sports Day*, or custom schedules.
- **Editable Weekly Log Table:** Full-width inline-editable table covering all 20 classes (`N1 A`–`5B` + `Club Activities`) with instant auto-save, status cycling (`To Do` → `In Progress` → `Done`), `Copy from Last Week`, and CSV export.
- **Rehearsal To-Do List + Dual Google Sync:** Animated strikethrough completion, event tags (*Assembly*, *Choir*, *Annual Day*, *Admin*), and live sync to both **Google Tasks** and **Google Calendar** (plus `.ics` export).

## Quick Start
```bash
git clone [https://github.com/](https://github.com/)<your-username>/cadence-music-companion.git
cd cadence-music-companion
npm install
cp .env.example .env   # Add your VITE_GOOGLE_CLIENT_ID
npm run dev