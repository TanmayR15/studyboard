# Study Board

A personal study timer for desktop browsers, inspired by YPT (Yeolpumta). It has an AMOLED black and orange theme and lives in a single `index.html` file, with no build step.

**Live site:** https://tanmayr15.github.io/studyboard/

## Features

- **Timer:** per-subject timing with a full-screen focus view. Press `Space` to start or stop.
- **Statistics:** weekly and monthly views, comparison with the previous period and a time-of-day chart.
- **Sessions:** a 3, 5 or 7 day timeline, with each day running from 5 am to 5 am.
- **Subjects:** colours pulled from YPT, with optional overrides.
- **Goals:** daily study target and exam countdown.
- **Profile:** overall hours and totals per subject.
- **YPT sync:** live start and stop, subjects, colours and study history.

## Setup

1. Fork or download this repository.
2. In **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/ (root)**.
3. Open your GitHub Pages address.

The timer works on its own. YPT sync is optional.

## YPT sync

1. Get your own YPT login token (JWT). With a Google account, one way is to sign in on [wannabeYPT](https://github.com/redwedding213-byte/wannabeYPT) and read `flutter.jwt` from the browser's local storage.
2. In Study Board, open the **profile icon → YPT sync**.
3. Paste the token without quotation marks and click **Connect**.
4. To bring in past time, choose the number of days and click **Import from YPT**.

> **Keep your token private.** It gives access to your YPT account. Never commit it, share it or include it in a screenshot.

## Data and privacy

- Data and the token are stored in your browser's local storage.
- Clearing site data deletes them, and there is currently no backup option.
- All GitHub Pages sites under the same `username.github.io` address share that storage.
- With sync on, the browser talks directly to YPT's server.

## Limitations

- Designed for desktop screens.
- Sessions cannot be added or edited in Study Board.
- When sync is on, the subject list comes from YPT.

## Disclaimer

This is an unofficial project, not affiliated with or endorsed by YPT. It relies on an undocumented API that can change or stop working at any time, and using it may go against YPT's terms. Use it at your own risk.

## Credits

The YPT API behaviour was worked out from the source of [wannabeYPT](https://github.com/redwedding213-byte/wannabeYPT), which builds on [deveworld/ypt_client](https://github.com/deveworld/ypt_client).
