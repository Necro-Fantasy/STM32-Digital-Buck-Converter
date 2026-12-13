# STM32 Digitally Controlled Buck Converter

A 12 V-input synchronous buck converter with digital voltage control on an STM32F103C8T6, running FreeRTOS.

## Hardware

- **Topology:** synchronous buck; half-bridge of two IRF3205Z N-MOSFETs driven by an IR2104 with a bootstrap supply
- **PWM:** 20 kHz (TIM1 CH1 on PA8, 72 MHz / 3600), duty limited to 95%
- **Sensing:** output voltage through a divider and OPA2188; output current through a 10 mΩ shunt and INA213
- **Auxiliary supply:** LM2596S-5.0 (12 V to 5 V)
- **Protection:** gate-driver shutdown and a protection relay on fault
- **User interface:** 0.96" OLED and push buttons
- **Design files:** EasyEDA Pro project and BOM in [`Hardware/`](Hardware/)

## Firmware

STM32CubeIDE project using the STM32 HAL and FreeRTOS (CMSIS-RTOS v2).

| Module (`Core/Src`) | Role |
|---|---|
| `adc_sample` | ADC1 with DMA in circular mode for the voltage and current channels |
| `measurement` | Converts raw ADC counts to volts and amps, with zero-offset compensation and calibrated scale factors |
| `buck_pwm` | TIM1 PWM output and duty limits |
| `power_stage` | Gate-driver enable and protection relay control |
| `buck_control` | Voltage setpoint (0.5–11.5 V in 100 mV steps) and PID loop with a per-cycle output step limit |
| `pid` | PID controller |
| `protection` | Over-voltage and over-current detection |
| `app_state` | State machine: OFF, READY, RUN and latched FAULT |
| `key` | 20 ms debounced buttons; events passed through a FreeRTOS queue |
| `ui` | OLED display of state, setpoint, voltage and current |

FreeRTOS tasks, highest priority first: `controlTask`, `appTask`, `inputTask`, `measurementTask`, `uiTask`.

**Control path:** setpoint → ADC (DMA) → measurement → PID → TIM1 compare → IR2104 → power stage

**Fault path:** over-voltage or over-current → FAULT state → PWM off, driver off, relay open

## Build

1. Open STM32CubeIDE and choose **File → Import → Existing Projects into Workspace**.
2. Select this folder and build. Peripheral configuration is in `STM32F103C8T6_BUCK_FreeRTOS.ioc`.

## Status

- Module-level bring-up and open-loop tests completed, following an 8-module bring-up plan with pass/fail criteria
- Closed-loop validation (output ripple, load transient response, protection) in progress

See [DEBUG_LOG.md](DEBUG_LOG.md) for the faults found during bring-up and how each one was isolated.

## Credits

I designed the hardware myself and brought up and debugged the board. The firmware is refactored from reference code: I build the firmware architecture with the FreeRTOS tasks and the PID loop.
