New York Knicks Performance Analysis
================

GROUP: John Tapia, James Pfaff, Jacob Dudas

## Project Resources

[![Video Tutorial](https://img.shields.io/badge/Video_Tutorial-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/tt8xlcilWUo)
[![Project Analysis](https://img.shields.io/badge/Project_Analysis-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/_h_ypuYKXBk)
[![Project Website](https://img.shields.io/badge/Project_Website-006BB6?style=for-the-badge&logo=github&logoColor=white)](https://tapiaj-git.github.io/DS201Final_Knicks/)
[![Run in RStudio Cloud](https://img.shields.io/badge/Run_in_RStudio_Cloud-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://posit.cloud/content/13524224)

# **1) Business Understanding**

**Research Question: What factors contribute most to the New York
Knicks’ on-court success, and how has the importance of these factors
evolved over time?**

Instead of looking at the Knicks’ win-loss record, we want to understand
which aspects of their performance are different between wins and
losses.

The NBA’s statistics uses shooting, possessions, rebounding and
free-throws. Effective field goal percentage is useful for measuring
shooting because it accounts for the extra point earned from a
three-pointer. Rebounds and steals also give teams additional
opportunities, while turnovers end possessions. We expect efficient
shooting, more rebounds and fewer turnovers to be associated with
winning.

Since the game of basektball has changed over time, we want to see if
the statistics associated with winning in the 1990s and early 2000s are
still important in recent seasons. We will use EDA to examine these
relationships and regression to determine which statistics contribute
the most information about a win or loss.

Source: The entire data set comes from NBA.com. The NBA gathers all this
data from multi-camera computer vision tracking systems in every arena.
We retrieved team game logs from the R package hoopR.

# **2) Data Understanding**

The original CSV includes 2,932 observations and 31 variables from
November 6, 1992 to December 2, 2026. Each observation represents one
Knicks game. The dataset includes regular-season games and playoff
games. The 2026–27 season is still incomplete at the time of collection.
Our main analysis focuses on regular-season games because playoff
participation depends on regular-season success.

Most basketball statistics are quantitative ratio variables. Game
outcome, team identifiers and matchup are nominal categorical variables,
while the game date is a nominal variable. The table below describes the
original columns, grouping related statistics together.

| Feature | Description | Data Type |
|:---|:---|:---|
| SEASON_ID, season | Season identifier and season label | Nominal |
| TEAM_ID, TEAM_ABBREVIATION, TEAM_NAME | Team identifiers | Nominal |
| GAME_ID | Unique game identifier | Nominal |
| GAME_DATE | Date of game | Ordinal |
| MATCHUP | Opponent and home/away designation | Nominal |
| WL | Win or loss | Nominal |
| MIN | Total player minutes | Ratio |
| FGM, FGA, FG_PCT | Field goals made, attempted and fraction made | Ratio |
| FG3M, FG3A, FG3_PCT | Three-pointers made, attempted and fraction made | Ratio |
| FTM, FTA, FT_PCT | Free throws made, attempted and fraction made | Ratio |
| OREB, DREB, REB | Offensive, defensive and total rebounds | Ratio |
| AST | Assists | Ratio |
| STL, BLK | Steals and blocks | Ratio |
| TOV | Turnovers | Ratio |
| PF | Personal fouls | Ratio |
| PTS | Points scored | Ratio |
| PLUS_MINUS | Final score differential | Interval |
| VIDEO_AVAILABLE | Video availability flag | Nominal |
| season_type | Regular season or playoffs | Nominal |

Knicks Dataset: Feature Descriptions

# **3) Data Preparation**

We created a csv path in order to load the data and put it inside ‘raw’
since we are going to make further changes.

| Description            | Value      |
|:-----------------------|:-----------|
| Number of observations | 2932       |
| Number of variables    | 31         |
| Earliest game          | 1992-11-06 |
| Latest game            | 2026-12-02 |
| Duplicate game IDs     | 0          |

Dataset Overview

| Variable | Missing | Missing Percentage |
|:---------|--------:|-------------------:|
| WL       |       1 |              0.034 |
| FT_PCT   |       1 |              0.034 |

Variables Containing Missing Values

There are no duplicate game IDs. The original file has one missing game
outcome and one missing free-throw percentage, both belonging to the
unfinished December 2, 2026 game. We remove the incomplete game because
a win or loss has not yet been recorded.

| season_type    |    n |
|:---------------|-----:|
| Playoffs       |  196 |
| Regular Season | 2735 |

Completed games by game type

    ## [1] 2735   45

Our main data set has 2735 regular-season games. We created the
following variables for analysis:

- WIN: 1 for a win and 0 for a loss. Nominal data.
- HOME: 1 for a home-designated game and 0 for an away-designated game.
  Nominal Data
- ERA: three time periods based on season starting year (1992–2002,
  2003–2013, and 2014–2026). These are our chosen groupings, not
  official NBA eras. Ordinal Data.
- EFG_PCT: effective field goal percentage. A made three-pointer
  receives extra credit. Ratio data
- THREE_RATE: percentage of field goal attempts that are three-pointers.
  Ratio data
- FT_RATE: free throws made per 100 field goal attempts. Ratio data
- Statistics ending in \_48: rebounds, assists, turnovers, steals and
  blocks per 48 minutes of team playing time. This adjusts for overtime
  but not for pace. Excludes overtime.

We do not include total points or final point differential as
predictors, since the outcome of a game is determined by which team
scores more points. We also avoid including total rebounds since we used
offensive and defensive rebounds separately.

# **4) Modeling+Evaluating**

## **Basic EDA**

We first look at the summary statistics to understand the distribution
of each selected performance variable.

| Variable   |   Min |    Q1 | Median |  Mean |    Q3 |   Max |    SD | Missing |
|:-----------|------:|------:|-------:|------:|------:|------:|------:|--------:|
| AST_48     |  7.00 | 18.00 |  21.00 | 21.58 | 25.00 | 45.00 |  5.08 |       0 |
| BLK_48     |  0.00 |  2.00 |   4.00 |  4.22 |  6.00 | 15.00 |  2.44 |       0 |
| DREB_48    | 14.00 | 28.00 |  31.00 | 31.10 | 34.00 | 50.00 |  5.08 |       0 |
| EFG_PCT    | 30.82 | 45.35 |  50.00 | 50.06 | 54.44 | 71.91 |  6.67 |       0 |
| FT_RATE    |  3.23 | 15.62 |  20.83 | 21.92 | 27.06 | 69.23 |  8.80 |       0 |
| OREB_48    |  2.00 |  8.00 |  11.00 | 11.27 | 14.00 | 29.00 |  3.95 |       0 |
| STL_48     |  0.00 |  5.00 |   7.00 |  7.28 |  9.00 | 20.00 |  2.82 |       0 |
| THREE_RATE |  1.32 | 18.07 |  25.27 | 26.27 | 33.73 | 61.36 | 10.83 |       0 |
| TOV_48     |  2.72 | 12.00 |  14.00 | 14.50 | 17.00 | 29.00 |  3.98 |       0 |

Summary Statistics of Independent Variables

| ERA       | Games | Wins | Losses | Win Percentage |
|:----------|------:|-----:|-------:|---------------:|
| 1992-2002 |   870 |  511 |    359 |          58.74 |
| 2003-2013 |   886 |  381 |    505 |          43.00 |
| 2014-2026 |   979 |  438 |    541 |          44.74 |

Knicks Regular-Season Performance by Era

### Historical performance

First, we want to see how the Knicks’ winning percentage has changed
over time. Instead of using the number of wins, we use the percentage of
games won so that seasons with different numbers of games can be
compared. This is mainly because of external factors such as lockouts
and COVID which impacted the total games played in certain seasons.

![](images/season-win-percentage-1.png)<!-- -->

The Knicks’ success fluctuates rather than following a steady upward or
downward trend. Across the three eras, their winning percentages are
approximately 58.7%, 43.0% and 44.7%, respectively. The most recent era
includes both weaker and stronger seasons. The final point represents an
incomplete season and may change.

### Changes in shooting

Since three-point shooting is an important part of our question, we
compare the average effective field goal percentage and three-point
attempt share across seasons.

![](images/shooting-trends-1.png)<!-- -->

| ERA       | Effective FG (%) | Three-point attempt share (%) |
|:----------|-----------------:|------------------------------:|
| 1992-2002 |            48.69 |                         17.92 |
| 2003-2013 |            49.62 |                         25.59 |
| 2014-2026 |            51.66 |                         34.31 |

Three-point attempt share increased from about 17.9% in the first era,
to 25.6%, to then 34.3% in the most recent era. Effective field goal
percentage also increased from about 48.7% to 49.6%, then to 51.7%. This
shows the Knicks’ offensive style has changed, but the increase in
three-point usage does not by itself show that three-pointers have
become more important to winning. These are averages of game-level
percentages, not ratios of total shots across a season.

### Boxplots of wins and losses

Since the dependent variable is categorical (win or loss), we compare
the distributions of our independent variables in each outcome group
using boxplots. We separate the boxplots into three eras to see whether
these differences appear consistent over time.

![](images/knicks-boxplots-1.png)<!-- -->![](images/knicks-boxplots-2.png)<!-- -->![](images/knicks-boxplots-3.png)<!-- -->![](images/knicks-boxplots-4.png)<!-- -->![](images/knicks-boxplots-5.png)<!-- -->![](images/knicks-boxplots-6.png)<!-- -->![](images/knicks-boxplots-7.png)<!-- -->![](images/knicks-boxplots-8.png)<!-- -->![](images/knicks-boxplots-9.png)<!-- -->

| outcome | EFG_PCT | THREE_RATE | FT_RATE | OREB_48 | DREB_48 | AST_48 | TOV_48 | STL_48 | BLK_48 |
|:--------|--------:|-----------:|--------:|--------:|--------:|-------:|-------:|-------:|-------:|
| Loss    |   47.06 |      25.61 |   19.32 |      11 |      29 |     20 |  14.49 |      7 |      4 |
| Win     |   52.98 |      24.71 |   22.44 |      11 |      32 |     23 |  14.00 |      8 |      4 |

Median game statistics in losses and wins (all eras)

The Knicks generally shoot more efficiently in wins than in losses.
Defensive rebounds also tend to be higher in wins. Assists appear higher
in wins in the overall median comparison, but they may be related to
shooting efficiency, so we cannot conclude that assists independently
explain winning. Three-point attempt share does not show the same clear
separation as effective shooting percentage. We use the regression below
to compare these relationships after controlling for other variables.

## **Machine Learning Model: Logistic Regression**

Our dependent variable is binary, so we use logistic regression rather
than linear regression. Logistic regression estimates the probability of
a win between 0 and 1. It also allows us to examine the direction of
each variable’s association with winning.

We fit a logistic regression using the game performance variables, home
designation and era. The era variable allows the baseline probability of
a win to differ across time periods.

We divide the games by **NBA season**, not calendar year. All seasons
from 1992–93 through 2024–25 form the training set. The complete 2025–26
regular season is reserved for final testing.

### Time-based cross-validation

Instead of randomly assigning games to folds, we use five training
windows. Each validation set contains the next two seasons. We start
validation in 2015–16 so the training set contains all three era
categories. We do not use the final test season to select or tune the
model.

| Training    | Validation  | Games | Accuracy | Baseline |
|:------------|:------------|------:|---------:|---------:|
| 92/93–14/15 | 15/16–16/17 |   164 |    0.805 |    0.616 |
| 92/93–16/17 | 17/18–18/19 |   164 |    0.866 |    0.720 |
| 92/93–18/19 | 19/20–20/21 |   138 |    0.833 |    0.551 |
| 92/93–20/21 | 21/22–22/23 |   164 |    0.762 |    0.488 |
| 92/93–22/23 | 23/24–24/25 |   164 |    0.829 |    0.384 |

Expanding-window cross-validation

| Mean_accuracy | SD_accuracy | Mean_baseline |
|--------------:|------------:|--------------:|
|         0.819 |       0.039 |         0.552 |

The mean validation accuracy is 81.9%%, and the standard deviation
across folds is 3.9% percentage points. This lets us examine how
consistently the same model classifies games in later seasons, rather
than relying on one split. Each fold is evaluated using its own training
data and the model does not see its validation outcomes when fitting.
These are unweighted averages across folds.

### Final test: 2025–26

| Model                   | Accuracy |
|:------------------------|---------:|
| Majority class baseline |    0.354 |
| Logistic regression     |    0.890 |

    ## Training games: 2632 
    ## Test games: 82

|      | Loss | Win |
|:-----|-----:|----:|
| Loss |   26 |   3 |
| Win  |    6 |  47 |

Confusion matrix: held-out games

![](images/confusion-matrix-1.png)<!-- -->

The logistic regression correctly classifies 89% of the 82 held-out
games, compared with 35.4% for the training-majority baseline. The model
correctly identifies 47 wins and 26 losses (73/82 total). Since the
model uses statistics measured during each game, these results describe
classification of completed games, not the ability to predict wins
before tipoff.

### Which variables contribute most to success?

To keep the final test season separate, the historical coefficient and
interaction analysis below also uses the training seasons only (1992–93
through 2024–25). Exponentiating coefficients gives odds ratios. To make
them understandable, the table uses a five-percentage-point increase in
shooting efficiency, ten-percentage-point increases in shot share and
free-throw production, and one-unit increases for the other statistics.

| Variable   | Increase | Odds_ratio | P_value   | Adjusted_p |
|:-----------|---------:|-----------:|:----------|:-----------|
| EFG_PCT    |        5 |     5.2188 | 1.140e-92 | 1.140e-91  |
| THREE_RATE |       10 |     0.7144 | 4.485e-06 | 1.345e-05  |
| FT_RATE    |       10 |     2.4142 | 9.771e-33 | 5.862e-32  |
| OREB_48    |        1 |     1.1881 | 6.933e-24 | 3.466e-23  |
| DREB_48    |        1 |     1.3727 | 9.858e-84 | 8.872e-83  |
| AST_48     |        1 |     1.0098 | 5.242e-01 | 5.242e-01  |
| TOV_48     |        1 |     0.8001 | 7.783e-39 | 5.448e-38  |
| STL_48     |        1 |     1.3651 | 3.380e-40 | 2.704e-39  |
| BLK_48     |        1 |     1.1319 | 2.016e-07 | 8.063e-07  |
| HOME       |        1 |     1.6791 | 6.800e-06 | 1.360e-05  |

Adjusted associations with winning

Because variables are measured in different units, we do not rank them
by coefficient size. Instead, removes each predictor separately and
shows how much model fit worsens. A larger likelihood-ratio statistic
means that a variable adds more explanatory information after accounting
for the remaining variables.

|            | Variable   | Importance |
|:-----------|:-----------|-----------:|
| EFG_PCT    | EFG_PCT    |     663.55 |
| DREB_48    | DREB_48    |     562.31 |
| STL_48     | STL_48     |     209.33 |
| TOV_48     | TOV_48     |     201.80 |
| FT_RATE    | FT_RATE    |     164.44 |
| OREB_48    | OREB_48    |     111.97 |
| BLK_48     | BLK_48     |      27.59 |
| THREE_RATE | THREE_RATE |      21.46 |
| HOME       | HOME       |      20.38 |
| AST_48     | AST_48     |       0.41 |

Decrease in model fit when each variable is removed

![](images/variable-importance-1.png)<!-- -->

Effective field goal percentage is the most impactful variable in this
model, followed by defensive rebounds, steals and turnovers. Holding the
other predictors constant, a five-percentage-point increase in effective
field goal percentage is associated with approximately 5.22 times the
odds of winning. Three extra defensive rebounds per 48 minutes
correspond to about 2.59 times the odds, while three extra turnovers
correspond to about 0.51 times the odds. These are changes in odds, not
changes in probability. Assists contribute relatively little additional
information after the other variables are included.

Three-point attempt share has a negative adjusted relationship when
effective shooting efficiency is held constant. That does not imply the
Knicks should shoot fewer three-pointers: shot selection and efficiency
are related, and game situation can affect both. These results are
correlations, not causal estimates.

## **Hypothesis Test: Does the importance of the variables change over time?**

Our second question is whether the relationships between game
performance and winning differ across eras. We compare the previous
logistic regression to another model that allows each of the nine
performance statistics to have a different coefficient in each era.

- H0: The relationships between the performance statistics and winning
  are the same across eras (all interaction coefficients are zero).
- Ha: At least one performance statistic has a different relationship
  with winning across eras.

We use a likelihood-ratio test at a significance level of 0.05. This is
a single joint hypothesis test. Both models use the same observations
and home designation is held constant across eras.

| Resid. Df | Resid. Dev |  Df | Deviance | Pr(\>Chi) |
|----------:|-----------:|----:|---------:|----------:|
|      2619 |   1930.467 |  NA |       NA |        NA |
|      2601 |   1911.241 |  18 |  19.2257 |    0.3781 |

The likelihood-ratio statistic is approximately 19.23 with 18 degrees of
freedom, giving a p-value of approximately 0.378. Since this is above
0.05, we fail to reject the null hypothesis. Although we observed a
change in the Knicks’ playing style, we did not find sufficient evidence
that the relationships between the selected performance statistics and
winning changed across these three eras. This does not prove that the
relationships are equal.

## **Conclusion**

Based on our EDA and regression analysis, the effective field goal
percentage and defensive rebounding stats stand out as the strongest
indicators for predicting the Knicks to win, with steals and turnovers
also providing important explanatory information. Although it seems like
the Knicks have increased their reliance on three-point shooting over
time, our interaction test does not provide sufficient statistical
evidence that the relationships between the selected performance
statistics and winning have changed across our three eras.

Our logistic regression achieved an average cross-validation accuracy of
81.9%, with a standard deviation of 0.039. When evaluated on the testing
season (2025-26), the model correctly classified 89% of games,
outperforming the baseline accuracy of 35.4%. These results demonstrate
that our selected performance statistics are useful in separating wins
from losses across different seasons. However, because the model uses
statistics recorded during games, its purpose is to explain completed
game outcomes rather than predict future games.

A coaching staff could use these findings to prioritize shooting
efficiency, defensive rebounding and possession management when
evaluating team performance. However, our results demonstrate
statistical correlations rather than causal relationships. Other
factors, such as opponent strength, injuries, player lineups and pace of
play, are not accounted for in our model. Additionally, games within the
same season may not be entirely independent, which is a limitation of
our statistical analysis. Future research could incorporate these
factors to develop a better understanding of what impacts the Knicks’
success.
