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
   

 
