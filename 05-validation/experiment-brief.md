# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**Method:** A/B Test

**Why:** This method fits because our hypothesis says one change, guiding new trial users to import their own data and see a real-data runway model in session 1, will raise activation and then trial-to-paid conversion. That's a single variable with a clear before-and-after, which is exactly what a standard A/B test isolates.

_____

## Hypothesis + primary metric

If we Show a guided "connect your data" first screen that takes new trial users straight from importing their bank or accounting data to a runway model built on their real numbers for New reverse-trial sign-ups in their first session (new trials only, not existing users), we expect to see Activation Rate goes up, meaning more trial users import their own data and build a real-data cash-flow model in session 1.

**Primary metric:** Activation Rate

**Success threshold:** Activation Rate rises by at least 10 percentage points, from a ~42% baseline (last 6 months' Import Data %) to 52%+ among new trial users, measured in their first session

_____

## Guardrail + read date

- **Guardrail:** First-session drop-off, meaning trial users who leave before reaching any model (real or sample data), must not rise by more than 5%. As a secondary check, trial-to-paid must not fall below the 1.87% historical floor
- **Read date:** 6 weeks (42 days) after launch, no earlier.  Reason for 6 weeks: a 10-point lift needs about 390 trials per arm (80% power, 95% confidence), so about 780 total. At roughly 520 trials a month, that takes about 6 weeks. It also covers six full weekly cycles, which avoids short run times and smooths out the Jun/Jul-style swings in your data.

_____

## Next moves

- **If it clears your threshold:** Roll the real-data onboarding out to all new trials. Then test the Runway Confidence progress bar and the Weekly Runway Check-in next, to turn activation into a weekly habit and trial-to-paid conversion. Keep a small holdout to track whether 1-year retention improves
- **If it doesn't:** Look at the funnel to find where users dropped. Was it the bank connection step (an error or trust issue) or after the model loaded (the Aha didn't land)? Check the guardrail too. Then test the fix for that step, like making CSV upload the default, adding bank security messaging, or showing a pre-filled runway preview before asking users to connect.

_____
