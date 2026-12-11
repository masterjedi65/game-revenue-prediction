# What Makes a Game a Hit? Modeling Revenue from Synthetic Steam-Styled Data
A data science focused project exploring what factors influence how profitable a steam game is.  Using a dataset imported from Kaggle, Python, and machine learning to analyze game characteristics, spot trends, and be able to answer what truly makes a game commercially successful.

## Initial Question
1. What launch-time features are associated with a game's revenue?
2. Can we predict whether a game will be a hit?
3. How do review ratings relate to success and what happens to a model if post-launch info leaks in?

## Hypothesis
1. Peak concurrent players will have a strong correlation with revenue
2. Among many launch features, we can use wishlists and trailer views as a prediciton revenue over the genre, game price, and other feature.
3. Including post-launch review scores (steam positive_pct) will inflate the model's accuracy (data leakage).
   
## Defining Success
True profit longterm isn't available within this dataset, thus success will be measured by lifetime revenue (revenue_musd) and a binary "hit" label (top 20% revenue).  Peak concurrent players, owners, and reviews will be treated as post-launch outcomes, not necessarily as predictors.

## Data Set
[What Makes a Steam Game a Hit? 8,000 games](https://www.kaggle.com/datasets/vedauv/what-makes-a-steam-game-a-hit-8000-games)
Note: Conclusions describe this dataset and not real Steam.

## Status
In progress: data exploration


