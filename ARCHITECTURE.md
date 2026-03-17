# 🏗️ RiWave — Architecture & Design

## Core Philosophy

RiWave separates **framework concerns** (physics loop, telemetry, plugin management) from **simulation concerns** (what's being simulated). This means:

- The core engine never knows what domain it's simulating
- Each sim is a self-contained plugin that can be added/removed independently
- All sims share the same telemetry, plotting, and config infrastructure
- NVIDIA Newton handles all low-level physics; Python orchestrates everything above it

---

## System Architecture

```
┌────────────────────────────────────────────────────────────┐
│                     CLI  (python -m riwave)                │
│          run / list / new / plot / benchmark               │
└──────────────────────┬─────────────────────────────────────┘
                       │
┌──────────────────────▼─────────────────────────────────────┐
│                   core/engine.py                           │
│   - Initializes Newton world                               │
│   - Manages timestep loop                                  │
│   - Calls sim.step(dt) each tick                           │
│   - Feeds data to telemetry                                │
└────────┬─────────────────────────────┬─────────────────────┘
         │                             │
┌────────▼──────────┐       ┌──────────▼──────────────────┐
│ core/registry.py  │       │   core/telemetry.py         │
│ - Discovers sims  │       │   - Records state per tick  │
│ - Validates API   │       │   - Saves to .npz output    │
│ - Routes CLI cmds │       │   - Feeds plots/            │
└────────┬──────────┘       └─────────────────────────────┘
         │
┌────────▼──────────────────────────────────────────────────┐
│                   core/base_sim.py                        │
│   Abstract interface every sim must implement:            │
│     setup(world, config) → initialize scene               │
│     step(dt)             → advance one timestep           │
│     teardown()           → cleanup                        │
│     telemetry() → dict   → return current state           │
└────────┬──────────────────────────────────────────────────┘
         │  subclassed by
┌────────▼──────────────────────────────────────────────────┐
│                      sims/                                │
│   ocean_cleanup/   robotics/   aerospace/   climate/      │
│   (active)         (planned)   (planned)    (planned)     │
└───────────────────────────────────────────────────────────┘
```

---

## Core Module Contracts

### `BaseSim` — the plugin contract

Every simulation must subclass `BaseSim` and implement these methods:

```python
class BaseSim:
    def setup(self, world, config: dict) -> None:
        """Initialize all physics objects for this simulation."""
        raise NotImplementedError

    def step(self, dt: float) -> None:
        """Advance simulation by one timestep dt (seconds)."""
        raise NotImplementedError

    def telemetry(self) -> dict:
        """Return current state as a flat dict for the recorder.
        Keys become columns in the telemetry output."""
        raise NotImplementedError

    def teardown(self) -> None:
        """Clean up Newton objects after simulation ends."""
        pass
```

### `Registry` — plugin discovery

Sims self-register via their `__init__.py`:

```python
# sims/ocean_cleanup/__init__.py
from riwave.core.registry import register
from .world import OceanCleanupSim

register("ocean_cleanup", OceanCleanupSim)
```

The CLI then routes `python -m riwave run ocean_cleanup` to the right class automatically.

---

## Simulation 01 — Ocean Cleanup

### What it simulates

An RC boat (modeled after the Drew Builds Stuff 3D-printed design) navigating an open water surface, collecting floating debris particles.

### Physics components

**1. SPH Fluid (Water Surface)**

Water represented as ~5,000 particles using Smoothed Particle Hydrodynamics:

```
ρᵢ = Σⱼ mⱼ · W(rᵢⱼ, h)           # density
fᵢ = -mᵢ Σⱼ mⱼ(pᵢ/ρᵢ² + pⱼ/ρⱼ²)∇W  # pressure force
fᵢᵛ = μ·mᵢ Σⱼ (vⱼ-vᵢ)/ρⱼ · ∇²W    # viscosity
```

**2. Boat — Newton Rigid Body**

```
F_buoy  = ρ_water · g · V_submerged      # buoyancy
F_drag  = -½ · ρ · Cd · A · v²          # hydrodynamic drag
F_thrust = 3.5 N  (along forward axis)   # propulsion
```

**3. Debris Particles**

Low-density (50–200 kg/m³) surface particles, fully advected by the SPH velocity field.

**4. Collection Zone**

Axis-aligned bounding box (AABB) attached to the bow. Debris particles entering the zone are marked inactive and counted.

---

## Domain Expansion Plans

### Sim 02 — Robotics / Mechanical Systems
- Multi-body articulated systems (joints, actuators)
- Newton constraint solver (hinge, ball-socket, slider)
- Example: robotic arm, legged walker, wheeled rover

### Sim 03 — Aerospace / Aerodynamics
- Aerodynamic lift/drag via panel method or lookup tables
- 6-DOF flight dynamics
- Example: fixed-wing glider, quadrotor, reentry vehicle

### Sim 04 — Climate / Environmental
- Large-scale particle advection (atmospheric/ocean circulation)
- Thermal gradients and convection
- Example: ocean current model, wildfire spread, flood simulation

---

## Adding a New Simulation — Developer Guide

```
1. Create sims/<your_sim>/
2. Implement world.py with a class subclassing BaseSim
3. Register in sims/<your_sim>/__init__.py
4. Add sims/<your_sim>/config.yaml
5. Add tests in tests/sims/<your_sim>/
6. Update ROADMAP.md
```

The framework handles the rest: CLI routing, telemetry recording, plot generation.

---

## Data Flow

```
config/riwave.yaml + sims/<sim>/config.yaml
              │
              ▼
        engine.py — init Newton, load sim
              │
     ┌────────┴────────┐
     │                 │
  sim.setup()    telemetry.start()
     │
  ── tick loop ──────────────────────────────────
  │  sim.step(dt)                                │
  │  telemetry.record(sim.telemetry())           │
  ── until duration reached ─────────────────────
     │
  sim.teardown()
  telemetry.save() → output/<sim>/telemetry.npz
     │
  plots/generate_all.py → output/<sim>/plots/*.png
```

---

## Performance Targets (Sim 01)

| Metric | Target |
|---|---|
| Fluid particles | 5,000–10,000 |
| Debris particles | 200–500 |
| Timestep | 2 ms |
| Duration | 30 s (15,000 ticks) |
| Wall-clock time | < 5 min (CPU) |
| Newton substeps | 8 per tick |
