# P1.1 · What can the model observe?

**45 minutes on paper.** Connect the [course objective](../COURSE.md) to a concrete sensing decision before choosing a board, language or model.

## Recall · 5 minutes

1. How do sampling period and frequency relate? Give their units.
2. How does a failed read differ from a valid but unusual observation?

## Read and reason · 10 minutes

Read the performance table and communication timing in the [Aosong DHT22 datasheet](https://cdn.sparkfun.com/assets/f/7/d/9/c/DHT22.pdf). Compare them with [Wokwi controls](https://docs.wokwi.com/parts/wokwi-dht22). Find the constraint on fresh measurements and record its units and section.

Distinguish the physical event, the sensor update, the controller read and the model decision. Each has a time of its own. A model’s inference latency covers only the computation from available input to output. Event detection delay starts at the physical event.

## Experiment · 20 minutes

Assume instantaneous observations, a perfectly periodic clock, no noise and no extra inputs. These are teaching simplifications. Consider two rooms with the same initial conditions and constant humidity. In room A temperature stays at 22 °C. In room B it rises to 30 °C from second 20 up to but excluding second 35, then returns to 22 °C. Treat that excursion as the event of interest for this exercise only.

1. Draw both timelines from 0 to 60 seconds. Mark observations starting at zero, first every 60 seconds, then every 10 seconds. What data reaches the model in each case? Could another model distinguish the rooms from identical inputs?
2. Which wake periods would you schedule? Compare observation opportunities and detection delay. What else would you need to estimate energy per cycle?
3. If optimization halved inference time without changing any samples, which delays could change? Which evidence would you collect to judge accuracy, latency and size together?

## Explain back · 10 minutes

In [step1.1.md](../notes/README.md), include the datasheet citation, two labelled timelines, one observation table for both periods and a three-sentence explanation of what sensing and model optimization can each affect. Mark assumptions. No implementation is needed.

Next, compare eligible boards for memory, compute, sleep, runtime support and testability. Keep your choice open until you can defend it.
