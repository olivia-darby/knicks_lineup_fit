# More Than the Sum of Its Parts

### Exploring individual talent, lineup composition, and collective performance in the NBA

**[Explore the Interactive Visualization](https://olivia-darby.github.io/knicks_lineup_fit/)**

*University of California, Berkeley — Master of Information and Data Science*

*DATASCI 209: Data Visualization | Fall 2026*

---

## Project Overview

Individual player statistics are central to evaluating talent in professional basketball. However, the performance of a five-player lineup may depend not only on the abilities of its individual players, but also on how their roles and tendencies complement one another.

This project investigates the relationship between individual player characteristics, lineup composition, and collective performance using historical NBA data and an interactive case study of the 2025–26 New York Knicks.

Rather than attempting to assign a single numerical value to lineup chemistry, the project develops a framework for examining player compatibility, evaluating expected performance, and investigating how individual production changes across different lineup configurations.

## Research Question

**How much of collective lineup performance can be explained by individual player characteristics, and what can lineup composition reveal beyond those characteristics?**

## Interactive Visualization

The visualization guides users through four stages of lineup analysis:

### 01 — Change One Piece

Compare the Knicks' primary lineup against an observed alternative that shares four of its five players. Examine differences in actual net rating, model-expected net rating, and performance relative to the model benchmark.

### 02 — The Anatomy of a Lineup

Investigate differences in individual player roles and examine how replacing one player changes the composition of the entire five-player unit.

### 03 — How Does the Shared Core Respond?

Compare the individual production of the four shared players across the two lineup configurations.

### 04 — Shot Profile Comparison

Explore differences in the shot-location distributions of a selected shared player to identify potential changes in offensive utilization.

The visualization also includes a research appendix documenting model evaluation, sensitivity analyses, feature definitions, methodological limitations, and data quality.

## Data

Data were obtained from [NBA.com/Stats](https://www.nba.com/stats) using the open-source [nba_api](https://github.com/swar/nba_api) Python package.

The project draws on:

- Historical NBA five-player lineup statistics from the 2007–08 through 2025–26 regular seasons.
- Individual player statistics and tracking-derived characteristics.
- Lineup-level offensive, defensive, and net ratings.
- Player production within specific five-player lineups.
- Detailed shot-location data for the Knicks case study.

The analytical sample is restricted to observations with sufficient playing time and usable prior-season player information. Historical feature availability varies across seasons.

Official NBA statistical definitions are available in the [NBA Stats Glossary](https://www.nba.com/stats/help/glossary).

## Methodology

### Expected Lineup Performance

Ridge regression is used to estimate expected lineup net rating from prior-season individual player characteristics.

Player statistics are standardized relative to their respective seasons and aggregated into lineup-level features describing the characteristics and variability of the players within each unit.

Performance relative to expectation is calculated as observed net rating minus model-expected net rating.

This residual provides a model-dependent reference point. It is not a direct measure of lineup chemistry or a causal estimate of player compatibility.

### Individual Player Roles

Four constructed player-role scores describe different dimensions of player involvement:

- On-Ball Load
- Perimeter Spacing
- Rebounding Role
- Interior Role

These scores are intended to characterize player tendencies rather than overall player quality.

### Lineup Composition

Individual role scores are aggregated into five lineup-level descriptors:

| Feature | Construction |
|---|---|
| Creator Depth | Second-highest On-Ball Load score |
| Spacing Floor | Minimum Perimeter Spacing score |
| Rebounding Floor | Minimum Rebounding Role score |
| Ball-Dominance Imbalance | Variation in On-Ball Load scores |
| Interior Presence | Maximum Interior Role score |

### Matched Lineup Comparisons

Historical matched comparisons identify five-player lineups that share four players within the same team and season.

The analysis examines associations between changes in lineup composition and differences in observed and model-relative performance.

These comparisons are observational and do not isolate the causal effect of replacing a player.

### Model Evaluation

A supplemental statistical investigation evaluates multiple predictive approaches using chronological validation, training-only preprocessing, minutes-threshold sensitivity analyses, and team-season clustered uncertainty estimates.

The interactive visualization retains its original Ridge benchmark, while the research appendix documents a related, more rigorously evaluated chronological modeling pipeline.

## Key Findings

### Individual player characteristics provide limited predictive information

The chronological Ridge model explains a modest proportion of historical lineup-performance variation. However, its predictive performance is substantially weaker in the 2025–26 evaluation sample.

| Evaluation sample | R² | MAE |
|---|---:|---:|
| Historical forward validation | 0.124 | 7.70 |
| 2025–26 evaluation | 0.005 | 9.15 |

MAE represents mean absolute error in net rating points per 100 possessions.

### Lineup composition motivates further investigation

Historical matched-lineup comparisons reveal a negative association between Creator Depth and lineup-performance differences across multiple specifications.

However, uncertainty remains, and incorporating the constructed role features did not produce substantial improvements in unseen-season prediction. These findings motivate further investigation rather than establish optimal lineup characteristics.

### Player production varies across lineup contexts

The Knicks case study illustrates how observed differences in lineup composition can coincide with changes in shared-player production and shot selection.

These comparisons provide basketball-specific context for examining collective performance beyond individual statistics.

## Limitations

- Lineup assignments are not randomized.
- Opponent strength, game state, injuries, matchups, and coaching decisions may influence observed performance.
- Five-player lineup statistics may exhibit substantial sampling variability, particularly over limited playing time.
- Constructed role scores are proxies and do not directly measure defensive gravity, spatial interactions, or interpersonal chemistry.
- The 2025–26 evaluation sample has been examined repeatedly and should not be interpreted as an untouched final test set.
- Model residuals reflect omitted variables, prediction error, and sampling variability in addition to any potential lineup-fit effects.

## Practical Implications and Future Research

The framework provides a starting point for investigating rotation decisions, player utilization, and roster construction through complementary statistical and film-based analysis.

Future research could incorporate possession-level game context, opponent adjustments, defensive versatility, tracking-based spacing measures, and alternative player-impact benchmarks.

Additional validation across future seasons would help establish whether the observed relationships are persistent and whether more comprehensive measures of lineup composition can improve predictive performance.

## Technologies

- Python
- pandas
- NumPy
- scikit-learn
- statsmodels
- Altair
- Vega-Lite
- nba_api
- Jupyter Notebook
- GitHub Pages

## Reproducibility

The research notebooks document the data preparation, feature engineering, statistical modeling, sensitivity analyses, data quality checks, and interactive visualization pipeline.

The published HTML contains embedded visualization data and can be explored without running the Python notebooks.

Reproducing the complete analysis requires the underlying NBA datasets, the appropriate Python environment, and the corresponding research output files.

## Authors

- Emmanuel Damas
- Olivia Darby
- Ryan Zhang

University of California, Berkeley

Master of Information and Data Science

Fall 2026

## Acknowledgments

This project was developed as part of DATASCI 209: Data Visualization at the University of California, Berkeley.

Data are provided by NBA.com/Stats. This project is an independent academic research project and is not affiliated with the NBA or the New York Knicks.
