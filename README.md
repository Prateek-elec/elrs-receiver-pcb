<div align="center">

<img src="docs/banner.png" alt="DIY ExpressLRS Receiver" width="100%"/>

**A tiny, open-source ELRS receiver you can study, modify and build: ESP8285 + Semtech SX1280, U.FL antenna, 4-pad UART output, designed in KiCad 9.**

![KiCad](https://img.shields.io/badge/KiCad-9.0-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![ExpressLRS](https://img.shields.io/badge/ExpressLRS-2.4%20GHz-0ea5e9?style=for-the-badge)
![Status](https://img.shields.io/badge/status-layout%20complete-f59e0b?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)

</div>

---

<p align="center">
[![View PCB in browser](https://img.shields.io/badge/View_PCB-in_browser-6E40C9?style=for-the-badge&logo=kicad&logoColor=white)](https://kicanvas.org/?github=https://github.com/Prateek-elec/elrs-receiver-pcb/blob/main/hardware/kicad/elrs_receiver.kicad_pcb)
[![View schematic](https://img.shields.io/badge/View-schematic-0E7490?style=for-the-badge&logo=kicad&logoColor=white)](https://kicanvas.org/?github=https://github.com/Prateek-elec/elrs-receiver-pcb/blob/main/hardware/kicad/elrs_receiver.kicad_sch)
</p>

## Highlights

- 📡 **2.4 GHz ExpressLRS:** the open RC link most FPV pilots fly today.
- 🔬 **See inside a receiver:** ESP8285 + SX1280, every trace visible.
- 🧩 **Tiny, double-sided layout:** MCU on top, radio and U.FL underneath.
- 🛠️ **KiCad source included:** fork it, shrink it, make it yours.

## What it is

[ExpressLRS](https://www.expresslrs.org/) is the open-source RC link most FPV pilots now fly. Commercial receivers are tiny and cheap, but you rarely see *how* they're built. This repo is the full hardware design for a minimal 2.4 GHz ELRS receiver, small enough to read in one sitting.

## Hardware at a glance

| Block | Part | Notes |
|---|---|---|
| MCU | **ESP8285** | ESP8266 core with built-in flash, the standard ELRS RX MCU |
| Radio | **Semtech SX1280** | 2.4 GHz LoRa / FLRC transceiver on SPI (with BUSY + RESET lines) |
| Reference clock | 52 MHz crystal | For the SX1280 |
| RF output | L-C network → **U.FL** coax | Plug in any 2.4 GHz dipole / T-antenna |
| Power | **MIC5219-3.3** LDO + Schottky diode | 5 V in, 3.3 V out |
| Interface | **TX · RX · 5V · GND** pads | Connects straight to your flight controller UART (CRSF) |
| Extras | Bind / boot button, status LED, UART test points for flashing | |

The board uses double-sided placement: the MCU and pads on top, the radio and antenna connector underneath.

## Design files

<table>
<tr>
<td width="50%"><img src="docs/images/schematic.png" alt="Schematic"/><br/><sub><b>Schematic</b>: <code>hardware/kicad/elrs_receiver.kicad_sch</code></sub></td>
<td width="50%"><img src="docs/images/pcb-layout.png" alt="PCB layout"/><br/><sub><b>PCB layout</b>: <code>hardware/kicad/elrs_receiver.kicad_pcb</code></sub></td>
</tr>
</table>

## Open it yourself

1. Install [KiCad 9](https://www.kicad.org/download/).
2. Clone the repo:
   ```bash
   git clone https://github.com/Prateek-elec/elrs-receiver-pcb.git
   ```
3. Open `hardware/kicad/elrs_receiver.kicad_pro`.

## Known issues

- **ESP8285 crystal: fixed in the schematic, not yet on the PCB.** Rev A left `XTAL_IN` (pin 28) and `XTAL_OUT` (pin 27) on U2 unconnected, so the MCU couldn't boot. (The 52 MHz crystal Y1 belongs to the SX1280 radio.) The schematic now adds **Y2**, a 26 MHz crystal (3.2 × 2.5 mm, 4-pad), with **C13 / C14** 10 pF load capacitors. Match those to your crystal's rated load capacitance. **The PCB layout is still rev A:** Y2, C13 and C14 need placing right next to U2 with short, symmetric traces before you order boards.
- **D2 (Schottky) is not connected.** Both pins are floating in the schematic. It was probably meant for reverse-polarity protection on the 5 V input. Either wire it in series with the input to U1 or remove it.

## Roadmap

- [x] Schematic
- [x] PCB layout
- [ ] Gerbers + BOM
- [ ] Bring-up, flashing ELRS firmware and range test

> **Note:** this is a learning design that hasn't been flight-tested yet. Check the RF layout, matching network and ESP8285 clock circuit against the reference designs before you rely on it in the air.

## Applications

- Long-range, low-latency control link for FPV quads, wings and RC planes
- Drop-in CRSF receiver for Betaflight, INAV and ArduPilot flight controllers
- Learning RF PCB layout: 50 Ω antenna feed, ground stitching and LDO placement around a 2.4 GHz radio
- Starting point for a custom ELRS receiver with your own form factor or connector

## FAQ

<details><summary><b>What is ExpressLRS?</b></summary>

An open-source RC link built on Semtech LoRa radios (SX127x for 900 MHz, SX1280 for 2.4 GHz). It gives long range at packet rates up to 500 Hz or more, with very low latency.

</details>

<details><summary><b>Which flight controllers work with it?</b></summary>

Any controller with a free UART that speaks CRSF: Betaflight, INAV, ArduPilot and PX4.

</details>

<details><summary><b>Can I flash official ELRS firmware?</b></summary>

The ESP8285 + SX1280 pairing matches common commercial 2.4 GHz ELRS receivers, so ELRS targets for that hardware are the place to start. Check pin mapping before flashing.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **ExpressLRS receiver** · **ELRS RX PCB** · **SX1280 receiver** · **ESP8285 receiver** · **2.4 GHz LoRa receiver** · **CRSF receiver** · **FPV receiver PCB** · **DIY ELRS** · **RC receiver KiCad** · **open source RC link**.


## Contributing

RF folks: reviews of the matching network and layout are very welcome. [Open an issue](https://github.com/Prateek-elec/elrs-receiver-pcb/issues).

## More projects

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/custom-flight-controller-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/custom-flight-controller-pcb/main/docs/banner.png" alt="STM32F405 flight controller"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/custom-flight-controller-pcb">STM32F405 flight controller</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/uart-to-can-gps-adapter"><img src="https://raw.githubusercontent.com/Prateek-elec/uart-to-can-gps-adapter/main/docs/banner.png" alt="UART-to-CAN GPS adapter"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/uart-to-can-gps-adapter">UART-to-CAN GPS adapter</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/drone-strobe-light-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/drone-strobe-light-pcb/main/docs/banner.png" alt="Drone strobe light"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/drone-strobe-light-pcb">Drone strobe light</a></b></sub></td>
</tr>
</table>

## License

[MIT](LICENSE) © Prateek Sarkar

---

<div align="center">

### Found this useful?

**Drop a ⭐ so more builders find it, and share it with someone who'd build one.**

[![Share on X](https://img.shields.io/badge/share%20on-X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=Ever%20wondered%20what%27s%20inside%20an%20ExpressLRS%20receiver%3F%20%F0%9F%93%A1&url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Felrs-receiver-pcb)
[![Share on LinkedIn](https://img.shields.io/badge/share%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Felrs-receiver-pcb)
[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>

---

<div align="center" id="support-this-project">

### ⭐ If this project helped you, give it a star

Stars help other engineers find it. Questions or ideas? Open an [issue](https://github.com/Prateek-elec/elrs-receiver-pcb/issues).

[![GitHub stars](https://img.shields.io/github/stars/Prateek-elec/elrs-receiver-pcb?style=social)](https://github.com/Prateek-elec/elrs-receiver-pcb/stargazers)
[![Share on X](https://img.shields.io/badge/Share-on%20X-000000?style=flat-square&logo=x)](https://twitter.com/intent/tweet?text=Check%20out%20elrs-receiver-pcb%20by%20%40Prateek-elec%20on%20GitHub%20&url=https%3A//github.com/Prateek-elec/elrs-receiver-pcb)
[![Share on LinkedIn](https://img.shields.io/badge/Share-on%20LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A//github.com/Prateek-elec/elrs-receiver-pcb)

**Need a PCB like this designed?** [I'm available for freelance work](mailto:prateeksarkar07@gmail.com?subject=Freelance%20PCB%20design) · [More projects](https://github.com/Prateek-elec)

</div>
