# Python library

The `Spectral-BLDC` package ([Spectral-BLDC-Python](https://github.com/Source-Robotics/Spectral-BLDC-Python),
`pip install Spectral-BLDC`) has one method per CAN message in `Spectral_BLDC.SpectralCAN`, and
`Spectral_BLDC.CanCommunication` for the bus. [With Python](../06-operation/python.md) shows how they are used.

## Calls and messages

<!-- python-calls -->

The calls for the messages added in firmware 109 (Send_Parameter, Send_Get_Parameter, Send_Respond_Identity,
Send_Respond_Telemetry, Send_Buffer_Read, Send_Cogging_Harmonic, Send_Cogging_Table, Send_Sound, Send_Samples),
Send_Settings and Send_Brake_Coast for the idle behaviour, and the actions 'Coast' and
'Descend' of Send_Watchdog, come with library 1.21. It also adds calls built on the
parameters, among them Send_Watchdog_Fallback, Send_Tool_ID, Send_Cogging_Mode, Send_Capture_Setup,
Send_Capture_Trigger, Send_Histogram, Send_Cogging_Calibrate and Send_Encoder_Calibrate; the sound calls Send_Tone,
Send_Sound_Stop, Send_Sound_Event, Send_Sound_Play, Send_Sound_Clear, Send_Samples_Play and Send_Samples_Stop on top
of Send_Sound and Send_Samples; and the module `Spectral_BLDC.music` (note names, ringtone melodies, MIDI and WAV
files as queue events and samples, see [Sound](../06-operation/sound.md)).

The same release adds `Spectral_BLDC.helpers`, blocking functions that send a request and wait for the answer:
`get_parameter` and `set_parameter` (which reads the value back), `read_identity`, `read_telemetry`, `features`,
`read_buffer`, `capture`, `wait_for_state` (for the encoder table, the anti-cogging and other runs), and
`play_events` and `stream_samples` for sound. They are for setting up and diagnostics, not for the inside of a fast
control loop. The library's `examples` folder shows them at work: `parameters_and_status.py`, `capture.py`,
`calibration_features.py`, `watchdog.py` and `sound.py`.

Library 1.23 goes with firmware 111:

- names for the new parameters: `PARAM_SETPOINT_FORWARD_MS` (94), `PARAM_COGGING_PD_TORQUE` (95),
  `PARAM_OVERCURRENT_MA` (96), `PARAM_CALIBRATE` (97), `PARAM_OFFSET_CHECK` (98), `PARAM_OFFSET_FOUND` (99),
  `PARAM_OFFSET_LEFT` (100) and `PARAM_SPEED_CAP` (101); older libraries set them by their numbers;
- `helpers.calibrate_motor(motor)`, which calibrates over CAN. **The motor spins**
  ([Calibrating over CAN](../05-setup/calibration.md#calibrating-over-can)). With `only=True` it runs the calibration
  alone. `on_change` is called with the seconds and the new state at every step, and `timeout` is 300 s. It returns a
  `CalibrationResult`: `ok`, `saved`, `calibrated`, `state` and `message`;
- the example `calibrate_motor.py`, which spins the motor only with `--run`.

Library 1.21 is stricter than 1.20 about what it sends and reads:

- `Send_Parameter` takes the value itself. Parameters 8 to 16 and 20 are sent as floats
  (`Send_Parameter(16, 1500)` is 1500 mA); every other parameter takes a whole number, and anything else raises
  `ValueError`.
- A position or a speed that does not fit 24 bits, or a current that does not fit 16 bits, raises `ValueError`;
  1.20 wrapped it round. `Send_Voltage_Limit` raises `ValueError` outside 0 to 60000 mV.
- A node ID must be 0 to 15.
- `UnpackData` ignores frames from other nodes, remote frames and extended frames.
- Parameters 79, 80 and 84 to 87 read as unsigned numbers.
- A send that fails returns `False` and is logged once.

## Receiving

`CanCommunication.receive_can_messages(timeout)` returns `(message, ids)`: the raw `python-can` message and a tuple
`ids` with `node_id`, `command_id` and `error_bit` from the identifier, or `(None, None)` after the timeout.
`SpectralCAN.UnpackData(message, ids)` decodes the message into the object's attributes:

| Message | Attributes |
|---|---|
| Respond_data_pack_1 | `position`, `speed`, `current` |
| Send_Respond_Encoder_data | `position`, `speed` |
| Send_Respond_Iq_data | `current` |
| Send_Respond_Temperature | `temperature` |
| Send_Respond_Voltage | `voltage` |
| Send_Respond_Device_Info | `HARDWARE_VERSION`, `BATCH_DATE`, `SOFTWARE_VERSION`, `SERIAL_NUMBER` |
| Send_Respond_State_of_Errors | `error`, `temperature_error`, `encoder_error`, `vbus_error`, `driver_error`, `velocity_error`, `current_error`, `estop_error`, `calibrated`, `activated`, `watchdog_error`; from 1.21 also `wrong_product` |
| Send_Respond_Identity (1.21 and newer) | `product_id`, `product_name`, `tool_id`, `firmware_version`, `identity_hardware_version`, `pole_pairs`, `identity_calibrated`, `identity_flags` |
| Send_Respond_Telemetry (1.21 and newer) | `temperature`, `voltage`, the error flags as above, `current` |
| Respond_Parameter (1.21 and newer) | `parameters[number]` (floats for 8-16 and 20), `unknown_parameter`; `tool_id` and `watchdog_fallback` when those parameters come in |
| Respond_Buffer_Data (1.21 and newer) | `capture[index]`, `histogram[bin]`, `cogging_harmonics[slot]`, `cogging_table[index]`, `encoder_table[index]` |
| Send_Respond_Kt | `Kt` |
| Respond_Gripper_data_pack | `gripper_position`, `gripper_current`, `gripper_activated`, `gripper_action_status`, `gripper_object_detection`, `gripper_temperature_error`, `gripper_timeout_error`, `gripper_estop_error`, `gripper_calibrated` |

!!! note "Object detection in the library"
    Library 1.20 and older assemble `gripper_object_detection` with the two bits swapped relative to the
    firmware, so they report 1 where the gripper sends 2 (object detected while opening) and 2 where it sends 1
    (object detected while closing); 0 and 3 are unaffected. 1.21 and newer read them right.
