# KIA_CARNIVAL_4TH_GEN — 18-Input NNLC Model & `STEER_MAX=270` Notes

Trained NNLC (Neural Network Lateral Control) model JSON for a **2023 Kia Carnival (`KIA_CARNIVAL_4TH_GEN`)** matching the exact 18-input `FluxModel` schema used in [`sunnypilot/neural-network-data`](https://github.com/sunnypilot/neural-network-data) (`neural_network_lateral_control/`) and SunnyPilot `dev-c3` (`11c81b1`).

> **Privacy note:** No raw `rlog` files, GPS traces, dongle IDs, or personal identifiers are included in this repo — only the 7 KB model weights JSON, aggregate metrics, and plots.

## Vehicle & Environment
- **Platform:** `KIA_CARNIVAL_4TH_GEN` (CAN FD, red panda)
- **EPS firmware:** `b'\xf1\x00KA4 MDPS C 1.00 1.05 56370-R0000 2530'` (`ecu=eps`, `addr=0x7d4`, `bus=1`)
- **Device:** Comma 3 (`tici`), AGNOS `10.1`, SunnyPilot `dev-c3` (`2024.11.16-3490`, commit `11c81b1`)
- **Stock torque params:** `latAccelFactor = 1.75`, `friction = 0.15`, `steerActuatorDelay = 0.10`, `STEER_MAX = 270`, `SP_UPSTREAM_TACO = False`
- **Model file:** [`KIA_CARNIVAL_4TH_GEN.json`](KIA_CARNIVAL_4TH_GEN.json) (7,192 bytes, SHA256 `616b3ba77630593fd232a0c82a53b6ed463f28420d54e69f873e1e10ca3ebd3e`)

## Dataset & Offline Validation
- **Collection:** 27 routes, 620 1-minute `rlog.zst` segments (10.33 hr, 0 holes, all verified `CarParams.carFingerprint == KIA_CARNIVAL_4TH_GEN` with matching EPS firmware).
- **Extraction & pruning:** 3,639,889 raw `torqueState` rows -> dropped 7,732 saturated + 128,163 lane-change + 146,428 driver/mechanical override frames (`openpilot-nnlc-tools` `nnlc-prune-routes` + `nnlc-interventions --prune both`) -> **2,093,088 clean active rows**.
- **Architecture:** `18 -> 7 (sigmoid) -> 13 (sigmoid) -> 3 (identity) -> 1 (identity)` (`276` parameters), exact key/shape parity with `KIA_SORENTO_4TH_GEN.json`.
- **Sign verification before training:** `corr(-torqueState.output, actual_lateral_accel) = +0.540`, `corr(-torqueState.output, lateral_jerk) = +0.301`, `corr(-torqueState.output, roll | |lat_accel|<0.05) = -0.384` (matches all 14 bundled `KIA_*.json` models).
- **Training:** 121x121 `(v_ego, lat_accel)` balanced bins (86,270 symmetrized train / 25,238 test), left/right symmetric augmentation, monotonicity/odd/origin penalties, grad check `2.27e-10`, best of 3 seeds.

### Real Holdout Accuracy (unbalanced)
| Speed band | MSE | RMSE |
| :--- | ---: | ---: |
| `0–5 m/s` (`0–11 mph`) | `0.2065` | — |
| `5–10 m/s` (`11–22 mph`) | `0.0607` | — |
| `10–15 m/s` (`22–34 mph`) | `0.0285` | — |
| `15–20 m/s` (`34–45 mph`) | `0.0194` | — |
| `20–25 m/s` (`45–56 mph`) | `0.0158` | — |
| `25–35 m/s` (`56–78 mph`) | **`0.00825`** | **`0.091`** |

- **Overall raw MSE:** `0.0331` (RMSE `0.182`); balanced-bin test MSE: `0.0885` (reference `KIA_SORENTO_4TH_GEN.json`: `0.0120`).
- **On-device `dev-c3` `FluxModel` check:** `nonfinite = 0`, `friction_override = False` (probe `+0.2500`), `max_abs = 1.3045`, `max_asym = 0.0492`, `mono_violations = 1`, `v=25 m/s` outputs `+0.8657` at `+1.5 m/s^2` and `-0.8607` at `-1.5 m/s^2`.
- **Coverage limits:** sparse data above `|lat_accel| = 1.5 m/s^2`, zero data above `~32 m/s` (`~72 mph`).

### Validation Plots
![Lat Accel vs Torque](plots/lat_accel_vs_torque.png)
![Torque vs Speed](plots/torque_vs_speed.png)
![Coverage Pruned](plots/coverage_pruned.png)

## Real On-Road Test Drives & `STEER_MAX = 270` Finding
Tested on two back-to-back runs of the same ~6.5-minute neighborhood route (confirmed `NN Lateral Controller Loaded`, zero EPS faults on both). Both drives tracked normal/higher-speed segments cleanly, but **both hit the exact same hard wall on an 18–20 mph right curve with adverse left road bank (`roll = -0.054` to `-0.028`)**:

| Metric | Drive 1 (`NNFFNoLateralJerk=True`) | Drive 2 (`NNFFNoLateralJerk=False`) |
| :--- | :---: | :---: |
| Unpressed active `\|err\|` mean | `0.0846 m/s^2` | `0.0844 m/s^2` |
| Unpressed active `\|err\|` p95 | `0.2655 m/s^2` | `0.2667 m/s^2` |
| `0–10 mph` `\|err\|` mean | `0.1391 m/s^2` | `0.1132 m/s^2` |
| `16–22 mph` `\|err\|` mean | `0.0825 m/s^2` | `0.0855 m/s^2` |
| `22–35 mph` `\|err\|` mean | `0.0353 m/s^2` | `0.0390 m/s^2` |
| Time at max torque (`\|cmd\| >= 0.98`) | `4.45%` | `5.50%` |
| Banked right curve `cmd` | **`+1.000`** (maxed) | **`+1.000`** (maxed) |
| Banked right curve `EPS_trq` | **`-11.9`** (pinned) | **`-11.7 to -12.0`** (pinned 4 s) |
| Curve `act_la` before driver took over | `0.55–0.64 m/s^2` | `0.55–0.68 m/s^2` |
| Driver override torque | `-430` | `-488` |
| `Turn Exceeds Steering Limit` alerts | `1` | `3` |

- **Stock-controller baseline confirms the same cap:** across all 27 pre-NNLC stock routes at `16–22 mph` with `cmd >= +0.98` and adverse bank `roll <= -0.03` (2,130 frames), median `actualLateralAccel` is only **`0.17 m/s^2`** (mean `0.44`).
- **Question for `sunnyhaiban`:** In `dev-c3` (`selfdrive/car/hyundai/values.py:29-35` and `interface.py:129-130`), `SP_UPSTREAM_TACO` lifts CAN FD `STEER_MAX` from `270` to `384` below `11 m/s` (`24.6 mph`) / `330` above (with `STEER_DELTA_UP: 2 -> 10` below `11 m/s`), but is gated to 3 hardcoded test dongle IDs. Is `KIA_CARNIVAL_4TH_GEN` (`KA4 MDPS C 1.00 1.05 56370-R0000 2530`) safe/cleared for higher `STEER_MAX` on CAN FD?

![Seg 4 and Seg 5 right turns from Drive 1](plots/seg4_seg5_right_turns.png)

## 4 Pitfalls Found in Upstream `amzoo/openpilot-nnlc-tools` (FYI)
1. `training/README.md` shows `"input_size": 25`, while `latmodel_temporal.jl` and `dev-c3` both use **18 inputs** (`4 + 2*7`).
2. `extract_lateral_data.py` calls `int(sm["modelV2"].meta.laneChangeState)` on a `pycapnp` `_DynamicEnum`, throwing `TypeError` silently to `0` on every frame (and `getattr(ctrl, "active", ...)` throws on `dev-c3` logs missing `active`), slowing extraction ~10x. Using `.raw` and caching `activeDEPRECATED` fixed both.
3. `extract_lateral_data.py` shifts temporal features across route boundaries unless run per-route.
4. `latmodel_temporal.jl` appends `lateral_jerk` at column 18 instead of column 3 (expected by `FluxModel` / `KIA_SORENTO_4TH_GEN.json`) and divides `tp03` (`+0.3 s`) by `0.03` instead of `0.3`. Also note `dev-c3` `latcontrol_torque.py:288` logs `pid_log.output = -output_torque`, so training must negate `torqueState.output` to match bundled `KIA_*.json` sign convention.
