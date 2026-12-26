<div align="center">

<img src="docs/banner.png" alt="DIY ExpressLRS receiver PCB" width="100%"/>

**An open 2.4 GHz ExpressLRS (ELRS) receiver design, small enough to read in one sitting. ESP8285 + Semtech SX1280 on a 16.5 × 12 mm, 4-layer board.**

![KiCad](https://img.shields.io/badge/KiCad-9.0-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![ExpressLRS](https://img.shields.io/badge/ExpressLRS-2.4%20GHz-0ea5e9?style=for-the-badge)
![Status](https://img.shields.io/badge/status-rev_A,_not_built_yet-f59e0b?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)

</div>

<p align="center">
<a href="https://kicanvas.org/?github=https://github.com/Prateek-elec/elrs-receiver-pcb/blob/main/hardware/kicad/elrs_receiver.kicad_pcb"><img src="https://img.shields.io/badge/View_PCB-in_browser-6E40C9?style=for-the-badge&logo=kicad&logoColor=white" alt="View PCB in browser"/></a>
<a href="https://kicanvas.org/?github=https://github.com/Prateek-elec/elrs-receiver-pcb/blob/main/hardware/kicad/elrs_receiver.kicad_sch"><img src="https://img.shields.io/badge/View-schematic-0E7490?style=for-the-badge&logo=kicad&logoColor=white" alt="View schematic in browser"/></a>
</p>

> [!WARNING]
> **Rev A is a learning design. Please don't order or fly it yet.** A review of the files found errors that stop it from working. They are listed in [Known issues](#known-issues), each with its fix.

<table>
<tr>
<td width="50%"><img src="docs/images/3d-top.png" alt="ELRS receiver PCB, top side with ESP8285 and UART pads" width="100%"/><br/><sub><b>Top:</b> ESP8285, 3.3 V regulator, bind button and the four solder pads</sub></td>
<td width="50%"><img src="docs/images/3d-bottom.png" alt="ELRS receiver PCB, bottom side with SX1280 and U.FL connector" width="100%"/><br/><sub><b>Bottom:</b> SX1280 radio, 52 MHz crystal and U.FL antenna connector</sub></td>
</tr>
</table>
<p align="center"><sub>3D renders from KiCad. No board has been built yet.</sub></p>

## At a glance

| | |
|---|---|
| **Size** | 16.5 × 12 mm |
| **Board** | 4 layers, 1.6 mm, parts on both sides |
| **Radio** | 2.4 GHz, Semtech SX1280 (LoRa / FLRC) |
| **Antenna** | U.FL connector for a 2.4 GHz dipole or T-antenna |
| **Power** | 5 V in, 3.3 V made on board |
| **Output** | Serial (UART), meant for CRSF to Betaflight, INAV, ArduPilot or PX4 |

## Why this exists

[ExpressLRS](https://www.expresslrs.org/) is the open-source radio link many FPV pilots fly. Receivers are cheap and tiny, but you rarely get to see how one is laid out. Here you can open every trace, learn from it (mistakes included) and change it.

## Main parts

| Block | Part | Job |
|---|---|---|
| MCU | **ESP8285** | Runs the receiver firmware, flash memory built in |
| Radio | **Semtech SX1280** | 2.4 GHz transceiver, connected over SPI |
| Radio clock | 52 MHz crystal | Reference for the SX1280 |
| Antenna path | 3.9 nH + 2 pF network to **U.FL** | Matches the radio to the antenna |
| 3.3 V supply | **MIC5219-3.3** | Low-dropout regulator |
| Pads | **TX · RX · 5V · GND** | Wires to the flight controller, also used for flashing |
| Controls | Bind / boot button, status LED | |

<details><summary><b>Schematic and PCB layout</b></summary>

<img src="docs/images/schematic.png" alt="ELRS receiver schematic"/>

<img src="docs/images/pcb-layout.png" alt="ELRS receiver PCB layout"/>

</details>

## Known issues

Found by checking the netlist, the PCB file, the ESP8285 datasheet and the [official ELRS pin map](https://github.com/ExpressLRS/targets/blob/master/RX/Generic%202400.json).

| # | Problem in rev A | Fix for rev B |
|---|---|---|
| 1 | The ESP8285 has no crystal on the PCB, so it can't start | Already in the schematic: 26 MHz crystal Y2 with C13 and C14 (10 pF, match to your crystal). Still to be placed close to U2 on the PCB |
| 2 | The U.FL connector is wired backwards: the antenna signal goes to the outer shell and the centre pin is grounded | Swap the two nets on J1 |
| 3 | The SX1280 `DIO1` pin is not connected. The generic ELRS pin map expects it on GPIO4, which drives the LED here | Route `DIO1` to GPIO4 and move the LED to GPIO16 |
| 4 | The ESP8285 `RES12K` pin is not connected | Add a 12 kΩ resistor to ground, as the datasheet asks |
| 5 | The SX1280 regulator pins (`VR_PA`, `VDD_IN`, `DCC_SW`) are all tied straight to 3.3 V | Check them against Semtech's application circuit |
| 6 | Two short gaps remain in the 3.3 V copper, one of them at U2 pin 11 | Finish the routing |
| 7 | Reverse-polarity diode D2 is not connected, and it isn't on the PCB | Put it in series with the 5 V input, or remove it |

The ESP8285 antenna pin is also unused, so this board has no Wi-Fi updates. Flash it through the UART pads.

## Roadmap

- [x] Schematic and PCB layout
- [x] Design review of rev A
- [ ] Rev B with the fixes above
- [ ] Gerbers and parts list
- [ ] Build, flash ELRS firmware and range test

## Open it yourself

Install [KiCad 9](https://www.kicad.org/download/) or newer, then:

```bash
git clone https://github.com/Prateek-elec/elrs-receiver-pcb.git
```

Open `hardware/kicad/elrs_receiver.kicad_pro`. You can also use the buttons at the top to look at the board in your browser, with nothing to install.

## FAQ

<details><summary><b>What is ExpressLRS?</b></summary>

An open-source RC link for FPV drones, wings and planes. The 2.4 GHz version uses Semtech's SX1280 radio and offers long range with very low delay.

</details>

<details><summary><b>Can I build this DIY ELRS receiver today?</b></summary>

Not from rev A. If you need a receiver to fly with, buy a commercial one. Use this design to learn, or as a starting point for a custom ELRS RX board.

</details>

<details><summary><b>Will official ELRS firmware run on it?</b></summary>

That is the goal for rev B. The SPI, `BUSY`, `RESET` and serial pins already match the generic 2.4 GHz ELRS pin map. `DIO1` and the LED still need to move (issue 3).

</details>

<details><summary><b>Which flight controllers will it work with?</b></summary>

The plan is any controller with a free UART that supports CRSF receivers, including Betaflight, INAV, ArduPilot and PX4.

</details>

## Contributing

Reviews of the RF layout and antenna matching are very welcome: [open an issue](https://github.com/Prateek-elec/elrs-receiver-pcb/issues).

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

<p align="center">If this helped you, a ⭐ helps other builders find it.<br/>
Designed by <b>Prateek Sarkar</b>, freelance PCB designer. Have an idea or a problem to solve? <a href="mailto:prateeksarkar07@gmail.com?subject=PCB%20design%20enquiry">Tell me about it</a> · <a href="https://github.com/Prateek-elec">More projects</a></p>
