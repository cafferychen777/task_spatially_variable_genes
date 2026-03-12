# Custom Benchmark Methods

This branch collects custom method additions used in the FlashS benchmark
comparison against the Open Problems SVG task.

Included methods:

- `src/methods/flashs`
- `src/methods/pretsa`
- `src/methods/hotspot`
- `src/methods/scbsp`

Notes:

- The FlashS method is pinned to `flashs==0.2.0`.
- The FlashS ranking score exposed to the benchmark is `effect_size`.
- This branch exists as a public, auditable snapshot for manuscript review and
  reproducibility. It is separate from exploratory benchmarking scripts used on
  internal servers.
