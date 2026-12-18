# Airbrake2025-2026
SIL/PIL simulation of airbrake with non-linear model.

Sounding rocket, max apogee ~30k ft, max speed ~Mach 1.67.

## Concept of operation
- Deploy only when below Mach 0.8 and after the rocket passes 6,000 m. 
- Stay deployed until apogee, then retract to neutral state (deployment level = 0).
- Also go to neutral if pitch exceeds 30° from the normal line.

## Control
- Nonlinear Apogee Prediction (NAP): RK2 predicts apogee, binary search picks the deployment level. ( solves for the constant u that hits the target apogee)
- ESO (Extended State Observer) estimates the disturbance

## Files
| Path | What it is |
|---|---|
| `Sim_airbrake.prj` | MATLAB project. Open this first. |
| `Main.slx` | Full SIL model: plant (3DOF), drag, Mach, servo conversion, and the controller (`control.slx` as a model reference). |
| `control.slx` | Controller only (ESO + NAP functions). This is the part that gets code-generated for PIL. |
| `Sim_rev1.slx` | Previous revision of the full model. |
| `Variable_for_Main.mlx` | Variables and lookup data for `Main`, plus flight-data noise extraction. |
| `fix_control_params.m` | Sets `control.slx` config for ARM Cortex-M code gen (32-bit, no complex, etc.). |
| `For plant/` | Plant data: motor thrust (AeroTech O5500X), mass, Cd (power on/off, airbrake), density and temperature vs altitude, flight logs. |
| `Setup_D5_sim/` | Older sim setup data (motor .eng, Cd tables). |
| `PILH743/` | STM32 firmware for PIL. |
| `slprj/`, `*.slxc`, `*.mexw64` | Simulink build cache. Generated, can be rebuilt. |

## PIL hardware
- MCU: STM32H743VIT6, SYSCLK 187.5 MHz
- Link to Simulink: USART2 at 1,500,000 baud, DMA on RX/TX
- Toolchain: IAR EWARM 8.50 (`PILH743/EWARM`), STM32CubeIDE project also included
- Pin/clock config: `PILH743/PILH743.ioc`

## How to run
1. Open `Sim_airbrake.prj` in MATLAB.
2. Run `Variable_for_Main.mlx` to load variables.
3. Run `Main.slx` for SIL.
4. For PIL: run `fix_control_params.m`, flash `PILH743`, then run `control.slx` in PIL mode.
