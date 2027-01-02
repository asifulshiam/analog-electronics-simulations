# Analog Electronics Simulations

NI Multisim simulations of analog electronics circuits: diodes, BJTs, MOSFETs, and passive RC/RL circuits.

## Contents

- `simulations/` — .ms14 files (NI Multisim 14)
- `simulations/rc/` — RC circuit simulations + oscilloscope screenshots
- `simulations/rl/` — RL circuit simulations + oscilloscope screenshots
- `screenshots/` — PNG captures from all experiments

## Experiments

### Exp 1 — I-V Characteristics of Diode
Forward and reverse bias behavior of a 1N4007 diode. Threshold voltage observation and load line construction.

### Exp 2 — Diode Rectifier Circuits
Half-wave and full-wave bridge rectifiers. Filter capacitor effect: no cap → 0.22 µF → 10 µF.

| Half-wave, no cap | Half-wave, 0.22 µF | Half-wave, 10 µF |
|---|---|---|
| ![](screenshots/halfwave/lab2without.PNG) | ![](screenshots/halfwave/capacitor22.PNG) | ![](screenshots/halfwave/capacitor10.PNG) |

| Full-wave, no cap | Full-wave, with cap |
|---|---|
| ![](screenshots/fw/wc.PNG) | ![](screenshots/fw/fullwwc.PNG) |

### Exp 3 — Clipper and Clamper Circuits
Series clipper, parallel clipper (biased), and DC clamper. Input triangular wave, Vb swept 0–5 V.

![Clipper output](screenshots/clipper.PNG)

### Exp 4 — Zener Diode Applications
Reverse-bias I-V characteristics of a Zener diode, load regulation, and line regulation. Simulated with an 8.2 V Zener (BZT52H-C8V2).

| I-V setup | I-V curve | Load regulation | Line regulation |
|---|---|---|---|
| ![](screenshots/pot/t1.PNG) | ![](screenshots/pot/2_i-v.PNG) | ![](screenshots/pot/2_220_vl.PNG) | ![](screenshots/pot/3.PNG) |

### Exp 5 — BJT CE Characteristics (2N2222)
Input characteristics (IB vs VBE) and output characteristics (IC vs VCE) at IB = 20 µA and 30 µA. β extraction and Q-point.

| Varying VCC | Varying VBB | Output measurement |
|---|---|---|
| ![](screenshots/lab5/input/5_1%20varying%20Vcc.PNG) | ![](screenshots/lab5/input/5_3%20varying%20vbb.PNG) | ![](screenshots/lab5/output/5_3%20varying%20Vcc%20to%20measure%20Vce,%20Vrc.PNG) |

### Exp 6 — BJT Biasing (Fixed vs Self Bias)
Q-point stability comparison using 2N2222 and BD135 transistors with different β values.

| Setup | Varying RB | VCE at VCC/2 |
|---|---|---|
| ![](screenshots/lab6/6_1%20setup%20Vce%20and%20Vrc.PNG) | ![](screenshots/lab6/6_2%20varying%20Vrb.PNG) | ![](screenshots/lab6/6_3%20observe%20Vce%20at%20half.PNG) |

### Exp 7 — MOSFET Switching Characteristics (IRF540)
Enhancement NMOS as a switch. VGS swept to observe channel formation. VDD = 15 V and 20 V.

| Channel off | Channel on |
|---|---|
| ![](screenshots/lab7/7_1%20channel%20is%20not%20created.PNG) | ![](screenshots/lab7/7_2%20channel%20created.PNG) |

### RC Circuits
Charging, discharging, and time constant measurement on oscilloscope.

| Charging | Discharging | Time constant |
|---|---|---|
| ![](simulations/rc/charging%20voltage.jpg) | ![](simulations/rc/discharge%20voltage.jpg) | ![](simulations/rc/time.jpg) |

### RL Circuits
Transient step response for two RL configurations on oscilloscope.

| Two-channel oscilloscope | Tektronix oscilloscope |
|---|---|
| ![](simulations/rl/circuit.jpg) | ![](simulations/rl/digital%20oscilloscope.jpg) |

## Tools

- NI Multisim 14 (Windows only) — open `.ms14` files with Multisim 14.0 or later
- No Multisim? The screenshots above show the results without it

## License

MIT — see [LICENSE](LICENSE). Free for educational reuse.

## Author

GitHub: [asifulshiam](https://github.com/asifulshiam)
