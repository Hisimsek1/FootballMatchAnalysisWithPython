# Champions League 2019 Final — Tottenham vs Liverpool

**Tottenham Hotspur 0–2 Liverpool · 1 June 2019 · Madrid**

Event-level analysis using the same two-notebook workflow and visualization catalog as the other matches in this repository.

## Dataset discovery

1. Query `sb.competitions()` and select **Champions League / 2018/2019** → `competition_id=16`, `season_id=4`.
2. Query `sb.matches(competition_id=16, season_id=4)` and select Tottenham Hotspur–Liverpool, stage **Final** → `match_id=22912`.
3. Fetch `sb.events(match_id=22912)`, cache the response, sort by provider event index, parse coordinates, validate scores and xG, and save processed events.
4. Load that cache in the visualization notebook and export **16 PNGs at 300 dpi**.

Sources: [StatsBomb Open Data](https://github.com/statsbomb/open-data), [competition fixtures](https://github.com/statsbomb/open-data/blob/master/data/matches/16/4.json), [match events](https://github.com/statsbomb/open-data/blob/master/data/events/22912.json). Data credit: StatsBomb; its [data usage agreement](https://github.com/statsbomb/open-data/blob/master/LICENSE.pdf) applies separately from this repository's code license.

## Run

Tested with Python 3.11. From the repository root:

```bash
python -m pip install -r Tottenham-Liverpool2019/requirements.txt
python -m jupyter nbconvert --to notebook --execute --inplace Tottenham-Liverpool2019/01_data_pipeline.ipynb
python -m jupyter nbconvert --to notebook --execute --inplace Tottenham-Liverpool2019/02_visualizations.ipynb
```

Alternatively, open the notebooks and run them in order. Both accept the repository root or match folder as working directory. `cache/` contains all local API responses, `events.pkl`, `events_processed.pkl` and `meta.json`; only its `.gitkeep` is committed. Cache hits avoid network requests. Remove the local cache files to fetch a fresh dataset. The pickle files are created locally by the first notebook.

## Findings

| Metric | Tottenham Hotspur | Liverpool |
|---|---:|---:|
| Goals | 0 | 2 |
| Shots | 16 | 14 |
| Shots on target | 8 | 3 |
| StatsBomb xG | 0.924 | 1.203 |
| Non-penalty xG | 0.924 | 0.420 |
| Passes attempted | 564 | 326 |
| Pass completion | 79.26% | 61.96% |
| Pressure events | 64 | 250 |

Liverpool scored through Mohamed Salah's penalty at **1:48 (2′)** and Divock Origi at **86:54 (87′)**. Salah's penalty contributes **0.7835 xG**, about 65% of Liverpool's total. Tottenham generated more non-penalty xG and completed more passes, while Liverpool recorded many more pressure events. These counts describe the recorded match; they do not establish a causal explanation for the result.

The xG timeline shows Tottenham accumulating much of its threat late in the match. The pass networks use each team's completed passes before its first substitution (Liverpool 57′, Tottenham 65′ in the provider's zero-based minute field). Jan Vertonghen and Sadio Mané are selected for the radar by their teams' highest event counts, making this a transparent volume comparison.

## Visualizations

| # | Figure | Definition |
|---|---|---|
| 01 | [Player touch heatmaps](figures/gorsel_01_player_touch_heatmaps.png) | KDE for each team's most involved on-ball player |
| 02 | [Pass density](figures/gorsel_02_pass_density.png) | KDE of pass origins |
| 03 | [Shot map](figures/gorsel_03_shot_map.png) | xG-sized shots, stars for goals |
| 04 | [Pass networks](figures/gorsel_04_pass_networks.png) | Mean pass origins and completed-pass pair counts |
| 05 | [Progressive passes](figures/gorsel_05_progressive_passes.png) | Completed passes gaining at least 10 m toward goal |
| 06 | [Defensive actions](figures/gorsel_06_defensive_actions.png) | Pressure, Block, Interception, Ball Recovery |
| 07 | [Zone control](figures/gorsel_07_zone_control.png) | Six-zone action shares in one shared pitch frame |
| 08 | [Dribbles](figures/gorsel_08_dribbles.png) | Complete / Incomplete outcomes |
| 09 | [Counter-press proxy](figures/gorsel_09_counter_press.png) | Pressure within 5 s of own Miscontrol or Dispossessed |
| 10 | [Goal buildups](figures/gorsel_10_goal_buildups.png) | Last eight on-ball events in the scoring possession |
| 11 | [Shot freeze frames](figures/gorsel_11_shot_freeze_frames.png) | Recorded player snapshots at goal shots |
| 12 | [xG timeline](figures/gorsel_12_xg_timeline.png) | Cumulative xG with goal markers |
| 13 | [Momentum](figures/gorsel_13_momentum.png) | Five-minute trailing action count and differential |
| 14 | [Player radar](figures/gorsel_14_player_radar.png) | Seven event counts, scaled per metric across two players |
| 15 | [Pass direction rose](figures/gorsel_15_pass_direction.png) | 24-bin pass-angle histograms |
| 16 | [Team statistics](figures/gorsel_16_team_stats.png) | Separate axes for six metrics |

![Shot map](figures/gorsel_03_shot_map.png)

![Pass networks](figures/gorsel_04_pass_networks.png)

![xG timeline](figures/gorsel_12_xg_timeline.png)

![Match momentum](figures/gorsel_13_momentum.png)

![Team statistics](figures/gorsel_16_team_stats.png)

## Methods and availability

- **3,165 events; 30 shots; periods 1–2.** All shots have xG. The pipeline retains periods 1–4 and excludes penalty shootouts; this fixture has no extra time or shootout.
- **29/30 shot freeze frames.** Salah's penalty has no recorded snapshot, which is explicitly labelled in the chart. Origi's goal has a snapshot. These annotations are not continuous tracking or StatsBomb 360; no 360 analysis is produced.
- **Coordinates:** StatsBomb 120 × 80; each team attacks toward x=120. Only zone control rotates Liverpool's coordinates into a common physical frame. Heatmaps scale independently per panel.
- **Progression:** reduction in Euclidean distance to goal centre after conversion to an assumed 105 × 68 m pitch; displayed locations remain in StatsBomb units.
- **Timing:** elapsed playing time sums period-local timestamps, including stoppage time and excluding the interval. It differs from the broadcast clock after half-time. Goal labels use the conventional one-based minute.
- **Counter-pressing:** a limited event-based proxy, matched within the same period and after a loss by the pressing team. It is not a complete detection of every turnover or a tracking-derived measure.
- **Momentum and zone shares:** event-volume proxies, not possession time, territory duration, win probability or causal measures. Radar values are counts, not per-90 rates or player ratings.
- **Shots on target:** Goal, Saved and Saved to Post outcomes. Pass completion follows missing `pass_outcome` in StatsBomb's schema.

Both notebooks were executed successfully. Data checks cover event IDs/order, monotonic elapsed time, pitch bounds, complete xG and agreement between goal events and the fixture score. Exported images were checked for readability, team colors and pitch orientation.
