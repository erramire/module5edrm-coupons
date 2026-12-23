# Will the Customer Accept the Coupon?

This project looks at when drivers said they would accept a coupon in a survey about everyday driving situations. The [completed Jupyter notebook](./prompt.ipynb) contains the analysis, tables, and charts. The [survey dataset](./data/coupons.csv) is included in this repository.

## What we found

- **Just over half of all offers were accepted.** Drivers said yes to 56.84% of 12,684 offers. Acceptance was 49.92% for coffeehouse coupons and 41.00% for bar coupons.
- **Regular customers were more likely to say yes.** For coffeehouse offers, 67.50% of offers to drivers who visited at least four times a month were accepted, compared with 18.88% of offers to drivers who never visited. For bar coupons, the rates were 76.88% for four or more visits a month and 37.06% for three or fewer.
- **Longer-lasting coffeehouse offers were accepted more often.** Acceptance was 58.39% when the coupon lasted a day, versus 43.20% when it lasted two hours. That comparison alone does not show that the longer window caused the difference.

## What to try next

1. **Test a longer redemption window.** Randomly give each participating driver either a one-day or a two-hour coffeehouse coupon. Keep the discount and delivery time the same, then compare actual redemptions per offer.
2. **Test targeting regular visitors.** Compare redemption rates and campaign costs for regular visitors and a broad audience before changing who receives offers.

These are survey responses to hypothetical offers, not actual purchases. Respondents answered multiple scenarios, so 12,684 offers does not mean 12,684 different drivers.

## Run the notebook

Open [prompt.ipynb](./prompt.ipynb) in Jupyter or VS Code, using the repository root as the working directory. Install `pandas`, `matplotlib`, and `seaborn` in the selected Python environment, then choose **Run All**.

## Data source

[In-Vehicle Coupon Recommendation](https://doi.org/10.24432/C5GS4P), UCI Machine Learning Repository. The dataset was collected via Amazon Mechanical Turk and is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The included CSV is the copy provided with the assignment.
