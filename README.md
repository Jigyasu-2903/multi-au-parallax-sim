# Multi-AU Baseline Parallax Simulator

Quantifying how extending an astrometric telescope's orbital baseline beyond Earth's **1 AU** orbit (Gaia-like limit) un-compresses 3D Milky Way distance mapping—alongside the real aerospace engineering trade-offs (**Kepler's Third Law**, **1/r² solar power**, **deep-space downlink bandwidth**, and **light-time latency**).

## Project Structure
- `baseline_parallax_sim.py` — Simulates 600 synthetic Milky Way spiral-arm stars (0.8–12 kpc, 20 μas noise floor) across 1, 5, 10, and 30 AU baselines.
- `mission_feasibility.py` — Models inverse-square downlink bandwidth (10 Mbps reference @ 1 AU), 100 GB catalog transmission time, and two-way round-trip light-time delay.

## 1. Parallax Precision & Power/Period Trade-Offs

| Baseline | Single-Orbit Period (T = a^1.5) | Solar Power (1/r²) | Median Distance Error | 90th Pct Error |
| :---: | :---: | :---: | :---: | :---: |
| **1 AU** | 1.0 yr | 100.00% | 6.47% | 22.54% |
| **5 AU** | 11.2 yr | 4.00% | 1.26% | 3.91% |
| **10 AU** | 31.6 yr | 1.00% | 0.67% | 2.06% |
| **30 AU** | 164.3 yr | 0.11% | 0.22% | 0.62% |

[multi_au_galaxy_maps.png]

[baseline_tradeoffs.png]

## 2. Deep-Space Communications Feasibility
Assumes an illustrative 10 Mbps reference link at 1 AU scaled by inverse-square path loss (R ∝ 1/r²) and a 100 GB star-catalog snapshot.

| Baseline | Downlink Rate | 100 GB Tx Time | Round-Trip Delay (2r/c) |
| :---: | :---: | :---: | :---: |
| **1 AU** | 10.00 Mbps | 0.9 d | 16.6 min |
| **5 AU** | 400.0 kbps | 23.1 d | 83.2 min |
| **10 AU** | 100.0 kbps | 92.6 d | 166.3 min (2.8 hr) |
| **30 AU** | 11.1 kbps | 833.3 d (2.3 yr) | 499.0 min (8.3 hr) |

[mission_feasibility.png]

## Key Takeaway
**5–10 AU** captures most of the 3D mapping gain (cutting 90th-percentile error from **22.54%** down to **2.06%–3.91%**) while staying within reachable comms windows—provided the mission uses:
1. A **dual-spacecraft simultaneous baseline** (avoiding multi-decade orbital waits),
2. **Nuclear RTGs** (replacing ineffective solar panels beyond ~5 AU), and
3. **On-board edge AI / compression** to transmit only vetted catalog detections instead of raw frames.

## Run Locally
```bash
pip install numpy matplotlib
python baseline_parallax_sim.py
python mission_feasibility.py
