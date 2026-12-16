# Verification record

No checks on firmware have run. Before an experiment, write down the expected observation. Record failures as well as successes.

| Scenario | Input and timing | Expected | Observed | Revision and trace | Status |
| --- | --- | --- | --- | --- | --- |
| Stable baseline | | | | | Pending |
| Slow drift | | | | | Pending |
| Sudden spike | | | | | Pending |
| Read failure and recovery | | | | | Pending |
| Gas event | | | | | Optional |

If a fault cannot be induced in Wokwi, label it unsupported and document any separate injected test. Do not equate injection with a physical failure.

## Host tests planned for P4

Agree on a host harness before transferring detector code. Cover exact boundaries in both directions, repeated values near a threshold, startup, window rollover, zero spread, invalid data, recovery and identical replay. Record command, tool versions, revision and pass/fail counts. Verify timer wraparound separately from the pure detector.

## Evaluation

Define what counts as an event and the allowed detection delay before tuning. Record labelled events, false alarms, misses and latency with units. Keep a separate sequence for evaluation. Document sample size and limitations.

## Model comparison plan

Define the unit of classification, ground truth and data split before fitting. Reserve independent sequences for final evaluation. Compare both models on identical held-out inputs, target and runtime settings. Record sample counts, class balance, errors and repeated inference timings. Separate inference time from waiting for the next sensor sample. Label simulator timings explicitly.

| Model revision | Accuracy (correct / total) | False alarms | Misses | Median inference time (ms) | Model bytes | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| Original | | | | | | |
| Optimized | | | | | | |

Use the same artifact definition for size in both rows. Record firmware footprint and peak RAM separately where available. Which candidate, if any, improves at least one objective without worsening another? Limit conclusions to measured candidates. No measurements are available yet.
