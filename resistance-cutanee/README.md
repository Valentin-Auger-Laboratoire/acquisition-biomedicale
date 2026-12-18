# Skin resistance measurement

## Objective

Measure the electrical resistance of the skin (electrodermal response) and track its changes, which reflect autonomic nervous system activity through sweating. Wearable devices use this kind of measurement to estimate stress, emotion or effort.

## Physical principle

Skin resistance depends mainly on sweat gland activity. When sweating increases (stress, effort, stimulation), the ion-rich sweat makes the skin more conductive, so its resistance drops.

To measure it, two electrodes are placed on the skin and a very small current flows through it. The resulting voltage depends on the skin resistance *R*skin. The skin is therefore placed in a **Wheatstone bridge**, which turns a change in resistance into a potential difference.

With *E* = 5 V, *R*1 = *R*2 = 330 kΩ and *R*3 = 200 kΩ:

$$V_+ = E\,\frac{R_2}{R_1 + R_2} = 2.5\ \text{V} \qquad V_- = E\,\frac{R_\text{skin}}{R_3 + R_\text{skin}}$$

The bridge is balanced (*V*+ = *V*−) when *R*skin = *R*3 = 200 kΩ. The current through the skin stays below *E*/*R*3 = 25 µA, which is safe.

## Circuit

### Initial circuit: Wheatstone bridge and amplifier

![Initial circuit diagram](images/schema-montage-initial.png)

At first we wanted to balance the bridge at rest, then track the imbalance voltage caused by stimuli.

### Final circuit: bridge, differential amplifier and low-pass filter

![Final circuit diagram](images/schema-montage-final.png)

| Component | Role |
|---|---|
| *E* = +5 V | Powers the bridge |
| *R*1 = *R*2 = 330 kΩ | Reference divider: sets *V*+ to 2.5 V |
| *R*3 = 200 kΩ | Resistor of the measuring branch, in series with the skin; sets the balance point |
| *R*skin (electrodes) | Sensing element: its resistance changes with sweating |
| Op-amp wired as a **differential amplifier** | Amplifies the difference *V*+ − *V*− between the two bridge midpoints and rejects the common-mode voltage |
| *R* = 330 kΩ and *C* = 0.47 µF | Output RC low-pass filter: keeps the slow skin-resistance component and removes noise (including 50 Hz mains) |

> **Correction to the original report:** one section of the report described the stage after the bridge as a "charge-to-voltage converter". It is actually a **differential amplifier**: it amplifies the bridge imbalance voltage, and the skin supplies no charge to convert.

The circuit was powered at ±5 V from the VirtualBench, which also supplied the bridge's +5 V.

## Cut-off frequency

$$f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi \times 330\ \text{k}\Omega \times 0.47\ \mu\text{F}} \approx 1.03\ \text{Hz}$$

> **Correction to the original report:** the final filter does use **330 kΩ and 0.47 µF**, as on the diagram. The cut-off frequency is therefore about 1.03 Hz.

Electrodermal changes lie mostly below 1 Hz, so the filter keeps them. At 50 Hz, attenuation reaches about 34 dB.

## Tests and observations

**Amplifier check with a sine wave.** We injected a 10 mV peak-to-peak sine wave at 110 Hz. The red trace (amplifier output) shows an amplified sine wave: the measured amplitude is 57.5 mV, a gain of roughly 6 including noise. The yellow trace (filter output) is flat: at 110 Hz the filter attenuates by about 40 dB, which matches *f*c ≈ 1 Hz.

![110 Hz test](images/oscillo-test-sinus-110hz.png)

**Changing finger pressure on the electrodes.** The raw signal (red) shows large spikes and a lot of noise from movement. The filtered signal (yellow) removes these sudden changes.

![Changing pressure on the electrodes](images/oscillo-appui-doigt.png)

**Simulated sweating with salt water.** To reproduce light sweating in a controlled way, we applied salt water to the measuring area. The ions increase skin conductivity, so its resistance drops. The report states that the filtered channel made it possible to follow the corresponding voltage change without ambient interference.

![Simulated sweating with salt water](images/oscillo-eau-salee.png)

## Difficulties and limitations

- **Hard to balance the bridge**: skin resistance varies widely between people and with humidity. A fixed *R*3 cannot balance the bridge in every case.
- **Sensitivity to interference**: 50 Hz mains noise and artefacts from electrode movement.
- **Weak useful signal**: without amplification and filtering, the direct oscilloscope display was not stable.
- **Undocumented gain**: the resistors that set the differential amplifier's gain are not on the diagram. The value of about 6 is estimated from the measurement.
- **Slow change hard to see on the captures**: at 200 mV/div, the slow change on the filtered channel is not clearly visible in the salt-water capture. A longer recording at a more sensitive scale would be needed.
- **Filter loading**: the oscilloscope input impedance (1 MΩ) is not much larger than 330 kΩ. It reduces the amplitude and slightly shifts the actual cut-off frequency.

## Possible improvements

- Replace *R*3 with a **potentiometer** to balance the bridge for each person.
- Use an **instrumentation amplifier** (better common-mode rejection, gain set by a single resistor).
- Add a **buffer** after the filter, or switch to a second-order active filter with a lower cut-off (0.5 Hz, for example).
- Use Ag/AgCl gel electrodes attached to a stable spot (finger phalanges) to limit motion artefacts.
- Digitise the signal to compute *R*skin continuously and separate the tonic component (baseline level) from the phasic component (responses to stimuli).
