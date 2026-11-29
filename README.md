# Basketball data science

A family of basketball analytics studies and tools built on public data
(NBA, WNBA, G League, and college), sharing one discipline: every analysis
is implemented twice (R/tidyverse and Python/polars, with a few stated
Python-only steps), reconciled to numeric tolerance before any finding is
written, validated against
independent external data, and explicit about its limitations.

<!-- terms -->
> **Terms used in this analysis.** Dotted-underlined terms anywhere below repeat these definitions on hover ([full glossary](docs/glossary.md)).
>
> - **xPTS**: Expected points: the modeled make probability times the shot's point value, summed over attempts.
> - **xMake**: The model's probability that a given shot goes in, estimated from location and shot type; the per-shot building block behind xPPS and xPTS.
> - **RAPM**: Regularized adjusted plus-minus: a ridge regression crediting each player with net points per 100 possessions while adjusting for the other nine players on the floor.
> - **stint**: A stretch of game time with no substitution at either end - the unit of observation for the stint-level RAPM model.
> - **plus-minus**: Points scored minus points allowed while a player or lineup is on the floor.
> - **2-for-1**: Shooting early with 25-36 seconds left in a period so your team gets two possessions to the opponent's one before the buzzer.
> - **ridge**: Ridge regression: least squares with an L2 penalty that keeps many-parameter models stable at the cost of a little bias.
> - **empirical Bayes**: Estimate the spread of true skill across the league from the data, then pull each individual's noisy estimate toward the league mean in proportion to its noise.
> - **shrinkage weight**: The fraction of an observed number that survives empirical-Bayes regression: 1 means fully trusted, 0 means replaced by the league mean.
> - **SportVU**: The NBA's 2013-16 optical tracking system: x,y for all ten players (plus z for the ball) at 25 frames per second.
> - **window function**: SQL construct computing a value over a set of rows related to the current row (a rank, running total, or centered average) without collapsing them.
> - **DuckDB**: An in-process analytical SQL engine that queries CSV and parquet files directly, with no server or load step.
<!-- /terms -->

## The studies

Grouped by the question each one answers. [Read them as narratives on the family page](https://chesterismay.com/basketball-data-science/).

### Game strategy and endings

| Repo | Data | Headline |
|---|---|---|
| [safe-lead-study](https://github.com/ismayc/safe-lead-study) | Every regular-season game: 35,492 NBA (1996-97 to 2025-26) and 6,469 WNBA (1997 to 2026) | A double-digit lead entering the fourth is less safe than it was: NBA teams down 10 to 14 won 5.8% of the time in the first five seasons and 10.1% in the last five |
| [playbyplay-study](https://github.com/ismayc/playbyplay-study) | Play-by-play for NBA 2023-24 to 2025-26 (1,230 games each) and WNBA 2024 to 2026 | The <abbr title="Shooting early with 25-36 seconds left in a period so your team gets two possessions to the opponent's one before the buzzer.">2-for-1</abbr> adds a real possession at a small shot-quality cost; on **net** points the comparable-sample edge is ~+0.2 pooled over three NBA seasons (an association, corrected October 19, 2026); with the possession start held fixed, holding for the last shot does not measurably lose |
| [elam-ending-study](https://github.com/ismayc/elam-ending-study) | 4,866 games, the last three seasons of each league, replayed under a target-score ending | Under TBT settings the Elam Ending barely moves the leader's odds and removes the clock-driven endings in which a close NBA game's last two minutes take a median of 10.2 real minutes; how many winners it would change (about 3% in a replay), this data cannot pin down |

### Shooting and offense

| Repo | Data | Headline |
|---|---|---|
| [shot-quality-study](https://github.com/ismayc/shot-quality-study) | All 218,701 shots of 2023-24 (+94k G League, +71k WNBA) | <abbr title="The model's probability that a given shot goes in, estimated from location and shot type; the per-shot building block behind xPPS and xPTS.">xMake</abbr>/<abbr title="Expected points: the modeled make probability times the shot's point value, summed over attempts.">xPTS</abbr> model separating shot **selection** from shot **making**; selection repeats (r ≈ .9), making half-repeats (r ≈ .6); an <abbr title="Estimate the spread of true skill across the league from the data, then pull each individual's noisy estimate toward the league mean in proportion to its noise.">empirical-Bayes</abbr> projection built on that beats naive carry-forward by ~10% out of sample, though plain <abbr title="The fraction of an observed number that survives empirical-Bayes regression: 1 means fully trusted, 0 means replaced by the league mean.">shrinkage</abbr> of raw points per shot ties it |
| [heliocentrism-study](https://github.com/ismayc/heliocentrism-study) | Every regular-season game: 35,492 NBA and 6,469 WNBA | NBA offenses did not become solar systems: the top creator's per-game share went from 31.5% to 30.5% between the first and last five seasons, a fall not distinguishable from zero; the WNBA was the more concentrated league in 2026 alone, a one-season result |
| [playoff-series-study](https://github.com/ismayc/playoff-series-study) | Every NBA and WNBA postseason with complete three-point records | Game 1 three-point accuracy is not worse than the rest of the series (NBA -0.03 points); NBA teams take a smaller share of their shots from three in Game 1, and part of that gap comes from Game 1's lower free-throw rate |

### Player value and contracts

| Repo | Data | Headline |
|---|---|---|
| [lineup-valuation-study](https://github.com/ismayc/lineup-valuation-study) | Every five-man lineup and every <abbr title="A stretch of game time with no substitution at either end - the unit of observation for the stint-level RAPM model.">stint</abbr>, 2023-24 and 2025-26 | Player and lineup value from a lineup-aggregate <abbr title="Ridge regression: least squares with an L2 penalty that keeps many-parameter models stable at the cost of a little bias.">ridge</abbr> (teammates only, not <abbr title="Regularized adjusted plus-minus: a ridge regression crediting each player with net points per 100 possessions while adjusting for the other nine players on the floor.">RAPM</abbr> in the full sense), checked against an opponent-adjusted <abbr title="A stretch of game time with no substitution at either end - the unit of observation for the stint-level RAPM model.">stint</abbr> model in both seasons; ±2–3 pts/100 intervals show how little one season can separate players |
| [contract-year-study](https://github.com/ismayc/contract-year-study) | NBA contract years, 1999-00 to 2025-26 | Role players do a little better in contract years in the main comparison (+0.21 Box Plus/Minus), but not among veteran contracts, so the bump leans on the comparison with rookie-scale seasons; stars do not (-0.25) |
| [mebounds](https://github.com/ismayc/mebounds) | WNBA and NBA play-by-play, 2024 to 2026 | Angel Reese's "mebound" holds up over her career: 132 career mebounds, 11.9% of her rebounds (95% interval 9.9% to 13.8%). Her WNBA lead in mebound count is clear over the three seasons together (2026 through July 25), not in each single season |

### The draft

| Repo | Data | Headline |
|---|---|---|
| [draft-study](https://github.com/ismayc/draft-study) | 56,781 college player-seasons + 12 draft classes | On held-out drafts, college box-score stats show **no detectable gain** over the pick; byproduct: a pick-value curve for trades |
| [draft-potential-by-team](https://github.com/ismayc/draft-potential-by-team) | Every draft class of the two-round era, priced by slot | Oklahoma City, with its Seattle years, leads at +489 Win Shares above slot, but 25 of 30 franchise intervals cross zero and none clears it after a multiplicity adjustment: provable draft skill is rare |

### Measurement and data quality

| Repo | Data | Headline |
|---|---|---|
| [jersey-height-study](https://github.com/ismayc/jersey-height-study) | 46 seasons of rosters (19k player-seasons), plus every WNBA season | Most of the "players are getting shorter" trend is one 2019-20 step, timed with a league measurement rule: ~75% of the net decline (95% interval 42% to 169%), and the same returning players show it; the WNBA never had the big-man-big-number convention the NBA lost |
| [tracking-study](https://github.com/ismayc/tracking-study) | 686,381 frames (7.5 million player and ball positions) of raw 25 Hz <abbr title="The NBA's 2013-16 optical tracking system: x,y for all ten players (plus z for the ball) at 25 frames per second.">SportVU</abbr> + play-by-play join | A 2.5–6 s per-game clock offset between tracking and play-by-play fabricates findings if unhandled; after calibration the possession heuristic agrees with play-by-play on 97.6% of shots in-sample, 95.9% with each game's offset chosen from the other nine games, and 94.0% of turnovers |

## The layers on top

| Repo | What |
|---|---|
| [basketball-sql-layer](https://github.com/ismayc/basketball-sql-layer) | The family's headline tables re-expressed as <abbr title="An in-process analytical SQL engine that queries CSV and parquet files directly, with no server or load step.">DuckDB</abbr> <abbr title="SQL construct computing a value over a set of rows related to the current row (a rank, running total, or centered average) without collapsing them.">window-function</abbr> SQL, reconciled column-for-column against the polars outputs (observed diff exactly 0.0) |
| [nba-scouting-onepagers](https://github.com/ismayc/nba-scouting-onepagers) | Auto-generated opponent scouting one-pagers for all 30 teams, full 2025-26 season, with a byte-for-byte staleness gate |
| [nba-season-data](https://github.com/ismayc/nba-season-data) | Season player tables (per-100, shooting, box scores) and NBA Draft Combine measurements as plain CSV, built from pinned hoopR files and readable in a browser |
| [basketball-analysis-tools](https://github.com/ismayc/basketball-analysis-tools) | Shared tooling: the glossary/tooltip engine, nba_api compatibility shims, cross-study identity tests, and the family-wide check orchestrator |

## Analysis standards

- **Dual implementation, reconciled.** Each study is written independently
  in R and Python with a reconcile gate (non-zero exit) that must pass
  before findings are written. This is not ceremony: it caught a
  text-vs-numeric sort bug that silently corrupted every score in the
  play-by-play study, and a dplyr sequential-`summarise` masking bug that
  silently degraded an SE column, while every sum and ranking still
  matched. After the November 28, 2026 review, the R side of most studies
  starts from the same raw files as the Python side. The stated
  exceptions: tracking-study's R starts from the de-duplicated frames
  (`data/moments/`), because the raw feed is not kept on disk;
  lineup-valuation-study builds its <abbr title="A stretch of game time with no substitution at either end - the unit of observation for the stint-level RAPM model.">stints</abbr> once, in Python (the
  2023-24 builder uses the Python package nba-on-court, and the 2025-26
  builder is its own PlayByPlayV3 code); shot-quality-study's
  source check and mebounds' cross-feed check run in Python only; and
  playbyplay-study's bulk-archive decision table, used only in its
  correction note, has no R version. Each study's README says where its
  R side starts.
- **Generated findings.** No analysis number in any study README is
  typed by hand: every Findings section and numeric block is written by
  that study's findings script from committed `output/` files, and a
  per-study drift gate fails the checks if a README stops matching what
  the outputs say. The narrative pages and briefs are hand-written prose,
  but a family-wide gate re-verifies every number in them against the
  same committed outputs on every check run.
- **External validation before self-reporting.** Tracking metrics reproduce
  the NBA's published aggregates; lineup tables reconstruct official team
  minutes, and team <abbr title="Points scored minus points allowed while a player or lineup is on the floor.">plus-minus</abbr> to within one point; the roster pipeline reproduces the Bill Russell #6
  retirement it was never told about.
- **Stated limitations.** Every study says what it cannot claim; the audit
  trail of issues found and fixed is public in
  [docs/analysis-audit.md](docs/analysis-audit.md).
- **Documented provenance.** Every source and its season vintage is
  cataloged in [docs/data-provenance.md](docs/data-provenance.md),
  including why the one non-current source (raw 2015-16 <abbr title="The NBA's 2013-16 optical tracking system: x,y for all ten players (plus z for the ball) at 25 frames per second.">SportVU</abbr>) is the
  only public option for raw tracking work.
- **Defined terms.** Every term of art is defined at the top of each
  analysis and carries a hover tooltip at each use.
  [docs/glossary.md](docs/glossary.md) is the master list.

## Running the family

```bash
git clone https://github.com/ismayc/basketball-analysis-tools
bash basketball-analysis-tools/clone_family.sh   # sibling checkouts
bash basketball-analysis-tools/run_all_checks.sh # every gate, every repo
```

Each repo also stands alone: `./run_checks.sh` inside any study runs its
unit tests and reconciliation gate.

## Related public work

- **NBA Over/Under Projection Tracker**, six consecutive seasons with one
  live page each:
  [2020-21](https://ismayc.github.io/2021-nba-over-under.html),
  [2021-22](https://ismayc.github.io/2022-nba-over-under.html),
  [2022-23](https://ismayc.github.io/2023-nba-over-under.html),
  [2023-24](https://ismayc.github.io/2024-nba-over-under.html),
  [2024-25](https://ismayc.github.io/2025-nba-over-under.html),
  [2025-26](https://ismayc.github.io/2026-nba-over-under.html).
- **Dashboards & tools**:
  [NBA Player Finder](https://ismayc.github.io/nba-player-finder/),
  [NBA](https://ismayc.github.io/nba-schedule/) &
  [WNBA](https://ismayc.github.io/wnba-schedule/) schedule viewers,
  [men's](https://ismayc.github.io/mens-march-madness/) &
  [women's](https://ismayc.github.io/womens-march-madness/) March Madness
  bracket viewers, the
  [Sports Trackers hub](https://ismayc.github.io/sports-trackers/), and
  the rest of [chester.rbind.io/portfolio](https://chester.rbind.io/portfolio).
- **[ModernDive](https://moderndive.com)** (co-author, CRC Press, 2nd ed.
  2025) and the [`infer`](https://github.com/tidymodels/infer),
  [`fivethirtyeight`](https://github.com/rudeboybert/fivethirtyeight), and
  `moderndive` R packages.
