# Debug Log

Faults found during board bring-up and firmware development, recorded as **symptom → investigation → root cause → fix**.

| Date | Symptom | Root cause | Type |
|---|---|---|---|
| 2026-07-27 | Abnormal current reading at no load | Damaged INA213 current-sense amplifier | Hardware |
| 2026-07-30 | LED1 off in READY/RUN; relay indicator branch abnormal | Cold solder joint on R7 | Hardware |
| 2026-08-03 | Nonzero ADC voltage reading at no load | ADC zero offset (reading ~0.44–0.45 V high) | Firmware calibration |
| 2026-08-05 | Debugger could not connect | Leftover GDB server process holding the debug port | Tooling |
| 2026-08-10 | Wrong ADC reading in RUN; ~3.27 V on VOUT with VIN disconnected | Abnormal IR2104 / solder area, and a cold joint on gate resistor R10 | Hardware (2 faults) |
| 2026-08-19 | Buttons unresponsive after moving key scan into a FreeRTOS task | Task period broke the scan routine's implicit 1 ms timing | Firmware |

---

## 2026-07-27 · Abnormal current reading at no load

**Symptom:** After power-up, the ADC current reading was abnormal with no load connected.

**Investigation:**
1. Checked the firmware ADC conversion logic; the calculation was correct.
2. Suspected the current-sensing circuit.
3. Measured around the INA213 and found an abnormally low resistance (continuity beep) near its V+ and GND pins.
4. The voltage across C2/C3 and the +5 V to DGND rail were both normal, so the board's +5 V was not hard-shorted to DGND.
5. Suspected a cold joint, a local soldering defect on the INA213, or a damaged chip.
6. Reflowed the INA213; the problem remained.
7. Replaced the INA213; the ADC current reading returned to normal.

**Root cause:** Damaged INA213. A soldering defect was an intermediate hypothesis, but replacing the chip confirmed the fault was in the chip itself.

**Fix:** Replaced the INA213.

---

## 2026-07-30 · LED1 off in READY/RUN state

**Symptom:** After power-up, the firmware entered READY/RUN, but LED1 stayed off and the relay indicator branch behaved abnormally.

**Investigation:**
1. Measured the +5 V pads for the relay and D1; the supply was normal.
2. At the nominal +5 V end of R7, the solder/component side read about −2.1 V to DGND, suggesting the node was floating or poorly connected.
3. Continuity test: R7's +5 V pad beeped, but the solder/component end did not.
4. During the continuity test LED1 could be lit, so LED1, the downstream circuit and the Q3 low-side path were most likely fine.
5. The pad was connected to the +5 V net, but the component and solder were not reliably connected to the pad: a cold joint at R7's +5 V end.

**Root cause:** Cold solder joint at the +5 V end of R7, leaving the LED1 indicator branch without a stable supply.

**Fix:** Reflowed R7 with a fine-tip iron and flux. The board entered RUN and LED1 lit normally.

---

## 2026-08-03 · Nonzero ADC voltage reading at no load

**Symptom:** With no load, the ADC voltage reading was not zero.

**Investigation:**
1. Measured the voltage on the ADC input pin PA0.
2. The pin voltage was nonzero and the ADC reading matched it, so the fix belonged in software compensation.

**Root cause:** A voltage present on the pin at no load made the reading inaccurate; the displayed voltage was about 0.44–0.45 V higher than the actual value.

**Fix:** Added compensation parameters to remove the zero offset, then re-verified the offset error and gain error.

---

## 2026-08-05 · Debugger could not connect (tooling)

**Symptom:** VS Code debugging failed with "could not connect" / error 138, although Keil MDK could flash the board and the `.elf` file was generated. The log showed `Failure starting GDB server: TCP port 61234 not available`.

**Root cause:** Neither hardware nor code. A GDB server, GDB or ST-LINK process left over from the previous session was holding the debug port.

**Fix:** Ended the leftover processes with `taskkill` (as administrator), or rebooted.

---

## 2026-08-10 · Wrong ADC reading in RUN; voltage on VOUT with VIN disconnected

**Symptom:** After entering RUN, the ADC voltage reading was abnormal. With the buck power input VIN disconnected, VOUT still showed about 3.27 V.

**Investigation:**
1. Reviewed the ADC conversion, the TIM1 interrupt, `Buck_IsControlEnabled()` and `Timer_SetPwmCompareValue()`; found no obvious problem.
2. Tested all four combinations (00, 01, 10, 11) of the `BuckRunning` and `ControlEnabled` flags. The fault tracked `ControlEnabled` and was largely unaffected by `BuckRunning`.
3. Confirmed the firmware was correct and moved the investigation to hardware.
4. With VIN disconnected, VOUT ≈ 3.27 V, and it stayed essentially the same with a 6 kΩ load. The output had a real energy source, not a phantom multimeter reading.
5. Disabling the IR2104 made the abnormal VOUT disappear, narrowing the fault to the IR2104, the MOSFETs and the half-bridge drive circuit.
6. Compared the high-side MOSFET gate-source resistance between the old and new boards: about 9.6 kΩ on the old board versus only 35–46 Ω on the new one. Suspected the high-side MOSFET or the HO drive path.
7. With the high-side MOSFET removed, the MOSFET itself measured open (OL) gate to source, but the PCB gate-source pads still measured about 35 Ω, ruling out the MOSFET.
8. Compared the IR2104: on the new board HO–VS was about 35 Ω and LO–COM was low-resistance (beep); on the old board HO–VS was about 350 Ω and LO–COM was open. Suspected the IR2104 or its solder area.
9. With the IR2104 removed, the low resistance on the PCB's HO–VS and LO–COM disappeared. After replacing and re-soldering the IR2104, HO–VS read about 1.6 kΩ and LO–COM about 15 MΩ, so the static anomaly was gone. The ADC/VOUT fault in RUN remained, which meant there was a second fault.
10. Checked the bootstrap circuit: bootstrap diode forward drop about 0.5 V and VB to ground about 11.8 V, but only about 8.3 V across C12 (VB–VS). Moved on to the VS node.
11. On the oscilloscope, LO switched normally between 0 and 12 V, but VS only fell to about 3–3.5 V instead of being pulled close to 0 V by the low-side MOSFET. Narrowed the fault to the low-side drive chain.
12. Forced PWM_IN (PA8) low in firmware with the IR2104 enabled, holding LO high. LO ≈ 12 V but Q1 VGS ≈ 0 V: the IR2104 output was fine, but the drive voltage was not reaching the low-side gate.
13. Measured node by node along LO → R10 → Q1 gate and found a cold joint on R10. A continuity test from R10 to the gate passed, but under operating conditions the drive voltage did not get through R10.
14. After reflowing R10, Q1's gate drive was restored, VS was pulled low normally, and the ADC reading and VOUT returned to normal.

**Root cause:** Two independent faults:
1. The IR2104 or its solder area was abnormal, shown by clearly wrong static resistance on HO–VS and LO–COM. Replacing and re-soldering the IR2104 cleared it; whether the chip itself was damaged or the original soldering was at fault could not be fully confirmed.
2. A cold joint on R10 was the confirmed cause of the main RUN failure. Q1 could not get a proper VGS and never turned on, so VS could not be pulled low, which disrupted the half-bridge, the bootstrap supply, VOUT and the ADC reading.

**Fix:** Replaced and re-soldered the IR2104, which cleared the abnormal static resistance in the driver area. Reflowed R10, which restored the low-side MOSFET drive, the VS node, VOUT and the ADC reading.

---

## 2026-08-19 · Buttons unresponsive after moving key scan into a FreeRTOS task

**Symptom:** After moving button scanning from the TIM1 1 ms schedule into the FreeRTOS `inputTask`, the buttons did not respond and `CurrentState` stayed at `APP_OFF`.

**Investigation:**
1. Set a breakpoint at `Key_Scan1ms()` to confirm `inputTask` was created and scheduled: no problem.
2. Watched `PendingKeyEvent` in the debugger's Expressions view to confirm the scan produced events: no problem.
3. Checked the event consumption chain in the debugger, confirming `PendingKeyEvent` and `KeyEvent` were read by `Key_GetEvent()`: no problem.
4. Reviewing `StartInputTask()` showed a problem with its `osDelay()` call.

**Root cause:** Moving the scan from the ISR into a task changed how often the scan function was called, breaking the original code's implicit assumption that it ran every 1 ms. The module relied on an unwritten timing contract, and the RTOS migration broke it.

**Fix:** Changed `osDelay(50)` to `osDelay(1)`.
