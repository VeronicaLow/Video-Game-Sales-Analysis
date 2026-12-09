# Video Game Sales Analysis
Exploratory data analysis of 16,700+ [Video Game Titles' Sales Records](https://www.kaggle.com/datasets/ghassenkhaled/video-games-data/data) (1980-2020) to understand what drives sales across genres, platforms and regions: 16,719 rows × 16 columns covering sales by region,
genre, publisher, critic/user scores and ESRB ratings.

## Lets connect:
[Go to my LinkedIn](https://www.linkedin.com/in/veronica-low-4a4b931bb/)

## About this project

This project takes a raw video game sales dataset through the full analysis
workflow: loading and exploring the data, auditing its quality, cleaning it, and visualising it
to answer business questions.

The scenario I framed it around is a game publisher or studio's strategy team deciding where
to invest. The seven questions are the kind such a team might ask before committing budget:
what sells, how risky it is, which regions and genres to target, and whether reviews matter.

At the end of the project, I reflect on my choices (the limitations) in how I cleaned the data, how they could affect the results and interpretation of it.

## Tools and libraries
Python · Google Colab · pandas · NumPy · matplotlib · seaborn  

## Summary
- **The market is a lottery with a few jackpots.** Median global sales are ~0.17M units
  against a maximum of 82.5M, so a handful of blockbusters account for a disproportionate
  share of sales. This suggests keeping most investment in proven franchises and capping
  budgets on experimental titles.
- **Regions differ.** North America leads on average sales per title in most genres, while
  Role-Playing is the only genre where Japan's average exceeds North America's. Region-specific
  portfolios may be worth considering.
- **Review scores are weak signals of sales** in this analysis, so marketing and brand
  strength likely matter more than review scores alone (with caveats under Limitations).
  
## Business questions
1. What are the top 5 best-selling games globally?
2. How have game releases changed over time?
3. How is global sales success distributed, and what does that mean for investment risk?
4. What is the market composition by ESRB age rating?
5. How do genre sales patterns differ across regions?
6. How do critic and user scores relate to sales?
7. How have genre trends evolved over time?


## How I Approached the Analysis
**1. Data exploration**: Understanding the data, summary statistics, correlation matrix, data quality evaluation.

**2. Data cleaning decisions**
- Dropped 2 rows with missing Name/Genre
- Imputed `Critic_Score` and `User_Score` using genre medians (trade-offs discussed under Limitations)
- Imputed Release_Year using platform mode
- Replaced missing review counts with 0; labelled missing Publisher/Developer "Unknown" and missing ratings "Not_Rated"
- Converted `User_Score` from text (contained "tbd") to numeric
- Kept sales outliers as they reflect genuine blockbuster behaviour

**3. Visualisation, interpretation and recommendations** – 7 charts answering the questions above.

## Key findings and recommendations
### 1. Best-selling games
**Finding:** Wii Sports leads with over 80M units, followed by Grand Theft Auto V and
Super Mario Bros. Mario and GTA franchise titles dominate the top 5. Wii Sports was bundled
with the Nintendo Wii console, which probably helped.
**Recommendation:** Prioritise franchise development and platform partnerships. Non-franchise
titles may do better targeting niche markets than competing head-on with major franchises.
<img width="785" height="640" alt="top5_games" src="https://github.com/user-attachments/assets/4e6e516c-5c3f-4fb4-9206-2ee9fd2cc7dc" />

### 2. Game releases over time
**Finding:** Releases grew through the 1990s and 2000s, peaking around 2008–2009 at over
1,400 titles a year, then declined. The near-zero values after 2016 reflect limited dataset
coverage, not a real collapse. The decline after 2010 may partly reflect the shift to mobile,
which the dataset doesn't cover.
- **Recommendation:** The market appears to have become crowded at its peak, so a selective
release strategy and timing releases around console launches may be worth considering.
<img width="840" height="642" alt="releases_per_year" src="https://github.com/user-attachments/assets/a1500da5-af93-46a3-b675-fea431af20cd" />

### 3. Sales distribution and investment risk
**Finding:** Most titles sold under about 1M units, with a long tail of rare hits.
- **Recommendation:** Concentrate most spend on proven franchises and sequels, and keep smaller
budgets for experimental projects with breakout potential.
<img width="810" height="426" alt="sales_distribution" src="https://github.com/user-attachments/assets/de6dc65c-2b61-4a1a-99ca-86efd1e42d21" />

### 4. Age rating composition
**Finding:** 40.5% of titles have no rating recorded. Of the titles that do, E (Everyone) is the
largest group (23.9% of all titles), followed by T (17.7%), M (9.3%) and E10+ (8.5%).
- **Recommendation:** Family-friendly (E) titles are the largest segment by title count, so
competition there may be heavy. Teen-rated games are a smaller segment that may be worth
exploring. This is based on title counts, not sales.
<img width="761" height="636" alt="esrb_ratings" src="https://github.com/user-attachments/assets/a66b8abd-c8b9-4ff8-8d12-7d264ad49a92" />

### 5. Regional and genre patterns
**Finding:** North America leads in average sales per title for most genres, especially Platform
(~0.5M) and Shooter (~0.45M). Role-Playing is the only genre where Japan's average sales per
title exceed North America's. Averages can be inflated by a few blockbusters, so these results
need confirming with medians.
- **Recommendation:** Build region-specific portfolios, with Role-Playing for Japan and
Platform/Shooter for Western markets, and tailor marketing to each region.
<img width="837" height="516" alt="genre_regions" src="https://github.com/user-attachments/assets/fe0a9a23-fadb-471b-a92a-f89449810d5c" />

### 6. Review scores and sales
**Finding:** Critic and user scores are moderately correlated with each other (r = 0.47) but
only weakly with global sales (critic r ≈ 0.2, user r ≈ 0.06). On real scores only (from initial
exploration), the critic–sales correlation was 0.25. These results include imputed scores, so
treat them as indicative.
- **Recommendation:** Use critic scores for quality validation rather than sales prediction, and
put budget into marketing, brand and release timing. This doesn't prove reviews don't affect
sales, only that the association is weak in this data.
<img width="647" height="542" alt="score_correlation" src="https://github.com/user-attachments/assets/485ae7c0-d940-45c9-8d71-e4e1485531f5" />

### 7. Genre trends over time
**Finding:** Action is the most frequently released genre, peaking around 2008–2009. Sports shows
spikes around 2002 and 2008. All top genres decline after 2010–2011, and counts near zero after
2016 reflect limited dataset coverage.
- **Recommendation:** Release counts don't show profitability. Action and Shooter are the most
frequently released genres, and Q5 suggests Shooter performs well per title in the West, but this
would need confirming with sales data.
<img width="822" height="630" alt="genre_trends" src="https://github.com/user-attachments/assets/9b95fc79-f942-4891-b9f7-d4844ed7803c" />

## Limitations of my approach
There are limitations that come from the choices I made during data cleaning, and they affect how the findings can be interpreted and trusted. 

**Imputation**
- **Review scores were imputed with genre medians to preserve the sample size.** This gives
  many titles identical scores, which reduces variance and likely weakens the measured
  correlations in Q6. The real-scores-only critic–sales correlation from my initial exploration was r = 0.25, versus r ≈ 0.2 after imputation.
- **Release_Year was imputed with the platform mode** (269 titles). I made this decision to simplify an assumption that a game was released in the most common year for its platform. So missing years all land on one year and may create small artificial peaks in the release-count charts (Q2, Q7)
-  **Filling missing review counts with 0.** I treated "missing" as "no reviews", but it could also
  mean the data wasn't collected. This also means imputed scores sit alongside a count of 0, so
  scores and counts shouldn't be analysed together.
- **Labelling missing ESRB ratings "Not_Rated".** This merges "no rating recorded" with
  "not rated", and it makes up 40.5% of the Q4 pie chart. I can't tell from the data why they are missing.
- **Keeping sales outliers.** I kept them because they represent genuine blockbusters, but they
  strongly influence the means, standard deviations and Pearson correlations I report.

**Interpretation**
- **Units sold, not revenue or profit.** Recommendations about "investment" are inferences
  from sales volume and don't account for development costs or pricing.
- **Averages are skewed by blockbusters.** The regional genre averages in Q5 can be inflated by
  a few huge titles (e.g. Mario), so they should be confirmed using medians.
  - **No statistical testing.** I described differences between regions, genres and years
  visually and with correlations, but did not test whether they are statistically significant.
