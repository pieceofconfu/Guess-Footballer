# Ortak Yıldız — Guess Footballer ⚽

**Ortak Yıldız (Guess Footballer)** is a browser-based Turkish football trivia game where players have **60 seconds** to name footballers who have played for both randomly paired Süper Lig clubs.

---

## Gameplay & Features

- **Objective:** Identify a player who has worn the shirt of both clubs displayed on screen.
- **Timer & Scoring:** **60-second** countdown; each valid match awards **+10 points**.
- **Autocomplete Suggestions:** Live suggestion dropdown (`#suggestionsList`) helps players pick exact names without spelling errors.
- **Visual & Audio Feedback:**
  - Background soundtrack (`bg-music.mp3`) plus correct/wrong sound effects (`correct.mp3`, `wrong.mp3`).
  - Shake animation (`.shake`) on wrong guesses and confetti canvas (`#confettiCanvas`) for celebrations and new high scores.
  - Player name entry, live score & high-score tracking, and a 3-2-1 start countdown.
- **Responsive Layout:** Dark theme with responsive rules down to `< 480px` mobile screens.

---

## Repository Structure

| File / Folder | Description |
| :--- | :--- |
| `index.html` | Main HTML page containing the welcome screen, game board, results view, audio elements, and confetti canvas. |
| `style.css` | Dark palette, `Poppins` typography, card layout, autocomplete list styling, keyframe animations, and mobile media queries. |
| `data.json` | JSON dataset containing 15 Süper Lig clubs and 25 footballers who played for at least two of them. |
| `assets/` | 19 club crest images (`.png`) and 3 audio files (`bg-music.mp3`, `correct.mp3`, `wrong.mp3`). |

---

## Dataset (`data.json`)

- **Clubs (15):** Galatasaray, Fenerbahçe, Beşiktaş, Trabzonspor, Başakşehir, Bursaspor, Konyaspor, Sivasspor, Antalyaspor, Kasımpaşa, Ankaragücü, Kayserispor, Göztepe, Adana Demirspor, Gençlerbirliği.
- **Players (25):** Burak Yılmaz, Caner Erkin, Mehmet Topal, Sergen Yalçın, Emre Belözoğlu, Mert Günok, Umut Bulut, Serdar Gürler, Şener Özbayraklı, Tolga Ciğerci, Yusuf Erdoğan, Ozan Tufan, Volkan Şen, Hasan Ali Kaldırım, Aatif Chahechouhe, Salih Uçan, Emre Akbaba, Adem Büyük, Soner Aydoğdu, Serdar Aziz, Tümer Metin, Gökhan Gönül, Egemen Korkmaz, Tolgay Arslan, Jeremain Lens.

To expand the dataset, add entries to the `teams` and `players` arrays in `data.json` and place the corresponding club crest `.png` in `assets/`.

---

## Running Locally

Because browsers restrict `fetch()` requests to local JSON files over `file://` (CORS), serve the folder via a local HTTP server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser (or use the VS Code **Live Server** extension).

---

## Current Status & Known Gaps

- **Missing `app.js`:** `index.html` (line 79) references `<script src="app.js"></script>`, which is not yet present in this repository; without it, the start button stays disabled in its loading state.
- **Missing `assets/placeholder.png`:** Referenced as the initial crest image in `index.html` but not yet added to `assets/`.
- **Unused club crests:** `assets/` already includes `barcelona.png`, `realmadrid.png`, `atleticomadrid.png`, and `gaziantep.png`, which are ready to be wired into `data.json`.
