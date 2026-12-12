<div align="center">

<img src="docs/banner.png" alt="Single-channel BLDC ESC" width="100%"/>

**A 52.6 × 31 mm, 4-layer brushless motor ESC: STM32G431 + TI DRV8300 gate driver, 12 MOSFETs (two in parallel per switch), phase-current sensing, back-EMF sensing and its own 10 V / 5 V / 3.3 V supplies.**

![STM32](https://img.shields.io/badge/STM32-G431-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Gate driver](https://img.shields.io/badge/gate%20driver-DRV8300-c00000?style=for-the-badge)
![Layers](https://img.shields.io/badge/PCB-4%20layer-f97316?style=for-the-badge)
![EasyEDA](https://img.shields.io/badge/EasyEDA-Pro-1677FF?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)

</div>

---

<img src="docs/pcb_layout.png" alt="PCB layout of the ESC" width="100%"/>
<sub>Motor phase pads (SHA / SHB / SHC) on the left, battery pads (+ / −) on the right, STM32G431 (U3) in the middle, wide PVDD copper along the bottom.</sub>

## What it is

An electronic speed controller (ESC) drives one brushless (BLDC) motor, like the ones on a drone or RC plane. It takes a throttle signal from the flight controller and switches the battery across the motor's three phases in the right order, thousands of times a second.

This board has the parts used by modern open-source ESC firmware: a fast Cortex-M4 microcontroller with motor-control timers, a three-phase gate driver, back-EMF sensing for sensorless commutation, and a current shunt. The STM32G431 is a supported MCU family in **AM32**, the open-source ESC firmware.

## How it works

```text
 Battery + ──┬── SMBJ18A TVS ── bulk caps ──► PVDD ──────────────┬───────────────────────┐
             │                                                   │                       │
             ├─► 78L10 ──► +10 V ──► DRV8300 (gate drive)        │   3 half-bridges      │
             │                       ▲  INHx / INLx              ├─► Phase A (Q1–Q4) ──► SHA ─┐
             └─► SY8303 buck ──► +5 V ──► RT9013 ──► +3.3 V      ├─► Phase B (Q5–Q8) ──► SHB ─┼─► motor
                                         │                       └─► Phase C (Q9–Q12) ─► SHC ─┘
                                         ▼                                │
 Throttle ──► PESD5V0 + 1 kΩ ──► STM32G431 ◄── back-EMF dividers ◄────────┘
 (PWM/DShot)                    TIM1 CH1-3 + CH1N-3N ──► DRV8300
 Telemetry ◄────────────────── PB TX         ◄── INA181A3 ◄── 0.5 mΩ shunt (PGND)
                                              ◄── battery voltage divider
```

- **Power stage:** twelve **AON6360** N-MOSFETs (30 V, DFN 5×6). Each phase is a half-bridge, and each switch is **two MOSFETs in parallel** to share the current and heat. Each gate has its own 10 Ω resistor and a 10 kΩ pull-down.
- **Gate driver:** a **TI DRV8300** three-phase driver with bootstrap capacitors for the high side. The microcontroller's **TIM1** drives it with three complementary PWM pairs (CH1–3 and CH1N–3N).
- **Microcontroller:** an **STM32G431C6** (Cortex-M4F, 170 MHz) with an 8 MHz crystal. It has the analog comparators and ADCs that sensorless firmware uses to detect the zero crossings.
- **Sensing:**
  - **Back-EMF:** each phase goes through a 47 kΩ / 6.8 kΩ divider with a 1 nF filter. A virtual neutral is built from three 47 kΩ resistors.
  - **Battery voltage:** the same 47 kΩ / 6.8 kΩ divider ratio, giving about 26 V full scale.
  - **Current:** a **0.5 mΩ** shunt in the ground return, read by an **INA181A3** amplifier (gain 100). That gives about 66 A full scale at 3.3 V.
- **Supplies:**
  - **78L10:** +10 V for the gate driver.
  - **SY8303** synchronous buck: +5 V. Its 100 kΩ / 13.7 kΩ feedback divider gives 4.98 V.
  - **RT9013** LDO: +3.3 V for the MCU.
- **Protection:**
  - An **SMBJ18A** TVS diode on the battery input.
  - A **PESD5V0** ESD diode with a 1 kΩ series resistor on the throttle input.
- **Interfaces:**
  - Throttle (PWM / DShot) and telemetry pads.
  - SWD pads (CLK, DIO, 3.3 V, GND) for flashing.
  - A pad for a temperature sensor (TH).
  - Test points on every rail and phase.

## Specs

| | |
|---|---|
| Size | 52.6 × 31.0 mm, 4-layer |
| Input | 3–4S LiPo (the 78L10 gate-drive regulator needs about 12 V in; SMBJ18A TVS, 30 V MOSFETs) |
| MCU | STM32G431C6T6, 170 MHz Cortex-M4F |
| Gate driver | TI DRV8300DPWR |
| MOSFETs | 12 × AON6360 (2 in parallel per switch) |
| Current sense | 0.5 mΩ shunt + INA181A3, ~66 A full scale |
| On-board rails | +10 V (gate drive), +5 V (buck), +3.3 V (LDO) |
| Firmware | Not included. The hardware follows the AM32 / sensorless-BLDC pattern (BEMF dividers, virtual neutral, TIM1 complementary PWM). |

## Schematic

<img src="docs/schematic.png" alt="Schematic of the ESC" width="100%"/>

## Files

| File | What |
|---|---|
| [`easyeda/single-channel-bldc-esc.epro2`](easyeda/single-channel-bldc-esc.epro2) | Full EasyEDA Pro project (schematic + 4-layer PCB). Open it in EasyEDA Pro to export Gerbers, pick-and-place or 3D. |
| [`BOM.csv`](BOM.csv) | Bill of materials with LCSC part numbers |
| [`docs/`](docs) | Schematic and layout images |

## Status

The design is complete and the board has not been manufactured or tested yet. The current rating depends on cooling and on copper thickness, so treat the shunt range as the sensing limit, not as a continuous rating.

## Applications

- Driving a BLDC motor in a drone, wing or robot
- Learning ESC design: gate drive, shunt sensing, back-EMF
- Base for sensorless or FOC firmware experiments

## FAQ

<details><summary><b>Why STM32G431?</b></summary>

It has fast comparators, op-amps and timers that suit motor control, and is used by modern open ESC firmware.

</details>

<details><summary><b>Why 12 MOSFETs?</b></summary>

Two in parallel per switch lowers resistance and heat at high current.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **BLDC ESC PCB** · **STM32G431 ESC** · **DRV8300 ESC** · **open source ESC hardware** · **brushless motor controller PCB** · **AM32 ESC**.


## More projects

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/custom-flight-controller-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/custom-flight-controller-pcb/main/docs/banner.png" alt="STM32F405 flight controller"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/custom-flight-controller-pcb">STM32F405 flight controller</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/ardupilot-log-doctor"><img src="https://raw.githubusercontent.com/Prateek-elec/ardupilot-log-doctor/main/docs/banner.png" alt="ArduPilot Log Doctor"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/ardupilot-log-doctor">ArduPilot Log Doctor</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/uart-to-can-gps-adapter"><img src="https://raw.githubusercontent.com/Prateek-elec/uart-to-can-gps-adapter/main/docs/banner.png" alt="UART-to-CAN GPS adapter"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/uart-to-can-gps-adapter">UART-to-CAN GPS adapter</a></b></sub></td>
</tr>
</table>

## License

MIT, see [LICENSE](LICENSE).

---

<div align="center">

### Found this useful?

**Drop a ⭐ so more builders find it, and share it with someone who'd build one.**

[![Share on X](https://img.shields.io/badge/share%20on-X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=Single-channel%20BLDC%20ESC%2C%20open%20source%20on%20GitHub&url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fsingle-channel-bldc-esc)
[![Share on LinkedIn](https://img.shields.io/badge/share%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fsingle-channel-bldc-esc)
[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>

---

<div align="center" id="support-this-project">

### ⭐ If this project helped you, give it a star

Stars help other engineers find it. Questions or ideas? Open an [issue](https://github.com/Prateek-elec/single-channel-bldc-esc/issues).

[![GitHub stars](https://img.shields.io/github/stars/Prateek-elec/single-channel-bldc-esc?style=social)](https://github.com/Prateek-elec/single-channel-bldc-esc/stargazers)
[![Share on X](https://img.shields.io/badge/Share-on%20X-000000?style=flat-square&logo=x)](https://twitter.com/intent/tweet?text=Check%20out%20single-channel-bldc-esc%20by%20%40Prateek-elec%20on%20GitHub%20&url=https%3A//github.com/Prateek-elec/single-channel-bldc-esc)
[![Share on LinkedIn](https://img.shields.io/badge/Share-on%20LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A//github.com/Prateek-elec/single-channel-bldc-esc)

**Need a PCB like this designed?** [I'm available for freelance work](mailto:prateeksarkar07@gmail.com?subject=Freelance%20PCB%20design) · [More projects](https://github.com/Prateek-elec)

</div>
