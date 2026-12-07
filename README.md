# Traffic Light FSM

*[Română](README.ro.md)*

Traffic light controller with a pedestrian request button, written in SystemVerilog (Digital Integrated Circuits Lab 11 — Finite State Machines, ETTI UPB).

## States

| State | Encoding | Duration (cycles) |
|---|---|---|
| RED | `00` | 8 |
| RED + YELLOW | `01` | 2 |
| GREEN | `10` | 8 |
| YELLOW | `11` | 2 |

If `pedestrian == 1` while in `GREEN`, the FSM transitions immediately to `YELLOW`.

## Outputs

- `led_rosu`: active in `RED` and `RED + YELLOW`
- `led_galben`: active in `RED + YELLOW` and `YELLOW`
- `led_verde`: active in `GREEN`

## Files

- `src/traffic_light.sv`
- `sim/traffic_light_tb.sv`

## Simulation in Vivado

1. Create New Project -> RTL Project
2. Add Sources from `src/` and `sim/`
3. Set `traffic_light_TB` as simulation top
4. Run Behavioral Simulation

## Waveform

![Traffic Light Waveform](screenshots/traffic_light_waveform.png)

FSM transitions: `00 -> 01 -> 10 -> 11 -> 00`. At `40ns`, `pedestrian_t` asserts in `GREEN` and forces the transition to `YELLOW`.
