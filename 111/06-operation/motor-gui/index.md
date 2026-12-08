# Working in Motor GUI

Everyday use of the driver from [Motor GUI](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/motor-gui/): moving the motor, watching it, recording
what it does, running several motors, and the few things that only work from the console.

## Moving the motor

The jog controls send setpoints in the matching control mode: *Jog velocity* turns the motor at a speed in encoder
ticks per second (16384 is one revolution per second), *Jog position* moves it to a position in ticks, *Jog
current* applies a torque in mA.

*Send setpoint* sends a value in the mode the driver is in. Idle stops the motor; [Control modes](https://docs.source-robotics.com/Spectral-BLDC-docs/111/06-operation/modes/) says what
each mode does. With *Live stream while dragging* the setpoint follows the slider, which is the quickest way to feel a
tuning change.

## Watching it

The plots show position, speed and current as the driver reports them. Pan and zoom to a move; hover for the
value. A step in the position setpoint shows overshoot and settling at once, a speed step shows the velocity
loop's response; [Current limit and loop tuning](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/tuning/) uses them step by step.

## Recording

A recording keeps the telemetry stream to a file: *New recording*, run the move, *Stop recording*. Record the
response before and after a tuning change to compare them, or a failure to attach to a bug report
([Report a problem](https://docs.source-robotics.com/Spectral-BLDC-docs/111/support/report-a-problem/)).

## Clearing errors

The errors the driver reports are listed with the state; **Clear errors** sends what `#Clear` does. An error whose
cause is still present comes straight back; [Errors and recovery](https://docs.source-robotics.com/Spectral-BLDC-docs/111/06-operation/errors/) says what each one needs.

## Calibrating over CAN

From firmware 111 **Calibration** also works over the CANvas adapter; the steps are in
[Calibrating over CAN](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/calibration/#calibrating-over-can). The motor spins, so its shaft must be free. While
it runs:

- **Stop** ends it. **STOP** and ++esc++ end it with an E-stop.
- The GUI stays on that driver's node and sends it nothing else.
- **Disconnect** stops it first. Keep the page open until it ends.

## The settings of firmware 111

They are in **Tuning**, and show only on a driver with firmware 111. All but the offset are off until you set them.

| In Tuning | Parameter | What it is |
|---|---|---|
| *Setpoint run-on ms* | 94 | [Smoother motion between commands](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/tuning/#smoother-motion-between-commands) |
| *In PD and torque*, under *Anti-cogging* | 95 | [Anti-cogging in PD and torque modes](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/anti-cogging/#in-pd-and-torque-modes) |
| *Overcurrent mA* | 96 | [The overcurrent error](https://docs.source-robotics.com/Spectral-BLDC-docs/111/06-operation/errors/#the-overcurrent-error) |
| *PD, torque ticks/s* | 101 | [A speed limit in torque and PD modes](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/tuning/#a-speed-limit-in-torque-and-pd-modes) |
| *Offset 0.1°* | 61 | [The electrical offset](https://docs.source-robotics.com/Spectral-BLDC-docs/111/05-setup/calibration/#checking-the-offset-alone) |

## Several motors

Over the CANvas adapter the GUI sees every driver on the bus and addresses each by its node ID.

Give each driver its own ID over the serial adapter first (the CAN node ID in the settings, then Save), terminate the
first and the last node, and set a watchdog (*Watchdog ms*) on a bus that drives something that must not run away:
[Power and the CAN daisy chain](https://docs.source-robotics.com/Spectral-BLDC-docs/111/04-mounting/power-and-can/), [Over CAN](https://docs.source-robotics.com/Spectral-BLDC-docs/111/06-operation/can/).

## Gripper

A driver in gripper mode shows the gripper controls: calibrate the jaws, a position from open to closed, a speed,
a current limit, and the state the gripper reports. *No gripper connection* means the driver is not in gripper
mode or not on the bus. [Gripper mode](https://docs.source-robotics.com/Spectral-BLDC-docs/111/06-operation/gripper-mode/).

## Firmware updates

*Firmware update* lists the releases from GitHub and flashes one through the bootloader; on a bus, *Scan
bootloaders* finds the boards. [Updating through the bootloader](https://docs.source-robotics.com/Spectral-BLDC-docs/111/07-firmware/update/).

## The console

Anything the GUI has no control for is one `#` command away in the console, with the driver's answer below it;
the whole set is in the [UART commands](https://docs.source-robotics.com/Spectral-BLDC-docs/111/reference/uart/) reference. The cyclic output (`#Cyc`) is what
the GUI's telemetry stream uses over serial, so do not start it by hand while the plots run.

## Reading a fault

<figure class="gui-shot" markdown="1">
<div class="gui-shot__image" markdown="1">

![Motor GUI demo with a latched E-stop fault and the Errors tab open](https://docs.source-robotics.com/Spectral-BLDC-docs/111/assets/motor-gui/errors-demo.jpg){ width="1000" }

<span class="gui-shot__mark" style="left:1%;top:14%" aria-hidden="true">1</span>
<span class="gui-shot__mark" style="left:7%;top:57%" aria-hidden="true">2</span>
<span class="gui-shot__mark" style="left:13%;top:81%" aria-hidden="true">3</span>
<span class="gui-shot__mark" style="left:7%;top:26%" aria-hidden="true">4</span>

</div>
<figcaption markdown="1">**1. Errors state:** a fault is active. **2. Errors tab:** inspect individual flags. **3. E-stop error:** 1 identifies the latched fault in this simulation. **4. Clear errors:** clear it after removing its cause; a persistent cause returns on the next update. Screenshot captured from **Mock CAN (demo)**.</figcaption>
</figure>

!!! success "Check"
    After recovery the fault flag returns to 0 and the state shows *No errors*. If it returns, stop and follow
    [Errors and recovery](https://docs.source-robotics.com/Spectral-BLDC-docs/111/06-operation/errors/).
