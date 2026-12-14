
# Environmental Anomaly Detection on Edge

An AIoT prototype for environmental anomaly detection on a
resource-constrained STM32 microcontroller.

## Objective

Design, implement and evaluate an embedded system capable of
detecting abnormal environmental conditions through local AI
inference.

The project explores the trade-offs between detection accuracy,
inference latency, memory footprint and energy efficiency.

## Use Case

Environmental condition monitoring of industrial equipment rooms
and electronic control cabinets.

The system monitors temperature and relative humidity to identify
deviations from normal operating conditions.

This prototype is not a certified industrial safety system.

## Hardware

| Component | Specification |
|---|---|
| Board | STM32 NUCLEO-L031K6 |
| Processor | ARM Cortex-M0+, up to 32 MHz |
| SRAM | 8 KB |
| Flash | 32 KB |
| Sensor | DHT22 |
| Interface | Bidirectional digital GPIO |
| Output | Onboard LED and UART |

## System Architecture

Physical environment
    -> DHT22 sensor
    -> GPIO acquisition
    -> Data validation
    -> Preprocessing
    -> Edge AI inference
    -> Anomaly detection
    -> Alert and telemetry

## Technology Stack

- Firmware: C, STM32 HAL
- Simulation: Wokwi Web
- Development: Visual Studio Code
- Model training: Python / PyTorch
- Edge inference: Native C
- Model optimization: Quantization (proposed)
- Version control: Git

## Repository Structure

- `firmware/`: Embedded firmware
- `hardware/`: Circuit configuration
- `ml/`: Datasets, training and model optimization
- `tests/`: Functional and performance validation
- `docs/`: Technical documentation

## Evaluation Metrics

- Detection precision and recall
- False positive rate
- Inference latency
- Model size
- RAM and Flash utilization
- Sampling interval and timing stability
- Energy consumption, if measurable on physical hardware

## Development Roadmap

- [ ] Hardware setup
- [ ] Sensor communication
- [ ] Data acquisition pipeline
- [ ] Dataset collection and preparation
- [ ] Baseline anomaly detection
- [ ] AI model training
- [ ] Embedded inference
- [ ] Model quantization
- [ ] Performance benchmarking
- [ ] Technical report
- [ ] Video demonstration

## Current Status

Initial hardware design and requirements definition.

## Known Limitations

Wokwi does not fully emulate the power-management peripherals
of the selected microcontroller.

Actual low-power behavior and energy consumption require
physical hardware validation.

## Academic Context

Course: Developing the Artificial Intelligence of Things
(2026–2027)

University of Helsinki.

AI assistance is used for conceptual explanations, design
discussion and troubleshooting. Its use must be disclosed
in the final technical report.
