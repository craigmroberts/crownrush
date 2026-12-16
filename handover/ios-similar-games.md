# Handover — the iOS comparables session (20–21 September 2026)

Written 16 December 2026, for whoever picks Crown Rush up next. The session this describes ran in
September; everything it produced is already on `main`, and everything it proposed has since shipped.
The point of this file is so nobody re-does the research or re-argues the decisions.

---

## What was asked, and what came of it

The owner asked a simple question — *what should I play on iOS to get ideas?* — and it turned into
four things:

1. **A list of comparables**, picked for what each one would teach rather than for being similar.
2. **A reading of their players' reviews**, which is the part that mattered. It is in the repo as
   `docs/competitors.md`, on the board at `/board/#/players`.
3. **A coupling audit of the Queen**, prompted by the owner asking whether Wren was making the game
   inflexible.
4. **Three tickets** out of that audit — #232, #233, #234 — **all three now closed and shipped.**

---

## 1. The comparables

| | On iOS | What it is evidence about |
| --- | --- | --- |
| **Kingdom Two Crowns** | ~$7.99 | The loop, almost line for line. Coins carried to build points, walls pushed out, waves every night |
| **Bad North: Jotunn Edition** | ~$3.99 | Low-poly legibility on a phone, nightly landings at choke points |
| **Vampire Survivors** | free | A virtual joystick under crowd pressure — mostly as a warning |
| **Brotato** | ~$4.99 | The wave → shop → wave rhythm at ~25 minutes a run |
| **Northgard** | ~$7.99 | A dense builder's UI moved onto a phone. The cautionary tale |
| **ISLANDERS: Mobile** | ~$4.99 | Placement feedback |
| **Bloons TD 6** | ~$4.99 | A decade of pruning on tap targets, and still fiddly at six inches |
| **Archero 2** | free | Difficulty spikes and a paywall, both loudly resented |
| **Dome Keeper** | not out on iOS as of Sept 2026 | The closest thing to mine-and-sell-between-waves. Was pre-order, tentative 31 Dec 2026 — **worth re-checking now** |

Prices were approximate and from September; most of these discount often.

## 2. The reviews

Full write-up with quotes: **`docs/competitors.md`** (rendered at `/board/#/players`).

**Read its provenance note before leaning on any single quote.** The quotes were gathered through web
search, not by opening the stores — that session's egress policy blocked `apps.apple.com`, Metacritic,
Reddit and Steam — so each is a search engine's rendering of a review rather than the review itself.
They are evidence of a theme, not testimony. The themes are solid: each turned up independently in
three or more games.

The nine themes, compressed:

1. **"No tutorial" cuts both ways.** Kingdom's players split hard; the complaint is never "too much
   text", it is not knowing what a thing does before paying for it.
2. **Slow reads as *relaxing* until it reads as *a waiting game*.** The dividing line is whether the
   slow part contains a decision, not how many seconds it takes.
3. **Repetition ends these games sooner than difficulty.** Bad North sits at a 7.8 user score with 40%
   mixed reviews, nearly all of them sameness, despite near-universal praise for its art.
4. **The difficulty complaint is about the *step*, not the height.**
5. **Touch is where mobile versions die**, and specifically: sluggish virtual joysticks with no
   sensitivity option, taps that do not register, clunky rotate, and the iOS home indicator catching
   thumbs at the bottom of the screen.
6. **Scaling the UI up is not a fix** — Northgard's port is resented for exactly that.
7. **Performance shows up as a star rating.** Northgard: laggy after ~15 minutes, *never recovering*,
   especially after a phone call. Crown Rush's runs are 19 and 37 minutes.
8. **A run has to survive a phone.** Lost progress is the retention killer.
9. **Monetisation** — only useful here as a list of what not to do.

What they love, and worth protecting: short cycles that keep moving; scarcity that makes a decision
matter; discovery by observation; and art style, which buys a lot of forgiveness.

**Where to read more** — these links are in the doc too, but the second one is the useful trick:

- App Store "see all reviews" per app.
- `appsupports.co/<numeric App Store id>/<slug>/negative-reviews` — one app's one- and two-star
  reviews on a page of their own. The fastest hundred complaints available anywhere.
- Metacritic user reviews, where the mixed 40% lives.
- Pocket Gamer's App Army pieces: a panel of ordinary players writing a paragraph each.
- Steam discussions for the desktop versions — longer, and about design rather than ports.

**The doc has not been touched since it was written** (verified against `main`, December). It was a
reading of the stores as they were in September, and it says in its last section how to refresh it:
replace the themes rather than appending, and move the date.

## 3. The Queen audit

Measured from the source in September, before any of the work below landed:

| | |
| --- | --- |
| Source files mentioning her | 20 of ~25 |
| Heaviest | `game-enemies.js` (67), `game-build.js` (46), `game.js` (25), `game-units.js` (23) |
| `queen.captive` reads | **22, across 6 files** |
| Build pads gated on the rescue | **1 of 23** |
| Loss conditions that were hers | 2 of 3 |

Two findings came out of it, and both drove the tickets:

**`queen.captive` was the run's phase flag wearing a character's name.** It gated the day/night clock,
the rain, the diary, wave spawning, pad availability, the HUD verbs and whether the King could be
attacked at all. Every one of those was asking *has the prologue ended?* — which is why any change to
the opening had to be routed through Wren. The build tree, the expensive part, was barely coupled at
all (one pad).

**She was pure liability and never a resource.** Her bar is not health, it is how much of her the
raiders have got (#83). Nothing she did made a night go better. Sheltering her was therefore always
right, so the Keep was not a decision — it was a chore with a lid on it. That asymmetry, rather than
the coupling, was the real reason she felt like a tax on the design.

---

## Decisions, and what happened to them

All three tickets closed **completed** on 21 September. What shipped:

| Ticket | Commit | Outcome |
| --- | --- | --- |
| #232 — the prologue gets a name | `36f9958` | `this.phase` is `'prologue' \| 'run'` on `main` today, exactly as proposed |
| #233 — park the escort behind a flag | `36f9958` | shipped with it |
| #234 — Wren comes out of the Keep | `eb23de0` | shipped; `CFG.wren = { charge: 12, danger: 9, hold: 2.6, radius: 9 }` |

The six design calls made in #234, and the reasoning, in case any of them is ever revisited:

1. **Charge-and-release, not a warrior princess.** A second fighter is more damage per second, and
   more damage per second is not a decision — you would simply always take her out, inverting the
   problem rather than fixing it. A charge that only builds while she is exposed makes it a bet.
2. **A hold, not a blast.** It reuses the warhorn's own line (`e.cooldown = Math.max(e.cooldown,
   stun)`); a damage number would need balancing against four ranks across two run lengths and a hold
   does not; a hold rewards *where you were standing*; and it opens a window the player fills with
   their own army rather than replacing it.
3. **Night only.** Charging in daylight would make the safe hours the profitable ones.
4. **Proximity as a state, not a gradient.** Otherwise the optimal play is an empty corner and a
   farmed meter. A gradient is unreadable on a phone and untunable; a stalled ring explains itself.
5. **The whole meter, one release.** Small repeated releases become more sameness — see theme 3.
6. **No Keep scaling; growth goes through `src/upgrades.js`.** The Keep level is already the story
   clock and the age ladder. Also leaves the legacy tree somewhere to hook.

Plus: two new voice lines only, and **being seized loses the charge**.

**One thing the session got wrong, corrected by the owner:** a claim that the bottom-right corner
carried four buttons including a build hammer. There is no hammer — #137 replaced it with a tick, and
`#place-btn` is not persistent; it takes the horn's own corner during a placement. The real corner was
a three-button row (horn 64px, banner 56px, mount 50px). The ticket proposed a fourth at ~206px; what
actually shipped was different and better — **#240, `f1547d6`: the mount and Wren share one slot.**

A constraint found while checking that, worth keeping: `#banner-btn`'s own comment says *"a second
thing pulsing at the corner of the eye for most of a run is a tic, not a cue"*. Wren's ring may pulse
when full and must be silent while filling.

---

## Also added, and still live

The board grew a **Players** page in the same commit as the doc (`c6f5efc`), because a prose doc the
board does not render is the "eleven of twelve windows" problem:

- `tools/board/competitors.mjs` carries `docs/competitors.md` into `public/board/` (the page cannot
  fetch `docs/`), wired into `npm run board`.
- `renderPlayers` in `public/board/index.html` splits it by its own `##` headings.
- The README file map and the prose-files table in `CLAUDE.md` both list it.

All still present on `main` in December.

---

## Unfinished

**Nothing from this session is outstanding.** Its one deliverable merged and its three tickets shipped.
Two standing items, neither urgent:

- **`docs/competitors.md` is three months old** and was never a strong reading to begin with (the
  quotes are second-hand). Refreshing it is best done *after* playing the games, not instead.
- **Dome Keeper's iOS release** was tentative 31 December 2026 when this was written. Worth a check.

One hazard flagged in September that should be confirmed rather than assumed: **#181** — Wren walked
through the King on every turn, closest approach 0.04. The ticket said it should be fixed before or
with #234, since she becomes something the player deliberately positions. Whether that happened was
not verified for this handover.

## Where Wren has gone since

Context for anyone reading the September reasoning now: she has moved on considerably. `main` carries
**Wren as a recruit** in the raids work (#257, `63ed5f4`/`fea377a`), with a price alongside swordsmen
and archers, and an ability slot in #258. The "pure liability" framing above describes the game as it
was in September and is no longer the state of play — it is kept here because it is why the change was
made, not as a description of the game today.

---

## Links

- The doc: `docs/competitors.md` · the board page: `/board/#/players`
- Tickets: [#232](https://github.com/craigmroberts/crownrush/issues/232) ·
  [#233](https://github.com/craigmroberts/crownrush/issues/233) ·
  [#234](https://github.com/craigmroberts/crownrush/issues/234) — all closed
- Commits: `c6f5efc` (the doc and its board page), `36f9958` (#232, #233), `eb23de0` (#234),
  `f1547d6` (#240, the shared slot)

## Files that existed only in that session's workspace

None. The container was replaced between then and now, and nothing was lost with it: the one commit
had already been pushed and merged. The session's temporary files were browser screenshots taken to
check the board page at 390 × 844 and at desktop width, and they were deleted before the commit
deliberately — the board takes no screenshots, ever, because a screenshot is a copy and starts rotting
the moment it is taken.
