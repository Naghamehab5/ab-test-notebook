# A/B test: did the email campaign work, and does the email need to match the customer?

An analysis of a real three-arm email test on 64,000 customers: one men's-style email,
one women's-style email, and a control group that received nothing. The notebook is
executed with all outputs saved, so every number is visible without running anything.

**The short answer:** both emails beat sending nothing, the men's email is the better
single email, and matching the email to what the customer has bought before lifts
visits but not yet money.

## What is in here

```
ab-test-notebook/
  ab_test_email_campaign.ipynb   the analysis, executed, 12 sections
  figures/ab_test_summary.png    the three charts, saved from the last cell
  data/hillstrom_email.csv       the dataset (64,000 rows), so it runs offline
  requirements.txt
```

## The dataset

The **MineThatData E-Mail Analytics and Data Mining Challenge** dataset, published by
Kevin Hillstrom in 2008 and still one of the standard teaching sets for email A/B
testing. 64,000 customers of an online retailer, randomly assigned to three arms, with
30-day outcomes: whether they visited, whether they converted, and how much they spent.

Source: <http://www.minethatdata.com/Kevin_Hillstrom_MineThatData_E-MailAnalytics_DataMiningChallenge_2008.03.20.csv>

It is a public dataset released for analysis and teaching. Nothing in it is personal
data: no names, no email addresses, only anonymised behavioural columns.

## What the notebook does, in order

| Section | What it establishes |
|---|---|
| 1-2 | Data shape, missing values, arm sizes: no missing data, arms within 81 customers of each other |
| 2 | Randomisation check: chi-square on channel, zip and newbie; ANOVA on history and recency. All p > 0.45, so the split looks random |
| 3 | Baseline: visits, conversions and spend per arm |
| 4 | Power: what this test could detect, and what it could not |
| 5 | The tests: two-proportion z-tests with Newcombe intervals for visits and conversion; bootstrap plus Welch for spend |
| 6 | The money: incremental revenue per 1,000 emails, with intervals, and the break-even cost |
| 7 | Segment interaction: does the email work better on the audience it was written for? Difference-in-differences with a bootstrap interval |
| 8 | Three policies priced per 1,000 customers, including a matched policy |
| 9 | What could make this wrong: multiplicity, one campaign, no cost data, no unsubscribe data |
| 10-11 | Recommendation, and what to do next |

## The results

**Baseline, by arm**

| Arm | Customers | Visit rate | Conversion rate | Spend per customer | Revenue per 1,000 sends |
|---|---|---|---|---|---|
| No email | 21,306 | 10.62% | 0.57% | 0.65 | 652.79 |
| Women's email | 21,387 | 15.14% | 0.88% | 1.08 | 1,077.20 |
| Men's email | 21,307 | 18.28% | 1.25% | 1.42 | 1,422.62 |

**The tests** (95% intervals; a difference whose interval excludes zero is real)

| Comparison | Visit rate | Conversion rate | Spend per customer |
|---|---|---|---|
| Men's vs no email | +7.66 pp [+7.00, +8.32] | +0.68 pp [+0.50, +0.86] | +0.77 [+0.49, +1.06] |
| Women's vs no email | +4.52 pp [+3.89, +5.16] | +0.31 pp [+0.15, +0.47] | +0.42 [+0.18, +0.69] |
| Men's vs women's | +3.14 pp [+2.43, +3.84] | +0.37 pp [+0.17, +0.57] | +0.35 [+0.03, +0.66] |

In money per 1,000 sends: **+769.83** for the men's email over no email
[+490.87, +1,057.39], **+424.41** for the women's email [+175.16, +684.98].

**Was the test big enough?** Visits: yes, it could see a 0.84 pp change (7.9%
relative), and a 10% relative lift would have needed 13,791 per arm. Conversion: only
just. The smallest detectable change was 0.20 pp (35.8% relative), and a 10% relative
lift would have needed 286,117 per arm. The campaign's +119% conversion effect was
large enough to be seen; a subtle one would not have been.

**Does matching matter?** Among customers who bought only womenswear, the women's
email lifts visits by 6.29 pp more than it does among menswear-only buyers
[+5.00, +7.53]. So yes for visits. But on spend the extra is about $0.35 and noisy,
and the matched policy is worth +4.63 per 1,000 over a blanket men's email with an
interval of [-187.87, +191.83] - indistinguishable from zero.

**Priced per 1,000 customers**

| Policy | Expected revenue |
|---|---|
| Men's email to everyone | 1,420.02 |
| Women's email to everyone | 1,077.52 |
| Matched to purchase history | 1,427.17 |
| No email | 652.28 |

## The recommendation

1. Send. Both emails beat sending nothing on visits, conversion and revenue; the
   men's email is worth about $770 more per 1,000 sends than sending nothing.
2. The men's email is the better single email, by about 3 points of visit rate and
   $345 per 1,000 sends.
3. The women's email is not a loser: it wins with womenswear buyers, so the overall
   ranking is partly audience mix.
4. Do not split the file yet. Matching lifts visits by about 6 points but adds nothing
   measurable to revenue, so the operational split is not justified by money - test it
   properly next time.
5. Watch the guardrails. Unsubscribes and complaints are not in this dataset, and a
   campaign that lifts revenue while burning the list is not a win.

## Requirements

- `pandas`, `numpy`, `scipy` and `matplotlib` (`requirements.txt`); `jupyter` and
  `nbclient` only to execute the notebook again.
- The dataset is committed at `data/hillstrom_email.csv`, so the analysis runs offline.
- The notebook ships executed, with every output saved. Every random draw is seeded, so
  the bootstrap intervals reproduce exactly.

## Choices worth defending

- **Visits, conversion and spend, not just one metric.** Visits move first and are
  cheap to measure; conversion is the money event; spend is what the business actually
  banks. A campaign that lifts visits and not spend is a campaign that wasted clicks.
- **Bootstrap for spend, z-test for proportions.** Spend is 99.1% zeros with a long
  right tail, so a t-test on its own would be fragile; the Welch test is reported only
  as a cross-check. Proportions get a Newcombe interval because Wald intervals behave
  badly at rates under 1%, which conversion is.
- **Intervals everywhere, not just p-values.** "Significant" is not a size. Every
  claim comes with the range the data supports.
- **The interaction is labelled secondary.** It was found after looking at the data,
  so it is a hypothesis for the next test, not a result to ship on.
- **The matched policy is priced, not assumed better.** It looked obviously right and
  turned out to be worth nothing measurable, which is exactly why it gets a number.
