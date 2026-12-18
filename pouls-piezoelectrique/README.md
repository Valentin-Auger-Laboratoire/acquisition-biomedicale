# Pulse detection with a piezoelectric sensor

## Objective

Detect the heartbeat from the mechanical vibrations that the carotid artery transmits to the neck. A piezoelectric sensor converts these vibrations into an electrical signal, which is then conditioned (conversion and filtering) and displayed on an oscilloscope.

## Physical principle

A piezoelectric material becomes polarised when it is deformed: mechanical stress produces an electric charge *Q* proportional to the applied force (direct piezoelectric effect). The sensor therefore acts as a **charge source** in parallel with a small internal capacitance. The charge is very small and leaks into the impedance of the measuring instrument, so it is not measured directly: an operational amplifier first converts it into a voltage.

To a first approximation, an ideal charge amplifier with a feedback capacitor *C*f gives:

$$V_{out} = -\frac{Q}{C_f}$$

## Circuit

### Initial circuit: charge amplifier only

![Initial circuit diagram](images/schema-montage-initial.png)

At first we wanted to keep only the positive half of the signal, then work out the beat period in software. That circuit did not produce a usable oscilloscope display. We therefore kept the full signal and added a charge amplifier.

| Component | Role |
|---|---|
| Piezoelectric sensor | Converts neck vibrations into electric charge |
| Op-amp (− input to the sensor, + input to ground) | Holds the sensor at zero potential (virtual ground) and outputs a voltage proportional to the charge |
| *C*f = 10 pF (feedback) | Sets the charge-to-voltage gain (*V*out = −*Q*/*C*f) |
| *R*f = 1 MΩ (feedback, in parallel with *C*f) | Discharges *C*f to prevent drift and output saturation; largest value available in the lab |
| NI VirtualBench oscilloscope | Displays the output voltage |

The op-amp was powered at ±9 V from the VirtualBench supply.

### Final circuit: added RC low-pass filter

![Final circuit diagram](images/schema-montage-final.png)

| Component | Role |
|---|---|
| *R* = 1 MΩ | Series resistor of the low-pass filter (largest value available) |
| *C* = 0.47 µF | Filter capacitor to ground |

The two oscilloscope channels show at the same time the raw signal at the charge amplifier output (red trace) and the filtered signal (yellow trace).

## Cut-off frequency

For a first-order RC filter:

$$f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi \times 1\ \text{M}\Omega \times 0.47\ \mu\text{F}} \approx 0.34\ \text{Hz}$$

> **Correction to the original report:** the report stated C = 0.47 nF. The value actually used, and shown on the diagram, is **0.47 µF**. With 0.47 nF the cut-off would have been about 340 Hz.

## Tests and observations

**Sensor pressed with a finger, no filter.** Each press produces a clear voltage spike (measured peak-to-peak amplitude: 1.18 V). The sensor responds well to mechanical stress, but the signal is noisy.

![Raw signal when pressing with a finger](images/oscillo-brut-doigt.png)

**Sensor tapped with a finger, with filter.** The raw signal (red) shows very large spikes and a lot of noise. The filtered signal (yellow) is much smoother: sudden changes and high-frequency noise are strongly attenuated.

![Raw and filtered signals while tapping](images/oscillo-filtre-doigt.png)

**Sensor on the carotid artery.** The signal produced by the heartbeat is very small. The filtered signal remains hard to interpret because the useful signal is about as large as the noise.

![Measurement on the carotid artery](images/oscillo-carotide.png)

## Difficulties and limitations

- **Initial circuit unusable**: keeping only the positive half-wave did not give a stable oscilloscope display.
- **Very weak carotid signal**: the signal-to-noise ratio is too low to read the beats clearly.
- **Cut-off frequency too low**: a resting pulse is roughly 1 to 1.7 Hz (60 to 100 beats per minute). With *f*c ≈ 0.34 Hz, the filter already attenuates the pulse fundamental (gain of about 0.27 at 1.2 Hz). It therefore removes part of the signal being measured.
- **Charge amplifier time constant**: with *R*f = 1 MΩ and *C*f = 10 pF, the amplifier's lower cut-off is 1/(2π·*R*f·*C*f) ≈ 16 kHz. At heart-rate frequencies the circuit does not really work as a charge amplifier. It mainly responds to fast changes in charge, which favours spikes over the slow pulse component.
- **Oscilloscope loading the filter**: the oscilloscope input impedance (1 MΩ) is close to *R*. It forms a voltage divider with the filter and shifts the actual cut-off frequency.
- **Fixed component set**: values were picked from what the lab had, not from a specification.

## Possible improvements

- Use a **band-pass** filter of about 0.5 to 10 Hz to keep the pulse fundamental and first harmonics while removing slow drift and noise.
- Use a much larger feedback resistor (100 MΩ to 1 GΩ) or a larger *C*f, so the amplifier's lower cut-off drops below 0.5 Hz.
- Add an **amplification stage** after the charge amplifier and a **buffer** before the oscilloscope.
- Improve the mechanical coupling (soft mount, constant pressure) and shield the wiring.
- Digitise the signal (DAQ board or microcontroller) and compute the heart rate in software (autocorrelation, FFT or peak detection).
