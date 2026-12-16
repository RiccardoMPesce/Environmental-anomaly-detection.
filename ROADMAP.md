# Environmental anomaly detection · Roadmap

Each row is one 30–90 minute session. Follow the order unless marked ↔ (reorderable after prerequisites). Optional steps can be skipped with a reason. The learner writes [stepX.Y.md](docs/notes/README.md) for each row. “Done when” also requires [session close](AGENTS.md). Use the [source index](docs/REFERENCES.md). Board-specific references must be selected and recorded in P1.2.

Read the [course requirements and AI policy](docs/COURSE.md) first. Statistics are a learning baseline. The required model runs on the device.

## P1 · Sensors and reliable reading

| Step · minutes | Status | Goal · concept and source | Questions before coding | What I build | Done when | Note to write |
| --- | --- | --- | --- | --- | --- | --- |
| 1.1 · 45 | Current · theory | Connect sensing to inference. [DHT22 and course exercise](docs/concepts/README.md) | What can the model observe? Which delay can optimization change? | Two timelines and sample table | Cite one timing constraint, compare two periods and explain event delay versus inference time | 1.1 · Observability |
| 1.2 · 45 | Pending | Choose platform together. Course brief, official board and framework manuals, Wokwi support matrix | Will inference fit in RAM and flash? What survives sleep? | Two-option comparison and decision record | Compare two eligible options for compute, memory, model runtime, sleep, timing, tools and tests. Learner confirms one | 1.2 · Trade-offs |
| 1.3 · 45 | Pending | Establish circuit and serial baseline. [Wokwi DHT22](https://docs.wokwi.com/parts/wokwi-dht22) and board pinout | Which pins are safe? What proves the sketch started? | Browser circuit and startup trace | Two restarts produce the expected startup line. Wiring and run link recorded | 1.3 · Pin choices |
| 1.4 · 60 | Pending | Obtain fresh readings. Aosong timing and chosen driver documentation | When is the first read legal? Does the library cache values? | Timestamped temperature and RH observations | Three timestamped pairs respect timing. Change each control independently and record units and response | 1.4 · Timing evidence |
| 1.5 · 60 | Pending | Distinguish faults from excursions. Aosong range and driver error contract | How is failure reported? What if only one field fails? | Validation and recovery experiment | Record valid, failed, out-of-range and recovered cases. Label injected inputs. No failed sample reported as a valid observation | 1.5 · Data quality |
| 1.6 · 60 ↔ | Optional | Explore analog gas input after 1.3. [Wokwi MQ2](https://docs.wokwi.com/parts/wokwi-gas-sensor) and board ADC manual | What does an ADC count represent? Where can it saturate? | Raw readings and input sweep | Record three simulator settings and corresponding raw values with ADC configuration | 1.6 · Counts and units |
| 1.7 · 45 ↔ | Optional | Assess gas readiness after 1.6. [Winsen](docs/REFERENCES.md) test conditions | What does the simulator omit? What would calibration require? | Conditioning and calibration plan | Cite heater and preheat conditions, name a reference exposure and document two simulation limits | 1.7 · Calibration limits |

## P2 · Timing and duty cycling

| Step · minutes | Status | Goal · concept and source | Questions before coding | What I build | Done when | Note to write |
| --- | --- | --- | --- | --- | --- | --- |
| 2.1 · 45 | Pending | Select cadence. Aosong timing and assignment | What is the shortest event of interest? What delay is acceptable? | Comparison of two periods and event phases | Quantify latency and misses for both on the same timeline. Record a justified period with units | 2.1 · Sampling choice |
| 2.2 · 75 | Pending | Schedule without blocking. Selected framework clock reference | What if work overruns? What happens at timer wrap? | Scheduler and timestamp trace | Compare ten intervals against a declared tolerance. Exercise one wrap boundary with labelled synthetic time and one late iteration | 2.2 · Jitter and wrap |
| 2.3 · 45 ↔ | Pending | Compare power states after 1.2. Chip manual and Wokwi support matrix | Which clocks continue? Which memory survives? | State and wake-source table | Compare awake and at least one sleep state for retention, wake and simulator coverage. Record choice | 2.3 · State retention |
| 2.4 · 75 | Pending | Exercise sleep and wake. Board sleep API and sensor startup timing | Does waking restart execution? When can I trust the next read? | Duty-cycle experiment | Capture three wake/read cycles and check spacing. If unsupported, document the limitation and keep wake verification open | 2.4 · Wake trace |
| 2.5 · 60 | Pending | Estimate battery life. Board schematic and component power tables | What stays powered? Which loads overlap? | [Energy comparison](docs/ENERGY.md) | Two budgets at equal cadence, every current sourced, units checked, lifetime and uncertainty stated | 2.5 · Dominant load |

## P3–P5 · Baselines, required on-device AI, evaluation and submission

| Step · minutes | Status | Goal · concept and source | Questions before coding | What I build | Done when | Note to write |
| --- | --- | --- | --- | --- | --- | --- |
| 3.1 · 60 | Pending | Thresholds, hysteresis and alarm states. DHT22 accuracy and [requirements](docs/README.md) | What happens at equality? Can noise cause chatter? | State diagram and pure detector | Replay entry, noisy boundary, recovery and invalid data against predicted transitions | 3.1 · Alarm semantics |
| 3.2 · 90 | Pending | Compare rolling mean and spread or [EWMA](docs/REFERENCES.md), then assess z-scores | What is normal during startup? What if variance vanishes? | Statistical candidate and reference calculations | Match a hand-worked sequence within stated tolerance and exercise constant input | 3.2 · Assumptions |
| 3.3 · 60 | Pending | Define the learning task. [Course objective](docs/COURSE.md) | What counts as an anomaly? What would leak across splits? | Input, labels and data plan | Record label rationale, independent training, validation and test sequences and class counts | 3.3 · Ground truth |
| 3.4 · 90 | Pending | Develop an initial AI model. AI on Edge chapter | What fits the target? How will I compare against statistics? | Learner-built model and validation run | Record reproducible training settings, validation errors and estimated memory needs | 3.4 · Model choice |
| 3.5 · 90 | Pending | Run inference on the chosen Wokwi board. Runtime manual | Do input units match? Where does timing start? | Sensor-to-model trace | Demonstrate inference on the simulated device for normal and unusual inputs and record outputs | 3.5 · On-device evidence |
| 3.6 · 90 | Pending | Apply one [course technique](docs/COURSE.md). AI on Edge chapter | Which resource is limiting? What could degrade? | Optimized model | Justify quantization, pruning or knowledge distillation, record settings and run the variant on the same board | 3.6 · Optimization |
| 4.1 · 90 ↔ | Deferred | Host verification after 3.1 and harness agreement. Selected test framework manual | Which cases expose state leakage? | Detector unit tests | Record repeatable command and passing boundary, startup, fault and recovery cases | 4.1 · Regression evidence |
| 4.2 · 75 | Pending | Scenario replay. Wokwi part references | What can we actually inject? | [Results table](docs/TESTING.md) | Compare expected and observed baseline, drift, spike, failure and optional gas event. Identify unsupported cases | 4.2 · Simulation limits |
| 4.3 · 75 | Pending | Assess Pareto trade-offs. [Comparison protocol](docs/TESTING.md) | Does one model dominate? What limits the evidence? | Paired evaluation | Report accuracy, latency and bytes for both variants on identical held-out inputs, misses and false alarms. Revisit P2 energy with inference included | 4.3 · Trade-offs |
| 5.1 · 60 | Pending | Prepare source and README. Project traces and manuals | Can another engineer reproduce this? | Source bundle, README, diagram, limitations and energy budget | Reproduce a saved trace from the documented source in a fresh session | 5.1 · Reproduction |
| 5.2 · 30 | Pending | Explain the design from evidence. Decisions and results | Which claim is weakest? What would I measure next? | Interview pitch | Deliver three sentences unaided and defend one quantitative trade-off | 5.2 · Pitch |
| 5.3 · 90 | Pending | Write the report. [Course requirements](docs/COURSE.md) and Report page | Which evidence supports my claims? What assistance did I use? | Learner-written report | Check separate instructions, justify design and results and end with the required AI declaration including tool, model/version and purpose | 5.3 · Evidence |
| 5.4 · 60 | Pending | Demonstrate the prototype. Chapter 3 | Can the viewer follow a reading to a decision? | Learner-recorded video | Replay demo and verify that report, source and video correspond to the same revision | 5.4 · Demo |

## Later

Full local migration, physical power measurements, cloud services, apps and dashboards require a separate scope decision.
