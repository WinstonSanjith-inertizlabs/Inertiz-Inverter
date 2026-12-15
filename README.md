# Inertiz-Inverter
Smart inverter monitoring and tamper detection system with battery voltage tracking, a local siren, remote web dashboard, Telegram alerts, heartbeat monitoring, and firmware updates over Wi-Fi.


### Tamper Detection System

An ESP8266 project for monitoring a **12 V lead-acid inverter battery** and detecting magnetic-contact tampering. It combines a local siren, battery-voltage sensing, a responsive web dashboard, Telegram notifications and firmware updates over Wi-Fi.

**Documented release:** `2.6.0-diagnostics`  
**Example battery profile:** 12 V, 200 Ah  
**Edition:** public project documentation  
**Repository contents:** this README and the accompanying PDF. Firmware, configuration and other working files are not included.

[Download the complete working guide](Inertiz-Inverter-Working-Guide.pdf)

## Overview

The monitor connects to a separate fused battery branch. It observes voltage without carrying the inverter's main load current. An MC38 contact detects separation from its magnet, while a MOSFET driver powers the siren independently of the cloud.

The ESP8266 sends authenticated outbound HTTPS updates to a Cloudflare Worker. A Durable Object maintains the latest state and heartbeat deadline, serves a remote dashboard and queues Telegram alerts. Remote viewing does not require an always-on computer, tunnel or router port forwarding.

## Features

- Calibrated battery-voltage measurement using a direct 47 kOhm / 10 kOhm divider.
- Voltage trend and a qualified, voltage-based charge indication.
- Contact-triggered siren: open activates it; closed stops it after debounce.
- Local alarm response independent of internet availability.
- Four dashboard sections: Battery Status, Inverter Protection, System Control and Connections.
- Telegram notifications for tampering/restoration, connection loss/recovery, restarts, persistent voltage warnings and likely charging/discharging transitions.
- Best-effort cloud check-ins every three seconds, with a 15-second timeout followed by a three-second grace period.
- Automatic network recovery and bounded failure diagnostics.
- Authenticated local firmware updates, saved alarm controls and JSON exports.

## Architecture

```mermaid
flowchart LR
    Battery[Battery monitoring branch] --> Fuse[DC fuse]
    Fuse --> Supply[Regulated MCU supply]
    Fuse --> Divider[47k / 10k divider]
    Supply --> MCU[NodeMCU ESP8266]
    Divider -->|A0| MCU
    Contact[MC38 magnetic contact] -->|D5| MCU
    MCU -->|D6| Driver[MOSFET siren driver]
    Fuse --> Driver
    Driver --> Siren[Siren]
    MCU -->|Authenticated HTTPS| Cloud[Cloudflare Worker + Durable Object]
    Cloud --> Dashboard[Remote dashboard]
    Cloud --> Telegram[Telegram notifications]
```

## Hardware interface

| Component / signal | Connection | Function |
| --- | --- | --- |
| MC38 contact | D5 / GPIO14 and common ground | Contact input with internal pull-up |
| Voltage divider | 47 kOhm upper resistor; 10 kOhm lower resistor | Scales the sense voltage |
| Divider junction | A0 | Connection between the two resistors |
| Divider lower end | Common ground | Defined sensing return |
| Driver trigger / PWM | D6 / GPIO12 | Active HIGH siren command |
| Driver input/control ground | Common ground | Shared logic reference |
| Driver OUT+ / OUT- | Siren positive / negative | Switched siren output |
| Driver power input | Suitable fused supply and return | Supplies siren power |
| MCU supply | Verified regulated supply appropriate to the board | The reference custom board uses a removable 3.3 V feed link |

The example interface board also includes series and rail-clamp diodes. The earlier reference identifies a DE-SW033 regulator, but its actual identity and every hidden connection are not established by the photographs. The PDF distinguishes the reference design from physically verified details.

Battery negative, controller ground, divider ground and driver input/control ground share a reference in this non-isolated design. Siren current must use suitable power wiring, not a breadboard rail or Dupont jumper. Driver OUT- may be a switched node and must not be bypassed to ground.

A fuse protects a correctly rated branch against overcurrent; it is not surge protection. Fuse, diode, driver, regulator and siren ratings must cover the actual operating conditions, including charging voltage. The recorded diode-to-3.3 V clamp is not complete ADC or supply surge protection. Keep external supply and USB powering separated according to the supply-link arrangement.

## How it works

### Voltage measurement

The divider creates a lower sensing voltage:

```text
Vjunction = Vsense × Rbottom / (Rtop + Rbottom)
```

Ignoring board loading, 12 V through 47 kOhm / 10 kOhm produces about 2.11 V at the junction. The NodeMCU board's internal A0 divider also loads the circuit. Firmware accounts for a nominal board input model and applies a calibrated scale and offset:

```text
Battery voltage = filtered ADC × calibrated scale + calibrated offset
```

Calibration values are specific to the board and sensing path; configure them privately for each build. Confirm the actual A0 range and sense-tap position. A drop across a series diode changes the relationship to battery-terminal voltage.

The main loop attempts samples approximately every 20 ms, averages them over about one second and applies a low-pass filter. Trend estimation requires at least 60 seconds of data. Network operations can delay main-loop sampling.

### Contact and local siren

The MC38 input is sampled by a timer interrupt every 10 ms, with approximately 50 ms of debounce. When alarm protection is enabled, an open contact drives D6 HIGH and the MOSFET driver powers the siren. Closing the contact stops it. A disconnected contact wire also appears open.

The MC38 detects magnet separation, not all movement. Its mounting must cause separation when the protected object moves. The driver must accept 3.3 V logic; the GPIO does not power the siren directly.

### Battery transition notifications

| Evidence | Inferred state |
| --- | --- |
| Voltage at least 13.3 V | Charging / float likely |
| Voltage at most 13.0 V after charging was established | Discharging likely; possible charger loss |
| Voltage at most 13.0 V with trend at most -0.05 V/min | Discharging likely |
| Ten seconds of consistent evidence | Confirm and buffer a transition |
| Startup, invalid readings or monitoring paused | Establish/reset the baseline |

Low/high-voltage warnings use separate ten-second persistence and recovery hysteresis. These notifications do not automatically disconnect a load or charger.

## Dashboard and controls

| Section | Contents |
| --- | --- |
| Battery Status | Voltage, inferred state, qualified charge indication, history and rated battery details |
| Inverter Protection | Contact, siren, recorded alarm and event history |
| System Control | Arm/disarm, pause/resume, exports, firmware update, calibration and diagnostics |
| Connections | Check-in age, Wi-Fi signal and notification status |

The dashboard is designed to fit each view within one screen. Remote commands wait for the device to acknowledge the requested state. Pausing monitoring keeps networking available for a resume command; it does not switch off the inverter or disconnect battery power.

Remote viewing uses a deployment-specific HTTPS address configured by the operator. Local firmware updates and calibration remain on the local network. Browser audio requires user activation and an open page; Telegram provides remote event notifications.

## Heartbeat reliability and diagnostics

- A fresh authenticated check-in starts a new deadline. Replayed sequences do not keep a disconnected device online.
- After 15 seconds without a check-in, the cloud waits three more seconds. A heartbeat during that grace cancels the pending loss silently. Otherwise, loss is confirmed after 18 seconds, with delivery subject to service/network delay.
- The actual shared TLS context uses a 3,000 ms wait timeout, reapplied before connection, after handshake and before each upload. DNS preflight uses 2,000 ms. These are per-phase waits, not a total transaction limit.
- Failed uploads have a minimum one-second cooldown, also subject to the normal interval gate. Automatic Wi-Fi recovery remains enabled.
- A four-entry RAM buffer retains failure stage, error codes, timing, memory and signal information across later successes. It resets on reboot.
- Diagnostics appear under **System Control > Monitor diagnostics > Signal** and in JSON exports. Raw diagnostic exports should remain private.

## Technology and build

| Layer | Technology |
| --- | --- |
| Controller | NodeMCU ESP8266 |
| Firmware | Arduino C++ / ESP8266 core |
| Interface | HTML, CSS and JavaScript |
| Cloud | Cloudflare Worker and SQLite-backed Durable Object |
| Notifications | Telegram Bot API |
| Verification | Native firmware tests, Node.js tests and browser layout checks |

The documented build uses ESP8266 core 3.1.2, 160 MHz, and **16 KB cache + 48 KB IRAM with the shared second heap**. The source requires that MMU profile.

```sh
arduino-cli compile \
  --fqbn esp8266:esp8266:nodemcuv2:xtal=160,mmu=4816H \
  --build-path /tmp/inertiz-build \
  firmware/InverterDashboard
```

Configure Wi-Fi, cloud ingestion, upload authentication and optional notifications through private configuration. Public examples should contain placeholders only. Never put live passwords or tokens into a README, screenshot, commit or firmware release.

This repository contains only the README and PDF. The build configuration describes the underlying source project; source code and flashable firmware are not distributed here.

## Validation

Release testing covered 26 cloud regression tests, transport timeout/clone behavior, bounded diagnostics, battery transitions, battery/siren logic, streaming and dashboard behavior. Eleven dashboard views were checked at seven viewport sizes.

A short bench observation exercised two secure reconnections without a module upload failure, memory deferral or unexpected restart. Typical observed check-in spacing was around 3.1 seconds. An observer request did disconnect while the module continued uploading. These are short-test observations, not a guarantee of indefinite uptime or that every client request passed. Raw deployment records and individual device details are excluded.

## Limitations

- Voltage is measured; battery percentage and charging/discharging are estimates.
- There is no current sensor, temperature sensor, direct mains detector or LDR in this configuration.
- The system cannot confirm mains loss/restoration, measure watts, determine actual usable battery capacity or reliably predict backup hours.
- A steady voltage can occur under a steady load. Surface charge and load sag can affect status and delay notifications.
- A missed heartbeat indicates communication loss, not a proven loss of power.
- The 12 V, 200 Ah profile implies 2,400 Wh of nominal rated energy, not measured available energy.
- Prototype photos do not certify final wiring, component ratings or surge immunity.

## Project photographs

The PDF includes four reviewed close-up photographs: the siren and enclosure, plus three breadboard-development views. All photographs are embedded in the PDF, so no separate image folders are required in this repository. EXIF/GPS data and original camera filenames are excluded. Wider installation views containing equipment labels are omitted.

The prototype views do not show the final soldered-board underside, enclosure internals, complete fuse wiring or every hidden termination. Pin assignments are documented from the firmware and reference design.

## Public configuration and privacy

This README and the accompanying PDF contain no live login values, service address, device/MAC identifier, original camera filenames or raw telemetry. Embedded project photographs contain no EXIF/GPS metadata.

Review source files separately before publishing code. Keep Wi-Fi settings, cloud/device tokens, update passwords, notification credentials, local deployment records and firmware packages outside the public repository. Ignore rules alone do not remove secrets already present in tracked content or Git history.

## References

- [ESP8266 board documentation](https://arduino-esp8266.readthedocs.io/en/latest/boards.html)
- [ESP8266 secure-client documentation](https://arduino-esp8266.readthedocs.io/en/latest/esp8266wifi/bearssl-client-secure-class.html)
- [DE-SW033 manufacturer information](https://www.dimensionengineering.com/products/de-sw033) - applicable only when the installed part matches that model.
- [Flooded lead-acid voltage reference](https://www.trojanbattery.com/resources/battery-maintenance) - general reference, not a battery-specific accuracy or capacity certificate.
