# Instant move sequences

Measured on 2026-12-21 against the original move-by-move ECS implementation at revision `0a7a8d7`.

## Method

- Intel Xeon E5-2680 v4 (2.40 GHz), x86-64 Linux, 10 logical CPUs available to the shared VPS.
- Rust and Cargo 1.97.1, Bevy 0.14.2, native test profile with `opt-level = 1`.
- Two separate ECS worlds, each containing the same surface cubies and transforms. The benchmark applies deterministic scrambles from consecutive seeds to both worlds, alternating execution order.
- Two warm-up iterations and nine timed iterations per workload. Timings include the ECS traversal and move application. Scene creation, rendering, storage I/O and animations are excluded.
- Every iteration checks cubie grid positions, translations and the directions of all three local axes against the sequential reference.

Run from `frontend/`:

```sh
cargo test --locked benchmark_instant_batches -- --ignored --nocapture
```

## Results

| Cube | Moves | Sequential median (ms) | Batch median (ms) | Speedup | Sequential range (ms) | Batch range (ms) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 3×3 | 25 | 0.033 | 0.009 | 3.51× | 0.032–0.039 | 0.008–0.011 |
| 10×10 | 150 | 3.882 | 1.050 | 3.70× | 3.728–4.085 | 0.957–1.196 |
| 20×20 | 200 | 27.047 | 6.614 | 4.09× | 22.608–31.073 | 6.036–9.032 |
| 20×20 | 1,000 | 134.744 | 47.437 | 2.84× | 115.676–169.846 | 43.685–53.544 |

Speedups are calculated from unrounded medians. The batched path traverses cubies once per sequence and uses exact integer basis rotations, snapping the final quaternion and writing changed transform components once. The native timings fluctuate on the shared machine and do not measure browser or GPU frame performance.
