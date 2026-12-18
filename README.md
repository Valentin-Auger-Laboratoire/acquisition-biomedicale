# Biomedical signal acquisition

Lab work in pairs, ECUE 325 Wearable Measurement Systems (Systèmes de mesures nomades), EPISEN.

This repository presents two analogue acquisition chains for physiological signals, from the sensor to the oscilloscope display: sensor, op-amp conditioning and low-pass filtering.

## Projects

| Project | Measured quantity | Measurement chain | Filter cut-off frequency |
|---|---|---|---|
| [Pulse detection with a piezoelectric sensor](pouls-piezoelectrique/) | Carotid artery vibrations | Piezoelectric sensor → charge amplifier → RC filter (1 MΩ / 0.47 µF) | ≈ 0.34 Hz |
| [Skin resistance measurement](resistance-cutanee/) | Electrical resistance of the skin | Electrodes → Wheatstone bridge → differential amplifier → RC filter (330 kΩ / 0.47 µF) | ≈ 1.03 Hz |

Each folder has a README covering the objective, physical principle, circuit and role of each component, cut-off frequency calculation, tests, limitations and possible improvements. Diagrams and oscilloscope captures are in `images/`.

## Equipment

- Operational amplifiers
- Lab resistors and capacitors
- Piezoelectric sensor (project 1) and skin electrodes (project 2)
- NI VirtualBench: mixed-signal oscilloscope, DC power supply and function generator (used to test the project 2 amplifier)
