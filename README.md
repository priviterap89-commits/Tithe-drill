# Tithe drill

Secondary mission practice for the Dec Slate v1.4 Genestealer Cults list (Final Day + Heroes of the Uprising, Disruption).

- **Play a hand**: a small table, a hand of two to four secondary cards, and five or six of your units. Give every unit a job, end the turn, choose which cards to score, and compare your VP and your losses with the best plan. 23 lessons, one for each card and five on playing the whole hand, and 90 dealt tables.
- **Learn the cards**: flashcards and quizzes on all 18 cards, with the ones you miss coming back first. Every card has a small table picture that shows what it wants.
- **Who pays?**: pick a card and a round, and see which unit is cheapest to spend on it. There is a cheat sheet for all 18 cards and a quick drill.
- **Rules**: drawing, scoring and limits, how the tables work, and what to ask your organiser.
- **Progress**: streak, cards known, lessons solved, and backups.

The cards were checked on 24 December 2026 against the Chapter Approved 2026-27 Mission Deck and the Warhammer Event Companion v1.4. The prices in Who pays? are a rule of thumb, not a rule of the game.

## Put it on your phone

This folder is a complete offline web app with no subfolders, so it uploads from a phone.

1. On github.com, create a new **public** repository, for example `tithe-drill`.
2. Choose **Add file > Upload files** and upload all seven files in this folder. Commit.
3. Open the repository's **Settings** (the gear tab after Insights), then **Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute the page is live at `https://<your-username>.github.io/tithe-drill/`.
5. Open that address in Chrome on your phone and tap **Install** in the bar at the top of the app, or use Chrome's menu and **Add to Home screen**.

Once installed it works with no signal.

## Updating

Upload the new files over the old ones in the same repository. The app picks up the new version the next time it is opened online, and uses it from the launch after that.

## Your progress

Progress is stored inside the app on your phone. Use **Progress > Copy backup** or **Save backup file** now and then, and **Restore** to bring it back. To move progress from the Claude page into the phone app, copy a backup there and restore it here.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app, with its typefaces built in |
| `sw.js` | Keeps the app available offline |
| `manifest.webmanifest` | Name, colours and icons for the home screen |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |
| `README.md` | This file |

Typefaces: Barlow, Barlow Condensed and Saira Stencil One, under the SIL Open Font License 1.1.
