# One-Stage CMOS Operational Amplifier

## Overview

This project presents the design and simulation of a **one-stage CMOS operational amplifier** using **Cadence Virtuoso** and **GPDK 180 nm** technology.

The one-stage op-amp uses a differential input pair with an active load and a tail current source. The design was analyzed to evaluate its frequency response, stability, transient behavior, noise performance, and robustness to device variations.

## Objectives

* Design a one-stage CMOS operational amplifier.
* Analyze the circuit using AC and transient simulations.
* Evaluate gain, bandwidth, unity-gain bandwidth, CMRR, slew rate, THD, phase margin, power consumption, offset voltage, and noise.
* Evaluate circuit robustness using Monte Carlo and PVT analysis.
* Study the stability and dynamic behavior of the amplifier.

## Tools and Technology

| Parameter  | Details                                           |
| ---------- | ------------------------------------------------- |
| EDA Tool   | Cadence Virtuoso                                  |
| Technology | GPDK 180 nm                                       |
| Circuit    | One-Stage CMOS Op-Amp                             |
| Analyses   | AC, Transient, Noise, Monte Carlo, PVT, Stability |

## Circuit Architecture

The one-stage op-amp consists of a **single differential input pair with an active load** and a **tail current source**.

The active load provides differential-to-single-ended conversion and contributes to the voltage gain. The tail current source provides the required bias current for the differential pair.

The one-stage architecture has fewer internal nodes than a multi-stage op-amp, which helps provide faster response.

## Schematic

![One-Stage CMOS Op-Amp Schematic](schematic.png)

## AC Analysis

AC analysis was performed to evaluate the small-signal frequency response and important performance parameters such as voltage gain, bandwidth, unity-gain bandwidth, CMRR, and phase margin.

![AC Analysis](ac_analysis.png)

### AC Performance

| Parameter            |             Result |
| -------------------- | -----------------: |
| Gain                 |           48.23 dB |
| Bandwidth            |          22.68 kHz |
| Unity-Gain Bandwidth |           5.87 MHz |
| CMRR                 |             339 dB |
| Slew Rate            |          2.01 MV/s |
| THD                  |             0.346% |
| Phase Margin         |             89.39° |
| Power Consumption    |              50 µW |
| Offset Voltage Error |           10.20 pV |
| Noise                | 7.87 × 10⁻¹⁵ V/√Hz |

## Transient Analysis

Transient analysis was performed to evaluate the time-domain response of the amplifier.

The input pulse used a **1 µs delay**, **100 mV amplitude**, **10 kHz frequency**, and **1.5 V DC level**. Slew rate and settling behavior were evaluated from the output waveform.

The output swing was verified within the expected range, and minimal overshoot was observed, indicating stable transient behavior.

![Transient Analysis](Transient_analysis.png)

## Stability Analysis

Stability was evaluated using **STB analysis** to determine the phase margin and gain margin.

An **iprobe** was used for measurements such as slew rate and THD without disturbing the DC bias conditions.

The measured phase margin was:

**89.39°**

This indicates a stable closed-loop response under the simulated conditions.

## Monte Carlo Analysis

Monte Carlo analysis was performed using statistical simulations to evaluate the effect of device mismatch on circuit performance.

The analysis showed that the design remained within the required specifications across the simulated samples.

Key observations included:

* Moderate gain variation due to differential-pair mismatch.
* Unity-gain bandwidth remained close to the nominal value.
* Power consumption showed low variation.
* Slew rate remained around 2 MV/s.
* The design demonstrated robustness against device mismatch.

## PVT Analysis

PVT analysis was performed across different process corners and temperatures to evaluate the robustness of the design.

The simulated corners included:

* FF
* TT
* SS
* NN
* SF

The temperature conditions included **0°C, 27°C, and 82°C**, with **VDD = 1.8 V**.

### PVT Observations

| Parameter |  Observed Range |
| --------- | --------------: |
| Gain      |    42.7 – 49 dB |
| UGB       | 5.13 – 6.38 MHz |
| CMRR      |   ~334 – 340 dB |
| Slew Rate |         ~2 MV/s |

## Key Results

The one-stage CMOS operational amplifier achieved:

* **48.23 dB** voltage gain
* **5.87 MHz** unity-gain bandwidth
* **89.39°** phase margin
* **2.01 MV/s** slew rate
* **339 dB** CMRR
* **0.346%** THD
* **50 µW** power consumption
* **10.20 pV** offset voltage error
* **22.68 kHz** bandwidth

## Key Design Concepts

This project provided practical experience with:

* Differential pair design
* Active-load design
* Tail current-source biasing
* CMOS operational amplifier design
* AC frequency-response analysis
* Transient analysis
* Stability analysis
* Phase-margin evaluation
* Noise analysis
* Monte Carlo mismatch analysis
* PVT analysis
* THD and slew-rate measurement

## Conclusion

A **one-stage CMOS operational amplifier** was designed and simulated using **Cadence Virtuoso with GPDK 180 nm technology**.

The design was evaluated using AC, transient, noise, Monte Carlo, PVT, and stability analyses. The simulated results demonstrate a stable amplifier with **48.23 dB gain, 5.87 MHz UGB, 89.39° phase margin, 2.01 MV/s slew rate, and 50 µW power consumption**.

The project provided practical experience in **analog CMOS circuit design, biasing, frequency-response analysis, stability evaluation, and robustness analysis**.
