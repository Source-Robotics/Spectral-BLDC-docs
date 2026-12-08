# Troubleshooting

By symptom. The error flags and what clears them are in [Errors and recovery](https://docs.source-robotics.com/Spectral-BLDC-docs/111/06-operation/errors/); the
faults of the firmware that are known and not yet fixed, with what to do until they are, in
[Known issues](https://docs.source-robotics.com/Spectral-BLDC-docs/111/08-troubleshooting/known-issues/).

## The motor does not move

```mermaid
flowchart TD
    A([The motor does not move]) --> B{Does the driver answer?}
    B -- no --> C[The supply and its polarity, the LED;<br>UART: the baud rate, TX and RX;<br>CAN: the node ID, 1 Mbit/s, the termination]
    B -- yes --> D{Calibrated?}
    D -- no --> E[#Cal and #Save]
    D -- yes --> F{An error active? The LED on steadily}
    F -- yes --> G[#Error names it: fix the cause, then #Clear]
    F -- no --> H{A current limit above 0?}
    H -- no --> I[#Ilim to the motor's rated current, #Save]
    H -- yes --> J[Command a setpoint in a closed-loop mode;<br>#Mode and #Info show the state]
```

## The driver does not answer

| Symptom | Check |
|---|---|
| No LED | the supply, DC+ and DC−, the power cable's orientation. If the cable was the wrong way round the driver is destroyed |
| LED on, nothing on the terminal | 256000 baud; TX to RX and RX to TX; the adapter's port; 3.3 V adapter; the line ending CR+LF |
| LED on, nothing on CAN | the node ID; 1 Mbit/s on the adapter; termination (about 60 Ω across CAN H and CAN L with everything unpowered); the CAN cable's orientation |
| `Unknown command` | the name's spelling and case: `#Kpiq`, not `#kpiq`; an argument with a space in it (`#WdFb 2000,0,1000,2`, not `#WdFb 2000, 0, 1000, 2`) |
| `Wrong firmware for this board (product lock)`, the LED on steadily | the other product's firmware was flashed: a STEPFOC image on a Spectral Micro. Flash the Spectral Micro firmware; the configuration was not touched ([The product lock](https://docs.source-robotics.com/Spectral-BLDC-docs/111/06-operation/diagnostics/#the-product-lock)) |
| the LED is off and nothing works after a firmware update | the bootloader has no valid firmware: flash again, see [Updating through the bootloader](https://docs.source-robotics.com/Spectral-BLDC-docs/111/07-firmware/update/) |

## Motor GUI

| Symptom | Check |
|---|---|
| the browser offers no port | a Chromium-based browser (Chrome, Edge, Brave, Opera); Firefox and Safari have no Web Serial |
| the port is listed but will not open | another program holds it: a terminal, PlatformIO's monitor, the Arduino serial monitor |
| the port opens, nothing appears | the driver's power; TX and RX crossed on a non-Source adapter; the baud rate on a non-Source adapter (256000) |
| *No connection* on CAN | the CANvas adapter's port; the bus termination; the node ID of the driver; 1 Mbit/s |
| the calibration does not start over CAN | it needs firmware 111, an idle driver without errors, and gripper mode off; the GUI says what is missing. On older firmware calibrate over the serial connection |
| *Node … is calibrating. Stop it first.* | a motor calibrates, and until it ends the GUI sends that driver nothing else: wait, or **Stop** it in **Calibration** |
| *Unsaved changes* after a power cycle | the settings were not saved to the driver; Save writes them |
| the firmware update finds no bootloader | power-cycle the driver while the GUI scans, to catch the bootloader's 2 s window. A driver with firmware 101 or older has no bootloader (one that reports 101 may have it: [Drivers that report 101](https://docs.source-robotics.com/Spectral-BLDC-docs/111/07-firmware/releases/#drivers-that-report-101)): [Installing the bootloader on an older board](https://docs.source-robotics.com/Spectral-BLDC-docs/111/07-firmware/bootloader/) |

## Calibration

The messages and their causes are in [Calibration](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/calibration/). The ones that
come back most:

| Symptom | Cause |
|---|---|
| `Magnet test: Failed` | magnet too far, axially magnetised, or missing |
| the motor wobbles left and right during calibration | one phase is not connected |
| `Open loop: Failed` | the rotor did not follow the open-loop field, or the pole pairs came out outside 1 to 49: a phase open, the shaft not free, the open-loop voltage (`#Openv`) too low for the motor |
| `Commutation/alignment check failed!` | the motor did not respond to the commutation check: a phase open, `#Iqoffset` too low, a magnet that slips |
| calibration succeeds, the motor then runs badly or in the wrong direction | the magnet slipped on the shaft; glue it and calibrate again |
| after `Calibration success!` the motor turns by itself for a minute or two | the encoder table, the offset check (faster, from firmware 111) and the anti-cogging that follow a `#Cal`; let them finish, they save everything ([What follows the calibration](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/calibration/#what-follows-the-calibration)) |
| a calibration over CAN does not start: parameter 97 does not read 1 | the driver refuses without an answer. It must run firmware 111, be idle, have no error except "not calibrated", and not be in gripper mode ([Calibrating over CAN](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/calibration/#calibrating-over-can)) |
| the driver is silent for about half a second at the end of a calibration | it is saving; wait |
| the anti-cogging does not switch on (parameter 37 stays 0) | no set is identified for that form; run `#Cogcal save`. After an encoder table measured on its own the set is switched off until it is identified again ([Encoder table and anti-cogging](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/anti-cogging/)) |
| calibration succeeds but the LED stays on and `#Error` shows nothing | `#Info` shows `-1`, a value from an older release ([The check at power-up](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/saving/#the-check-at-power-up)): `#Default`, calibrate again |

## The motor

| Symptom | Cause |
|---|---|
| crunching or whining at speed | the current limit or the current loop gains too high; lower `#Ilim`, lower `#Cbw` and calibrate again, or lower `#Kpiq` |
| humming, oscillating at rest | `#Kpv` or `#Kpp` too high; see [Current limit and loop tuning](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/tuning/) |
| weak torque | `#Ilim` low; the supply's current limit; a calibration run at a low supply voltage (the constants are off) |
| the motor is hot | lower `#Ilim`, enable the thermistor; a gimbal motor held against a load at its current limit heats quickly |
| it stops with a Vbus error when decelerating | the supply cannot absorb the returned energy; a different supply, or a brake resistor |
| it stops with a current error | the current stayed above parameter 96 (off unless something sets it): raise it above the current limit, or find what loads the motor ([The overcurrent error](https://docs.source-robotics.com/Spectral-BLDC-docs/111/06-operation/errors/#the-overcurrent-error)) |
| it passes the speed limit of torque and PD modes for a moment | normal: the limit brakes with `#Kpv` and `#Kiv` ([A speed limit in torque and PD modes](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/tuning/#a-speed-limit-in-torque-and-pd-modes)) |
| after a restart a limit, a gain or the calibration is wrong, though it was saved | a save on firmware 110 or older stored a wrong value (known issue KI-20): update to 111, set it again and save |
| it stops with a velocity error | the measured speed passed the fixed limit of 20,000,000 ticks/s: an encoder fault or a slipping magnet, rarely a real runaway; `#Vlimit` does not change it |
| it falls behind under a load | the torque limit: raise `#Ilim` within the motor's rating, or a bigger motor |
| it holds position with a sawtooth noise | the position loop gain; the magnet distance |

## Low-quality motors

Motors with visibly bad windings, an uneven back-EMF or a resistance that differs between the phases calibrate
poorly and run rough. The [tested motors](https://docs.source-robotics.com/Spectral-BLDC-docs/111/03-technical-data/tested-motors/) are known good.

## The magnet and the encoder

- The distance is 1 mm. "Magnet Good" from the magnet test does not mean the distance is right, only that the
  field is strong enough.
- A magnet touching the chip can destroy the microcontroller; a magnet too far gives a noisy, wrong position.
- The magnet must be diametrically magnetised and centred on the shaft.

## The driver gets hot or shuts down

The MOSFET driver stage shuts down on its own overtemperature or overcurrent and reports a driver error. Lower
the current limit, give the board airflow, check the motor leads for a short. Near 2.8 A the driver needs
cooling.

## After a firmware update

`#Info` shows the new release. If the values look wrong or the LED stays on: `#Default`, `#Cal`, `#Save`. A release note says when an update clears the calibration.

After an update from 107 or older, calibrate again (`#Cal`) where the motor can turn freely; on an assembled SSG-48 apply
its preset instead. [Upgrading from older firmware](https://docs.source-robotics.com/Spectral-BLDC-docs/111/07-firmware/upgrading/) says why and what else changes. From 109
or 110 to 111 nothing has to be run.

A Vbus error right after power-up, cleared by `#Clear`, was the supply ramping up; from firmware 109 a low supply is
not checked in the first 500 ms.

## Getting help

[Support](https://docs.source-robotics.com/Spectral-BLDC-docs/111/support/) says where to ask and what to include; `#Info`'s output is the first thing.
