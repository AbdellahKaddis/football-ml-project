# Data Dictionary — Football Match Prediction Dataset

## 1. Dataset overview

| Property | Value |
|---|---|
| Dataset file | `data/processed/clean_matches.csv` |
| Description | Historical football matches prepared for predicting the full-time result |
| Number of rows | 118,796 |
| Number of columns | 11 |
| Divisions represented | 14 |
| Unique team names | 507 |
| Date range | 2000-07-28 to 2026-09-03 |
| Prediction target | `FTResult` |

Each row represents one football match. The intended prediction task is to classify the match outcome as a home win, draw, or away win using information available before the match.

## 2. Column definitions

| Column | Data type | Description | Role |
|---|---|---|---|
| `Division` | Categorical (`string`) | Identifier of the league or division in which the match was played. | Feature |
| `MatchDate` | Date (`datetime`) | Calendar date on which the match was played. | Feature |
| `HomeTeam` | Categorical (`string`) | Name of the team playing at home. | Feature |
| `AwayTeam` | Categorical (`string`) | Name of the team playing away. | Feature |
| `HomeElo` | Numeric (`float`) | Home team's latest available Elo rating from a snapshot strictly before the match date. | Feature |
| `AwayElo` | Numeric (`float`) | Away team's latest available Elo rating from a snapshot strictly before the match date. | Feature |
| `Form3Home` | Numeric (`float`) | Total points earned by the home team in its three most recent completed matches before the current match. | Feature |
| `Form5Home` | Numeric (`float`) | Total points earned by the home team in its five most recent completed matches before the current match. | Feature |
| `Form3Away` | Numeric (`float`) | Total points earned by the away team in its three most recent completed matches before the current match. | Feature |
| `Form5Away` | Numeric (`float`) | Total points earned by the away team in its five most recent completed matches before the current match. | Feature |
| `FTResult` | Categorical (`string`) | Final full-time result of the match: home win (`H`), draw (`D`), or away win (`A`). | Target |

## 3. Target variable: `FTResult`

The target variable represents the final result after the match has finished.

| Value | Meaning |
|---|---|
| `H` | Home team wins |
| `D` | Match ends in a draw |
| `A` | Away team wins |

### Target distribution

| Class | Matches | Percentage |
|---|---:|---:|
| `H` | 53,439 | 44.98% |
| `A` | 33,237 | 27.98% |
| `D` | 32,120 | 27.04% |
| **Total** | **118,796** | **100.00%** |

The classes are not perfectly balanced. Model evaluation should therefore include metrics such as macro F1-score, balanced accuracy, and per-class precision and recall, in addition to overall accuracy.

## 4. Form calculation

Form features represent points earned in previous completed matches. The points system is:

| Previous match outcome | Points |
|---|---:|
| Win | 3 |
| Draw | 1 |
| Loss | 0 |

- `Form3Home` and `Form3Away` range from 0 to 9.
- `Form5Home` and `Form5Away` range from 0 to 15.
- The current match is excluded from the calculation.
- Historical results from the original matches dataset were used to reconstruct these features.
- A missing form value means that the team did not have enough earlier recorded matches to calculate the full 3-match or 5-match window. It does **not** mean that the team earned zero points.

## 5. Elo rating calculation

`HomeElo` and `AwayElo` are reconstructed from the historical Elo ratings dataset.

For each team, the value used is the most recent available Elo snapshot with a date strictly earlier than the match date. Snapshots dated on the match date are excluded because the source contains dates but does not establish whether that day's rating was available before kickoff.

This rule avoids using a rating snapshot that could contain information from after the match.

## 6. Missing values

The final dataset contains missing values only in the four form columns:

| Column | Missing values |
|---|---:|
| `Form3Home` | 688 |
| `Form5Home` | 1,153 |
| `Form3Away` | 683 |
| `Form5Away` | 1,132 |
| **Total missing cells** | **3,656** |

These missing values result from insufficient historical match records. They were retained rather than automatically replaced with zero or used as a reason to remove the corresponding matches. Any imputation should be decided during model preparation and fitted using training data only.

## 7. Dataset preparation notes

- The final dataset contains 118,796 rows and 11 columns.
- Matches without a valid full-time result were excluded.
- Fourteen divisions were retained based on Elo coverage; the G1 division was intentionally retained despite lower coverage.
- Matches without a usable pre-match Elo rating for either team were excluded.
- Elo values were reconstructed using only snapshots strictly before the match date.
- Form features were reconstructed from previous completed matches, with the current match excluded.
- Match statistics recorded during or after a match, such as shots, fouls, corners, cards, and half-time scores, were excluded to avoid target leakage.
- Final full-time scores were excluded as input features because they directly determine the target.
- The final dataset has no duplicate rows.

## 8. Important limitations

1. **Historical coverage:** The dataset covers multiple leagues and seasons, but the availability and completeness of source records can vary.
2. **Form history:** A team's earlier matches may not all be present in the source dataset. Reconstructed form therefore reflects the available recorded history.
3. **Elo snapshots:** Elo ratings are sampled on the 1st and 15th of each month, so the selected pre-match rating may not reflect changes between snapshots.
4. **Recent Elo continuation:** According to the source README, snapshots after 1 June 2025 are provisional continuations generated from the last ClubElo snapshot using new match results, rather than original ClubElo snapshots.
5. **Date precision:** Match dates do not provide enough information to determine the exact availability time of same-day Elo snapshots. The strict-prior-date rule is a conservative choice.

## 9. Source files

- `Matches.csv`: Historical match records and results.
- `EloRatings.csv`: Historical Elo rating snapshots.
- `clean_matches.csv`: Processed dataset used as the starting point for model development.

