# 🎸 Songbook (Interactive Songbook PWA & Web)

A modern, full-featured app for musicians, singers and bands. Works on desktop and mobile devices (phone, tablet) with full offline support (PWA).

---

## ✨ Key features

### 🎶 Lyrics and chords
- **Interactive chord display**: Chords are aligned precisely above words and syllables.
- **Chord diagrams**:
  - Hovering (or tapping on mobile) shows a detailed vector SVG fretboard diagram.
  - Support for both **Guitar** and **Ukulele**.
  - Option to switch to a **left-handed fretboard** (mirrored strings).
  - Button for **audio playback of the chord** (natural acoustic sound via the Web Audio API).
- **Real-time transposition**:
  - Instant key shift by +/- semitones with a single click.
  - Option to switch between sharps (`#`) and flats (`b`).
- **Capo support**:
  - Select the capo fret (1–9).
- **Smooth autoscroll**:
  - Automatic text scrolling while playing.
  - Speed is continuously adjustable and **saved automatically per song**.
  - Controlled with the spacebar (Start/Pause) or a floating panel.
- **Two-column view**:
  - On tablets and PCs it splits the song into 2 columns, so even a longer track fits on one screen without scrolling.
- **Print and PDF export**:
  - A button for clean printing without navigation elements, for preparing a paper songbook.

### 🎙️ Chromatic tuner
- **Real microphone input** via the Web Audio API (autocorrelation algorithm).
- Visual needle indicator of the deviation in cents (-50 to +50) with a green in-tune indicator.
- Presets:
  - Guitar Standard (EADGBE)
  - Guitar Drop D (DADGBE)
  - Ukulele Standard (GCEA)
  - Chromatic mode
- **Pitch pipe**: Click a string to play the exact tuning tone for tuning by ear, plus a reference first note for singing.

### ⏱️ Metronome with tap tempo
- Visual beat light indicator (the first beat of the bar is highlighted).
- Audible click (can be muted for a quiet stage mode).
- Time signatures: 4/4, 3/4, 2/4, 6/8.
- **Tap Tempo**: Tap the rhythm on the button and the BPM is calculated and set automatically.

### 📋 Playlists & Stage Mode
- Create your own setlists / playlists for gigs, campfires or rehearsals.
- Reorder songs (up/down).
- **Stage Mode**:
  - Fullscreen high-contrast black mode with large type.
  - Support for a **Bluetooth page turner pedal** and keyboard shortcuts:
    - `PageDown` / `Right arrow` → Next song
    - `PageUp` / `Left arrow` → Previous song
    - `Space` → Start / stop autoscroll
    - `Escape` → Return

### 📥 Import from Ultimate Guitar
- **Paste a URL directly** from Ultimate Guitar (`https://tabs.ultimate-guitar.com/...`).
- **Search inside the app**: Enter a song title, review the rating and vote count, and import with one click.
- Automatic conversion of tags and formatting into clean ChordPro.

### 🔗 Music links
- Direct links to **YouTube**, **Spotify** and **Deezer** for every song.
- Option to auto-generate links from artist and title.
- Built-in mini YouTube player for practising with the original recording.

### 🏷️ Search and tags
- Full-text search by title, artist, album and tags.
- Filtering by tags (e.g. `#campfire`, `#acoustic`, `#rock`, `#czech`).
- Sorting by title, artist or date added.

---

## 🚀 Running the app

### Requirements
- Node.js (v18+)
- npm

### 1. Install dependencies
In the project root, run:
```bash
npm install
npm install --prefix client
npm install --prefix server
```

### 2. Start the development server
Starts both backend and frontend at once:
```bash
npm run dev
```

- **Frontend**: Open in your browser: [http://localhost:3000](http://localhost:3000)
- **Backend API**: Runs at [http://localhost:3001](http://localhost:3001)

---

## 📱 Using it on a phone (PWA)
The app is built as a **Progressive Web App (PWA)**:
1. Open the app in a mobile browser (e.g. Safari on iOS or Chrome on Android).
2. Choose **"Add to Home Screen"** in the browser menu.
3. The app installs as a full application without browser bars and works offline without a signal (e.g. in the woods at a campfire).

---

## 🐳 Running in Docker

The app is fully containerized with a multi-stage `Dockerfile`. Frontend and backend run together in a single lightweight Node.js Alpine based container.

### Quick start with Docker Compose

```bash
docker compose up -d
```
The app is immediately available at [http://localhost:3000](http://localhost:3000). The song and playlist database is persisted in the `songbook_data` volume.

### Standalone Docker build & run

```bash
# Build a local image
docker build -t songbook .

# Run with a mounted local folder for data persistence
docker run -d -p 3000:3000 -v $(pwd)/data:/app/data --name songbook songbook
```

---

## 🚀 Automatic GitHub Actions build (CI/CD)

The repository contains a workflow [`.github/workflows/docker-publish.yml`](.github/workflows/docker-publish.yml) that:
1. On every push to the `main` / `master` branch or when a tag is created (e.g. `v1.0.0`), automatically builds a multi-arch image (`linux/amd64`, `linux/arm64`, e.g. for Raspberry Pi).
2. Publishes it automatically to the **GitHub Container Registry (GHCR)**:
   ```text
   ghcr.io/foxxoowo/songbook:latest
   ```
3. Uses the built-in `GITHUB_TOKEN`, so no external secrets need to be configured.

### How to push the code to your GitHub:
```bash
git init
git add .
git commit -m "feat: initial commit of monochromatic songbook with docker support"
git branch -M main
git remote add origin https://github.com/FoxxoOwO/songboook.git
git push -u origin main
```
After pushing to GitHub an automatic build runs and the image becomes available in your profile [https://github.com/FoxxoOwO](https://github.com/FoxxoOwO?tab=packages).

---

## 📱 Native Android App (Jetpack Compose)

The [`android/`](android/) directory contains a complete native Android app built in **Kotlin** with **Jetpack Compose** and **Material 3**:
- **100% offline operation**: Includes a local database of songs and playlists, stored in the device's persistent JSON storage.
- **Interactive chords and transposition**: Tapping a chord shows a vector fretboard diagram (Guitar and Ukulele) and lets you play the chord's sound.
- **Smooth autoscroll**: Adjustable scroll speed with a floating panel.
- **Chromatic tuner**: Uses the device microphone in real time (autocorrelation algorithm) with a cents indicator and a pitch pipe for reference tones.
- **Metronome**: BPM setting, time signatures (4/4, 3/4, 2/4, 6/8), pulsing indicators and a **Tap Tempo** function for tapping out the rhythm.
- **Stage Mode**: Fullscreen OLED black mode with large type for playing at concerts.
- **Monochromatic design**: Full dark and light mode support.

### Building the APK:
```bash
cd android
./gradlew assembleDebug
```
The generated package can be found at:
`android/app/build/outputs/apk/debug/app-debug.apk`

---

## 🧪 Testing
Running the unit tests:
- **Web & Backend**: `npm run test`
- **Android**: `cd android && ./gradlew testDebugUnitTest`
