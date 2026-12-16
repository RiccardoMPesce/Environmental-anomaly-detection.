# Architecture · proposed boundaries

No firmware exists yet. The diagram describes responsibilities for review after theory.

```text
Wokwi sensor → acquisition → quality check → on-device inference → alarm reporting
                 ↑                 ↓                                   ↓
          scheduling         fault evidence                 serial monitor
```

| Boundary | Review question |
| --- | --- |
| Acquisition | Which units, timestamp and read status travel together? |
| Quality | Can a failed transaction be mistaken for an environmental event? |
| Model | What inputs, units and history does inference require? Will model storage and peak working memory fit? |
| Detection | Can the same inputs and initial state be replayed without board APIs? |
| Scheduling | Which state must survive sleep? |
| Reporting | How can an observer reconstruct an alarm transition? |

Keep board libraries outside the detector so recorded sequences can later be replayed on a host. Record the actual interfaces and source links here once the learner builds them.
