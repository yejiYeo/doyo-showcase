<p align="right"><b>English</b> | <a href="README.kr.md">한국어</a></p>

<p align="center">
  <img src="assets/app-icon.png" width="96" alt="Doyo app icon" />
</p>

<h1 align="center">Doyo</h1>

<p align="center">
  <b>A to-do app that starts from the calendar</b>
</p>

<p align="center">
  <a href="https://doyo.web.app"><b>▶ Open the app</b></a> ·
  <a href="https://github.com/yejiYeo/doyo-showcase/blob/main/assets/guide-ko.mp4"><b>User guide video (Korean)</b></a>
</p>

<p align="center">
  <a href="https://github.com/yejiYeo/doyo-showcase/blob/main/assets/guide-ko.mp4"><img src="assets/guide-ko.png" width="560" alt="Watch the Doyo user guide video" /></a>
</p>

---

## At a glance

| | |
|---|---|
| **Period** | Since Sep 4, 2026, still improving (solo) |
| **Type** | Personal portfolio project · planning, design, development and deployment |
| **Platforms** | Web app (PWA), installable from desktop and mobile browsers |
| **Stack** | Flutter Web · Dart · Bloc/Cubit · go_router · Firebase Auth / Firestore · WebCrypto · Google Gemini Live |
| **Source code** | Private repository. Review access is available on request. |

## What it is

We often think of to-dos by **date** rather than as a list. Doyo puts today's to-dos and the calendar together on the first screen; tap a date to see that day.

To-dos can be private too. Titles and notes are **encrypted on the device** before they are saved, and only your own password opens them.

| <img src="assets/calendar-en.png" width="280" alt="Today's to-dos and the calendar"/> | <img src="assets/voice-en.png" width="280" alt="Plan with AI"/> |
|:---:|:---:|
| Today's to-dos and the calendar | Plan with AI |

<sub>Screens made with sample data.</sub>

## Features

| Feature | Description |
|---|---|
| **Calendar first** | Today's to-dos and the month on one screen, filtered by favourites or category. |
| **Repeating to-dos** | Each occurrence of a repeating to-do is completed separately. |
| **Statistics** | Completed to-dos and the share of each category by day, week, month and year. |
| **Plan with AI** | Find, add, edit and complete to-dos by voice. Changes appear as cards and can be undone. |
| **Real-time sync** | The same to-dos on all your devices, right away. |
| **Korean / English** | Switch the UI language. |

## What I cared about

- **End-to-end encryption** — titles of to-dos and categories, and notes, are encrypted with AES-256-GCM. A key derived from the password with PBKDF2-SHA256 (600,000 iterations) wraps the data key; on the device it is kept under a non-extractable WebCrypto key.
- **Clear about what isn't encrypted** — dates and completion status stay readable to the server because queries and sorting need them.
- **The AI picks the tool, the app runs it** — when the AI asks for a tool such as "add a to-do", the app runs it on the device. The server only issues one-time tokens and never receives to-do data. What comes up in the conversation is sent to Google Gemini to produce the replies.
- **No server of its own, within free tiers** — Firestore security rules let people read and write only their own data, and the rules are covered by tests.

## How it fits together

```mermaid
flowchart LR
  U[Screens] --> B[Bloc / Cubit]
  B --> R[Repository]
  R --> C[Encryption on the device]
  C -->|ciphertext + dates, status| F[(Firestore)]
  U <-->|voice, tool requests| G[Gemini Live]
  T[Token server] -->|one-time token| U
```

## Try it

- **Web:** https://doyo.web.app (sign in with a Google account; you can install it from the browser menu)
- **Plan with AI:** needs an access code. Please get in touch.
- **Source code access:** please get in touch.

## Contact

Yeji Yeo · yejiyeo@gmail.com
