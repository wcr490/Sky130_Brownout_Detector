# Sky130_Brownout_detector

A low-power, glitch-hardened brown-out detector (BOD) in SKY130A (`87.5 × 96.5 µm`, 104 extracted devices including a 3:2 resistive divider with dynamic hysteresis, 5T-OTA comparator, `INHIBIT` interlock, RC + 6T Schmitt deglitch filter, 1×→4×→16× complementary output buffer, on-chip MIM/MOSCAP decoupling, and star-isolated dual grounds `VSS_A` / `VSS_D`).

![sky130A_bod Layout](docs/images/sky130_bod_layout.png)

## Post-Layout Performance

Full RC+p-substrate extracted post-layout simulation (`VREF = 0.500 V`, 7 PVT corners: `TT/SF/FS` at `27 °C`, `SS/FF` at `-40 °C` and `85 °C`, quasi-static `0.05 mV/µs` & dynamic `5 mV/µs` ramps, 0 V cold-start across `10 µs–10 ms`, and `N = 100` local-mismatch Monte Carlo on extracted devices).

| Parameter | Typical (`TT, 27 °C`) | Across Corners / PVT | Conditions |
|---|---:|---:|---|
| Rising Threshold (`V_UP`, quasi-static) | `1.3505 V` | `1.3490 – 1.3513 V` | `0.05 mV/µs` ramp, 7 PVT corners (`+0.2 mV` RC shift vs schematic) |
| Falling Threshold (`V_DOWN`, quasi-static) | `1.2600 V` | `1.2550 – 1.2650 V` | `0.05 mV/µs` ramp, 7 PVT corners (`+0.5 mV` RC shift vs schematic) |
| Hysteresis (`V_HYST`, quasi-static) | `90.5 mV` | `86.3 – 94.0 mV` | `0.05 mV/µs` ramp, 7 PVT corners |
| Dynamic Thresholds (`V_UP / V_DOWN`) | `1.3637 / 1.2457 V` | `1.3594–1.3702 / 1.2295–1.2524 V` | `5 mV/µs` ramp, 7 PVT corners (`107.0 – 140.8 mV` effective hysteresis) |
| Quiescent Current / Power | `1.91 µA` / `2.86 µW` | `1.50 – 2.71 µA` (`0.81 – 1.62 µA` @ `1.0 V`) | `VDD = 1.50 V`, 7 PVT corners |
| Glitch Rejection (`250 ns` / `500 ns` dip) | Rejected / Rejected | `7/7` pass `250 ns` (`6/7` pass `500 ns`)* | `VDD`: `1.42 → 1.05 V` dip, `5 pF` load |
| Brown-Out Trip (`3 µs` dip) | Clean trip (`0.00 V`) | `7/7` clean trip | `VDD`: `1.42 → 1.05 V` for `3 µs`, `5 pF` load |
| Propagation Delay (`t_PHL` / `t_PLH`) | `1.50 µs` / `1.29 µs` | `1.01–3.42 µs` / `1.05–1.72 µs` | `VDD` step `1.42 ↔ 1.10 V`, `5 pF` load |
| Output Edge & Skew (`t_r` / `t_f` / skew) | `7.57 / 7.39 / 1.23 ns` | `5.54–13.30 / 5.23–11.86 / 0.46–4.15 ns` | Complementary `OUT` / `OUT_B`, `5 pF` load |
| `INHIBIT` Interlock Delay (`t_INH`) | `795 ns` | `636 – 1057 ns` | `OUT` clamped `≤ 0.04 mV` when `INHIBIT = VDD` |
| Dual-Ground Bounce (`VSS_A` / `VSS_D`) | `0.102 mV` / `3.18 mV` | `0.076–0.135 mV` / `2.36–4.23 mV` | `30.6× – 31.5×` isolation (`5 pF` switching, `R_VSSA = 0.7 Ω`, `R_VSSD = 2.0 Ω`, extracted p-sub) |
| Cold-Start (`0 → 1.5 V`, BGR `VREF` + `INHIBIT`) | `0.00 mV` (`VDD ≥ 0.7 V`) | `≤ 5.37 mV` (`0.70–1.25 V`, `100 µs–10 ms`)** | `TT 27°C / SS -40°C / FF 85°C`, `10 µs–10 ms` ramps |
| Local Mismatch (`σ / 3σ`, `N = 100`) | `V_UP`: `10.62 / 31.86 mV` | `V_UP`: `1.3186 – 1.3792 V` (`V_HYST ≥ 88.2 mV`) | `TT, 27 °C`, extracted `PEX_RCR` devices (`V_DOWN` `σ = 9.90 mV`, `3σ = 29.69 mV`) |
| Physical Verification | `0` KLayout DRC · `0` Magic DRC | Unique LVS (`44/44` merged devices, `24/24` nets) | `gds/sky130_bod_top.gds` vs `netlist/sky130_bod_top.spice` |

*\*At `FF, 85 °C` the negative-TC poly resistor shortens the RC filter time constant so a `500 ns` dip trips intentionally, while `250 ns` glitches remain rejected across all 7 corners including `FF, -40 °C` and `FF, 85 °C`.*  
*\*\*When `VREF` is still `0 V` below `VDD ≈ 0.9 V` during cold-start, asserting `INHIBIT` suppresses `OUT` to `≤ 5.37 mV` for `VDD ∈ [0.70, 1.25] V` across `100 µs–10 ms` ramps (leaving `INHIBIT = 0` allows a transient sub-`0.97 V` bump before BGR startup; see `results/benchmark.json`).*

## Files

- `gds/sky130_bod_top.gds` — SKY130A foundry layout (`87.505 × 96.545 µm`; pins: `VDD`, `VSS_A`, `VSS_D`, `BE_BIAS`, `REF`, `INHIBIT`, `OUT`, `OUT_B`)
- `netlist/sky130_bod_top.spice` — 8-port schematic subcircuit (`_pex_c.spice` and Schur-reduced `_pex_rc.spice` also included)
- `verification/` — KLayout SKY130A MR DRC log, Magic DRC log, Netgen LVS report, and PEX summary
- `results/benchmark.json` — full 7-corner PVT, quasi-static, cold-start, and `N = 100` Monte Carlo data
- `LICENSE` — Apache-2.0
