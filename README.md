# Social Security break-even explorer

A self-contained, responsive calculator comparing Social Security claiming at **63 years, 6 months** with claiming at **67**.

## Open the calculator

Download `index.html` and open it in any modern browser. It runs entirely offline with no dependencies, tracking, or data uploads.

## Features

- Optional birthdate with calendar months for the comparison ages, selected lifespan, and crossover.
- Editable gross monthly benefit estimates for ages 63½ and 67, with immediate recalculation.

- Life-expectancy slider from ages 65–100, in monthly increments.
- Cumulative payout chart, estimated crossover age, and lifetime benefit difference.
- Optional annual COLA and an invested-value comparison with an annual return assumption.
- Accessible labels, keyboard controls, responsive layout, and a numeric comparison table.
- Detailed methodology and limitations in expandable sections.

## Personalizing the calculator

Enter separate gross monthly estimates for age 63½ and age 67 on a consistent dollar basis. Birthdate is optional: it adds calendar months only and does not infer Social Security amounts or change the fixed comparison ages. Reset assumptions preserves the personal fields; reloading restores the example defaults. Personal values stay in memory in the browser and are not stored or uploaded.

The input checks reject future or invalid birthdates and monthly benefit amounts outside $0.01–$50,000. When an input is invalid, an error explains that displayed results are from the last valid inputs.

## Example starting benefit estimates

Based on the March 13, 2026 benefit estimate supplied for this analysis:

| Claiming age | Monthly benefit |
| --- | ---: |
| 63 | $1,423 |
| 64 | $1,527 |
| 63½ | $1,475 (linear interpolation) |
| 67 | $1,940 |

The 63½ amount is an approximation, not an official SSA estimate for a specific month.

With zero COLA and investment return, the interpolated crossover is approximately **78 years, 1 month**. At age 85, cumulative benefits are **$380,550** when claiming early versus **$419,040** when waiting: a **$38,490** difference.

## Model assumptions

Payments are credited at monthly interval ends, with 42 early payments before the late strategy begins accruing benefits. COLA is approximated using smooth monthly growth on both benefits from a common age-63½ basis, including the waiting period. In invested-value mode, every payment is invested with no withdrawals; the effective annual return compounds monthly. Amounts are nominal, before taxes and fees. The model searches for crossover through age 110 and displays the chart through 100.

This comparison excludes actual SSA calendar payment lags, taxes, Medicare deductions, earnings-test effects, changes in work history, spouse/survivor benefits, future legislation, and funding expenses while waiting. Verify exact benefit amounts and statement assumptions with SSA before making a claiming decision.

## Validation

Checked baseline totals, mathematical crossover, payment start timing, slider endpoints, chart geometry, COLA behavior, investment return behavior, and a no-crossover scenario. The original calculator layout was visually checked in a browser.

## Optional website hosting

The root `index.html` is ready for static hosting. For GitHub Pages, choose Settings → Pages → Deploy from a branch → main → / (root), if available for this repository. Uploading the files does not itself enable hosting.

Personalization checks also cover custom payout totals and crossover, birthdate conversion, leap-day handling, invalid/blank inputs, and reset behavior.
