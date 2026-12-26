# Lorcana deck tester and bot: project brief

You are Claude Code running on the user's own server. This brief comes from an
earlier cloud session. Read it all, then start at "Phase 0".

## Goal

1. **Deck tester (first).** The user supplies a Disney Lorcana Core deck. Bots play
   it against current meta decks, and the tool reports whether it looks viable:
   win rate per matchup, expected win rate against the field, worst matchups.
2. **Strong bot (later).** Improve the pilot with search, then self-play training on
   a small, fixed set of decks. Mastery with any deck is not a promised outcome.

## What is known, and what is not

Checked on 2026-12-26:

- The engine has card files for sets 1-14. Core used sets 9-14 at that date.
- 20 trending Core decks from duels.ink used 254 distinct card ids. 17 had no engine
  file under that exact id. They look like promo or alternate-art printings, but were
  NOT matched to regular cards by name.
- The engine's dependencies installed and its i18n code compiled.

**Not checked: no game has been run.** Speed, rules accuracy, bot quality and whether
games finish are all unknown. Do not report them as working until you have tested them.

## Engine

- Repo: https://github.com/TheCardGoat/tcg-engines (MIT, TypeScript)
- Commit inspected: `6de59de1c203827edc1bc6faa1bc6184cd126a5f`. Pin it.
- Workspace: `submodules/lorcana`. The README asks for Node 24, pnpm 10.33 and Bun.

```bash
git clone https://github.com/TheCardGoat/tcg-engines
cd tcg-engines && git checkout 6de59de1c203827edc1bc6faa1bc6184cd126a5f
cd submodules/lorcana
CI=1 pnpm install --frozen-lockfile --ignore-scripts
cd packages/lorcana/lorcana-engine
pnpm dlx @inlang/paraglide-js compile --project ./project.inlang --outdir ./src/i18n/paraglide
cd ../lorcana-simulator
pnpm dlx @inlang/paraglide-js compile --project ./project.inlang --outdir ./src/lib/paraglide
```

The compile step printed `TypeError: fetch failed` on a restricted network, but still
reported success.

Useful paths under `submodules/lorcana/packages/lorcana/`:

| Path | What it is |
|---|---|
| `lorcana-engine/src/automation/README.md` | How the bots choose moves. Read first. |
| `lorcana-engine/src/automation/planner.ts` | Lists legal candidates and executes one |
| `lorcana-engine/src/automation/strategy-registry.ts` | The available bot strategies |
| `lorcana-simulator/src/testing/ai-strategy/strategy-suite.ts` | Bot-vs-bot harness; `simulateAutomatedDeckMatch()` plays one game |
| `lorcana-cards/src/cards/<set>/` | Card definitions, e.g. `014/characters/` |
| `lorcana-cards/src/utils/deck-list-resolver.ts` | Turns deck text into cards |

Known catches:

- `STRATEGY_CARD_POOL` in `strategy-suite.ts` stops at set 12. Add `all013Cards` and
  `all014Cards`, exported from `@tcg/lorcana-cards/cards/013` and `/014`.
- That harness writes decision logs to disk for every game, which probably slows it.
  Write a lean runner for bulk games.
- The built-in decks and deck-specific bot data cover eight decks, so the bots may
  play current meta decks poorly.
- `best-deck-aware-oracle-lore-race` sees the opponent's full deck. Do not use it for
  results. Check what hidden information the other strategies can see too.
- Automation concedes on deadlock. Count those games separately, never as real losses.

## duels.ink data

API reference: https://duels.ink/api-docs.md. These need no login:

| Endpoint | Use |
|---|---|
| `GET /api/stats/archetypes?queue=core-bo1&era=current` | Archetypes, meta share, matchup win rates, including going first |
| `GET /api/decks/community?format=core&sort=trending&limit=50` | Published decks, without card lists |
| `GET /api/decks/{id}` | One deck with its card ids, one entry per copy |

Rules to follow:

- Fetch once a day at most, sequentially, and cache to disk. Credit duels.ink on
  anything published and show the sample size and date.
- API tokens cannot play games. Do not automate play on the site.
- No terms page was found covering AI training. Do not train on its replays or game
  logs unless the user has the site's permission.
- Card ids are `<set>-<number>`. Map special printings to the regular card by name, and
  fail loudly on any card you cannot map.
- Community decks are not labelled by archetype. Match lists to archetypes by inks and
  signature cards, and have the user confirm the picks.

## How duels.ink win rates are used

They are the **answer key for checking the simulator**, not a target to train on.
Simulate meta deck against meta deck, then compare with the real result. If they agree,
the simulator's verdict on a new deck deserves some trust.

- Do not tune the bots until the numbers match. That can hide a bad bot or a rules bug.
  Keep some matchups aside and look at them only for a final check.
- Do not expect exact agreement. The real figures average many lists and many players
  of mixed skill. Use several lists per archetype.
- 1,000 games gives about +/-3 points of random error at 95% confidence.

Snapshot, Core best-of-one, Set 14, updated 2026-12-26 (source: duels.ink):

| # | Archetype key | Name | Win rate | Meta share |
|---|---|---|---|---|
| 1 | `emerald-steel-he-hurled` | Midrange | 53.50 | 13.14 |
| 2 | `amber-sapphire-grandmother-daisy` | Detectives | 52.61 | 11.85 |
| 3 | `amber-emerald-max-goof-tod` | Circle of Life | 51.81 | 10.49 |
| 4 | `amethyst-steel-demona-tinker` | Midrange | 52.19 | 7.64 |
| 5 | `amber-sapphire-moana` | Control | 49.14 | 5.22 |
| 6 | `amber-emerald-thomas` | Princess Aggro | 52.70 | 5.18 |

Real win rate of the row deck against the column deck (%):

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| **1** | - | 56.95 | 51.08 | 43.80 | 49.23 | 61.49 |
| **2** | 43.05 | - | 50.85 | 52.45 | 62.68 | 32.03 |
| **3** | 48.92 | 49.15 | - | 52.72 | 50.82 | 50.81 |
| **4** | 56.20 | 47.55 | 47.28 | - | 47.71 | 62.12 |
| **5** | 50.77 | 37.32 | 49.18 | 52.29 | - | 34.69 |
| **6** | 38.51 | 67.97 | 49.19 | 37.88 | 65.31 | - |

Guessing 50% for all 15 matchups is off by 6.3 points on average. **The simulator must
clearly beat that**, or it adds nothing.

## Phases

Stop after each phase, show the user the results, and agree the next step.

**Phase 0: Setup and speed.** Ask for the deck to test. Record CPU, RAM, GPU and OS.
Install the engine, then run its own tests. Play bot-vs-bot games with its built-in
decks, then with decks using set 13-14 cards. Report seconds per game per core, games
that finish, deadlocks and errors.

**Phase 1: Deck tester.** Build the duels.ink importer with a cache, card id mapping, a
parallel runner with fixed seeds and alternating first player, and a report with error
margins.

**Phase 2: Check against reality.** Run all 15 matchups above. Report the average error
against 6.3, whether favourites are right in the lopsided matchups (2-5, 2-6, 5-6, 4-6,
1-6), and the going-first advantage. Read sample game logs to separate rules bugs from
bad play. Suggested bar: average error under 4 points and all five favourites right.

**Phase 3: Test the user's deck.** Weight matchups by meta share and state which share
of the field was covered. If Phase 2 missed its bar, say the verdict is unreliable. A
poorly piloted combo or control deck will look weaker than it is.

**Phase 4: Search.** Add look-ahead that samples the hidden cards (determinized or
information-set MCTS). It must beat the built-in bot in mirror matches. Rerun Phase 2.

**Phase 5: Self-play training.** Only if Phase 0 speed makes it practical.

- Start with one mirror match, then the user's deck and the six archetypes.
- Score each legal move with a policy/value network trained with PPO, and combine it
  with search. Split complex plays into card, target and payment steps.
- Reward is +1 for a win and -1 for a loss. Rewarding lore teaches bad habits.
- Never give the bot hidden information.
- Mix in older versions as opponents. Keep a new version only if it wins a match with
  enough games to be sure.
- Self-play exploits rules bugs, so review strange winning lines by hand.
- Judge real skill by games against good human players.

## Working rules

- Keep the project code separate from the pinned engine, and record engine patches.
- Report failures and unknowns plainly. A wrong verdict on a deck is worse than none.
- This is an unofficial fan project; keep it non-commercial.
