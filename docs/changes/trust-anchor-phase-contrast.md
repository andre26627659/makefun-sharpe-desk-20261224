# Trust the anchor sleeve, sharpen phase contrast, shrink forecast drift

- index: ANCHOR_W 0.35 -> 0.85, weighting the anchor sleeve over the primary sleeve in the reference book.
- drift-phases: STRONG 1.35 -> 1.6 and WEAK 0.65 -> 0.55, widening the drift-strength contrast between trending and quiet phases.
- joint-book: AVERSION 38 -> 45, REFERENCE 55 -> 77, forecast drift shrunk by 0.85 against the reference book's implied drift, and the variance term in expected simple returns raised from 0.5 to 0.75 of variance.
- challenger: OFF_SCALE 0.65 -> 0.455.
- execution: STEP_DAY 0.88 -> 1.1.

On the 32 public sample paths this measures Sharpe 6.93 against the head's 6.70, mean gross 0.533, with the gain positive on both split halves and at doubled costs.
