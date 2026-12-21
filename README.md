# CreditLens

An explainable, fairness-checked credit risk model that runs entirely in the browser.

CreditLens builds a probability-of-default (PD) model for a retail personal loan book end to end. It generates the data, trains two models, validates them, sets the approval cutoff, checks the decision for fairness and explains every decision to the applicant.

## What it does

- **Two models, trained live.** Logistic regression (gradient descent with L2) and gradient boosted trees (200 depth-3 trees on quantile-binned features, Newton leaf values), both written from scratch with no ML library.
- **Validation metrics banks use.** AUC, Gini, KS and Brier score on a 30% held-out set, ROC curves and the score distributions of good and bad borrowers.
- **A 300–900 scorecard.** Score = 474 + 57.7 × ln(odds of repaying): 700 points at 50:1 odds, and every 40 points doubles the odds.
- **A profit-maximising cutoff.** Ranks applicants by PD and plots the book's realised profit at every approval rate, given an interest rate, cost of funds and loss given default.
- **Reason codes.** Each factor's contribution to an applicant's log-odds: exact for logistic regression, path-based (Saabas) for the trees.
- **Counterfactuals.** For a declined applicant, the smallest single change (loan size, bureau score, EMI burden or credit enquiries) that would flip the decision to approve.
- **Fair-lending check.** Approval rates by age and income band at the current cutoff, tested against the four-fifths rule for disparate impact.
- **Exports.** Copy a Markdown model report, or the 5,000-row dataset as CSV for Python or Excel.

## Live demo

Claude artifact: https://claude.ai/artifact/5s3utfoHEn7FQSrjdHjfij

## Run it

It is one HTML file with no build step and no server. Open `index.html` in a browser.

## Data

The data is **synthetic**: 5,000 applicants drawn from a known default process with non-linear effects, so you can check what each model recovers. A seed field regenerates it.

## Limits

Synthetic data, a single time period (no out-of-time test or economic cycle), no reject inference, and a simplified profit model with no operating costs, prepayment or recoveries. Treat the numbers as a demonstration of the method, not as a lending policy.

Built with Claude Code.
