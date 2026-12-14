
# Environmental Anomaly Detection on a Resource-Constrained Edge Device

**Author:** Riccardo Maria Pesce
**Course:** Developing the Artificial Intelligence of Things
**Institution:** University of Helsinki
**Academic Year:** 2026–2027
**Version:** 0.1
**Status:** Preliminary design

---

## Abstract

To be completed after experimental evaluation.

## 1. Introduction

### 1.1 Problem Definition

Describe the need for environmental anomaly detection
in equipment rooms and industrial environments.

Explain the consequences of abnormal temperature and humidity
conditions and the potential benefits of local detection.

### 1.2 Project Objective

Develop an AIoT prototype capable of acquiring environmental
measurements and executing anomaly detection directly on a
resource-constrained microcontroller.

Evaluate the trade-offs between detection performance,
inference latency and model size.

### 1.3 Scope

- Temperature and relative humidity monitoring.
- Periodic sensor acquisition.
- Local AI inference.
- Model optimization.
- Anomaly reporting.
- Experimental performance evaluation.

## 2. System Requirements

### 2.1 Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Acquire temperature and humidity |
| FR-02 | Validate sensor measurements |
| FR-03 | Sample data periodically |
| FR-04 | Execute local anomaly detection |
| FR-05 | Signal detected anomalies |
| FR-06 | Report measurements through UART |

### 2.2 Non-Functional Requirements

| ID | Requirement | Preliminary target |
|---|---|---|
| NFR-01 | Sampling period | 5 seconds |
| NFR-02 | SRAM utilization | Within 8 KB |
| NFR-03 | Flash utilization | Within 32 KB |
| NFR-04 | Inference deadline | Within sampling period |
| NFR-05 | External inference dependency | None |
| NFR-06 | Energy efficiency | Duty-cycled operation |

Targets must be refined and validated experimentally.

## 3. Hardware Architecture

### 3.1 Microcontroller Selection

Selected board: STM32 NUCLEO-L031K6.

Design considerations:

- Required computational capacity.
- Available memory.
- Digital peripheral support.
- Low-power capabilities.
- Embedded AI model constraints.

Explain why this board is appropriate and compare it with
alternative microcontrollers.

### 3.2 Sensor Selection

Selected sensor: DHT22.

Discuss:

- Measured physical quantities.
- Measurement range and accuracy.
- Digital communication protocol.
- Sampling constraints.
- Power requirements.

### 3.3 Electrical Interface

| DHT22 | STM32 |
|---|---|
| VCC | 3.3 V |
| DATA | PA12 / D2 |
| NC | Not connected |
| GND | Ground |

Proposed external pull-up: 10 kOhm.

### 3.4 Circuit Diagram

TODO: Insert validated circuit diagram.

## 4. Firmware Architecture

### 4.1 Peripheral Initialization

### 4.2 Sensor Driver

### 4.3 Timing and Sampling Strategy

### 4.4 Data Validation and Error Handling

### 4.5 Buffering and Preprocessing

### 4.6 Power Management

## 5. Machine Learning Methodology

### 5.1 Definition of Normal and Anomalous Conditions

### 5.2 Dataset Generation and Collection

### 5.3 Baseline Method

### 5.4 Model Selection and Justification

### 5.5 Training and Validation

### 5.6 Anomaly Score and Decision Threshold

## 6. Edge Deployment

### 6.1 Model Representation

### 6.2 Inference Implementation

### 6.3 Memory Management

## 7. Model Optimization

### 7.1 Selected Optimization Technique

### 7.2 Quantization Strategy

### 7.3 Accuracy-Latency-Size Trade-off

## 8. Experimental Evaluation

### 8.1 Experimental Setup

### 8.2 Functional Testing

### 8.3 Detection Performance

### 8.4 Inference Latency

### 8.5 Memory Footprint

### 8.6 Energy Efficiency

## 9. Results and Discussion

## 10. Limitations and Future Work

Wokwi simulation limitations must be distinguished from actual
microcontroller limitations.

Physical energy consumption cannot be established solely
through functional simulation.

## 11. Conclusion

## References

- STM32 NUCLEO-L031K6 documentation.
- STM32L031K6 datasheet and reference manual.
- DHT22 datasheet.
- Wokwi hardware documentation.
- Course materials.

## Appendix A — AI Tool Usage Declaration

- Tool: ChatGPT
- Model: GPT (v6.2)
- Purpose: conceptual explanations, preliminary architecture
  discussion, documentation scaffolding and troubleshooting.
