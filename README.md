# NGF — Fuck Allocation Efficiency Laboratory

Standalone, dependency-free browser application. No server, accounts, cookies, external APIs or analytics. The eight-stimulus experiment is a satirical self-report, not a validated psychological instrument. Skipped stimuli do not count. The cat benchmark is fictional and the simulation is a hypothetical numerical model. Inputs are not stored after reload; exported reports stay with the user. Shared links encode aggregate manual calculator totals only.

## GitHub Pages
1. Create a public repository (or update your existing NGF repository).
2. Upload `index.html`, `README.md`, and `.nojekyll` directly into its root.
3. Settings → Pages → Deploy from a branch → main → / (root) → Save.
4. Open the published Pages URL. For local use, double-click index.html.

## Calculation
For each stimulus, useful = min(actual, justified), waste = max(actual − justified, 0), unmet = max(justified − actual, 0). Efficiency = useful / (useful + waste) × 100, undefined when total is zero. The 16-hour simulator uses forward Euler integration, step 0.01 h, starting reserve 100, clamped between 0 and 100. It compares current rates with identical useful expenditure and recovery but zero waste rate. Assessment bands are illustrative.

Not Giving a Fuck Research Lab · Initial programme 2019 · Global objective 2028 · All rights reserved.
