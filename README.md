# Airbrake2025-2026
SIL/PIL simulation of airbrake with non-linear model.

Sounding rocket, max apogee ~30k ft, max speed ~Mach 1.67.

## Concept of operation
- Deploy only when below Mach 0.7 and after the rocket passes 6,000 m. 
- Stay deployed until apogee, then retract to neutral state (deployment level = 0).
- Also go to neutral if pitch exceeds 30° from the normal line.

## Control
- Nonlinear Apogee Prediction (NAP): RK2 predicts apogee, binary search picks the deployment level. ( solves for the constant u that hits the target apogee)
- ESO (Extended State Observer) estimates the disturbance


## Files
| Path | What it is |
|---|---|
| `Sim_airbrake.prj` | MATLAB project. Open this first. Adds `For plant/` to the path. |
| `Main.slx` | Full model: plant (3DOF), drag, Mach, servo conversion, deploy logic, and the controller (`control.slx` as a model reference, set to **SIL**). Reads `Copy_of_AeroTech_O5500X-PS.csv` (thrust) and `mass.csv`. 1 ms fixed step, 46 s. |
| `control.slx` | Controller only (ESO + NAP functions). This is the part that gets code-generated (ert.tlc, ARM Cortex-M). |
| `Sim_rev1.slx` | Same as `Main.slx` but the controller runs in **Normal** mode (no code gen). Use for quick runs. |
| `Variable_for_Main.mlx` | Loads variables for `Main`: constants (`Ar`, `Ab`, `It`, `Ia`, launch angle 84°), `Airbrake_Cd.csv` → `M_b`, `C_b`, `D11_poweron/off.csv` → `M_on`, `Cdr_on`, `M_off`, `Cdr_off`. Rest of the file is flight-data noise analysis (`koryerFlightState.csv`). |
| `fix_control_params.m` | Sets `control.slx` config for ARM Cortex-M code gen (32-bit, no complex, etc.). |
| `For plant/` | Data used by the models: motor thrust (AeroTech O5500X), mass, Cd (power on/off, airbrake), density and temperature vs altitude, flight logs. |
| `Setup_D5_sim/` | Old sim setup data. Not on the project path, not used by current models. |
| `PILH743/` | STM32CubeMX project (STM32H743) for PIL. `script` is the CubeMX command script. |
| `slprj/`, `*.slxc`, `*.mexw64` | Simulink build cache. Generated, can be rebuilt. |

## PIL hardware
- MCU: STM32H743VIT6, SYSCLK 187.5 MHz
- Link to Simulink: USART2 at 1,500,000 baud, DMA on RX/TX
- Toolchain: IAR EWARM 8.50 (`PILH743/EWARM`), STM32CubeIDE project also included
- Pin/clock config: `PILH743/PILH743.ioc`

## How to run
1. Open `Sim_airbrake.prj` in MATLAB.
2. Run `Variable_for_Main.mlx` to load variables.
3. Run `Main.slx` (controller as SIL), or `Sim_rev1.slx` for a normal sim without code gen.
4. For PIL: run `fix_control_params.m`, then in `Main.slx` set the `control` model block to Processor-in-the-loop (PIL) with the board set to STM32H7 + `PILH743/PILH743.ioc`. Simulink builds and loads the code itself.

## Known issues
- Project startup file is set to `Variable_for_sim_rev1.mlx`, which no longer exists. Point it to `Variable_for_Main.mlx` (Project > Startup and Shutdown).
- `Variable_for_Main.mlx` reads `GEN2.csv` near the end, which is not in the folder. Run All errors there; the variables above are already loaded. (It's from senior's old work)
- `Main.slx` active config (QuickStart) has no hardware board. 