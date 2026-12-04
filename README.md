# Marketing Channel Performance Analysis

## 📌 Business Scenario 
A company spends across multiple marketing channels. It lets people open a free account, and some of 
them upgrade to Gold, a paid subscription. Over the first half of 2025, the team spent money on search 
ads, social ads, display ads and finance blogs. The CMO is setting the budget for the second half and 
wants to know which channels are actually worth the money. Inspect the campaign’s performance and 
analyse how the budget should be spent in the second half. 

## Dataset Overview
- ad_spend.csv:
  - 1,046 records.
  - Grain:  row represents daily results for each paid campaign for 6 months, January to June 2025.
      
    | Rows | Columns |
    | --- | --- |
    | 1,039 | 7 |

- signups.csv:
  - 18,840 users.
  - One row per new user who signed up between Jan-June 2025.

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

[campaign_performance table](Tables/campaign_full_metrics.csv), [ad metrics](outputs/tables/campaign_ad_metrics.csv).

## Paid channel performance

| Channel | Spend | Signups | Paying | CPA | CPP | ROAS | Conversion |
| --- | --- | --- | --- | --- | --- | --- | --- |
| paid_search | $46,136.17 | 4,185 | 897 | $11.02 | $51.43 | 0.79x | 21.43% |
| paid_social | $46,902.95 | 8,949 | 631 | $5.24 | $74.33 | 0.56x | 7.05% |
| affiliate | $15,392.44 | 864 | 162 | $17.82 | $95.02 | 0.41x | 18.75% |
| display | $16,454.66 | 268 | 8 | $61.40 | $2,056.83 | 0.03x | 2.99% |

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

- Referral has least signups but converts 1.68 times the paid rate and generates the highest revenue per signup. 
- Referrals do outperform overall paid traffic, but the paid_search campaign converts better than 
referrals (21.43%), 1.07 times better.  
- Since the amount spent on referrals is not provided, it cannot be established whether referrals 
have a better CPA or ROAS.

## Monthly Performance 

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

![Monthly Ad Spend by Campaign ](Figures/5_monthly_spend_trend.png)
![Monthly CPA Trend by Campaign](Figures/6_monthly_cpa_trend.png)
