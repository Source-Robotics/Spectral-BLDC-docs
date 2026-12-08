# Calibration

Calibration teaches the driver its motor. It checks the magnet and the supply, then measures the motor's phase
resistance and inductance and computes the current loop gains from them.

It spins the motor in open loop to find the pole pairs and the direction, checks the order of the phases and
aligns the encoder to the rotor field, and measures the motor constants Kt, KV and the flux linkage. Nothing about
the motor has to be entered first.

It runs once per motor; the result is kept by saving. Every `#Cal` goes on by itself to more runs: the
[encoder table and the anti-cogging](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/anti-cogging/) from firmware 109, and a
[check of the angle offset](#the-offset-check) between them from 111. Then it saves. `#Calonly` is the calibration
alone.

!!! danger "The motor turns"
    Calibration spins the motor in both directions, fast at times. Fix the motor to the bench and take everything
    off the shaft.

!!! tip "Supply voltage"
    Calibrate at 24 V. At a lower voltage the resistance, the inductance, KV and Kt come out wrong.

## The settings

The routine uses six settings, which it prints when it starts. The defaults suit motors with a phase resistance
of 2 to 24 Ω; change them only for a motor outside that range.

| Setting | Default | Command | What it does |
|---|---|---|---|
| Current loop bandwidth | 160 Hz | `#Cbw` | the bandwidth the current loop gains are computed for (Kpiq ≈ ω·L, Kiiq = ω·R·T, with ω = 2π × the bandwidth and T the 200 µs control period); too high makes the motor vibrate and whine. 500 Hz up to firmware 107 |
| Resistance voltage | 1000 mV | `#Resv` | the voltage the resistance measurement starts at; it rises until the power reaches the limit below |
| Max power dissipation | 12 W | `#Calpwr` | the power the resistance and inductance measurements may put into the motor |
| Open loop voltage | 5000 mV | `#Openv` | the voltage of the open-loop spin that finds the pole pairs |
| Open loop speed | 20 rad/s | `#Opens` | the electrical speed of that spin |
| Phase search voltage | 5000 mV | `#Vp` | the voltage of the spin that checks the phase order |

A seventh setting is not printed: `#Iqoffset`, 300 mA by default, the current of the angle-offset search and of
the commutation check. None of the seven is saved; after a power cycle they are back at these defaults. The
current gains the bandwidth gives are saved with the calibration.

!!! danger "Low-resistance motors"
    These voltages are made for motors of 2 Ω and more. On a motor with a much lower resistance, such as a drone
    motor, they drive a destructive current. The Spectral Micro is not made for such motors; if you must try one,
    lower the three voltages first. Lowering the current limit does not help: calibration sets its own.

!!! warning "Calibration sets its own current limit"
    The routine does not use the current limit you set. It raises the limit to 1600 mA, and drives the motor with
    up to 1250 mA while it measures Kt and KV and with `#Iqoffset` while it aligns the encoder. From firmware 109 it
    puts the limit that was in force back when it ends; firmware 107 and older left 1600 mA in force (known issue
    KI-2).

## 1. Check the stored settings 

If the board has only its bootloader, [flash the Spectral Micro application](https://docs.source-robotics.com/Spectral-BLDC-docs/111/07-firmware/update/) first.
At first boot this firmware initializes blank motor settings. On a new board with blank EEPROM, go straight to
the matching preset below, then calibrate.

Flashing an application preserves the separate EEPROM. If the driver ran another motor, its settings and
compensation tables may still be present. Before discarding that setup, note the hardware version and batch date from
`#Info`. Use the board label or provisioning record for its serial number. Send `#Default` before applying the new preset.
Also use this procedure if old motor settings are implausible, such as a negative pole-pair count.

=== "Motor GUI"
    For a deliberate reset, connect over UART. In **Calibration**, click **#Default** and confirm.

=== "Terminal"
    ```
    #Default
    ```

This also sets the hardware version and batch date to factory values, and clears an encoder table and an
anti-cogging set from another motor; note what `#Info` printed if you need them. From firmware 109 the CAN node
ID is kept. [Saving the configuration](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/saving/) says what else it does.

## 2. Run it

!!! tip "We recommend a Motor GUI preset"
    In Motor GUI's **Presets** tab, apply *Generic motor*, *BLDC motor on Spectral Micro (soft)* before you
    calibrate. It writes a low current limit and soft loops and leaves the resistance, the inductance and the pole
    pairs to the calibration, which measures them, so the motor calibrates safely. Raise the limits and the gains
    from there ([Current limit and loop tuning](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/tuning/)). More: [Motor GUI](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/motor-gui/).

=== "Motor GUI"
    Over the serial adapter, start the calibration. The driver enters *Calibration mode* and the GUI shows its log
    step by step; when it finishes, the resistance, inductance and pole pairs it measured, the phase order and
    direction, Kt, KV and the flux linkage appear in the settings.

    Over the CANvas adapter, from firmware 111: [Calibrating over CAN](#calibrating-over-can).

=== "Terminal"
    ```
    #Cal
    ```

=== "CAN"
    From firmware 111. The motor spins, and over the bus there is no log: read
    [Calibrating over CAN](#calibrating-over-can) first.

The LED flashes fast, about 10 times a second, while the routine runs, and the driver prints each step as it
goes. The numbers below are those of one tested motor; yours will differ:

```
----------------
Calibration mode
-----Settings-----
Current loop bandwidth: 160.00Hz
Resistance voltage: 1000mV
Max Power dissipation: 12.00W
Open loop voltage: 5000mV
Open loop Speed: 20.00Rad/s
Phase search voltage: 5000mV
----------------
Magnet test: Passed
Vbus test: Passed
Resistance = 7.026575Ohm
Inductance = 0.001492H
Kp_iq = ...
Ki_iq = ...
Pole pair = 11
Dir = 1
Calibrating angle offset... stage 1/13, sweep point 0
Calibrating angle offset... stage 2/13, sweep point 0
...
Phase order = 2
Phase order is good!
KV is: ...
Kt is: ...
KV runs: ... ... ... ... (same direction within ... %)
Flux linkage is: ...
----------------
Calibration success!
Next, by itself: the encoder table, the offset check, then anti-cogging (a minute or two; keep the shaft free). Everything is saved when they finish (#Encal state, #Cogcal state)
Going to idle!
----------------
```

The `Calibrating angle offset...` lines come every half second while the encoder is aligned, which can take
about 40 seconds; the routine has not stopped.

`#Calonly` runs the same calibration and nothing after it; it ends with `Save config with #Save` instead.

From firmware 110 `#Estop` or `#Close` stops a running calibration; `#Idle` does not. It ends as a failed
calibration (`Calibration failed!`): the motor is released, and the driver is not calibrated until it calibrates
again. After `#Estop`, send `#Clear` first.

On firmware 109 a reset (`#Reset`) was the only clean way over UART: `#Close` switched the mode under the running
calibration and left it half done.

What the steps are:

| Step | What happens | Fails with |
|---|---|---|
| Magnet test | the encoder sees enough field: a magnet is there and close enough. The test says nothing about centring, the gap or the glue | `Magnet test: Failed`: magnet missing, too far, or axially magnetised |
| Vbus test | the supply is within limits | `Vbus test: Failed` |
| Resistance | a rising voltage is put on the windings and the current measured; the motor clicks. The resistance follows from the two | `Resistance test: Failed`: no current flows, a phase is not connected, or the motor is far outside the 2 to 24 Ω range |
| Inductance | a voltage step and the rate at which the current rises give the inductance. Kp_iq and Ki_iq are computed from R, L and the bandwidth | `Inductance test: Failed` |
| Open loop | the stator field is turned at the open-loop speed and the encoder watched: the pole pairs are the ratio of electrical to mechanical turns, and 1 to 49 are accepted. The direction the rotor turned is remembered as the commutation direction (`Commutation dir` in `#Info`); `Dir` is always 1 after a calibration | `Open loop: Failed`, then `The rotor did not follow the open-loop field (pole pairs must come out as 1 to 49).` and `Check the motor's three wires and that the shaft is free.` |
| Phase order | a current command must move the rotor the expected way, and the encoder's zero is aligned to the rotor field (the angle offset, `#Offset`). A motor that does not respond gets a second try at another angle | `Commutation/alignment check failed!`, `Motor did not respond as expected to a current command...` and a line `Spin-confirm delta: … ticks (need > 8192), Vbus: … mV` that says how far the motor turned (half a revolution is needed) and at what voltage |
| Kt, KV, flux linkage | four spins from standstill, about a second each and alternately forward and back; KV is the mean speed per volt available, and the constants follow from it. `KV runs:` in the log shows all four and how far they agree | nothing. `KV runs disagree` is a warning, not a failure: two runs in the same direction differ by more than 5 %. The shaft was not free, or something held it; calibrate again |

!!! note "The measured values are estimates"
    The resistance, the inductance and the motor constants differ a little from one run to the next, and KV, and
    with it Kt and the flux linkage, can be off by a factor of two or three on cheap motors with uneven windings.
    For the loops this does not matter; for a torque estimate in newton-metres, measure Kt yourself.

## What follows the calibration

Half a second after `Calibration success!` of a `#Cal` the driver starts more runs on its own:

1. the **encoder table**, about 20 s;
2. the **offset check**, 7 to 10 s (from firmware 111);
3. the **anti-cogging**.

When they succeed, everything is saved.

Keep the shaft free for a minute or two more. The encoder table and the anti-cogging turn the motor slowly, one turn
forward and one back. The offset check turns it faster, about five turns each way. `#Info` shows `running: …` under
`In force:` while they go.

A command from a host (a motion command, `#Idle`) stops them. Then nothing is saved, and the calibration is kept only
if you `#Save` it. A host that takes the drive before they start has 3 s: after that the runs are dropped and do not
start later.

`#Cal` always runs them; `#Calonly` never does. [Encoder table and anti-cogging](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/anti-cogging/) explains the two slow
runs.

!!! warning "Set the current limit before you calibrate"
    The encoder table turns the field with a current of 80 % of the current limit, for about 20 s. Calibration uses
    its own 1600 mA for its steps and puts the limit that was in force back before the encoder table runs. So set
    `#Ilim` for the motor before `#Cal` (known issue KI-19).

### The offset check

The calibration finds the angle offset at low speed. From firmware 111 the driver then checks it at speed, and
corrects it.

It turns the motor at a steady speed and looks at the voltage the motor generates. A wrong offset shows as
a part of that voltage on the wrong axis. Both directions are averaged.

The driver corrects the offset until the error is at most 2 electrical degrees. An error over 45 degrees, or one that
the corrections do not bring down, fails the check. The driver then puts the offset back, saves nothing, and
`#Encal state` prints `failed: the offset check after it`.

## 3. Set the current limit and save

Calibration puts back the current limit that was in force when it started (firmware 107 and older left
1600 mA). If that is not your motor's yet, set it now ([Current limit and loop tuning](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/tuning/)), then save. After
`#Cal` the driver saves by itself when the runs succeed; save anyway once they are done, or after `#Calonly`.

=== "Motor GUI"
    Set the current limit in the limits, then **Save**. The GUI marks *Unsaved changes* until you do.

=== "Terminal"
    ```
    #Ilim 1000
    #Save
    ```

Without it the calibration is gone at the next power cycle. After `#Calonly` the driver is idle. After `#Cal` it
ends the runs holding the position the shaft reached: `#Idle` releases it. The LED shows normal
operation; `#Info` shows *Calibrated*, the pole pairs, the resistance and inductance, Kt and KV, the phase order
and the commutation direction.

!!! success "Check"
    After a power cycle `#Info` still prints `Calibrated`, and Motor GUI shows *Calibrated*. `Not calibrated`
    means the save did not happen: calibrate and save again.

## Calibrating over CAN

From firmware 111 the whole calibration also runs over the bus: from Motor GUI, from Python, or with parameter 97. No
serial adapter is needed.

!!! danger "The motor spins several turns"
    Parameters 97 and 98 turn the motor in both directions, fast at times. The shaft must be free. Never use them on an
    assembled robot or gripper.

The driver starts only when all of this is true:

- the driver is idle;
- it has no error, except "not calibrated";
- gripper mode is off (parameter 92 = 0);
- no other calibration is running.

Otherwise it refuses the start. Over CAN a refusal has no answer, so read parameter 97 back. Motor GUI does that for
you and says *Not started*.

1. Set the current limit (parameter 16).
2. Take everything off the shaft.
3. Put the driver in idle: **Idle** in Motor GUI, or Send_Idle.
4. Start the calibration:

    === "Motor GUI"
        Connect over CAN and pick the driver's node. Open **Calibration** and click **Run full calibration**. The GUI
        names the node whose motor will spin: check it, then click **Start full calibration**.

        **Stop** ends it. **Run motor only** runs the calibration alone, as `#Calonly`.

    === "Python"
        ```python
        import Spectral_BLDC as Spectral
        from Spectral_BLDC import helpers

        comms = Spectral.CanCommunication(bustype='slcan', channel='COM41', bitrate=1000000)
        motor = Spectral.SpectralCAN(node_id=0, communication=comms)

        result = helpers.calibrate_motor(
            motor, on_change=lambda t, s: print(f"{t:.0f} s: {motor.CALIBRATE_STATES[s]}"))
        print(result.message)
        motor.Send_Idle()                    # the motor holds at the end; this lets go
        ```
        Library 1.23 or newer. Ctrl+C stops the motor.

    === "CAN"
        Send_Parameter(97, 1001) runs everything, as `#Cal`. Send_Parameter(97, 1002) runs the calibration alone, as
        `#Calonly`. A start that was taken reads 1 at once.

5. Wait two to three minutes. Motor GUI shows which part is running. So does parameter 97; 0 written to it stops the
   motor.

At the end the motor holds its position. **Idle** or Send_Idle lets go.

!!! success "Check"
    Motor GUI says *Calibrated and saved*, and parameter 97 reads 5. After the calibration alone they say
    *Calibrated, not saved* and 6: then **Save config** or Send_Save_config keeps it.

### What parameter 97 reads

| 97 | Meaning | What to do |
|---|---|---|
| 0 | no calibration since power-up | |
| 1 to 4 | running: 1 the motor, 2 the encoder table, 3 the offset check, 4 the anti-cogging | wait |
| 5 | done and saved | |
| 6 | done, not saved (after 1002) | save |
| 10 | stopped, by 0 written here, an E-stop or `#Close` | start it again |
| 12 | the magnet test failed | [The encoder magnet](https://docs.source-robotics.com/Spectral-BLDC-docs/111/04-mounting/magnet/) |
| 13 | the supply is out of its limits | check the supply |
| 14, 15 | the resistance (14) or the inductance (15) could not be measured | the three wires; a motor of 2 to 24 Ω |
| 16 | the motor did not turn as it should | the three wires, the supply, the shaft |
| 20 | the encoder table failed | parameter 52 says why |
| 21 | the offset check failed | parameter 98 says why |
| 22 | the anti-cogging failed | parameter 43 says why |
| 23 | another command came before the runs after the calibration | send nothing meanwhile |

Three things are easy to miss:

- **The driver can be silent** for about half a second while it saves.
- **A refused start leaves the last result.** After a good run 97 still reads 5. Read it before and after the start.
- **After 10 and above nothing is saved.** After 12 to 16 the driver is "not calibrated" until a restart brings the saved
  calibration back; do not save before that, or the saved one is lost. After 20 to 23 it runs with the new calibration.
  After 10 it can be either: the calibrated bit of Send_Respond_State_of_Errors tells.

### Checking the offset alone

Parameter 98 runs the offset check on a calibrated driver. It needs no idle, but a free shaft, gripper mode off and no
error.

In Motor GUI it is **Offset check** in **Calibration**: **Measure**, or **Measure and correct**. With the parameter:

- **98 = 1** measures. Parameter 99 gives the error, in 0.1 electrical degrees.
- **98 = 2** measures and corrects. Parameter 100 gives what is left. Send_Save_config keeps the correction.
- **98 = 0** stops it.

98 reads 1 while it runs and 3 when it is done; the [parameter table](https://docs.source-robotics.com/Spectral-BLDC-docs/111/reference/can/parameters/#every-parameter)
lists the failures. At the end the motor holds at speed 0.

A joint that cannot spin cannot run the check. There you can write the offset itself, parameter 61, in 0.1 electrical
degrees (*Offset 0.1°* in Motor GUI's **Tuning**):

- A positive error (99) means that 61 has to go down by it.
- The driver takes at most 30 degrees (300) from the saved offset and from the one in use.
- 61 reads back as 0 to 3600: -50 comes back as 3550.
- Send_Save_config keeps it.

## When to calibrate again

- After changing the motor, the magnet or the wiring.
- After restoring the defaults.
- After an update from firmware 107 or older to 109, where the motor can turn freely: the older calibration stored
  the resistance and the inductance too low. An assembled SSG-48 keeps its calibration and gets its preset
  ([Upgrading from older firmware](https://docs.source-robotics.com/Spectral-BLDC-docs/111/07-firmware/upgrading/)).
- After a firmware update that clears the calibration (a release note says so when it does).
- When a driver has behaved oddly since a calibration with firmware 109 or 110: its save could store a wrong value
  ([Saving the configuration](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/saving/)). Update to 111 first, and calibrate only where the motor can turn freely.

A calibration that reports success but a motor that runs badly afterwards usually means the magnet moved on the
shaft between calibration and use: fix the magnet and calibrate again.

## Troubleshooting

| Message | Cause |
|---|---|
| `Magnet test: Failed` | no magnet, magnet too far (more than about 1.5 mm), or an axially magnetised magnet |
| `Vbus test: Failed` | supply off, too low, or the cable the wrong way round (if the driver survived it) |
| `Resistance test: Failed`, `Inductance test: Failed` | a phase not connected or shorted; a motor far outside the 2 to 24 Ω range |
| the motor wobbles left and right and the routine fails | one phase is not connected |
| `Open loop: Failed` | the rotor did not follow the field, or the pole pairs came out outside 1 to 49: a phase open, the shaft not free, the open-loop voltage (`#Openv`) too low for a high-resistance motor, the supply's current limit set too low |
| `Commutation/alignment check failed!` | the motor did not respond to the current command: a phase open, `#Iqoffset` set too low, a magnet that slips. Run `#Cal` again. Firmware 101 printed `Phase order is wrong! Switch motor phases and try again!` here; since 105 the wiring is compensated and swapping wires does not help |
| `failed: the offset check after it` in `#Encal state` | the angle offset could not be confirmed at speed: check that the shaft is free and the magnet does not slip, then run `#Cal` again |
| `Cal: not started, the E-stop is latched (#Clear first)`, or `Stopped by an E-stop: #Clear, then calibrate again.` after `Calibration failed!` | an E-stop is latched or ended the calibration: `#Clear`, then `#Cal`; the alignment starts again from its first stage |
| the routine stops in a step and prints nothing more | stop it with `#Close` (firmware 110) or reset the driver (`#Reset`), and try again |
| success, but the LED stays on and no error is reported | Check the calibration state and motor parameters with `#Info`. Older firmware can leave implausible motor settings, such as a negative pole-pair count. In that case, [restore defaults](#1-restore-the-defaults), reapply the preset and calibrate again. An unwritten hardware version or batch date can read `-1` on a healthy new board. See [the check at power-up](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/saving/#the-check-at-power-up). |
| the resistance, KV or Kt look wrong | the supply was not 24 V, or the motor is one of the uneven ones; see the note above |

Before firmware 111 calibration runs over the serial connection only: a terminal, or Motor GUI over the serial adapter,
not over CAN.
