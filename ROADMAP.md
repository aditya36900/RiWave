# 🗺️ RiWave Roadmap

## Big Picture

```
Phase 1: Foundation          Phase 2: Sim 01              Phase 3: Framework Hardening
[Core engine + CLI]    →    [Ocean Cleanup]         →    [Tests + CI + Docs]
        ↓
Phase 4: Sim 02              Phase 5: Sim 03              Phase 6: Sim 04
[Robotics]             →    [Aerospace]             →    [Climate]
```

---

## Phase 1 — Core Framework Foundation

**Goal:** The RiWave engine runs, the plugin system works, and a blank simulation can be registered and stepped.

- [ ] `core/base_sim.py` — `BaseSim` abstract class with `setup / step / telemetry / teardown`
- [ ] `core/registry.py` — sim discovery, registration, validation
- [ ] `core/engine.py` — Newton world init, timestep loop, calls sim each tick
- [ ] `core/telemetry.py` — records dict per tick, saves to `.npz`
- [ ] `__main__.py` — `python -m riwave run/list/new/plot`
- [ ] `config/riwave.yaml` — global framework config
- [ ] NVIDIA Newton installed and Python bindings verified
- [ ] `python -m riwave list` prints available sims without error

**Deliverable:** Framework shell runs. Blank sim registers and steps 10 ticks cleanly.

---

## Phase 2 — Sim 01: Ocean Cleanup (RC Boat)

**Goal:** Full simulation of the RC ocean cleanup boat with SPH fluid, debris, and collection.

- [ ] `sims/ocean_cleanup/fluid.py` — SPH solver (density, pressure, viscosity, kernel)
- [ ] `sims/ocean_cleanup/boat.py` — hull rigid body, buoyancy, drag, propulsion, wake
- [ ] `sims/ocean_cleanup/debris.py` — low-density surface particles, advection
- [ ] `sims/ocean_cleanup/collector.py` — AABB trigger zone, collection counter
- [ ] `sims/ocean_cleanup/world.py` — scene assembly, registers all above with Newton
- [ ] `sims/ocean_cleanup/config.yaml` — fluid, boat, debris, sim parameters
- [ ] `python -m riwave run ocean_cleanup` completes 30s simulation
- [ ] Telemetry saved to `output/ocean_cleanup/telemetry.npz`

**Deliverable:** Full ocean cleanup sim runs end-to-end.

---

## Phase 3 — Telemetry, Plots & CI

**Goal:** All 4 plots generated, tests green, CI pipeline live.

- [ ] `plots/velocity_plot.py` — boat speed vs time
- [ ] `plots/pressure_plot.py` — hull pressure distribution
- [ ] `plots/density_heatmap.py` — debris density before/after
- [ ] `plots/energy_plot.py` — KE + PE conservation
- [ ] `plots/generate_all.py` — single command generates all 4
- [ ] `tests/core/` — engine, registry, telemetry unit tests
- [ ] `tests/sims/ocean_cleanup/` — fluid, boat, collector tests
- [ ] `.github/workflows/ci.yml` — pytest runs on every push
- [ ] Tag `v0.1.0` — first working simulation release

**Deliverable:** Green CI, 4 plots, `v0.1.0` tagged.

---

## Phase 4 — Sim 02: Robotics / Mechanical Systems

**Goal:** RiWave simulates a multi-body articulated mechanical system.

- [ ] Newton constraint solver integration (hinge, ball-socket, slider joints)
- [ ] `sims/robotics/` scaffolded and registered
- [ ] Choose first robotics sim (e.g. robotic arm, legged walker, wheeled rover)
- [ ] Implement and validate against analytical solution
- [ ] Telemetry: joint torques, end-effector position, energy
- [ ] Tag `v0.2.0`

---

## Phase 5 — Sim 03: Aerospace / Aerodynamics

**Goal:** RiWave simulates 6-DOF flight dynamics.

- [ ] Aerodynamic force model (lift/drag via lookup tables or panel method)
- [ ] `sims/aerospace/` scaffolded and registered
- [ ] Choose first aerospace sim (e.g. fixed-wing glider, quadrotor)
- [ ] Implement 6-DOF rigid body with aero forces
- [ ] Telemetry: altitude, velocity, attitude, energy
- [ ] Tag `v0.3.0`

---

## Phase 6 — Sim 04: Climate / Environmental

**Goal:** RiWave simulates large-scale environmental particle systems.

- [ ] Large-scale SPH / advection solver (10k–100k particles)
- [ ] Thermal gradient and convection forces
- [ ] `sims/climate/` scaffolded and registered
- [ ] Choose first climate sim (e.g. ocean current, flood, wildfire spread)
- [ ] Telemetry: temperature fields, flow velocity, density maps
- [ ] Tag `v0.4.0`

---

## Future Ideas (Post v1.0)

- **RiWave Studio** — visual GUI to configure and watch simulations live
- **RL integration** — plug in a reinforcement learning agent as a sim controller
- **Real-world data import** — seed climate sims with actual NOAA/NASA datasets
- **Web renderer** — stream simulation state to a browser via WebSockets
- **Sim benchmarking** — compare Newton vs Bullet vs custom solver on the same scene

---

## Release Plan

| Version | Phase | Description |
|---|---|---|
| `v0.1.0` | Phase 1–3 | Core framework + Ocean Cleanup sim |
| `v0.2.0` | Phase 4 | + Robotics sim |
| `v0.3.0` | Phase 5 | + Aerospace sim |
| `v0.4.0` | Phase 6 | + Climate sim |
| `v1.0.0` | Polish | All 4 domains, stable API, full docs |
