# LBM-World

**Microcosm — A computational physical world centered on the Lattice Boltzmann Method (LBM).**

Status: Research and concept definition, not an implemented solver.

## Vision

A low-resolution, interactive three-dimensional world whose physical state evolves according to numerical models. Gravity, periodically varying external light, heat exchange, and the initial distribution of materials drive the system. Buildings, roads, cars, aircraft, water and soil are objects or material configurations, rather than scripted events. Rendering can be stylized; optional AI enhancement must be separate from the authoritative physics.

The aim is not a conventional sandbox game, an ecosystem generator, or a full molecular simulation. It is an exploratory multiphysics environment: shared physical space, material properties, conservation and coupling, with LBM as the primary numerical foundation.

## Research baseline

- [Research foundation and design record — 2026-12-04](docs/research/2026-12-04-microcosm-foundation.md): concept, thermodynamics, fluid/solid coupling, radiation and electromagnetics, literature, GPU/grid and time-scale estimates, proposed milestones and open questions.

Provisional target: **100 m × 50 m × 20 m** outdoor domain, with 0.25–0.5 m coarse grids and possible local refinement. Begin with smaller validation cases; the full domain and feature set are not yet benchmarked.

## Development principles

- Real numerical physics, with documented assumptions and conservation tests.
- Unified world state, not necessarily one universal collision operator.
- Multirate and multiresolution methods where justified.
- Numerical and physical validation before high-fidelity graphics.
- Verify licenses and hardware performance before selecting dependencies.

Next: compare candidate solvers and decide the minimum demonstrator and technical architecture. No implementation or license has been selected yet.
