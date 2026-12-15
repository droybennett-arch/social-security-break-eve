# Social Security break-even explorer

Compare claiming at **62, 67, and 70 simultaneously**, plus an optional fourth age, using your estimated monthly benefit at each age.

[Open the website](https://droybennett-arch.github.io/social-security-break-eve/). Alternatively, download `index.html` and open it in a modern browser; it works offline with no external dependencies.

## Use

Enter three gross monthly estimates on a consistent dollar basis and with consistent work assumptions. Optionally enter your birthdate to see calendar months for each claiming age, lifespan, and break-even age. Adjust the lifespan slider from 65–100.

All three claiming ages appear together:

- Three lifetime totals, one each for claiming at 62, 67, and 70.
- Three cumulative chart lines, distinguished by color and solid/dashed/dotted styles.
- The leading strategy at the selected lifespan and its dollar advantage over the alternatives.
- Separate break-even ages for 67 versus 62, 70 versus 62, and 70 versus 67.
- A numeric table with a column for each claiming age.

Each strategy uses the matching entered benefit directly. There is no interpolation between claiming ages. All three base monthly inputs are required; the custom benefit is required only while the optional strategy is enabled. The original statement supplied $1,940 at 67 and $2,423 at 70 but did not provide a benefit at exactly 62, so no age-62 amount is assumed.

## Optional custom claiming age

Select **Add another claiming age**, enter whole years and months (for example, 63 years and 6 months), and enter the monthly benefit estimate for that exact age. The custom age must be strictly between 62 and 70 and different from 67. Its amount is entered directly; it is not inferred from the other benefits.

The custom strategy appears as a fourth total, chart line, and table column, and is included in the lifetime leader/difference calculation. Three additional break-even comparisons are shown against ages62,67, and 70. Pairwise comparisons always identify the earlier and later claiming ages correctly. Turning the optional strategy off restores the original three-strategy comparison without clearing its inputs. Reset assumptions preserves the optional strategy inputs.

## Method

The model starts at age 62. Monthly payments accrue from each claiming age and are credited at interval ends, beginning one month later. Pairwise crossover ages are interpolated between monthly balances after the earlier strategy establishes a lead, with a search limit of age 110. A crossover between two strategies does not imply leadership over the third; the three lifetime totals determine the leader. Initial ties before payments begin are not counted as crossovers.

Optional COLA uses smooth monthly growth from a shared age-62 dollar basis, including growth before claiming. Optional invested-value mode assumes every payment is invested at an effective annual return compounded monthly, with no withdrawals. All dollar values are nominal, before taxes and fees. The chart covers ages 62–100 and assumes survival to each age shown.

Birthdate only adds approximate calendar months. It does not calculate SSA benefits or determine full retirement age. Reset assumptions preserves the three benefit inputs and birthdate. Inputs stay in browser memory only and are cleared on reload; no personal inputs are stored or uploaded.

## Validation

Checked all three totals, independent input sensitivity, three chart lines, the three pairwise crossover formulas, leader changes and ties, payment-start timing, dates and leap days, invalid inputs, investment/COLA behavior, no-crossover cases, reset, and narrow chart geometry. A GitHub Actions check confirms both public URLs return HTTP 200 and contain all three claiming-age result fields.

## Limitations

Educational comparison only. It excludes actual SSA calendar payment lags and eligibility details, income taxes, Medicare premiums, earnings-test effects, changes in work history, spouse and survivor benefits, future law changes, and the cost of funding expenses while waiting. Verify exact estimates, dollar basis, and work assumptions with SSA. The website provides detailed methodology.

Custom-age validation covers both intervals (62–67 and 67–70), six pairwise crossover formulas, years/month labels, payment-start rounding, independent custom payouts, invalid or duplicate ages, disabling, winner selection, dates, investment/COLA behavior, reset, narrow chart geometry, and markup consistency.
