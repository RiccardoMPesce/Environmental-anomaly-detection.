# Hardware scope

| Part | Role | Evidence to collect |
| --- | --- | --- |
| DHT22 | Required digital temperature and relative humidity | Units, range, accuracy, startup and minimum interval from [Aosong](REFERENCES.md) |
| MQ2 | Optional analog gas channel | ADC range, heater assumptions, calibration conditions and limitations |
| Controller | Open | Course eligibility, timing, sleep and wake support, toolchain and host testing |

## Simulation versus device

The [Wokwi MQ2 model](https://docs.wokwi.com/parts/wokwi-gas-sensor) produces immediate readings. The [Winsen MQ-2 manual](https://www.winsen-sensor.com/d/files/PDF/Semiconductor%20Gas%20Sensor/MQ-2%20%28Ver1.4%29%20-%20Manual.pdf) specifies over 48 hours of preheating under standard test conditions. Keep conditioning, restart behaviour and simulator behaviour separate. A simulator setting cannot establish physical calibration.

## Wiring record after platform selection

| Part pin | Board pin | Supply or logic level | Reason | Source |
| --- | --- | --- | --- | --- |

Document each connection and diagram attribute here, including any simulation-only assumptions. Add a circuit diagram once built.
