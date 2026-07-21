# Wayfinders V2 — Interactive Prototype

Wayfinders V2 is a career management prototype built for the Republic of Singapore Air Force (RSAF). It demonstrates how a digital tool could support career conversations between WSOs (Weapons System Officers), their commanders, and HR personnel — helping officers explore career tracks, visualise progression ladders, and document career pacts.

This is a **research prototype using fictitious personas and illustrative data**. It is not connected to any live HR system.

---

## What's Inside

The prototype is a **single self-contained HTML file** (`index.html`). It requires no server, no installation, and no internet connection. Everything — including the Excel library — is embedded inside the file.

---

## How to Open

1. Download or clone this repository
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox)
3. No setup required — it runs entirely in your browser

> The file can be opened from a local folder, a shared drive, or hosted on any static web server (e.g. GitHub Pages).

---

## Pages and Features

### Career Twin
The main page for career exploration. Select one of three fictional personas (CPT Tan, MAJ Lee, LTC Kumar) and explore their career tracks.

- **Track Selection** — choose between Command, Staff, or Instructor track
- **Appointment Dropdown** — browse appointments available at each rank tier
- **Ladder Path** — step-by-step progression pathway with estimated year projections
- **Outcomes Panel** — benchmark data, gap analysis, and timeline
- **Career Conversation Brief** — a structured brief ready to print or share
- **What's-If Compare** — side-by-side comparison of two tracks
- **AI Insight Cards** — illustrative AI-generated career nudges

### Poach Value
A personnel dashboard showing how the same officer's profile looks to different stakeholders — the officer, supervisor, HR, and commander.

### Four-Seat Pact
A simulated career conversation tool. Select a scenario, walk through a guided dialogue, and generate a printable Career Pact document.

### Career Twin (Admin)
Admin-only panel for managing prototype data. Accessible via the top navigation bar.

- **Personnel tab** — add, edit, or remove personas; control which appointment rank tiers each persona sees
- **Appointments tab** — manage the master appointment library by rank and track
- **Export / Import tab** — export data as JSON or Excel (.xlsx); import data to update the prototype without editing code

---

## Admin: Export and Import

The Export / Import tab lets you manage all personnel and appointment data without touching the source code.

**To export:**
- Click **Download Excel** to get a `.xlsx` file with two sheets: Personnel and Appointments
- Click **Download JSON** for a full data snapshot

**To import:**
- Edit the exported Excel file and click **Import Excel** to upload changes
- Or paste a JSON snapshot into the import box and click **Import JSON**

Changes are saved to your browser's local storage and persist across sessions on the same device.

**To reset** all changes back to prototype defaults, use the **Reset to Defaults** button.

---

## Data and Privacy

All personas, appointments, career data, and scenarios in this prototype are **entirely fictitious** and created for demonstration purposes only. No real personal data is stored or transmitted. The prototype runs fully offline with no external connections.

---

## Technical Notes

- Built with vanilla HTML, CSS, and JavaScript — no frameworks or build tools required
- Excel export and import powered by [SheetJS](https://sheetjs.com/) (embedded inline)
- Data persisted via browser `localStorage` — tied to the device and browser used
- Tested on Chrome 124+, Edge 124+, Firefox 125+

---

## Repository Contents

| File | Description |
|------|-------------|
| `index.html` | The complete prototype (single file, self-contained) |
| `README.md` | This file |

---

## Version

**Wayfinders V2** — July 2026  
Certified Professional Innovator project, 57th AFWFT ACLM
