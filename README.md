# ⬡ Shedula

> **Schedule intelligence for leaders.**  
> A fast, standalone browser app for CEOs, CTOs, CFOs, department heads and project managers to create, organize and share schedules — with smart Google Calendar sync and AI-powered email drafts.

[![Status](https://img.shields.io/badge/status-beta-7C6EF7)](.)
[![Stack](https://img.shields.io/badge/stack-vanilla%20HTML%2FJS-4ECBA1)](.)
[![Load time](https://img.shields.io/badge/load%20time-%3C1.2s-E8C547)](.)
[![License](https://img.shields.io/badge/license-MIT-blue)](.)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [How It Works](#How-It-Works)
- [Contributing](#Contributing)
- [License](#License)
---

## Overview

Shedula solves a specific problem: **Google Calendar alone is not built for executive workflows.** Adding events one by one, re-syncing and creating duplicates, sharing schedules via messy copy-paste emails — these are daily pain points for leaders managing complex schedules.

Shedula gives you a command center that sits on top of Google Calendar:

- Plan your full schedule in one place
- Push all events to Google Calendar in one click — with zero duplicates
- Share your schedule as a beautiful AI-written email + a universal `.ics` file your recipient opens once to add everything

**Zero backend. Zero database. Zero frameworks. One HTML file.**

---

## Features

| Feature | Description |
|---|---|
| 📅 Smart GCal sync | Tracks every event's sync status. Re-syncing only pushes new/edited events — never duplicates |
| 🤖 AI email drafts | Claude AI writes campaign-quality schedule emails (subject, preheader, body, CTA, P.S.) |
| 📎 Universal `.ics` export | Generates a calendar file compatible with Google Calendar, Apple Calendar and Outlook |
| 🏷️ Categories & priorities | Work, Fitness, Social, Personal, Learning, Other — with High/Medium/Low priority |
| 🔐 Google OAuth | Every user signs in with their own Google account — no shared credentials |
| 🌙 Dark / light theme | Full theme toggle, persisted across sessions |
| ⚡ Offline support | Events saved in localStorage — works without internet |
| 📱 Mobile-friendly | Responsive layout, works on any browser |

---

## Project Structure

```
shedula/
├── index.html        # Landing page (marketing, features, social proof)
├── Shedula.html      # Core application (all tabs, sync, email, theme)
├── docs.html         # Full documentation site
└── README.md         # This file
```

> All three files are standalone. No build step, no `npm install`, no server required.

---

## How It Works

### Smart Sync (no duplicates)

Every event carries two fields that power the sync system:

```json
{
  "id": "a3f9k2p",
  "title": "Investor pitch",
  "synced": false,
  "gcalId": null
}
```
When you click **Sync new**:
1. Shedula filters events where `synced === false`
2. Each is POSTed to the Google Calendar API
3. On success, `synced` is set to `true` and `gcalId` stores the returned event ID
4. Re-syncing skips all events where `synced === true`

**Editing** a synced event resets `synced` to `false`, queuing it for the next sync.

### ICS Generation

The `.ics` file is built entirely in-browser with no server:

```js
function buildICS() {
  const events = activities.filter(a => a.date).map(a => {
    return [
      'BEGIN:VEVENT',
      `UID:${uid()}@shedula.app`,
      `DTSTART:${toUTC(a.date, a.time)}`,
      `DTEND:${toUTCEnd(a.date, a.time, a.duration)}`,
      `SUMMARY:${CAT[a.category].icon} ${a.title}`,
      'END:VEVENT'
    ].join('\r\n');
  });

  return ['BEGIN:VCALENDAR', ...events, 'END:VCALENDAR'].join('\r\n');
}
```

The resulting file is offered for download via `URL.createObjectURL(blob)`.

---

## Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes in `Shedula.html`, `index.html` or `docs.html`
4. Test in a browser served over HTTP (not `file://`)
5. Open a pull request with a clear description

### Code conventions

- No external JS frameworks — vanilla HTML/CSS/JS only
- All JavaScript in a single `<script>` block at the bottom of each file
- Comment every function and major block
- CSS variables for all colors — never hardcode hex values in logic

---

## License

MIT © 2026 Shedula

---

<div align="center">
  <strong>⬡ Shedula</strong> — built for leaders who move fast.
</div>
