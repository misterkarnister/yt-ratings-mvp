# YT Rating Playlist

A lightweight Firefox extension (Desktop & Android) that turns YouTube and YouTube Music into a smart, self-learning music library. Rate tracks from **1 to 10**, organize them with **#tags**, automatically refine scores based on your listening behavior, sync across devices via **GitHub Gist**, and generate **time-targeted playlists** on demand.

## Key Features

- **Floating Rating & Tag Bar (Desktop & Mobile):**
  - Rate any YouTube or YouTube Music track from `1` to `10` with a single click.
  - Add or remove custom `#tags` directly on the player overlay.
  - Collapsible pill mode (`★ 8/10`) keeps the player clean when minimized.
- **Behavior-Based Smart Scoring:**
  - **Skip penalty (`-0.5`):** Skipping a rated track before watching 50% of it automatically lowers its score.
  - **Completion bonus (`+0.2`):** Listening through to the end (at least 85% watched) automatically boosts its score.
  - **Freshness weighting:** Recently played tracks are temporarily deprioritized so generated playlists stay fresh.
- **Time-Targeted Knapsack Playlist Generator:**
  - Enter your desired session length in minutes (e.g., `15`, `30`, `60`).
  - Include (`+ #tag`) or exclude (`− #tag`) specific genres/moods.
  - Uses a dynamic programming knapsack solver to match your target duration while maximizing average rating.
  - Open immediately in the current browser (`Open here` with autoplay support) or scan the generated **QR code** to launch on your phone.
- **Auto-Discovery Mode:**
  - Optionally continue playing similar YouTube recommendations after a playlist finishes.
  - Automatically adds discovered tracks with a configurable starting rating and tags—and removes them automatically if you skip them before 50%.
- **YouTube Playlist Importer & Anti-AFK:**
  - Import entire open YouTube playlists in one click with auto-detected playlist title tags.
  - Automatically dismisses `"Continue watching?"` idle prompts during long listening sessions.
- **Cross-Device Cloud Sync & JSON Backup:**
  - Two-way synchronization between PC and Firefox for Android using a private **GitHub Gist** (with conflict resolution and deletion tombstones).
  - Full local JSON export and import.
- **Bilingual Interface (`EN` / `PL`):**
  - Automatically matches your browser language (English by default, Polish for `pl` locales) with an instant `EN / PL` toggle in the popup header.

## Installation (Firefox Desktop & Android)

1. Download the signed `.xpi` package from Releases (or Mozilla Add-ons).
2. Open Firefox and install the `.xpi` file.
3. *(Optional for hands-free sound on first track)* On YouTube (`youtube.com` / `m.youtube.com`), click the **padlock icon** in the address bar → **Permissions** → set **Autoplay** to **Allow Audio and Video**.

## Setting Up Cloud Sync (GitHub Gist)

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)** (or Fine-grained tokens with **Gists** read/write permission).
2. Generate a token with the `gist` scope.
3. Open the extension popup → **Database** tab → **Cloud Sync (GitHub Gist)**, paste your token, and click **Connect**.
4. Copy the generated **Gist ID** and enter it along with the token on your second device to keep both libraries synchronized.

## Privacy

All ratings, tags, and settings are stored locally in `browser.storage.local`. Network requests are only sent to `api.github.com` when you explicitly configure GitHub Gist sync, and to `api.qrserver.com` to render the playlist QR code. No analytics or third-party tracking are included.
