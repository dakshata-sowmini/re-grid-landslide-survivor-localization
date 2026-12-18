# RE-GRID: Landslide Survivor Localization System

RE-GRID is a multi-grid sensor network prototype intended to assist rescuers in locating people who may be trapped beneath landslide debris. Sensor nodes monitor possible signs such as vibration, movement, and sound, then transmit readings to a gateway over LoRa.

> **Important status note:** The current prototype demonstrates sensor checks and wireless communication. It has not yet been validated to reliably detect a trapped person or determine that person's location. Treat its output as experimental information for further testing, not as a rescue decision system.

## Project objectives

- Build sensor nodes for monitoring multiple grid areas.
- Collect vibration, movement, and sound measurements at each node.
- Send event and status packets to a gateway using LoRa.
- Compare observations across grid areas to help prioritize search locations.
- Develop synchronized event timing and validate a localization method.

## Prototype hardware

Each node uses:

- ESP32 development board
- SW-420 vibration sensor
- MPU6050 accelerometer and gyroscope
- MAX9814 microphone amplifier module
- SX1278 LoRa radio

A separate ESP32 and SX1278 radio act as the gateway.

## Wiring reference

| Module signal | ESP32 connection |
| --- | --- |
| SW-420 DO | GPIO 27 |
| MPU6050 SDA | GPIO 21 |
| MPU6050 SCL | GPIO 22 |
| MAX9814 OUT | GPIO 34 |
| LoRa SCK | GPIO 18 |
| LoRa MISO | GPIO 19 |
| LoRa MOSI | GPIO 23 |
| LoRa NSS / CS | GPIO 13 |
| LoRa RESET | GPIO 14 |
| LoRa DIO0 | GPIO 26 |

Connect module grounds together. Power the SX1278 from a suitable 3.3 V supply, attach the correct antenna before transmitting, and configure the radio frequency and settings for the actual module and local requirements.

## Software

The project firmware is not included in this repository yet. The prototype program described during development uses the Arduino IDE and these libraries:

- Adafruit MPU6050
- Adafruit Unified Sensor
- LoRa by Sandeep Mistry

The transmitter and gateway must use matching radio settings, including frequency and sync word. Add the current node and gateway source files here before publishing a code release.

## Reported implementation status

The following milestones have been reported as completed:

- Components purchased and circuits assembled
- Program uploaded to the ESP32
- Individual sensors tested
- LoRa packets sent and received at the gateway
- Multiple grids connected

The current project report is [RE-GRID Partial Completion Report](RE-GRID_Partial_Completion_Report_Landslide_Focused.docx).

## Preliminary technology readiness

**Provisional estimate: TRL 3 for proof-of-concept sensor acquisition and LoRa communication.** The estimate is limited to functions demonstrated so far. It does not mean that the complete landslide survivor detection and localization system is validated. Preserve test logs and measurements to support any readiness-level claim.

## Work remaining

- Measure detection repeatability, packet delivery, radio range, latency, and power use.
- Add and validate time synchronization and clock calibration across nodes.
- Develop and test a method for comparing event signals across grids and estimating a likely search area.
- Conduct representative field trials and document false alarms and missed detections.
- Evaluate geophones as an additional sensor for ground-borne vibration and compare their performance with the current sensors.
- Add the firmware source, test results, and project photographs to this repository.

## Safety and limitations

Sensor readings can be caused by sources other than a person, and a missed signal is possible. RE-GRID is a prototype and must not be treated as a substitute for trained rescue teams, established search procedures, or validated equipment.

## Repository contents

- README.md — project overview, prototype status, wiring, and next steps
- RE-GRID_Partial_Completion_Report_Landslide_Focused.docx — progress report and abstract

A software license has not yet been selected.

