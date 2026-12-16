# VitalWatch IoT: patient monitoring simulator and alert system

**▶ [Try the demo](https://valentin-auger-laboratoire.github.io/portfolio/demos/vitalwatch/)**

![Simulated sepsis: vital signs, threshold alarms and NEWS2 score](images/sepsis.png)

> Patient, sensor and network are **simulated**. Study project, **not a medical device**.

## The problem
A connected sensor at the patient's bedside sends vital signs to the nurses' station. Two difficulties:
- the **network is not perfect**: messages get lost, arrive late or out of order, and the link can drop;
- **alarms** must be reliable. Too many false alarms and the team ends up ignoring them. Too few and a deterioration is missed.

## What the code does
- **Virtual patient**: heart rate, respiratory rate, SpO2, systolic blood pressure and temperature, with five scenarios (stable, progressive sepsis, desaturation, oximeter slipping off the finger, degraded network).
- **IoT sensor**: one measurement every 10 s, sent as JSON with a sequence number, as on an MQTT bus.
- **Network**: losses, variable latency, reordering, outages.
- **Central monitor**:
  - puts messages back in order and counts losses;
  - reports a **lost link** after 60 s without a measurement;
  - triggers **threshold alarms** with **persistence** (30 s) and **hysteresis**, so it does not ring on an isolated spike or flicker around the threshold;
  - recognises an **oximeter artefact** (collapsed SpO2 with an implausible heart rate) and raises a **technical** "check the sensor" alarm instead of a clinical one;
  - computes **NEWS2** every 5 minutes, on the medians of the last 5 minutes, and reports every rise in the response level.

## Usage
```bash
python simulateur.py            # all 5 scenarios
python simulateur.py sepsis
```
Example output (the program prints in French):
```
== Scénario sepsis : 2160 mesures émises, 2114 reçues, 46 déclarées perdues
   2 h 35  [NEWS2] score 5 : niveau de réponse moyen
   2 h 45  [NEWS2] score 7 : niveau de réponse élevé
   3 h 19  [clinique] ALARME fr trop haute (26)
   3 h 22  [clinique] ALARME pas trop basse (89)
```
NEWS2, which combines several slightly abnormal vital signs, reaches the high level **34 minutes before** the first threshold alarm.

## Files
| File | Contents |
|---|---|
| `demo/` | web demo (copy of the one on the portfolio), with its tests: `node demo/tests/test.js` |
| `vitalwatch/news2.py` | NEWS2 scoring (SpO2 scale 1) and response levels |
| `vitalwatch/simulation.py` | virtual patient, sensor, imperfect network |
| `vitalwatch/moniteur.py` | reordering, clinical and technical alarms, NEWS2 |
| `simulateur.py` | alert log for each scenario |
| `figures.py` | figure above (matplotlib) |
| `tests/test_vitalwatch.py` | 43 checks: `python tests/test_vitalwatch.py` |

Among other things, the tests check every boundary of the NEWS2 scale, that a 20 s spike triggers nothing, that a value oscillating around a threshold gives a single alarm, that an artefact never triggers a clinical alarm, that messages delivered out of order produce exactly the same log, and that a stable patient generates no alert.

## Limitations
- Vital signs simulated with simple trends, without a real physiological model.
- No real MQTT broker or encryption: transport is simulated inside the program.
- Indicative alarm thresholds: in practice they are set patient by patient.

Dependency: `numpy` (and `matplotlib` for the figure). Written in 2026.
