# Can Team Efficiency Predict College Football Games Better Than the AP Poll?

I wanted to know if team efficiency stats predict college football winners better
than the AP poll does, and which stat works best. I used four seasons of FBS games
(2021 to 2024) and tested everything out of sample, so the results are honest.

## What I used
I pulled everything from the College Football Data API: every FBS game, each team's
play-by-play efficiency (EPA per play and success rate, on offense and defense), and
the weekly AP poll.

For every game I built three things, all measured before kickoff:
- EPA differential: the home team's net EPA (offense minus defense) minus the away team's
- Success rate differential: the same idea with success rate
- AP ranking differential: each team's rank going into that week (unranked counts as 30)

I fit a logistic regression on each one alone and on all three together. The bar to
beat is picking the home team every time, which wins 57.1% of the games.

## Avoiding data leakage
My first version used full-season efficiency stats. It looked great, but it was
cheating. Those season totals already include the games I was trying to predict, so
the model could basically see the answer. That is data leakage. I rebuilt every
feature so each game only uses a team's earlier games, a running average that stops
before the current game. It cost me the season openers and the scores came down, but
now they are real. EPA's AUC dropped from 0.81 to about 0.69 once I fixed it.

Then I tested across seasons. I trained on three seasons and tested on the fourth,
every way around, so every score comes from a season the model never saw.

## What I found (out of sample, 2021 to 2024)

| Predictor | Accuracy | AUC |
|---|---|---|
| All three combined | 0.677 | 0.723 |
| EPA differential | 0.658 | 0.693 |
| Success rate differential | 0.654 | 0.681 |
| AP ranking differential | 0.624 | 0.646 |

What stood out:
- The efficiency stats beat the AP poll. EPA and success rate both predict winners
  better than the human ranking does.
- Success rate mostly says the same thing EPA already says.
- The best model uses all three together. Efficiency and the poll each catch a little
  the other one misses.
- The numbers held up every season, so I am confident the result generalizes.

The biggest lesson was the leakage. My first cut made efficiency look way ahead of the
poll. Once I fixed the leak and tested across seasons, the gap was smaller but still
real, and the result was something I could actually trust.

## What I would add next
This is one model with a handful of features. Next I would compare the model's win
probabilities to the betting market to see if it finds value, build a Streamlit app so
you can pick two teams and get a prediction, adjust efficiency for strength of schedule,
and add roster turnover.

## Tools
Python, pandas, scikit-learn, matplotlib. Data from the College Football Data API.