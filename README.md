# A/B Test: Does the New Landing Page Bring More Subscribers?

A news website tested a new landing page with 100 visitors: half saw the old page and half saw the new one. I used hypothesis tests to check whether the new page works better.

This is a shorter version of a course project from my Post Graduate Program in Artificial Intelligence and Machine Learning.

## What I found

- **More visitors subscribed:** 66% after the new page, against 42% after the old one (p = 0.008).
- **Visitors stayed longer:** 6.2 minutes on the new page, against 4.5 on the old one (p = 0.0001).
- **Language:** the test did not show a link between language and subscribing (p = 0.21).

![Share of visitors who subscribed on the old page and the new page](subscription_rate.png)

## What I recommend

1. Launch the new page.
2. Repeat the test with more visitors, because the size of the gain is still uncertain.

**Limit:** with only 50 visitors per page, the real gain could be anywhere from 5 to 43 percentage points.

## Files

| File | What is inside |
|---|---|
| `ab_test_analysis.ipynb` | The full analysis, with code and results |
| `subscription_rate.png` | The chart shown above |

The data belongs to the course, so it is not included here.

## Made with

Python, pandas, SciPy and Matplotlib

**Methods used:** Welch's t-test, two-proportion z-test, chi-square test and a 95% confidence interval
