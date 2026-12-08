# Saving the configuration

Nothing you set survives a power cycle until you save it.

=== "Motor GUI"
    **Save**. The GUI marks *Unsaved changes* until you do.

=== "Terminal"
    ```
    #Save
    ```

Saving writes the configuration to the EEPROM: the motor parameters and the calibration, every gain and limit,
the CAN node ID, the heartbeat and watchdog settings, the thermistor and LED settings, the temperature and voltage
limits and the gripper flag.

From firmware 109 also the tool id and the watchdog fallback, the anti-cogging set with its mode and scale, and the
encoder table with its on/off switch, parameter 56 and the current-sense zero trims. From firmware 110 also the idle
behaviour (`#Brake`, Send_Settings or parameter 18).

From firmware 111 also the anti-cogging in PD and torque modes (parameter 95) and their speed limit (parameter 101).

Over CAN, Send_Save_config does the same. Saving also copies the node ID into the bootloader's board ID
([The bootloader](https://docs.source-robotics.com/Spectral-BLDC-docs/111/07-firmware/the-bootloader/#the-board-id)). Save after calibration, after tuning, and after
changing the node ID.

!!! warning "Set the current limit before you save a calibration"
    Firmware 107 and older left the current limit at 1600 mA after a calibration, and a save stored it. From
    firmware 109 calibration puts the limit that was in force back; check that it suits your motor (`#Ilim`)
    before you save.

## What is not saved

These settings are lost at a power cycle, whatever you save. The driver starts with the values in the
[Defaults](https://docs.source-robotics.com/Spectral-BLDC-docs/111/reference/defaults/) reference:

- the calibration settings `#Cbw` (160 Hz; the gains it computed are kept), `#Resv`, `#Calpwr`, `#Openv`,
  `#Opens`, `#Vp` and `#Iqoffset`: set them again before each calibration that needs other values;
- the parameters of firmware 109 that tune the loops: the speed estimate (the direct PLL at 100 Hz), the
  commutation delay compensation (234 µs), the sin/cos table (off), the position input filter and the velocity-integral deadband
  (off), the anti-cogging identification speed, the d-axis current, and the capture and histogram settings. The
  [parameter table](https://docs.source-robotics.com/Spectral-BLDC-docs/111/reference/can/parameters/#every-parameter) says for every parameter whether it is kept;
- from firmware 111, the setpoint that runs on between commands (parameter 94) and the overcurrent error (parameter 96):
  both are off;
- the cyclic output (`#Cyc`, `#Cyca`);
- the serial number. Saving writes it, but the firmware does not read it back at power-up: after a power cycle
  the driver reports 1, and the next save writes that 1 over the stored number.

!!! warning "Firmware 110 and older can store a wrong value"
    A save while the motor holds a position, as `#Cal` does at its end, could keep part of an old value without any
    error (known issue KI-20). Update to 111, or send `#Idle`, then `#Save` again, before you switch the driver off.

Firmware 111 reads back what it stored and writes it again until it is right. The fault was found on a STEPFOC, whose
code for this is the same: 7 of 18 such saves went wrong there. On a Spectral Micro with 111 none of 26 did.

## The defaults

=== "Motor GUI"
    Over UART, open **Calibration**, click **#Default** and confirm.

=== "Terminal"
    ```
    #Default
    ```

Restoring the defaults writes the factory values to the EEPROM and loads them. It erases the calibration (the
driver reports *Not calibrated*), clears the gripper flag, the heartbeat rate and the watchdog, sets the hardware
version to 1 and the batch date to 24092024, and stores 1111 as the serial number.

From firmware 109 it also clears the tool id, the watchdog fallback, the anti-cogging set, the encoder table and its
zero trims, and sets parameter 56 back to 0. From firmware 110 it also sets the idle behaviour back to coasting,
and from 111 it switches parameters 95 and 101 off.

The CAN node ID is kept from firmware 109 (it is 0 only when no valid ID is stored); firmware 107 and older set it
to 0.

Note what the driver reports before you use it. The values are listed in the [Defaults](https://docs.source-robotics.com/Spectral-BLDC-docs/111/reference/defaults/)
reference.

This firmware initializes blank motor settings at first boot. On a new board with blank EEPROM,
apply the matching motor preset and calibrate. Use `#Default` before a preset when deliberately discarding
a previous setup or recovering implausible motor settings. Then calibrate for the motor fitted to the drive.

## The check at power-up

The configuration lives in an EEPROM chip on the board (a 24C16, 2 KB), apart from the firmware: flashing a new
firmware never touches it, and only the firmware's check at power-up decides to reset a part of it. Since
firmware 106 the saved configuration is in blocks, each with its own checksum; firmware 109 adds three:

| Block | Bytes | Checksum at | Holds |
|---|---|---|---|
| calibration | 60-188, reserved 204-228 | 200 | the motor's resistance, inductance, pole pairs, phase order, direction, angle offset, Kt, KV and the current loop gains |
| settings 1 | 44-180 | 196 | the other gains, the limits, the node ID, the watchdog, the heartbeat and the flags |
| settings 2 (109) | 260-312 | 256 | tool id, watchdog fallback, the product stamp, the calibration ID, from 110 the idle behaviour, from 111 the speed limit of torque and PD modes; reserved slots |
| anti-cogging (109) | 324-879 | 320 | the harmonics, the table, mode and scale, from 111 parameter 95 |
| encoder table (109) | 884-1147 | 880 | the table, its on/off switch, parameter 56, the current-sense zero trims |

At power-up the driver checks each. A block that fails, after a power loss during a save for instance, is replaced
by its factory values without a message, and the others are kept.

A failed settings block gives the default gains and limits (from firmware 109 the node ID stays, if it was valid);
a failed calibration block leaves the driver *Not calibrated*.

The new blocks need the chip's upper banks; on a smaller chip they keep their defaults in RAM and are not saved, which
`#Info` says (`Settings block 2: not available`, `block 3 not available`).

Going back to an older firmware is safe: the first two blocks are unchanged, and older firmware ignores everything
from byte 256 on. [Upgrading from older firmware](https://docs.source-robotics.com/Spectral-BLDC-docs/111/07-firmware/upgrading/) says what changes when you update.

A board that comes from a release before 106 has no checksums yet: the driver keeps its values once and seals
them; from firmware 109 every board that was ever saved is trusted this way.

Old motor settings can carry over, including an invalid pole-pair count. In that case, restore defaults, reapply the
preset and calibrate again. A new EEPROM gets default motor settings. Unwritten hardware-version and batch fields can read `-1`.

## What the driver reports

- `#Info` prints the identity and the motor: hardware version, batch date, firmware version, CAN ID, whether the
  motor is calibrated, temperature, supply voltage, the phase order and direction, the pole pairs, resistance,
  inductance, Kt and KV, and from firmware 109 the build, the board ID and the calibration ID, the tool id, the
  watchdog, the EEPROM blocks and, at its end, what is in force;
- `#SERNUM` prints the serial number currently in RAM, which starts at 1 on power-up.
- `#Param` the gains and limits;
- `#Error` the active errors.

They are the first thing to look at when something is off, and the thing to copy into a bug report.
[Status and diagnostics](https://docs.source-robotics.com/Spectral-BLDC-docs/111/06-operation/diagnostics/) explains the new lines.
