# Evaluating the Impact of Marketing Campaign (A/B Testing Analysis)

## Project Overview

This project analyzes the effectiveness of a marketing campaign using A/B testing. It compares two groups:

Ad group, users exposed to advertisements

PSA group, users shown public service announcements

The goal is to determine whether ads lead to higher conversion rates and increased revenue.

This project demonstrates practical skills in data analysis, statistical testing, and business decision-making.

## Business Problem

Do ads increase user conversion compared to PSA?

Is the difference statistically significant?

What is the potential revenue impact of running ads?

## Dataset Description

The dataset contains 588,101 user records with the following features:

user id, unique user identifier

test group, ad or psa

converted, whether the user converted (True or False)

total ads, number of ads seen by the user

most ads day, day with highest ad exposure

most ads hour, hour with highest ad exposure

## Tools and Technologies

Python 3

Libraries used: pandas, data manipulation; numpy, numerical operations; matplotlib, visualization; seaborn, visualization; scipy, statistical testing; statsmodels, proportion z-test

## Data Exploration (EDA)

Key steps performed

Checked dataset structure and data types

Cleaned column names for consistency

Examined the distribution of test groups

### Conversion Rate Analysis

Conversion rates by group

Ad group, 2.55%

PSA group, 1.78%

Insight

Users exposed to ads convert more than those in PSA group

Visualization

Bar chart comparing conversion rates across groups
<img width="584" height="455" alt="download (1)" src="https://github.com/user-attachments/assets/6878a972-e503-4f1d-81a9-8b4c57edb9ed" />

Ad group has significantly more users than PSA group

## Hypothesis Testing

### 1. Independent T-Test (Total Ads Viewed)

Hypotheses

H₀: mean ads viewed are equal between groups

H₁: mean ads viewed are different

Result

T-statistic = 0.218

P-value = 0.8274

Decision rule: Reject H₀ if p-value < 0.05, hence do not reject H₀.

Decision: since p-value (0.8274) > 0.05, hence Fail to reject H₀

Conclusion: No significant difference in the number of ads viewed between groups

### 2. Z-Test (Conversion Rate)

Hypotheses

H₀: There is no difference in conversion rates between the ad group and the PSA group.

H₁: There is a difference in conversion rates between the ad group and the PSA group.

Result
Z-statistic = 7.370

P-value = 0.0000

Decision rule: Reject H₀ if p-value < 0.05, hence do not reject H₀.

Decision: Since the p-value(0.0000) < 0.05, H₀ is rejected

Conclusion: Ads significantly increase conversion rates

### 3. Chi-Square Test (Relationship Analysis)

Hypotheses

H₀: There is no relationship between test group and converted

H₁: There is a relationship between test group and converted

Result

Chi-square statistic = 54.01

P-value = 1.9989623063390075e-13 ≈ 0.0000

Decision rule: Reject H₀ if p-value < 0.05, hence do not reject H₀.

Decision: Since p-value(0.0000) < 0.05, Reject H₀

Conclusion: A strong relationship exists between campaign type and conversion

## Revenue Impact Analysis

Assumption: Each conversion generates $5

Estimated result: Revenue increase from ads = $21,714.91

Insight: Ads drive measurable financial impact

## Key Insights

Ads outperform PSA in conversion rate

Statistical tests confirm the difference is significant

User exposure level does not differ significantly between groups

Conversion behavior is strongly influenced by campaign type

Marketing ads generate real revenue gain

## Skills Demonstrated

Exploratory Data Analysis

A/B Testing

Hypothesis Testing

Statistical Modeling

Data Visualization

Business Insight Generation

## Why This Project Matters

This project shows you can

Translate business problems into data questions

Apply statistical tests correctly

Interpret results for decision making

Quantify business impact in revenue terms

Communicate insights clearly

## Conclusion

Ads significantly improve conversion rates compared to PSA campaigns. Statistical evidence supports this finding, and the revenue analysis shows clear financial benefits.

This supports data-driven decision-making in marketing strategy.
