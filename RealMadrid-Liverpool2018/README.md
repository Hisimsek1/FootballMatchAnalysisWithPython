# Real Madrid vs Liverpool — Champions League 2018 Final

Event-level analysis of Real Madrid's **3–1** win over Liverpool in Kyiv on **26 May 2018**, following the competition → season → fixture → events workflow used in the other match folders.

## Dataset discovery

1. Query `sb.competitions()` and select **Champions League**, season **2017/2018**: competition `16`, season `1`.
2. Query `sb.matches(competition_id=16, season_id=1)` and filter both teams and the **Final** stage. Exactly one fixture must match: **18245**.
3. Fetch `sb.events(match_id=18245)`, preserve provider event order and retain periods 1–4. Extract pass/carry endpoints and construct elapsed time from period-local timestamps, including stoppage time.
4. Validate unique event IDs, chronological order, pitch bounds, shot xG and goal totals against the fixture score. Cache API responses and the processed dataframe under ignored `cache/`.
5. Run the visualization notebook to generate **16 PNGs at 300 dpi** in `figures/`.

Source: [StatsBomb Open Data](https://github.com/statsbomb/open-data), [competition catalog](https://github.com/statsbomb/open-data/blob/master/data/competitions.json), [season fixtures](https://github.com/statsbomb/open-data/blob/master/data/matches/16/1.json), [match events](https://github.com/statsbomb/open-data/blob/master/data/events/18245.json). Data credit: StatsBomb; consult its [usage agreement](https://github.com/statsbomb/open-data/blob/master/LICENSE.pdf).

## Run

Python **3.11** was used for validation. From this folder:

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace 01_data_pipeline.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_visualizations.ipynb
```

Alternatively, open the notebooks in Jupyter and run all cells in this order. Both notebooks resolve paths from this folder or the repository root. The first run requires internet access; subsequent runs use cached data. Remove the relevant cache files to refresh API responses. Raw data and pickle caches are not committed; executed notebooks and output figures are included.

## Findings

The selected dataset contains **3,497 events**, **28 shots** and **four goals**. Both teams attempted 14 shots, but Real Madrid put six on target to Liverpool's three. The xG gap was modest (**1.68 vs 1.43**) relative to the two-goal winning margin.

| Metric | Real Madrid | Liverpool |
|--------|-------------|-----------|
| Goals | 3 | 1 |
| Shots | 14 | 14 |
| Shots on target | 6 | 3 |
| StatsBomb xG | 1.677 | 1.427 |
| Pass attempts | 673 | 360 |
| Pass completion | 88.56% | 73.89% |
| Pressure events | 92 | 134 |

Real Madrid recorded substantially more passes and higher completion. Liverpool recorded more pressures, which is an action count rather than evidence of better pressing effectiveness. Toni Kroos and Georginio Wijnaldum lead their respective teams in recorded on-ball events and are selected automatically for the touch heatmaps; they also lead total player event counts and appear in the radar.

Benzema opened the scoring in the 51st minute, Mané equalized in the 55th, and Bale scored in the 64th and 83rd. Bale's two shots were assigned approximately **0.046** and **0.008 xG**; the model rates those attempts as low probability. Those values do not measure goalkeeper error or establish why either shot became a goal. Plot goal labels use the conventional minute (`minute + 1`), while timeline positions retain exact elapsed timestamps.

## Visualizations

| # | Figure | Definition |
|---|--------|------------|
| 1 | [Player touch heatmaps](figures/gorsel_01_player_touch_heatmaps.png) | KDE of on-ball event locations for each team's most involved player |
| 2 | [Team pass density](figures/gorsel_02_pass_density.png) | KDE of all pass origins, separate panel scales |
| 3 | [Shot map](figures/gorsel_03_shot_map.png) | Bubble area scaled by xG; stars denote goals |
| 4 | [Pass networks](figures/gorsel_04_pass_networks.png) | Completed passes before each team's first substitution; minimum edge count 3 |
| 5 | [Progressive passes](figures/gorsel_05_progressive_passes.png) | Completed passes reducing goal distance by at least 10 m on a 105 × 68 m pitch |
| 6 | [Defensive actions](figures/gorsel_06_defensive_actions.png) | Pressure, Block, Interception and Ball Recovery locations |
| 7 | [Zone control](figures/gorsel_07_zone_control.png) | Six-zone share of selected actions in a shared physical frame |
| 8 | [Dribbles](figures/gorsel_08_dribbles.png) | Complete and Incomplete outcomes |
| 9 | [Counter-press proxy](figures/gorsel_09_counter_press.png) | Pressures within 5 seconds of the same team's Miscontrol or Dispossessed event |
| 10 | [Goal buildups](figures/gorsel_10_goal_buildups.png) | Up to eight on-ball events in the scorer's possession, ending at the goal |
| 11 | [Shot freeze frames](figures/gorsel_11_shot_freeze_frames.png) | Recorded player snapshots for all four goals |
| 12 | [xG timeline](figures/gorsel_12_xg_timeline.png) | Cumulative shot xG with goals and half-time marked |
| 13 | [Momentum](figures/gorsel_13_momentum.png) | Five-minute trailing event counts, reset at half-time |
| 14 | [Player radar](figures/gorsel_14_player_radar.png) | Seven event counts, normalized across Kroos and Wijnaldum |
| 15 | [Pass direction](figures/gorsel_15_pass_direction.png) | 24 angle bins; forward is right for both teams |
| 16 | [Team statistics](figures/gorsel_16_team_stats.png) | Six metrics with separate axes |

![Shot map](figures/gorsel_03_shot_map.png)

![Pass networks](figures/gorsel_04_pass_networks.png)

![Goal buildups](figures/gorsel_10_goal_buildups.png)

![xG timeline](figures/gorsel_12_xg_timeline.png)

![Team statistics](figures/gorsel_16_team_stats.png)

## Interpretation and limitations

- StatsBomb coordinates use a 120 × 80 pitch and are team-relative. The zone plot rotates Liverpool by `(120−x, 80−y)` to compare physical areas; other spatial panels show each team attacking right.
- Pass networks stop at **36:17 for Real Madrid** and **29:39 for Liverpool**, before their respective first substitutions. Edge counts cover different durations and should not be compared directly. Mean pass origins are not tracking positions.
- All **28 shots** have xG and recorded shot freeze frames. These event snapshots are distinct from StatsBomb 360; this fixture has no 360 availability in the competition catalog. Circles denote teammates, crosses opponents and squares goalkeepers.
- Momentum, zone shares and touch heatmaps are event-based proxies, not measured possession, territorial control over time or continuous player movement. The radar shows raw event volume, without minutes-played adjustment or an overall performance score.
- Counter-pressing includes only the two specified loss types, within the same period and later provider event order. It omits other turnover types and does not measure recovery success.
- Shots on target include `Goal`, `Saved` and `Saved to Post`; pass completion means a missing `pass_outcome`. Goals are reconstructed from Shot outcomes, with score assertions appropriate to this fixture's absence of own goals or a shootout.

## Validation

Both notebooks were executed successfully. Checks covered fixture identity, score reconstruction, event uniqueness and order, elapsed-time monotonicity, coordinates and xG bounds. A second pipeline run with HTTP requests disabled confirmed offline cache reuse from the match folder. All 16 figure files were checked as valid PNGs at 300 dpi; local documentation links were checked for existing targets.

```text
RealMadrid-Liverpool2018/
├── 01_data_pipeline.ipynb
├── 02_visualizations.ipynb
├── requirements.txt
├── README.md
├── .gitignore
├── cache/                  # ignored API responses and processed events
└── figures/                # 16 generated PNGs
```
