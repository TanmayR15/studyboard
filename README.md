<p align="center">
  <img src="logo.svg" width="96" alt="Study Board logo" />
</p>

<h1 align="center">Study Board</h1>

<p align="center">
  A study timer for desktop browsers, inspired by YPT (Yeolpumta) and styled like a motorsport timing board in AMOLED black and orange.
</p>

<p align="center">
  <img alt="type" src="https://img.shields.io/badge/type-single--file%20HTML-E85D2F" />
  <img alt="stack" src="https://img.shields.io/badge/stack-vanilla%20JS-F2C94C" />
  <img alt="storage" src="https://img.shields.io/badge/storage-localStorage-38B6FF" />
  <img alt="sync" src="https://img.shields.io/badge/sync-YPT%20(optional)-4CDE6E" />
  <img alt="build" src="https://img.shields.io/badge/build-none%20required-8F9296" />
</p>

<p align="center">
  <a href="https://tanmayr15.github.io/studyboard/"><b>▶ Open the live site</b></a>
</p>

---

## ⚡ What is this?

**Study Board** is a study timer that lives in one `index.html` file. Pick a subject, press `Space`, and study. It works on its own, and you can connect your YPT account to sync your time, subjects and groups.

## 🧩 Features

- **⏱️ Timer:** per-subject timing, ranked by today's time, with a full-screen focus view
- **📊 Statistics:** weekly and monthly views, comparison with the previous period and a time-of-day chart
- **🗓️ Sessions:** a 3, 5 or 7 day timeline of when you studied
- **👥 Groups:** see who in your YPT groups is studying now, with live timers (needs sync)
- **🎨 Subjects:** colours pulled from YPT, with your own overrides
- **🎯 Goals:** daily study target and exam countdown
- **🪪 Profile:** overall hours and totals per subject
- **🌅 5 am reset:** each study day runs from 5 am to 5 am, as in YPT
- **🟠 Sync dot:** the dot in the logo is orange when YPT is connected and grey when it is not

## ⌨️ Controls

| Key or button | Action |
| --- | --- |
| `Space` | Start or stop the timer |
| **View groups** (focus view) | Check your groups while the timer runs |
| Profile icon | Totals and YPT sync |

## 🚀 Getting started

There is nothing to install or build.

**Run it locally:** download `index.html` and open it in your browser.

**Host your own copy:**

1. Fork this repository.
2. In **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/ (root)**.
3. Open your GitHub Pages address.

A local copy and a hosted copy store their data separately.

## 🔄 YPT sync (optional)

1. Get your own YPT login token (JWT). With a Google account, one way is to sign in on [wannabeYPT](https://github.com/redwedding213-byte/wannabeYPT) and read `flutter.jwt` from the browser's local storage.
2. In Study Board, open the **profile icon → YPT sync**.
3. Paste the token without quotation marks and click **Connect**.
4. To bring in past time, choose the number of days and click **Import from YPT**.

> **Keep your token private.** It gives access to your YPT account. Never commit it, share it or include it in a screenshot.

## 🗂️ Project structure

```
studyboard/
├── index.html    # the whole app: markup, styles and logic
├── logo.svg      # logo used in this README
└── README.md
```

## 💽 Data and privacy

- Your data and token are stored in your browser's `localStorage`.
- With sync on, the browser talks directly to YPT's server.
- Clearing site data deletes everything stored locally, and there is no backup option yet.
- All GitHub Pages sites under the same `username.github.io` address share that storage.
- Some browsers also share it between local HTML files, so only open files you trust.

## 🛠️ Tech stack

- Vanilla HTML, CSS and JavaScript (no framework, no bundler)
- `JetBrains Mono` from Google Fonts
- Browser `localStorage` for persistence
- YPT's undocumented API for sync

## 🚧 Limitations

- Designed for desktop screens.
- Sessions cannot be added or edited in Study Board.
- When sync is on, the subject list comes from YPT.

## ⚠️ Disclaimer

This is an unofficial project, not affiliated with or endorsed by YPT. It relies on an undocumented API that can change or stop working at any time, and using it may go against YPT's terms. Use it at your own risk.

## 🙏 Credits

The YPT API behaviour was worked out from the source of [wannabeYPT](https://github.com/redwedding213-byte/wannabeYPT), which builds on [deveworld/ypt_client](https://github.com/deveworld/ypt_client). The group requests also draw on [CNT](https://github.com/mitesh-yadav1/CNT).
