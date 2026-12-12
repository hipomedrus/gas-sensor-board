# Gas Analyzer

Two-layer KiCad PCB for an Arduino Nano gas-sensor prototype. The board connects five analog MQ modules, a CCS811 air-quality sensor, and a DHT11 temperature and humidity sensor.

![3D render of the Gas Analyzer PCB](docs/images/GasAnalyzer_pcb.png)

## Hardware

- The MQ-3, MQ-4, MQ-7, MQ-135, and MQ-137 analog outputs share one ADC input on the Nano through a CD74HC4067 multiplexer.
- The CCS811 connects over I²C through a 5 V to 3.3 V level shifter. The DHT11 uses a separate digital input.
- A fused 5 V barrel input powers the board. An AMS1117-3.3 provides the 3.3 V rail. Two buttons and status LEDs provide local controls and indication.

## KiCad project

Open [`hardware/GasAnalyzer.kicad_pro`](hardware/GasAnalyzer.kicad_pro) in KiCad 10. The project loads its custom symbols and footprints from [`hardware/libraries`](hardware/libraries).

- [Schematic preview](docs/images/GasAnalyzer_schematic.png)
- [Exporting schematic PDFs, Gerbers, and drill files](outputs/README.md)

## Prototype status

This repository contains the PCB and schematic sources. Firmware and calibration data are not included.

KiCad 10.0.8 reports zero DRC violations, unrouted connections, or schematic-to-PCB differences. ERC reports one library mismatch warning for the Arduino Nano symbol. Board bring-up and sensor performance are unverified.
