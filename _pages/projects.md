---
layout: single
title: "Projects"
hide_title: true
permalink: /projects/
author_profile: true
---

Turing Test Style Volatility Model
------

A good volatility model should be indistinguishable from real observed vol. To this end, I tested various volatility models ability to fool a classifier into incorrectly classifying their output as real vol.

<figure class="half" style="display: flex; align-items: center; gap: 1em;">
  <a href="/images/auc_by_model.png" style="flex: 1;">
    <img src="/images/auc_by_model.png" alt="AUC of different volatility models"
         style="width: 100%; height: 320px; object-fit: contain;">
  </a>
  <a href="/images/fake_vs_real.png" style="flex: 1;">
    <img src="/images/fake_vs_real.png" alt="Fake Simulated Runs and a Real One"
         style="width: 100%; height: 320px; object-fit: contain;">
  </a>
</figure>


NFL and CFB Strength Ratings
------

Bayesian Model to produce team level strength measures across offence, defence, and special teams.

expected home margin = (mean possessions + home tempo + away tempo) × [(home offense + home defense) − (away offense + away defense) + home-field edge × home indicator] + (home special teams − away special teams)

[NFL and CFB Code](https://github.com/kennyws/Bayesian_football_models)

Image is NFL strengths after Week 6, 2026
![Strength Output with Uncertainties (After Game Week 6)](/images/NFL_strength_output.png){: width="450"}

NBA Copulas
------

Modeling the dependence structure of NBA box score values using Vine Copulas.

[Predicting Joint Distribution of Pts/Asts/Rebs/Threes](https://kennyws.shinyapps.io/nba-copula-app/)

![Copula Output](/images/copula_output.png){: width="450"}

To Foul or Not to Foul?
------

Modelling end game scenarios of NBA games to decide whether a team should foul or not.

[Foul Model Code](https://github.com/kennyws/NBA_fouls)

![Foul Model Output](/images/foul_output.png){: width="450"}

Kelly Shrinkage
------
*Ongoing Personal Project*

Project related to Kelly shrinkage under uncertainty.

[Shrinking bets that pass a screening process](https://kennyws.shinyapps.io/kelly-app/)

Sources of information gain in team strength estimation
------
Working on a project where I estimate the proportion of reduction in error produced by a team's own games and games where that team doesn't participate.


Injury Modeling for the Cleveland Browns
------
*Wharton Sports Analytics and Business Initiative, December 2025 &ndash; April 2026*

Streamlining data feeds relating to player injuries to calculate and predict games missed due to injury, and building NFL player comparisons, in terms of injury profile, for pre-draft college football prospects. Selected as one of six undergraduate/graduate students from Wharton to complete this project.
