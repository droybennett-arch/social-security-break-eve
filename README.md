# Social Security break-even explorer

A standalone, responsive calculator calibrated from your estimated gross monthly benefits at ages **62, 67, and 70**.

## Use the calculator

Open [the live website](https://droybennett-arch.github.io/social-security-break-eve/), or download `index.html` and open it in a modern browser. There are no external dependencies. Personal inputs remain in browser memory and are not saved or uploaded.

1. Enter monthly benefit estimates at 62, 67, and 70 using the same dollar basis and work assumptions.
2. Optionally enter a birthdate to show approximate calendar months.
3. Choose two claiming ages from 62–70, in monthly increments. Defaults are 63½ and 67.
4. Adjust lifespan from 65–100 and optionally explore COLA and investment returns.

All three benefit inputs must be provided before results appear. The original statement showed $1,940 at 67 and $2,423 at 70, but no amount at exactly 62, so the calculator does not assume an age-62 benefit.

## Calibration and calculations

At 62, 67, and 70, the model uses your exact entered amounts. Intermediate claiming ages use piecewise linear interpolation:

- Ages 62–67: B(a) = B62 + (B67 − B62) × (a − 62) / 5.
- Ages 67–70: B(a) = B67 + (B70 − B67) × (a − 67) / 3.

Interpolation is an approximation, not SSA's month-specific benefit formula. The model does not extrapolate outside 62–70, determine full retirement age from birthdate, or verify the user's SSA estimates.

Payments accrue from each chosen claiming age and are credited at the end of monthly intervals. Cumulative benefits, the chart, comparison table, lifetime difference, and crossover update together. The model starts at age 62 and searches for crossover through 110; the chart ends at 100. Initial ties before payments begin do not count as crossover.

COLA uses smooth monthly growth from a common age-62 dollar basis for both strategies, including the waiting period. Invested-value mode invests every payment with effective annual returns compounded monthly and no withdrawals. Results are nominal, before taxes and fees.

Reset assumptions preserves benefit inputs and birthdate while restoring the comparison ages, lifespan, COLA, and return. Reloading clears personal inputs. Invalid inputs hide results; decreasing age-based benefit estimates produce an advisory while preserving the entered values.

## Validation

Checked exact calibration anchors, interpolation on both segments, payout totals and mathematical crossovers, age-70 input sensitivity, monthly payment timing, lifespan before claiming, input and claiming-age validation, zero-value chart geometry, COLA and investment behavior, leap-day dates, reset behavior, and markup consistency. A GitHub Actions check confirms both public URLs return HTTP 200 and contain the current calibration fields.

## Limitations

This is an educational comparison. It excludes actual SSA payment-calendar lags and eligibility details, taxes, Medicare premiums, earnings-test effects, changes in work history, spouse and survivor benefits, future law changes, and the cost of funding expenses while waiting. Verify exact benefits for the chosen claiming month and check dollar-basis and work assumptions with SSA. The in-page methodology explains payment timing, interpolation, COLA, and investment assumptions.
