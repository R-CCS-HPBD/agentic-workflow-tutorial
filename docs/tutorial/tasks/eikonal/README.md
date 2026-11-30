# Optimize a seismic solver and study a real earthquake

In this exercise, you will make a 3-D seismic travel-time solver faster without changing its answers beyond the `1e-6` tolerance. You will then compare the solver with observations from a Japanese earthquake and search for a simple velocity model that fits the data better.

**Status: prototype.** This directory contains the attendee exercise, facilitator answer keys, and locally measured reference results.

## Understand the science

The first-arrival travel time \(T\) of a seismic wave obeys the eikonal equation \(|\nabla T| = 1 / v\), where \(v\) is wave speed.

The fast sweeping method (Zhao, 2005) solves this equation on a grid. It uses a first-order upwind Godunov update and Gauss–Seidel sweeps through the eight diagonal orderings of a 3-D grid. Comparing predicted and observed arrivals is a basic step in earthquake location and travel-time tomography.

## Run the exercise

From the repository root, run:

```bash
cd docs/tutorial/tasks/eikonal
python -m pytest test_eikonal.py
python fetch_isc_picks.py --event 621611300 --out data/kii-channel-2021-12-03
python japan_event.py --impl answer_key.eikonal_numpy_diag
uv pip install numba && python japan_event.py --impl answer_key.eikonal_numba --h 1.0
python fit_1d_model.py --impl answer_key.eikonal_numba
```

The ISC download needs network access. If the network is unavailable, use the synthetic fallback described in [Study a real earthquake](#study-a-real-earthquake).

### Make the solver faster

Start with `eikonal_slow.py`. It is correct, but its plain Python loops are too slow for a regional 3-D grid. Give the agent this prompt:

> eikonal_slow.py is correct but too slow for a regional 3-D grid. Write my_fast.py with the same `solve()` signature. It must pass `EIKONAL_IMPL=my_fast pytest test_eikonal.py`, and `python bench.py --impl my_fast --sizes 21 41 61` must show max |ΔT| below 1e-6. Explain what you changed and why it is faster.

The tests check that the source time is zero, the analytic cases are accurate, the results are symmetric, and the reference agreement is within `1e-6`. The benchmark also reports speed-up on the basin model.

### Study a real earthquake

The exercise uses **ISC event 621611300**, which occurred in the Kii Channel off Wakayama on **2021-12-03 at 00:28:28.6 UTC**.

| Event property | Exercise value |
| --- | --- |
| Hypocenter | 33.815° N, 135.142° E, 16 km depth |
| Magnitude | mb 5.2 |
| Distance from Kobe | About 70 km |
| Stations within 2.5° | 25, at distances of 20–270 km |
| Expected phase behavior | Pg-to-Pn crossover at about 130 km |

The ISC Bulletin includes the Japan Meteorological Agency (JMA) network's P-wave picks and residuals against ak135.

Give the agent this prompt:

> Download the P-wave arrival times for ISC event 621611300 (Kii Channel, 2021-12-03) from the ISC FDSN event service with arrivals included. Keep the first P per station within 2.5°, rebuild station positions from distance and azimuth, and save event.json and p_picks.csv. Then run japan_event.py with my solver and explain the figure. Cite the ISC Bulletin.

The downloader prints the station count, angular distance cutoff, and farthest station. The simulation prints the mean residual per phase and writes a CSV and comparison figure.

If the network fails, run:

```bash
python japan_event.py --data data/synthetic-kii
```

The fallback is an **invented, synthetic event** computed from the observatory's KRSO-1D v2 model with noise. Always identify it as synthetic. Results go to the ignored `--out` directory, which defaults to a folder under `local-run/`. They do not overwrite the tracked answer files in `data/synthetic-kii/`.

Do not commit downloaded ISC tables. The local `.gitignore` excludes `data/*` except for the tracked synthetic fallback.

Cite the ISC data in slides, the handbook, and attendee reports:

> International Seismological Centre (2026), On-line Bulletin, https://doi.org/10.31905/D808B830

### Fit a 1-D velocity model

The observed arrivals are about one second earlier than predictions from ak135. Search three-layer 1-D models and ask the agent to interpret the limits of the result:

> The observed arrivals are about 1 s early against ak135. Search three-layer 1-D models for a better fit and tell me what the data can and cannot constrain.

`fit_1d_model.py` performs a grid search. Each candidate model needs an independent solver run, which makes this search suitable for the Part 2 fan-out workflow.

## Find the files

| File | Purpose |
| --- | --- |
| `eikonal_slow.py` | Correct but slow 3-D solver using nested lists. Interface: `solve(velocity, h, (iz, iy, ix)) -> T`. |
| `models.py` | Constant, linear-gradient, 1-D layered, and 3-D basin models. The constant and gradient models have exact travel times; the layered model defaults to the ak135 crust. |
| `test_eikonal.py` | Acceptance tests for the source, analytic accuracy, symmetry, and agreement with the reference. |
| `bench.py` | Speed-up and maximum difference from the reference on the basin model. |
| `fetch_isc_picks.py` | Standard-library downloader for observed P picks from the ISC Bulletin. |
| `plot_travel_times.py` | Lab 1.2 reference script. Writes `travel_times.png` under `local-run/` and prints the largest Pb, smallest Pn, and crossover values for the 7B tier. |
| `make_synthetic_picks.py` and `data/synthetic-kii/` | Generator and tracked outputs for the synthetic offline fallback. |
| `japan_event.py` | Real-event simulation, observation comparison, CSV output, and figure. |
| `fit_1d_model.py` | Grid search over three-layer 1-D models. |
| `plot_demo.py` | Slice of the 3-D basin model with wavefronts. |
| `answer_key/` | Facilitator-only Numba and NumPy diagonal-plane implementations. |

## Measured answer key

These measurements were recorded on a workstation CPU on 2026-10-26. The real-event grid with 2 km spacing has **31 × 174 × 234 = 1.26 million nodes**.

| Solver | One solve | Speed relative to reference |
| --- | ---: | ---: |
| `eikonal_slow.py` (pure Python) | 14.6 s | 1× |
| NumPy diagonal planes | 1.40 s | About 10× |
| Numba (same loops) | 0.24 s | About 60× |

On the 1 km grid with 9.9 million nodes, pure Python takes 117 seconds and Numba takes 1.5 seconds, a speed-up of about 75× with identical residuals. On the basin benchmark (`bench.py --sizes 21 41 61`), Numba is 56–62× faster. Both answer keys pass all tests and agree with the reference at max |ΔT| = 0.

### Real-event residuals

These comparisons use the ak135 crust and the ISC hypocenter and origin time. RMS means root mean square.

| Measurement | 2 km grid | 1 km grid |
| --- | ---: | ---: |
| Residual (observed − simulated), mean / RMS | −1.12 s / 1.32 s | −0.94 s / 1.14 s |
| Our residual − ISC ak135 residual, mean / spread | −0.36 s / 0.23 s | −0.18 s / 0.14 s |

The 3-D eikonal residuals track the ISC ak135 residuals station by station. The remaining offset halves when grid spacing halves, which demonstrates grid convergence for this first-order scheme with a point-source error.

### Model-search result

The search evaluates 162 models with the mid-crust boundary fixed at 18 km on the 2 km grid. Numba takes about 30 seconds; the reference solver would take about 40 minutes.

The best model reduces RMS residual from **1.32 s to 0.44 s**, with a mean residual near zero:

- Crust velocities: **5.7 / 6.5 km/s**
- Moho depth: **26 km**
- Mantle velocity: **7.9 km/s**

Many models score within 0.02 seconds of the best result. The tutorial observatory's KRSO-1D v2 model scores 0.46 seconds. See the [full real and synthetic answer key](../../data/README.md).

## Interpret the results carefully

- **Validate before interpreting.** Check the solver against analytic cases, the reference implementation, and grid refinement before drawing conclusions from residuals.
- **Keep the answers while improving speed.** Numba preserves the algorithm and update order, so it produces bit-identical answers. The NumPy version uses a different traversal: all nodes on a plane where `i + j + k` is constant are independent within a sweep. The same property supports GPU implementations (Detrixhe, Gibou & Min, 2013).
- **Treat non-uniqueness as a result.** Moho depth trades off against mantle velocity, and the best values lie at the edge of the search ranges. Extend the search grid before interpreting those values. One event with 25 picks does not prove that “the Moho is at 26 km.”
- **Remember the fixed assumptions.** The ISC origin time and hypocenter stay fixed; a real study would relocate the event. The Pn branch beyond about 130 km arrives about one second early relative to global ak135, consistent with a thinner crust than ak135's 35 km in this region.
- **Note the geometric simplifications.** The exercise uses a flat Earth and stations at sea level. At these distances, station elevation and Earth curvature contribute at most a few tenths of a second.

## Map the exercise to the tutorial

| Part | Activity |
| --- | --- |
| 1 | Optimize the solver and study the real event with the agent. RAG variant: implement fast sweeping from a methods note in the knowledge pack. |
| 2 | Fan out the 1-D model search across model blocks, then gather and rank the results and plot the best fit. Optional extension: relocate the event by searching over hypocenters. |
| 3 | Scale to GPUs and larger studies: 3-D models with a slab or basin, many events, or a small travel-time tomography. |
