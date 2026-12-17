# 🎮 Video Game Sales Analysis

**What makes a video game commercially successful? Do highly rated games actually sell more? And do players in different regions prefer different genres?**

This project explores [16,719 video game sales records from 1980–2020](https://www.kaggle.com/datasets/ghassenkhaled/video-games-data/data) to investigate the patterns behind commercial success. Using Python, I cleaned and analysed the dataset, explored seven business questions and developed recommendations from the findings.

Rather than just looking at which games sold the most, I wanted to understand the broader market: how sales are distributed, where regional preferences differ, and whether review scores can tell us anything about commercial performance.

### 📊 Explore the full analysis

The project is documented in two reports, covering the process from initial data exploration through to business recommendations.

| Report | What you'll find |
|---|---|
| **Part 1: Data Exploration & Quality Evaluation** | Dataset structure, summary statistics, correlations and data quality assessment. |
| **Part 2: Data Analysis & Business Recommendations** | Data cleaning, seven business questions, visualisations, findings and recommendations. |

## Tools and libraries
Python · Google Colab · pandas · NumPy · matplotlib · seaborn  

## Lets connect:
[Go to my LinkedIn](https://www.linkedin.com/in/veronica-low-4a4b931bb/)

## 🔍 What did the data reveal?

A few findings stood out from the analysis:
- **Commercial success is heavily concentrated among a small number of games.:** Median global sales were approximately 170,000 units, compared with 82.5 million for the best-selling title.
- **Regional preferences exist:**  North America led average sales per title in most genres, while Role-Playing games were the exception, performing better in Japan. 
- **Good reviews don't necessarily mean high sales:** Critic scores had a weak positive correlation with global sales (r ≈ 0.20), while user scores showed an almost negligible relationship (r ≈ 0.06).
- **The market is highly competitive.** Annual game releases peaked at over 1,400 titles around 2008–2009, highlighting the growth and increasing volume of the console market during that period.

These findings raise interesting questions about portfolio strategy, regional targeting and how publishers should evaluate a game's commercial potential.

## ⚙️ How I Approached the Analysis
**1. Data exploration and quality assessment**

- Loaded and examined the dataset using pandas.
- Reviewed data types, summary statistics, distributions and correlations.
- Identified missing values, inconsistent data types and potential outliers.
- Evaluated how these issues could affect subsequent analysis.

**2. Data cleaning and preparation**

- Removed two records with missing game names or genres.
- Imputed missing critic and user scores using genre-level medians.
- Imputed missing release years using the most common release year for each platform.
- Converted user scores to numeric values and handled "tbd" entries.
- Addressed missing categorical values and review counts.
- Retained genuine sales outliers to preserve the representation of blockbuster titles.

**3. Exploratory analysis and visualisation**

- Developed seven business questions to guide the investigation.
- Used pandas and NumPy to aggregate, compare and examine sales patterns.
- Created visualisations using Matplotlib and Seaborn.
- Interpreted findings and developed recommendations based on the available evidence.

## 💡 Questions I investigated

I approached the dataset from the perspective of a game publisher or studio evaluating its portfolio and future investment decisions.

### 1. What are the top 5 best-selling games globally?

Wii Sports leads with over 80 million units sold, followed by major franchise titles such as Grand Theft Auto V and Super Mario Bros.

Established franchises and platform partnerships may offer advantages that new titles cannot easily replicate.

**Business takeaway:** The top sellers are mostly established franchises, and Wii Sports' lead was probably helped by being bundled with the Wii. Five titles can't show that franchises outperform in general.

<img width="785" height="640" alt="top5_games" src="https://github.com/user-attachments/assets/4e6e516c-5c3f-4fb4-9206-2ee9fd2cc7dc" />

### 2. How has the number of game releases changed over time?
Annual releases increased throughout the 1990s and 2000s, peaking at over 1,400 titles around 2008–2009.

The decline after 2010 may reflect changes in the gaming market, including the growth of mobile gaming, which is not covered by this dataset. The near-zero figures after 2016 are primarily a data coverage limitation.

**Business takeaway:** Releases peaked at over 1,400 titles a year around 2008–2009. The later fall is partly a coverage gap (near zero after 2016) and the dataset excludes mobile, so it doesn't show the market shrinking. Release counts say nothing about sales, so there's no recommendation from this alone.

<img width="840" height="642" alt="releases_per_year" src="https://github.com/user-attachments/assets/a1500da5-af93-46a3-b675-fea431af20cd" />

### 3. How is commercial success distributed?
Global sales are heavily right-skewed. Most titles sold fewer than 1 million units, while a small number of blockbusters achieved exceptionally high sales.

This highlights the uncertainty involved in game development and the uneven distribution of commercial success.

**Recommendation:** Plan budgets around a typical title (median about 170,000 units) rather than the average, and treat blockbuster sales as upside, not the base case..

<img width="810" height="426" alt="sales_distribution" src="https://github.com/user-attachments/assets/de6dc65c-2b61-4a1a-99ca-86efd1e42d21" />

### 4. What is the market composition by ESRB age rating?

40.5% of titles had no rating recorded. Among all titles, E-rated games represented the largest recorded rating category (23.9%), followed by T (17.7%), M (9.3%) and E10+ (8.5%).

**Business takeaway:** E-rated is the largest recorded category (23.9% of titles), but 40.5% of titles have no rating and these figures count titles, not sales, so they can't tell a publisher which rating to target.

<img width="761" height="636" alt="esrb_ratings" src="https://github.com/user-attachments/assets/a66b8abd-c8b9-4ff8-8d12-7d264ad49a92" />

### 5. How do genre sales patterns differ across regions?

North America leads in average sales per title for most genres, especially Platform
(~0.5M) and Shooter (~0.45M). Role-Playing is the only genre where Japan's average sales per
title exceed North America's.

**Recommendation:** Prioritise Role-Playing titles for Japan and Platform/Shooter titles for North America. Median sales would be useful for confirming whether these patterns extend beyond a few blockbuster titles.

<img width="837" height="516" alt="genre_regions" src="https://github.com/user-attachments/assets/fe0a9a23-fadb-471b-a92a-f89449810d5c" />

### 6. Do critic and user reviews predict commercial success?

Critic and user scores were moderately correlated with each other (r = 0.47), but their relationships with global sales were weak:

- Critic scores: r ≈ 0.20
- User scores: r ≈ 0.06

This suggests that review scores alone may not be reliable indicators of sales performance.

**Recommendation:** Use review scores as a quality check, not a sales forecast. The link to sales is weak (critic r ≈ 0.20, user r ≈ 0.06), and imputed scores likely understate it (r = 0.25 on real scores only from the initial data evaluation).

<img width="647" height="542" alt="score_correlation" src="https://github.com/user-attachments/assets/485ae7c0-d940-45c9-8d71-e4e1485531f5" />

### 7. How have genre release trends evolved over time?

Action games consistently accounted for the largest number of releases, while Sports, Role-Playing and Shooter games also experienced notable growth during the 2000s. All top genres decline after 2010–2011, and counts near zero after 2016 reflect limited dataset coverage.

**Business takeaway:** Action is the most-released genre, but release counts don't show profitability, so they can't say which genre to invest in. Comparing them with average sales per title (Q5) would be the next step.

<img width="822" height="630" alt="genre_trends" src="https://github.com/user-attachments/assets/9b95fc79-f942-4891-b9f7-d4844ed7803c" />

## ⚠️ Limitations & considerations

Data cleaning involved several decisions that affect how the results should be interpreted.

| Limitation | Potential impact |
|---|---|
| Missing review scores | Genre-median imputation reduces variation and may affect correlation results. |
| Missing release years | Platform-mode imputation may create artificial peaks in annual release counts. |
| Missing review counts | Replacing missing values with zero assumes no reviews were recorded, which may not always be true. |
| Missing ESRB ratings | Labelling missing ratings as "Not_Rated" does not distinguish unrated titles from unrecorded information. |
| Sales outliers | Genuine blockbuster titles strongly influence averages and correlations. |
| Incomplete coverage | Limited records after 2016 and the absence of mobile games restrict conclusions about more recent market trends. |

**An important consideration:** The analysis is descriptive. Correlations and observed differences do not establish causation, and the dataset measures units sold rather than revenue or profitability.

For a more detailed discussion of the cleaning decisions, their potential impact and the interpretation of each finding, see the uploaded full reports!
