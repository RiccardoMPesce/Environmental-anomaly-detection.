# Duty cycling and energy budget

Template only. No current or lifetime has been established. Define the system boundary, board revision, supply rails, battery chemistry, usable capacity, conversion losses and operating conditions first.

| Component | State | Duration (s/cycle) | Voltage (V) | Current (mA) | Source, page and conditions | Energy (mJ/cycle) |
| --- | --- | ---: | ---: | ---: | --- | ---: |
| Controller | Awake | | | | | |
| Controller | Sleep | | | | | |
| DHT22 | Measuring | | | | | |
| DHT22 | Standby | | | | | |
| MQ2 if used | Heater | | | | | |
| Other board loads | Specify | | | | | |

Every current needs a datasheet section or measurement log. Label typical, maximum and measured values separately. Avoid adding chip currents to an inclusive board measurement. Check that each component's state durations cover one cycle and account for overlapping loads.

## Comparison template

| Quantity | Always awake | Duty cycled | Assumptions and source |
| --- | --- | --- | --- |
| Cycle duration (s) | | | |
| Active fraction (%) | | | |
| Total energy per cycle (mJ) | | | |
| Average battery-side power (mW) | | | |
| Usable battery energy (Wh) | | | |
| Estimated battery life (h) | | | |
| Uncertainty and omitted loads | | | |

Show the dimensional calculation, compare equal sampling periods and distinguish simulated timing from measured electrical behaviour.
