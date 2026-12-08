# Gripper

The commands of gripper mode (`#Gripper 1`, saved).

### Send_gripper_data_pack

<div class="cmd-facts" markdown><span class="fact">ID 61</span><span class="fact">host → driver</span><span class="fact">0 or 5 bytes</span><span class="fact">Python: `Send_gripper_data_pack()`</span></div>

The gripper command, for a driver set up as a gripper (`#Gripper 1`, saved). Position, speed and the current limit of the move, plus the activate, action and E-stop bits. A move is carried out only while the gripper is calibrated, activated and the action bit is 1. An empty frame (0 bytes) only asks for the state.

**5 bytes**

<div class="ref-table fields" markdown>

| Byte | Bit | Field | Type | Meaning |
|---|---|---|---|---|
| 0 |  | Position | unsigned 8-bit | 0 fully open, 255 fully closed |
| 1 |  | Speed | unsigned 8-bit | 0 slowest, 255 fastest |
| 2-3 |  | Current | signed 16-bit | current limit of the move in mA; from firmware 109 its magnitude is used and it stops at 2800 mA; see the gripper manual for the safe range; from firmware 110 the gripper's own limit, the driver's current limit (parameter 16) stays as set |
| 4 | 7 | Activate | bit | 1 activate the gripper, 0 deactivate |
| 4 | 6 | Action | bit | 1 go to the position, 0 idle |
| 4 | 5 | E-stop | bit | 1 raises the gripper E-stop error |
| 4 | 4 | Release direction | bit | read by the firmware but not used |

</div>

The driver answers with **Respond_Gripper_data_pack**.

---

### Send_gripper_calibrate

<div class="cmd-facts" markdown><span class="fact">ID 62</span><span class="fact">host → driver</span><span class="fact">0 bytes</span><span class="fact">Python: `Send_gripper_calibrate()`</span></div>

Starts the gripper calibration (the jaws find their end stops). Needed after every power-up. From firmware 110 each end is read under a light push and positions 0 and 255 lie a few ticks inside the two ends; this frame sent during a calibration starts it again from its first step. Parameter 93 gives the stroke found. From firmware 111 the gripper reads "not calibrated" from this frame until the calibration has ended well.

The driver does not answer this command.

---

### Respond_Gripper_data_pack

<div class="cmd-facts" markdown><span class="fact">ID 60</span><span class="fact">driver → host</span><span class="fact">4 bytes</span></div>

The driver's answer to Send_gripper_data_pack: position, measured current, and the state bits. Python attributes `gripper_position`, `gripper_current`, `gripper_activated`, `gripper_action_status`, `gripper_object_detection`, `gripper_temperature_error`, `gripper_timeout_error`, `gripper_estop_error`, `gripper_calibrated`. The Python library 1.20 and older combine the two object-detection bits the wrong way round, so their `gripper_object_detection` reads 2 for an object found while closing and 1 for one found while opening; 1.21 and newer read them as the table says.

**The frame** (4 bytes)

<div class="ref-table fields" markdown>

| Byte | Bit | Field | Type | Meaning |
|---|---|---|---|---|
| 0 |  | gripper_position | unsigned 8-bit | 0 fully open, 255 fully closed |
| 1-2 |  | gripper_current | signed 16-bit | measured current in mA |
| 3 | 7 | gripper_activated | bit | 1 activated |
| 3 | 6 | gripper_action_status | bit | the action bit of the last Send_gripper_data_pack (1 after #Grippos); the driver never clears it, so it stays 1 after the move ends: the object detection tells when the move has ended |
| 3 | 5-4 | gripper_object_detection | 2 bits | bit 5 is the low bit, bit 4 the high bit: 0 moving, 1 object detected while closing, 2 object detected while opening, 3 at the position |
| 3 | 3 | gripper_temperature_error | bit | the driver's temperature error |
| 3 | 2 | gripper_timeout_error | bit | the driver's watchdog error: the CAN watchdog ran out |
| 3 | 1 | gripper_estop_error | bit |  |
| 3 | 0 | gripper_calibrated | bit | 1 calibrated; from firmware 111 it reads 0 while a gripper calibration runs |

</div>

---
