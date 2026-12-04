# Marketing Channel Performance Analysis

## 📌 Business Scenario 
A company spends across multiple marketing channels. It lets people open a free account, and some of 
them upgrade to Gold, a paid subscription. Over the first half of 2025, the team spent money on search 
ads, social ads, display ads and finance blogs. The CMO is setting the budget for the second half and 
wants to know which campaigns are actually worth the money. Inspect the campaign’s performance and 
analyse how the budget should be spent in the second half. 

## Dataset Overview
- ad_spend.csv:
  - 1,046 records.
  - Grain:  row represents daily results for each paid campaign for 6 months, January to June 2025.
  - After cleaning:       
          | Rows | Columns |
          | --- | --- |
          | 1,039 | 7 |

- signups.csv:
  - 18,840 users.
  - One row per new user who signed up between Jan-June 2025.
  - After Cleaning:
          | Rows | Columns |
          | --- | --- |
          | 18,840 | 9 |

- Date Range: 1 January, 2025 – 30 June, 2025

## Data Cleaning & Preparation
- ad_spend has 7 duplicate records which were removed, leaving 1039 records.
- Cleaned channel names and standardized by removing underscores and inconsistent cases.
- Fixed datatypes
- Created `channel_key` column for both tables to join tables reliably.
- Verified that campaign names in ad_spend match those in signups table.
- Created helper column `is_paying` to flag subscribers.
- Empty campaigns belong to organic or referral users. Empty payment dates indicate free users, missing campaigns are replaced with none.
- A paying subscriber has a nonempty subscription_start_date.
- Organic/referral acquisition costs are unavailable, so their CPA and ROAS are not estimated.

## Exploratory Data Analysis
- Nearly 88% of the people signuped have not subscribed.
   
| Plan | Distribution |
|----|----|
|(no plan / free) | 16,585  (88.0%) |
|monthly  | 1,602  (8.5%) |
|annual   |  653  (3.5%) |

-  Overall conversion: 2,255 paying / 18,840 total = 12.0%
-  `subscription_start_date` and `plan` have 88% missing values indicating the 88% free users.
-  2,255 users have revenue > 0.
-  653 users have annual plans, 1602 users have monthly plans.
-  22.3% people convert on the same day of signup, 87.7% people convert within 7 days, the average days taken to convert is 3.3 days (~3 days).
   
## Metrics 
| Metric | Formula |
| --- | --- |
| CTR | clicks / impressions |
| CPC | spend / clicks |
| CPA (cost per signup) | spend / signups |
| CPP (cost per paying subscriber) | spend / paying subscribers |
| Signup-to-paying conversion | paying subscribers / signups |
| 90-day ROAS | first-90-day revenue / spend |
 
## Campaign performance

| Campaign | Spend | Signups | Paying | CPA | CPP | ROAS | Conversion |
| --- | --- | --- | --- | --- | --- | --- | --- |
| brand_search | $10,196.99 | 2,177 | 465 | $4.68 | $21.93 | 1.91x | 21.36% |
| retargeting | $12,987.22 | 2,465 | 418 | $5.27 | $31.07 | 1.34x | 16.96% |
| generic_search | $35,939.18 | 2,008 | 432 | $17.90 | $83.19 | 0.47x | 21.51% |
| finance_blogs | $15,392.44 | 864 | 162 | $17.82 | $95.02 | 0.41x | 18.75% |
| prospecting_video | $33,915.73 | 6,484 | 213 | $5.23 | $159.23 | 0.26x | 3.29% |
| display_network | $16,454.66 | 268 | 8 | $61.40 | $2,056.83 | 0.03x | 2.99% |

| Campaign | Impressions | Clicks | CTR | CPC |
| --- | --- | --- | --- | --- |
| brand_search | 267,763 | 12,089 | 4.51% | $0.84 |
| retargeting | 1,084,880 | 17,245 | 1.59% | $0.75 |
| generic_search | 898,188 | 22,153 | 2.47% | $1.62 |
| finance_blogs | 706,611 | 7,752 | 1.10% | $1.99 |
| prospecting_video | 5,662,300 | 68,085 | 1.20% | $0.50 |
| display_network | 6,605,031 | 7,844 | 0.12% | $2.10 |

Paid campaigns generated **14,266 signups**, **1,698 paying subscribers**, and **$69,443.91 in 90-day revenue** on $124,886.22 spend: approximately **0.56x aggregate ROAS**. 
Only brand search and retargeting have 90-day revenue above their ad spend.

[Campaign Performance Table](Tables/2_campaign_spend_&_signups_combined.csv) \
[Ad Metrics](Tables/1_campaign_ad_metrics.csv)

## Paid channel performance

| Channel | Spend | Signups | Paying | CPA | CPP | ROAS | Conversion |
| --- | --- | --- | --- | --- | --- | --- | --- |
| paid_search | $46,136.17 | 4,185 | 897 | $11.02 | $51.43 | 0.79x | 21.43% |
| paid_social | $46,902.95 | 8,949 | 631 | $5.24 | $74.33 | 0.56x | 7.05% |
| affiliate | $15,392.44 | 864 | 162 | $17.82 | $95.02 | 0.41x | 18.75% |
| display | $16,454.66 | 268 | 8 | $61.40 | $2,056.83 | 0.03x | 2.99% |

[Paid Channel Comparision](Tables/4_paid_channel_metrics.csv)

paid_search leads at the channel level conversion rate, but its aggregate ROAS remains below 
1 because generic search consumes much more budget than brand search. paid_social has 
highest spent conversion rate is second worst. It has strong converting retargeting with low
converting prospecting video. Optimize allocation within channels at campaign level to avoid 
such differences.

## Paid versus unpaid signups

| Source | Signups | Paying | Conversion | 90-day revenue/user |
| --- | --- | --- | --- | --- |
| referral | 1,063 | 212 | 19.94% | $8.91 |
| paid | 14,266 | 1,698 | 11.90% | $4.87 |
| organic | 3,511 | 345 | 9.83% | $4.12 |

[Paid vs. Channel](Tables/5_channel_type_comparison.csv)

- Referral has least signups but converts 1.68 times the paid rate and generates the highest revenue per signup. 
- Referrals do outperform overall paid traffic, but the paid_search campaign converts better than 
referrals (21.43%), 1.07 times better.  
- Since the amount spent on referrals is not provided, it cannot be established whether referrals 
have a better CPA or ROAS.

## Monthly Performance 

![Monthly Ad Spend by Campaign ](Figures/5_monthly_spend_trend.png)
![Monthly CPA Trend by Campaign](Figures/6_monthly_cpa_trend.png)

- Brand search: Monthly CPA ranges from $4.36 to $5.00; monthly ROAS ranges from 1.74x to 
2.02x. It remains above 1x in every month.
- Retargeting: Monthly ROAS remains above 1x, but falls from 1.41x in January to 1.20x in 
June. June CPA rises to $5.69 from $4.97 in May. Before increasing spend in next half, monitor 
the campaign.
- Generic search: CPA rises from $17.50 in January to $18.88 in June, with a $19.83 peak in 
May. ROAS is below 1x every month. ROAS is lowest in May (0.36x).
- Prospecting video: CPA improves from $5.44 to $4.99, while CPP improves from $226.51 to 
$148.14. June ROAS is still only 0.29x, so cheaper signups alone do not justify scaling.
- Finance blogs: Monthly ROAS ranges from 0.35x to 0.50x, below ad-spend recovery 
throughout the period. CPA ranges from $6.14 to $19.4.
- Display: The last recorded ad date is May 14, 2025; there are no June ad records. Its May spend 
reflects a partial month. The data show cessation, but do not establish why it stopped. March 
and May have no paying subscribers, so CPP is undefined. Conversion rate and ROAS are 0 in 
March and May months.

[Monthly Trends](Tables/8_monthly_trends.csv)

## Campaign Rank

| Campaign | CPA rank | CPP rank | ROAS rank | CTR rank | CPC rank |
| --- | --- | --- | --- | --- | --- |
| brand_search | 1 | 1 | 1 | 1 | 3 |
| retargeting | 3 | 2 | 2 | 3 | 2 |
| generic_search | 5 | 3 | 3 | 2 | 4 |
| finance_blogs | 4 | 4 | 4 | 5 | 5 |
| prospecting_video | 2 | 5 | 5 | 4 | 1 |
| display_network | 6 | 6 | 6 | 6 | 6 |

![CPA and CPP Performance](Figures/2_cpa_vs_cpp.png)

- 90-Day ROAS can be used as primary metric, supported by CPP and Signup-to-paying 
conversion.  
- ROAS compares revenue with spend, CPP figures out how efficiently each campaign attracts 
users to subscribe. CTR and CPC summarizes ad engagement.  
- The cheapest campaign is brand search for both CPA and CPP.  
- prospecting video is second by CPA but fifth by CPP, while retargeting moves from third by 
CPA to second by CPP.
- Reducing CPA would may prioritize cheap signups, attract more free users but can not guarantee 
better subscriber quality. 
- The goal should not be only to acquire the cheapest signups, but to acquire valuable subscribers 
who convert to paid plans, stay longer, and generate sustainable revenue. Therefore, CPA should 
be evaluated alongside CPP, ROAS, paid conversion and customer lifetime value (Lifetime 
value could not be obtained from the current dataset). 

## Budget Allocation

We assume that the recommended budget for H2 2025 (July–December) is $124,886.22, equal to the 
marketing spend from H1 2025 (January–June). \
The main objective is to use the existing budget more effectively by giving a larger share to campaigns that have shown better returns, while keeping some budget available for testing and improvement. This approach aims to improve marketing efficiency without increasing the overall spend. \
The allocation follows this formula: \
`Campaign Allocation = 5% + 70% × (Campaign ROAS / Total Campaign ROAS)` 
  - 5% equal allocation per campaign: Each of the six campaigns receives a minimum 5% share. This provides a small budget for testing and allows campaigns to improve, even if their past 
performance was weaker. 
  - 70% performance-based allocation: The remaining 70% is distributed based on historical 
ROAS. Campaigns with higher ROAS receive a larger share of this budget.

![Campaign Budget Allocation](Figures/9_budget_allocation.png)

| Campaign | H1 actual | H2 allocation | H2 budget | ROAS |
| --- | --- | --- | --- | --- |
| brand_search | 8.17% | 35.22% | $43,983.20 | 1.91x |
| retargeting | 10.40% | 26.22% | $32,742.04 | 1.34x |
| generic_search | 28.78% | 12.46% | $15,560.80 | 0.47x |
| finance_blogs | 12.33% | 11.49% | $14,354.93 | 0.41x |
| prospecting_video | 27.16% | 9.09% | $11,352.46 | 0.26x |
| display_network | 13.18% | 5.52% | $6,892.80 | 0.03x |

Channel split:

| Channel | H1 Share | H2 allocation | H2 budget |
| --- | --- | --- | --- |
| affiliate | 12.32% | 11.49% | $14,354.93 |
| display | 13.17% | 5.51% | $6,892.79 |
| paid_search | 36.94% | 47.67% | $59,543.99 |
| paid_social |37.55% | 35.30% | $44,094.49 |

- Brand Search: Its budget share increases from 8.17% to 35.22% as it has good ROAS. But 
release funds gradually and test its incrementality because brand demand is finite.
- Retargeting: Its allocation increases from 10.40% to 26.22%. It has shown good ROAS, but is 
limited by audience size and frequency. Monitor the weaker performance in June. 
- Generic Search: Its share decreases from 28.78% to 12.46%. Since this campaign used a large 
portion of the H1 budget, the focus should be on improving efficiency through better keyword 
selection, bidding, and landing pages. 
- Finance Blogs: Its allocation changes slightly from 12.33% to 11.49%. Before increasing 
investment, better rates should be negotiated where possible. 
- Prospecting Video: Its allocation decreases from 27.16% to 9.09%. Reduce broad spending 
and test audience groups for conversions and ROAS. 
- Display Network: Its allocation decreases from 13.18% to 5.52%. The existing campaign will 
remain paused. This allocation is only a reserve for a redesigned test and should be used only 
when there is a clear test plan and a measurable success target.

The largest share goes to paid search (47.68%), followed by paid social (35.31%). Affiliate receives 11.49%, while display receives the remaining 5.52%. \
The allocated budget should be treated as a spending plan rather than a target that must be fully used. \
The H2 budget plan focuses on improving the use of the existing marketing budget rather than 
increasing total spending. It gives more importance to campaigns with stronger historical ROAS while keeping a small share for testing and improvement. 

## Recommendations 

- Not all signups can be directly attributed to advertising. Brand Search may capture users who 
already know the brand and would have signed up without seeing an ad. Therefore, reported 
signups and ROAS may not show the actual impact of each campaign. Before committing to 
the full budget increase, holdout tests should be conducted to measure how many additional 
signups are actually generated by advertising. 
- Historical average ROAS will not necessarily hold at higher spend. Increase budgets in stages; 
inspect marginal CPA, CPP, and ROAS. 
- Retargeting needs an eligible audience, potentially supplied by prospecting. Preserve controlled 
acquisition tests and monitor audience size and their frequency. 
- 90-day revenue does not emphasise lifetime value. Confirm all cohorts have complete 
observation windows, and compare mature cohorts before acting on recent performance. 
- ROAS excludes product, servicing, incentive, and other costs. Add contribution margins and a 
business-specific hurdle before calling a campaign profitable. 
- H1 market conditions may differ in H2. Review allocations monthly and keep exploration funds 
available. 
- Display has only eight paying users, its results are noisy. Any restart should be a capped 
experiment with predefined stop rules.
