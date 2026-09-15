# CLAUDE.md — WhisperBot

Added 2026-09-15. `~/Projects/AI/CLAUDE.md` and `AI/context/PROJECTS.md`
have cited `WhisperBot/CLAUDE.md` as this project's agent entry point
since 2026-08-02, but the file did not actually exist at this root until
now — a documentation gap, closed by this file.

## What is this project?

A Discord bot: "a story-driven Discord bot that turns everyday server
interactions — hugs, bets, quests, kingdoms — into cinematic, replayable
moments" (per `README.md`). Real, shipping, git-tracked (3 commits, most
recent 2026-08-01). Runs alongside `Wren` (a separate bot) in the same
Discord server/community; the two don't share a database or codebase —
see `AI/context/ECOSYSTEM_MAP.md` for the verified boundary.

## What does it currently do?

Per `README.md` and `docs/FEATURES.md`/`docs/COMMANDS.md` (not
re-verified line-by-line here — read those for the full command list):
cinematic 3-stage social interactions, a full casino/economy suite
(blackjack, poker, high/low, dice, races, slots), a rarity/combo system,
achievements, NPC lore cameos, a kingdom system, fishing, quests, and
daily missions. Uses `better-sqlite3` for persistence and `discord.js`
v14.

**Known, live, unresolved bugs** (per `docs/KNOWN_ISSUES.md` — don't
assume these are fixed without checking that file directly):
- Progressive 3-Card Poker pays out ~126% of what's wagered on average
  (20,000-hand simulation) — the house loses money at volume.
- Kingdom Slots has a ~7.46x average-return bug (50,000-spin simulation).

Both are known **house-edge/value-judgment issues, not simple correctness
bugs** — per `AI/context/DECISIONS.md`, picking new payout numbers isn't
a call to make unilaterally. Flag, don't silently "fix," if this comes up.

## What is authoritative?

`docs/README.md` and the files it indexes: `ARCHITECTURE.md`,
`AI_CONTEXT.md`, `COMMANDS.md`, `DATABASE.md`, `DEVELOPMENT.md`,
`FEATURES.md`, `FUTURE_PLANS.md`, `KNOWN_ISSUES.md`, `PROJECT_VISION.md`,
`SYSTEM_MAP.md`, plus a dated `docs/updates/` audit trail. `docs/
AI_CONTEXT.md` explicitly grades its own confidence per subsystem (see
below) — read that grading before trusting any specific claim at face
value. This file is a thin index only; it doesn't replace any of the
above.

## What major components exist?

Per the directory listing: `commands/`, `events/`, `handlers/`,
`services/`, `schedulers/`, `database/` (+ `database.js`), `social-engine/`,
`shop-engine/`, `config/`, `utils/`, `data/`, `assets/`. See
`docs/ARCHITECTURE.md`/`docs/SYSTEM_MAP.md` for how they fit together —
not restated here to avoid a second, driftable copy.

## How is it validated/tested?

**No automated test suite exists** — `package.json`'s `test` script is a
placeholder (`echo "Error: no test specified" && exit 1`). Verification
in this codebase's own history has instead meant running real numeric
simulations for anything involving payouts/odds (see the poker/Kingdom
Slots bugs above, both found by simulation, not by reading code) — per
`docs/AI_CONTEXT.md`'s "Confidence levels" section, the casino system,
quest hub, lore SQLite migration, activity system, and social-engine
context-menu refactor are marked "deeply verified, built and tested
directly"; treat anything not on that list as less certain until you
check.

## What should an AI read first?

1. This file, then `docs/PROJECT_VISION.md` — WhisperBot's own explicit
   philosophy ("not a Discord bot with Minecraft features... a living
   world"). Match this register; don't default to generic bot-speak.
2. `docs/AI_CONTEXT.md` for the confidence-graded overview.
3. `docs/KNOWN_ISSUES.md` before touching casino/economy code.

## What should an AI NOT assume?

- Don't assume a fix for the poker/Kingdom Slots payout bugs is wanted
  without asking — these require a house-edge-target decision, not a
  unilateral correctness patch.
- Don't assume `docs/updates/`'s dated, sequential-session framing is
  independently git-verified — `AI/VISION.md` documents a case where
  embedded dates predated their actual commit. The technical content is
  credible; the day-by-day narrative is this project's own record, not
  proven by git history.
- Don't assume this project shares any database, service, or code with
  Wren, WhisperOS, or WhisperSMP — none of that has been verified
  anywhere in this workspace.
- Don't assume the git commit history reflects granular day-to-day work —
  this repository has 3 commits total; most content arrived in large
  batches, not incrementally.

## Safety boundaries

- Never commit a real Discord bot token — check `.gitignore`/`.env`
  handling before adding config.
- Casino/economy math changes should be simulated (per this project's own
  established practice), not eyeballed — a payout table that looks
  reasonable can still be a 126%-return bug in practice.
- Don't merge WhisperBot's and Wren's responsibilities — they're
  deliberately separate systems (entertainment platform vs. AI interface
  layer); see `AI/VISION.md`.

## Related durable cross-project knowledge

`~/Projects/AI/` holds cross-project engineering knowledge for this
project's cluster (WhisperBot, Wren, WhisperOS, WhisperSMP) —
`AI/context/DECISIONS.md` (including several decisions specific to this
project's casino/notification/lore systems), `AI/memory/mistakes.md` and
`lessons-learned.md` (read before working on casino/economy code
especially), and `AI/VISION.md`'s documentation-trust principles. `AI/`
indexes and cross-references; it does not replace this project's own
`docs/`.
