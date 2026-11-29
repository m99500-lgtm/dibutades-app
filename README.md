# Dibutades (디부타데스)

**English** | [한국어](README.ko.md)

> "Feel something? Just scribble it." 🍀

A Pi Network community app that gathers lines people write with their own hands.
It is a small square where you can leave a scribble, join today's vote, paint a shared galaxy, and play short board games.

- **Public address:** https://dibutades8708.pinet.com (open in Pi Browser to log in and take part)
- **Deployment:** https://dibutades-app.vercel.app (the Mainnet URL registered in the Pi Developer Portal)
- **Made by:** Roger · 007로저 (X @minkyeungsoon31)

---

## 1. Languages

English is the base language. The app shows itself in the visitor's own language, chosen from the browser's language setting.

| | Languages (12) |
|---|---|
| Supported | English · 한국어 · 日本語 · 简体中文 · Tiếng Việt · Bahasa Indonesia · Filipino · हिन्दी · Español · Hausa · Deutsch · Русский |

- Anyone can switch at any time with **🌐 Language** at the bottom of the main screen. The choice is remembered on that device.
- Buttons, labels and guides follow the chosen language. Dates, times and country names are shown in local style.
- The art texts in the Gallery are written in English for every non-Korean visitor.
- **Scribbles are never translated.** Each one stays in the language its writer used, because the hand that wrote it is the point.
- All translations live in one file, `public/i18n.js`.

---

## 2. Screens

Four tabs fixed at the top: **Vote · Wall · Gallery · Games**

| Tab | What it does |
|---|---|
| ✏️ Vote | Today's vote, the daily 007 quiz, writing a short scribble, and today's news. |
| 🧱 Wall | Browse everyone's scribbles quietly. React with one of heart, thumbs up, prayer, joy or sadness. |
| 🖼️ Gallery | Roch's (Roger's) digital art series, the shared **Pioneers' Galaxy**, and finished galaxy works. |
| 🎮 Games | Intro cards and entry buttons for three short board games. |

**Header:** the Dibutades logo, a soSOso animation, a light/dark switch (🌙), and below it a strip of the "Alien Vision" series (tap to open the Gallery).

**First-visit pop-up:** shown once to new visitors, introducing the app and explaining that Pi login is safe. It can be reopened any time from the "About Dibutades" link at the bottom.

---

## 3. Vote screen

### Today's vote
- One question a day from themed sets that change by weekday (7 themes × 9 votes). Special days such as Pi Day (3.14) and 2π Day (6.28) get a special vote.
- Every vote has an automatic "✏️ Other thought" option. Tapping it fills `#TodaysVote` into the writing box so you can leave your own line.
- After voting, the result bars appear. **Tap a bar to see votes by country.** (Only country totals are kept, never a person's location.)
- **Past results:** "◀ Earlier / Later ▶" buttons page through previous votes, and "📋 Copy" copies a result as text.
- **Admin special vote:** when logged in with the admin account, a "Change today's vote" button appears. Write the question and options in Korean, the English field is translated automatically, and after a double check the day's vote changes. Other users never see this button.

### Daily 007 quiz
- "Is this a scam?" One question a day, no login needed. 60 questions rotate by date.

### Writing a scribble
- Pi login required. Pasting and drag-and-drop are blocked, so only hand-typed lines go up.
- A writing streak is shown. Every 7-day streak gives one free promotion ticket.

### Today's news
- Only four tab buttons are visible; content opens when tapped (tap again to close), so the screen stays short.
  - **Pi news · Coin news:** recent news only (refreshed every 15 minutes)
  - **On this day in history:** from Korean Wikipedia with an English translation (saved once a day)
  - **What should I eat today?:** post one meal per country on a world map (3 per person per day, kept for 3 days)

### Bottom
- **Today strip:** today's scribbles · visits · π price
- **Links:** About Dibutades · Promote your Pi app · 🌐 Language
- Copyright: © 2026 007로저 · Dibutades

---

## 4. Games (three board games)

Tap **Enter** on a card in the Games tab to open a game. The **← Back to games** button at the top of each game returns to the tab (`/#games`). A 007 agent character walks along the squares in every game.

| Game | File | How it plays | Level |
|---|---|---|---|
| 📜 Pi Chronicle Board | `game-chronicle.html` | Walk a 7×7 spiral path (40 squares) through Pi's history with two dice and five chances. Reach square 39 and the **Secret Room** opens in the centre: open 5 of 9 files and play scam-or-safe bingo. One badge per completed line. | ★☆☆ |
| 📅 Random Day Loop | `game-loop.html` | A round board based on the year-end trend "A Random Day In…". Roll two dice and **choose one or both** to move. On moon squares, time your shot to take a photo and collect stamps in your year-recap album. One badge per 3 stamps. | ★★☆ |
| ⏳ 314 Challenge | `game-314.html` | Walk an hourglass board (top row, bottom row, two diagonals) once as a figure 8, and make the sum of the numbers you stop on **exactly 314**. A 1–314 round wheel (move by its last digit), a centre square that offers a choice of 3 numbers, and 8 ± chance cards. Each new board checks itself so that careful play can reach 314 at least 70% of the time. One badge on success. | ★★★ |

- **Share:** after a game, "📤 Share result" shares a short result line with the app address.
- **Play counter:** each game card shows today's and total plays. These are anonymous totals only (number of plays and wins per game); no name, account or device is recorded.

**Badge rules**
- 007 badges are keepsakes used only inside the app. They have no money value and cannot be bought, sold or traded. There are no token or coin rewards.
- Badges are saved only on each person's own device (browser storage), up to 5 per game per day.

---

## 5. Pioneers' Galaxy (a shared artwork)

- There is no draw button. When a Pioneer logged in through Pi Browser taps **any button** in the app, one random stroke (arc, spiral, wave or ring) is drawn somewhere in space.
- One stroke per 15 seconds per person, up to 40 a day. Up to 6,000 strokes per work; when full, the oldest automatic strokes fade away first.
- Works are numbered **No. 1, No. 2…** When the admin taps "Complete", the work gets a title, is hung in the Gallery's "Finished galaxies", and the next number begins.
- A finished work can be viewed at `cosmos.html?ed=<number>`.

---

## 6. App promotion (for developers)

Pi ecosystem developers can introduce their own app on Dibutades.

| Plan | Shown for |
|---|---|
| 0.5 Pi | 7 days |
| 1.5 Pi | 30 days |
| Free ticket | 1 day (one for every 7-day scribble streak) |

- Payments go only through official Pi payments (U2A).
- Promotion links must be `pi://` or `*.pinet.com` addresses (checked on both screen and server).

---

## 7. Built to follow Core Team policy

| Policy | How this app follows it |
|---|---|
| Limits on redirecting to outside sites | Promotion links allow only Pi ecosystem addresses |
| No unnecessary personal data | No email, phone number or exact location. Only the Pi username and what the person wrote. Votes keep country totals only; game plays keep anonymous totals only |
| The app must fully work | Every tab and game actually works |
| No investment luring or hype | No feature or wording that promises rewards or profit. Game badges are keepsakes with no money value |

> Policies can change. Check the latest guidance in the Pi Developer Portal before applying for review.

**Login:** Pi login is tried automatically only inside Pi Browser (the mobile app and the PC version). Once logged in, you stay logged in when you go back or move between pages. Visitors arriving through in-app browsers such as X see "Open in Pi Browser" (with a copy-address button) if they are Pioneers, or a browsing guide if they are not.

---

## 8. File structure

```
server.js        Express backend (scribbles, reactions, visits, promotion, payments, today's vote, game counter)
cosmos.js        Pioneers' Galaxy (automatic strokes, numbered works and archive)
news.js          Today's news · On this day · What to eat · Daily 007 quiz · (old) 007 alerts
api/index.js     Vercel serverless entry (wraps server.js)
vercel.json      Sends every request to /api/index and turns off caching
package.json     express, @vercel/blob
README.md        This file (English)
README.ko.md     Korean version

public/
  index.html          Main screen (Vote · Wall · Games tabs · today's news)
  i18n.js             Translations for 12 languages and the language switch
  game-chronicle.html Pi Chronicle Board
  game-loop.html      Random Day Loop
  game-314.html       314 Challenge
  gallery.html        Gallery
  cosmos.html         Pioneers' Galaxy
  gallery/*.jpg       Gallery artwork images
  privacy.html        Privacy policy
  terms.html          Terms of use
  validation-key.txt  Pi Developer Portal domain check
```

---

## 9. Data storage (Vercel Blob, private)

| File | Contents |
|---|---|
| `dibutades-data.json` | Scribbles, reactions, promotions, streaks, free tickets |
| `dibutades-visits.json` | Visits per day |
| `dibutades-poll.json` | Today's vote results (count per option, country totals) |
| `dibutades-poll-override.json` | Special vote set by the admin |
| `dibutades-quiz.json` | Daily 007 quiz answer totals |
| `dibutades-history.json` | On this day in history (saved once a day) |
| `dibutades-meals.json` | What to eat today posts |
| `dibutades-cosmos.json` | The galaxy being drawn now |
| `dibutades-cosmos-ed-N.json` | Finished galaxy No. N |
| `dibutades-cosmos-editions.json` | List of finished galaxies |
| `dibutades-games.json` | Anonymous play and win totals per game, per day |
| `dibutades-scam.json` | Old 007 alert posts (archived) |

**Saving fewer times:** to stay under the Vercel Hobby plan's Blob write limit (2,000 a month), visits, votes, quiz answers, galaxy strokes and game plays are gathered in server memory and saved together **every 5 minutes or every 30 items**. The latest file is read again just before saving and merged, so nothing is lost.

Known limit: each file is read, changed and written back whole, so if two saves happen at nearly the same instant one may overwrite the other. If traffic grows, consider moving to a real database.

---

## 10. Environment variables (Vercel → Settings → Environment Variables)

| Name | Purpose |
|---|---|
| `PI_API_KEY` | Pi server API key (payment approval and completion, login check) |
| `BLOB_READ_WRITE_TOKEN` | Created automatically when Blob storage is connected |
| `COSMOS_ADMIN` | (Optional) Pi username of the admin for galaxy completion and special votes. Uses the default admin if empty |

---

## 11. Deployment

Upload files to the `main` branch of the GitHub repository `m99500-lgtm/dibutades-app` and Vercel redeploys automatically.

- Root folder: `server.js`, `news.js`, `cosmos.js`, `README.md`, `README.ko.md`
- `public/` folder: screen files (`index.html`, `i18n.js`, `game-*.html`, `gallery.html` and so on)
- When uploading through the web, check that no number such as `(1)` or `(9)` was added to the file name. A changed name will not show up in the app.

To run locally:
```
npm install
PI_API_KEY=your_key npm start
```
Then open http://localhost:3000. Login and payments work only inside Pi Browser.

---

## 12. Known issues

- In some in-app browsers the light/dark switch may not work (PC browsers are fine)
- The tabs were moved to the top of the screen because they overlapped the phone's system buttons at the bottom
- Game badges are stored only on the device, so clearing browser data or changing devices starts them over
- Today's vote questions, the quiz and the news are still shown in English (Korean for Korean visitors); more languages are planned
- The game pages themselves are in English for now

---

© 2026 007로저 · Dibutades. All rights reserved.
