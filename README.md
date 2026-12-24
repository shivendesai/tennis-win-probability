# Tennis Win Probability

Can a model predict pro tennis matches better than the rankings alone? I tested it on 42,989 ATP matches from 2010 to 2025.

**[Explore the interactive Tableau dashboard](https://public.tableau.com/app/profile/shiven.desai/viz/ATPTennisUpsets/Howoftendolower-rankedplayerswinontheATPTour)**

![Charts](charts.png)

## Results on 2025, a season the model never saw

| Model | Accuracy | Log loss (lower is better) |
|---|---|---|
| Rankings only | 64.8% | 0.629 |
| My model | 65.0% | 0.617 |

My model didn't pick noticeably more winners than the rankings did, but its win probabilities were more accurate.

## How it works

- Cleaned the data with pandas and explored it with SQL
- Built Elo ratings for each player, overall and by surface, using only earlier matches
- Trained a logistic regression on gaps in rank, age, height and Elo
- Trained on 2010–2023, compared models on 2024, and saved 2025 for one final test

## What I learned

- Upsets happen less in best-of-5 matches (27.2%) than in best-of-3 (35.9%)
- Court surface does not have a big impact

## What I'd try next

- How the player's form progresses over time and how it affects their wins or losses

## Data

Match data by [Jeff Sackmann / Tennis Abstract](https://github.com/JeffSackmann), from [this archive](https://github.com/Aneeshers/tennis-sackmann-archive), licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (non-commercial). I removed unfinished matches and rows with missing data.
