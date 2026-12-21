# 🌷 Bloom Sort — Flower Puzzle (Playtest)

A cozy flower-sorting puzzle. Tap a vase to pick up its top flower, then tap
another vase to drop it in. A flower can only land on an **empty vase** or on
a flower of the **same color**, and a vase holds at most **4 flowers**. Sort
every color into its own vase to win — finish in fewer moves for more stars
⭐ and coins 🪙, then spend coins decorating your garden shop 🏡.

**▶ Play in your browser:** https://owentemplates.com/bloom-sort/

- 20 levels, from a gentle 2-color tutorial to 9-color festival boards
- Undo, restart and hints — no timers, no fail state, play at your own pace
- Works on phones (portrait) and desktop; no download, no account

## Anonymous playtest

This is an early playtest build (v0.2.0). The game collects **no personal
information** and uploads **nothing** — there is no server or account, and
your progress, playtest stats and survey answers are stored only in your own
browser. The copied feedback report includes a random anonymous
session ID, used only to avoid counting the same feedback twice.

If you'd like to help, open the **📊 Stats** tab in the game, answer the
few quick questions, tap **Copy report**, and paste the text back wherever you
found this link (a screenshot of the stats screen works too). Thank you! 🌷

## Tech

Single self-contained `index.html` — original artwork drawn in code
(CSS/SVG/emoji), synthesized WebAudio sounds, zero external dependencies.
Every level was generated procedurally and verified solvable with an A*
search solver.
