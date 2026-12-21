# Credit risk scoring: who to approve, and what each point of default costs

Real LendingClub loans (2007–2011). Instead of only predicting who defaults, this project asks where to put the approval cut-off and how much profit the business gives up for each point of default it removes.

![Result](images/hero.png)

## Problem
A lender receives loan requests that already come with a grade and an interest rate. About 1 in 10 loans defaults. The business wants fewer defaults, but every loan rejected is also interest that never comes in.

Questions: **who should be approved, where should the cut-off be, and how much does each point of default cost?**

## Data
- 39,717 real LendingClub loans issued 2007–2011 (public loan data; mirror used: `Sureshkrishh/Lending-club-case-study`, downloaded by the notebook).
- Kept only **36-month loans, all already closed** (29,096 loans): 60-month loans from 2011 were still running and would bias the default rate.
- Outcome: `Charged Off` = default. Money result of each loan = total received − amount lent (nominal dollars).
- Only information known on the day of the request is used. Payment fields (`total_pymnt`, `recoveries`, `last_pymnt_d`...) are left out: that would be data leakage.

## Approach
1. Portfolio first: how much a good loan earns and a bad one loses, and the **break-even probability of default**.
2. Split by time: learn from **2007–2010** (14,995 loans), test on **2011** (14,101 loans).
3. Three ways to rank risk: LendingClub grade alone, logistic regression, gradient boosting. Chosen on 5-fold cross-validation in the training period.
4. Approval curve on 2011: approve the safest X% by the model and by the grade, compare default and money.
5. Two cut-offs, both calibrated on 2007–2010 and applied to 2011: **by money** (maximize the result) and **by risk appetite** (default of at most 8%, a hypothetical target).
6. Bootstrap for uncertainty and a sensitivity test with a cost of money.

## Results
| | Approved | Default | Net result (US$ mi) |
|---|---|---|---|
| Approve all 2011 loans | 100% | 10.6% | 12.3 |
| Cut-off by money (model) | 99.7% | 10.6% | 12.3 |
| Cut-off by risk, model | **76.6%** | **7.9%** | **9.3** |
| Same default, ordering by grade | 64.3% | 7.9% | 6.5 |

- A good loan returned **15.4%** over what was lent, a bad one lost **42.5%**. A loan only loses money on average if its chance of default is above **~26.5%**.
- AUC on 2011: grade alone **0.635**, logistic regression **0.675**, gradient boosting 0.665. Kept the logistic regression (tie in training, easier to explain).
- Bringing default from 10.6% to 7.9% costs **US$ 1.12 mi per point** ordering by the model, against **US$ 2.12 mi per point** ordering by the grade.
- Approving the same 77% of requests, the model earns **US$ 0.80 more per US$ 100 lent** than the grade (95% bootstrap interval 0.59 to 1.02) and has 0.5 point less default (0.2 to 0.8).

## Conclusion
Lowest default and the most money are different targets. Interest already pays for most of the default here, so the cut-off that makes the most money rejects only 45 of 14,101 loans. If the business wants less default anyway, that has a price, and the model makes it about half as expensive as the grade. Where to put the cut-off is a business decision: it depends on how much each point of default is worth to them and on the cost of money.

## Limitations
- **Only approved loans.** LendingClub already rejected many requests. The model never saw them, so it says nothing about who was refused (reject inference).
- Money is nominal: no discounting and no funding or operating cost. With a hypothetical 9% cost per dollar lent, the cut-off chosen on 2007–2010 was too strict for 2011.
- 2007–2011 includes the 2008 crisis; behavior today can differ.
- One lender, US market, consumer loans.

## Next steps
- Price risk instead of only cutting: a higher rate for riskier requests.
- Probability calibration check (does a 10% score really default 10% of the time?).
- Scorecard version (points per variable), which is how many credit teams use it.

## Tech stack
Python · pandas · scikit-learn (logistic regression, gradient boosting) · matplotlib

## How to run
Open `credit_risk_scoring.ipynb` in Google Colab and click "Run all". The data is downloaded on the first run.

## Use of AI
Built with AI assistance (Claude) for code and writing; the business question, the decisions and the conclusions are mine.
