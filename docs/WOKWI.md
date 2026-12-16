# Wokwi browser workflow

**Pending platform selection.** There is no project URL yet. No local installation is required for this stage.

1. After theory, check the course instructions and record the board, language and rationale in [Decisions](DECISIONS.md).
2. Open [Wokwi](https://wokwi.com/) and select the agreed template. Record the board model and library versions available in the editor.
3. Add the [DHT22](https://docs.wokwi.com/parts/wokwi-dht22) and document the wiring in [Hardware](HARDWARE.md). The learner writes the sketch.
4. Start simulation using Play or the [editor shortcut](https://docs.wokwi.com/keyboard-shortcuts). Observe the serial monitor. Change one sensor control at a time and record the simulated time and output.
5. Stop and restart to check reproducibility. Record the project link if shareable, revision, inputs and expected output in the README. Preserve actual traces in [Testing](TESTING.md).

If compilation fails, capture the first diagnostic and selected target. If output is missing, record startup behaviour and serial configuration before drawing conclusions about the sensor. Use simulated timestamps for timing checks. Browser wall time can differ from simulated time per the [Wokwi FAQ](https://docs.wokwi.com/faq).
