# Marketing A/B Testing: Ads vs. PSA

## Project overview

An ad campaign can reach more people without being more effective. To measure whether showing the ad actually lifts conversion, this project compares users assigned to see the ad with users assigned to see a public service announcement (PSA). It then asks a separate question within the ad group: does conversion vary by the weekday on which a user saw the most ads?

The project starts with a single user-level SQL table, `marketing_ab`. Each test has its own SQL preparation query: the first produces two group-level counts for the z-test; the second produces seven weekday rows for the chi-square test. The tests run on those aggregates, not on ad impressions or rounded percentages.

### Objectives

* Measure the absolute and relative conversion lift of the ad versus the PSA control, and quantify uncertainty around that lift.
* Test whether peak exposure weekday and conversion are associated within the ad group.
* Separate evidence that can inform a campaign decision from patterns that need a follow-up experiment.

### Analysis workflow

```mermaid
flowchart TD
    A["Main SQL table: marketing_ab"] --> B["Count users and converters by ad / PSA group"]
    A --> C["Filter to ad group and count users by peak weekday"]
    B --> D["Two-proportion z-test: estimate campaign lift"]
    C --> E["7 × 2 chi-square test: check weekday association"]
    D --> F["Evaluate campaign lift against costs"]
    E --> G["Design a randomized scheduling follow-up"]
```

## Data and experiment design

The project uses the [Kaggle Marketing A/B Testing dataset](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing). The experiment compares the `ad` treatment with the `psa` control. The documented dataset contains 588,101 users, with roughly 96% in `ad` and 4% in `psa`.

| Column in `marketing_ab` | How it is used |
| --- | --- |
| `user id` | Unique user identifier and unit of analysis |
| `test group` | `ad` for treatment or `psa` for control |
| `converted` | Whether the user converted |
| `total ads` | Exposure count, used in the exploratory impression summary only |
| `most ads day` | Weekday on which the user saw the most ads; used for the chi-square test |
| `most ads hour` | Peak exposure hour; not tested in this README |

Before reproducing the analysis, check that each user appears once, outcomes are non-null, group labels are valid, and peak day has seven valid categories. The primary metric is `converted users / total users`. Both completed tests use `α = 0.02`.

## Test 1 — Two-proportion z-test: Ad vs. PSA conversion

### Business question and hypotheses

Does the probability of conversion differ between users who were shown the ad and users who were shown the PSA? The outcome is binary and the groups contain different users, so a two-proportion z-test compares their conversion rates.

* `H₀`: The ad and PSA user conversion rates are equal.
* `H₁`: The rates differ. The test is two-sided, so it can detect either an increase or a decrease.

### Step 1 — Explore impression volume in SQL

This exploratory query sums impressions from users who converted and divides by all impressions in the group. It shows the share of impressions attributable to converters. It does **not** measure user conversion rate or identify which impression caused a conversion.

```sql
with ad_psa_testgroup_converted as
(
select "test group", sum("total ads") as total_ads_converted
from marketing_ab ma
where "test group" in ('ad', 'psa') and converted = 'true'
group by "test group"
),
ad_psa_testgroup_totalusers as
(
select "test group", sum("total ads") as total_ads
from marketing_ab ma
where "test group" in ('ad', 'psa')
group by "test group"
),
final_table as
(
select aptc."test group", aptc.total_ads_converted, aptt.total_ads
from ad_psa_testgroup_converted aptc
inner join ad_psa_testgroup_totalusers aptt
on aptc."test group"  = aptt."test group"
)
select "test group",
   total_ads_converted,
   total_ads,
   ROUND(
       total_ads_converted * 100.0 / NULLIF(total_ads, 0),
       2
   ) AS conversion_percentage
FROM final_table;
```

##### Output:
<img width="975" height="203" alt="image" src="https://github.com/user-attachments/assets/42ae35aa-f691-42c0-8c79-2b270e627008" />


### Step 2 — Prepare user-level inputs from `marketing_ab`

Count distinct users in each group, count distinct converted users separately, and join the two summaries on `test group`. These counts—not the impression totals from Step 1—are the inputs to the z-test.

```sql
with ad_psa_testgroup_converted as
(
select "test group", count(distinct "user id") as total_users_converted
from marketing_ab ma
where "test group" in ('ad', 'psa') and converted = 'true'
group by "test group"
),
ad_psa_testgroup_totalusers as
(
select "test group", count(distinct "user id") as total_users
from marketing_ab ma
where "test group" in ('ad', 'psa')
group by "test group"
),
final_table as
(
select aptc."test group", aptc.total_users_converted, aptt.total_users
from ad_psa_testgroup_converted aptc
inner join ad_psa_testgroup_totalusers aptt
on aptc."test group"  = aptt."test group"
)
select "test group",
   total_users_converted,
   total_users,
   ROUND(
       total_users_converted * 100.0 / NULLIF(total_users, 0),
       2
   ) AS conversion_percentage
FROM final_table;
```

| Group | Users | Converted users | User conversion rate |
| --- | ---: | ---: | ---: |
| Ad (treatment) | 564,577 | 14,423 | 2.55% |
| PSA (control) | 23,524 | 420 | 1.79% |
| Total | 588,101 | 14,843 | 2.52% |

### Step 3 — Calculate the z-test and confidence interval

1. **Calculate the rates and lift.** Divide converted users by users in each group. Using unrounded rates, `p_ad − p_psa = 0.007692`, or **+0.77 percentage points**. Relative lift is `(p_ad − p_psa) / p_psa = 43.1%`.
2. **Pool the rates under the null.** The null assumes a common conversion rate: `p_pool = (14,423 + 420) / (564,577 + 23,524) = 0.025239`.
3. **Calculate the pooled standard error.** `SE = sqrt(p_pool × (1 − p_pool) × (1/n_ad + 1/n_psa)) ≈ 0.001044`.
4. **Calculate the test statistic and p-value.** `z = (p_ad − p_psa) / SE = 7.37`. The two-sided p-value is `1.71 × 10⁻¹³`; the critical z-values at `α = 0.02` are `±2.326`.
5. **Estimate uncertainty.** Use the groups’ separate rates for the unpooled standard error: `SE_CI = sqrt(p_ad × (1 − p_ad)/n_ad + p_psa × (1 − p_psa)/n_psa)`. The interval is `(p_ad − p_psa) ± 2.326 × SE_CI`, giving a **98% confidence interval of +0.56 to +0.98 percentage points**.

### Decision and interpretation

Reject `H₀`. The ad group converted at a higher rate than the PSA group. Applying the estimated lift to the ad-group population gives about **4,343 incremental conversions** relative to the PSA baseline. The randomized comparison supports interpreting the lift as an effect of ad assignment, assuming assignment and measurement were valid. It does not show whether the campaign was profitable.

## Test 2 — Chi-square test: Conversion by peak exposure weekday

### Business question and hypotheses

Among users assigned to the ad group, is conversion associated with the weekday on which they saw the most ads? Peak exposure day is neither the day a user converted nor a randomly assigned schedule.

* `H₀`: Peak exposure weekday and conversion are independent.
* `H₁`: At least one peak-day segment has a different conversion rate.

### Step 1 — Prepare weekday counts from `marketing_ab`

Filter to the `ad` group before aggregating. Count distinct users and converters for each value of `most ads day`, then subtract converted users from total users to get non-converted users. The two count columns form the observed 7 × 2 contingency table.

```sql
with peakday_total_users_ad as
(
select "test group" as "test_group", "most ads day", count(distinct "user id") as total_users from
marketing_ab ma
where "test group" = 'ad'
group by 1,2
),
peakday_converted_users_ad as
(
select "test group" as "test_group", "most ads day", count(distinct "user id") as converted_users from
marketing_ab ma
where "test group" = 'ad' and converted = 'true'
group by 1,2
),
joined_data as
(
select ptu."test_group", ptu."most ads day", ptu.total_users, pcu.converted_users,
ROUND(
    (pcu.converted_users::numeric / ptu.total_users)*100,
    2
) AS conversion_pct from peakday_total_users_ad ptu inner join peakday_converted_users_ad pcu
on ptu."most ads day" = pcu."most ads day"
)
select * from joined_data
```

###### Output
<img width="975" height="329" alt="image" src="https://github.com/user-attachments/assets/68181ec7-c949-4f92-a644-14f713d6cc3f" />


| Peak exposure weekday | Users | Converted | Not converted | Conversion rate |
| --- | ---: | ---: | ---: | ---: |
| Monday | 83,571 | 2,778 | 80,793 | 3.32% |
| Tuesday | 74,572 | 2,270 | 72,302 | 3.04% |
| Wednesday | 77,418 | 1,963 | 75,455 | 2.54% |
| Thursday | 79,077 | 1,711 | 77,366 | 2.16% |
| Friday | 88,805 | 1,995 | 86,810 | 2.25% |
| Saturday | 78,802 | 1,679 | 77,123 | 2.13% |
| Sunday | 82,332 | 2,027 | 80,305 | 2.46% |
| Total | 564,577 | 14,423 | 550,154 | 2.55% |

Check that the weekday counts sum to the ad-group totals from Test 1. The conversion percentages are descriptive; the test uses the observed counts.

### Step 2 — Calculate expected counts and chi-square in Google Sheets

Use one row per weekday (rows 2–8). In the worksheet layout from the analysis, column `C` is total users and `D` is observed converters. Use the formulas below and fill the row-level formulas down through row 8.

| Cell | Purpose | Formula |
| --- | --- | --- |
| `K2` | Overall ad-group conversion rate under `H₀` | `=SUM(D2:D8)/SUM(C2:C8)` |
| `E2` | Expected converters | `=C2*$K$2` |
| `F2` | Observed non-converters | `=C2-D2` |
| `G2` | Expected non-converters | `=C2*(1-$K$2)` |
| `I2` | Weekday contribution from both outcome cells | `=(D2-E2)^2/E2+(F2-G2)^2/G2` |
| `I9` | Total chi-square statistic | `=SUM(I2:I8)` |
| `K3` | Right-tail p-value with 6 degrees of freedom | `=CHISQ.DIST.RT(I9,6)` |
| `K4` | Critical value at `α = 0.02` | `=CHISQ.INV.RT(0.02,6)` |

For example, Monday had 2,778 observed converters versus about 2,135 expected under independence. Both converters and non-converters contribute to the statistic. Keep expected counts unrounded in the formulas. The test has `(7 − 1) × (2 − 1) = 6` degrees of freedom.

### Decision and interpretation

Reject `H₀`: **χ²(6) = 412.79**, above the critical value of **15.03**, with `p = 4.96 × 10⁻⁸⁶`. Monday had the highest observed rate and Saturday the lowest. The overall test does not identify which pairs differ. The association was small (Cramér’s V ≈ 0.027), and the observed weekday pattern does not establish that moving spend to a particular day would raise conversion.

## Conclusion and next steps

* **Use the randomized comparison to evaluate scaling.** The ad lifted user conversion by 0.77 percentage points versus PSA. Combine the incremental conversion estimate with campaign costs and value per conversion before increasing spend.
* **Use weekday results to formulate a new experiment, not to change the schedule outright.** Randomize a scheduling or frequency-cap change to measure its effect directly.
* **Keep follow-up analyses separate from completed results.** Pairwise weekday comparisons, peak-hour analysis, and exposure-frequency analysis are not reported here. Define and adjust for multiple comparisons if pursuing them.
