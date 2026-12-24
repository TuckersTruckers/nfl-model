# Roadmap: true positions, depth, and matchup analysis

*Everything requested so far for this feature set, what is already built, and what each remaining phase needs. Hand this to any AI collaborator together with NFL_MODEL_PROJECT_BRIEF.md.*

## What the owner wants (kept in full)

**A. Games page, previous weeks**
- Every finished game should offer the same toggles as the best-covered games: **Show lines**, **Performance**, **Highlights**, with real stats and green/red highlights vs the selected projection, and `(--)` where a player has no line.

**B. Positions and depth**
1. Depth labels (WR1/WR2/WR3, RB1/RB2, TE1) must be right. Examples seen: some WR1s labeled WR3, some RB2s labeled RB1. Cause found: ranking used season-total target/carry share, so a player who missed games dropped down. The owner's point: a player is the #1 WR whenever he plays, even if he missed time.
2. Show **true alignment positions** next to names: **SWR** (slot), **LWR**, **RWR**, instead of just WR. Include TE and RB roles.
3. Understand *how teams use players*: the best receivers are usually the X (left/outside), but some teams' best WR is the slot (Amon-Ra St. Brown) or Z.
4. Purpose: find good matchups. Example: if the #1 targets (Chase, Jefferson, JSN) dominate a defense but the slot receivers do not, bet the left-side receiver, not "the top guy". Needs the link between "team favorites" (WR1/2/3) and "positional advantages" (SWR/LWR/RWR).

**C. Matchup tables (click a player in an expanded game)**
- Click a player (e.g., Amon-Ra vs GB): a table appears with the stat lines of **all** players at that position who faced the opponent this season.
- **Check boxes** (not toggles): SWR, LWR, RWR; WR1, WR2, WR3, Backups (all non-starters). Combinations allowed (e.g., SWR + WR1 + WR2).
- Same idea for TE and RB (e.g., "this defense allowed the most TE TDs; 7 of 10 came from backups or third-stringers, so play this week's backup TE").
- Possible extra: goal-line formation notes (two-TE sets, never covering the flat).

**D. Team styles and game script**
- Label teams (pass-heavy, run-heavy, balanced; efficient passers who keep throwing when ahead, e.g. a healthy Rams offense).
- Predict whether a team will be **up and running** or **down and passing**; adjust how much to trust pass vs run stats (a great passing offense against a bad defense that is also awful against the run may lead big and then run).
- A "similar teams" view: teams with near-identical pass/rush yardage to this team that also faced the opponent, shown as a filter or highlight.
- Extend to "who has the same style of offense" (e.g., teams whose #1 receiver is a TE, like the Chiefs and Cardinals).

**E. Layout idea**
- A toggle for the expanded game that shows a **football formation view** (like the Madden Ultimate Team lineup builder): starters as cards with projected stats, backups as names only. Tapping a card flips it to show the similar-matchups detail.

## Why site labels differ (clarification from thetwodeep.com)
The site states that NFL clubs list receivers by side (LWR, RWR, SWR). The player shown as the starter in each filter is its **formation read** (who lines up there in 11 personnel, from usage and a role registry), while the label above his head is the **club's own listed lane**. So a player can be the slot starter in the slot view and still carry "RWR" above his head (his club lists him that way), and a club that publishes plain WR1/WR2/WR3 shows "WR3" with no side. The owner's hunch was right: filter = how he actually lines up; label = his listed/natural lane.

## Status
| Item | State |
|---|---|
| A. Toggles on every finished game; coverage card showing which games lack saved lines; fetch retries when books have not posted yet; 4 workflow runs/day | **Built** |
| B1. Depth by per-game usage in games played (recent games weigh more) | **Built** (used in player tables and TD matchups) |
| C (depth part). Click a player → table of every same-position player vs that defense, with WR1/2/3/Backups, TE1/Backups, RB1/RB2/Backups check boxes | **Built** |
| B2/B3. Alignment (SWR/LWR/RWR) | Needs a data decision (below) |
| C (alignment check boxes), goal-line/formation patterns | After alignment |
| D. Team style labels, game-script expectation, similar teams | Not started |
| E. Formation card view | Not started (design after C and D) |

## Data decision needed for alignment
No free feed lists each receiver's alignment per snap. Options:
1. **Estimate from play-by-play** in `nfl_update.py`: each receiver's share of targets thrown left / middle / right and his average depth of target, to label SWR / LWR / RWR, stored in `roles.csv`, with manual overrides in the app. Free, automatic, approximate. Validate against thetwodeep.com's public slot / X / Z lists (as a check only, not a data source).
2. Maintain a **role registry** by hand (like that site). Accurate but manual and must be updated as rosters change.
3. Combine: estimate automatically, let the owner correct any player.

Recommendation: option 3. It also gives a second field, "listed lane vs lines up", for players like a slot receiver whose natural side differs.

## Principles
- Measure before claiming; show sample sizes; keep seasons separate; no silent assumptions.
- Alignment labels are estimates: show confidence and allow overrides.
