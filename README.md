# 90% agreement, but kappa = 0.45?

**The question:** Why can two coders "agree 90% of the time" and still be barely better than chance?

## What you see
Three cards (raw agreement, agreement expected by chance, Cohen's kappa) and a line chart of agreement and kappa × 100 against how common "yes" cases are. The "aha": with two coders who are each 95% accurate, raw agreement is always 90.5%, yet kappa is 0.45 when "yes" cases are 5% of cases, 0.14 at 1% and 0.81 at 50%. Kappa depends on prevalence, not only on the coders.

## The model
Computed exactly, nothing is simulated.
- prev = share of truly "yes" cases; a = accuracy of each coder, coding independently.
- Chance a coder says "yes": y = prev × a + (1 - prev) × (1 - a).
- Observed agreement po = a² + (1 - a)²
- Chance agreement pe = y² + (1 - y)²
- Cohen's kappa = (po - pe) / (1 - pe)
- Chart: the same formulas for prevalence 1% to 50% at the chosen accuracy.
- Assumes equal accuracy for "yes" and "no", independent errors, two categories.

## The evidence
- Cohen, J. (1960). A coefficient of agreement for nominal scales. *Educational and Psychological Measurement*, 20(1), 37-46. https://doi.org/10.1177/001316446002000104 — Defines kappa as agreement corrected for chance (title and reference checked in Crossref; no number from it is used).
- Feinstein, A. R., & Cicchetti, D. V. (1990). High agreement but low kappa: I. The problems of two paradoxes. *Journal of Clinical Epidemiology*, 43(6), 543-549. https://doi.org/10.1016/0895-4356(90)90158-l — Names the paradox this page shows: high raw agreement with low kappa (title checked in Crossref).

## Number check (try these settings; the page must show this)
| Settings | Card / chart | Must show |
|---|---|---|
| prev = 5, a = 95 (start) | Raw agreement / chance / kappa | 90.5% / 82.8% / 0.45 |
| prev = 50, a = 95 (Common cases) | Chance / kappa | 50.0% / 0.81 |
| prev = 1, a = 95 | Chance / kappa | 88.9% / 0.14 |
| prev = 2, a = 95 (Rare cases) | Chance / kappa | 87.3% / 0.25 |
| prev = 5, a = 99 (Great coders) | Raw agreement / chance / kappa | 98.0% / 88.9% / 0.82 |

(Independent check) Python without the page code, building the full 2x2 table of the two coders' answers from the truth and accuracy and computing kappa from the cell counts: po = 0.905, pe = 0.828, kappa = 0.4475 at prev = 5%, a = 95%; at prev = 50% kappa = 0.81; at prev = 1% kappa = 0.1444. All match the page.

## Extend it (pick one; each is one prompt for the AI)
1. Easy: "Give the two coders different accuracies (two sliders, coder 1 and coder 2) and update po, pe and kappa." Why: real coders are rarely equally accurate.
2. Medium: "Add a card with Gwet's AC1 or prevalence-adjusted kappa (PABAK = 2 × po - 1) next to Cohen's kappa and add it to the chart." Why: shows that alternatives to kappa are less sensitive to prevalence.
3. Harder: "Simulate 200 cases with makeRng(11): draw true yes/no, let each coder err independently, compute kappa, and repeat 500 times; show the average and the 5th to 95th percentile of kappa as a card." Why: with rare cases a small sample gives very unstable kappa.

## Limits of this simulation
- Two coders, two categories, equal accuracy for yes and no, and errors independent of each other; real disagreement is often systematic.
- The page shows the expected values for an unlimited number of cases; a real sample would wobble.
- Kappa is not "wrong"; it answers a different question (agreement beyond chance) from raw agreement, and the page does not say which one to report.
