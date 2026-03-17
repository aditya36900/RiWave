# 🌊 RiWave

> *A modular physics simulation framework — built for Ri.*

RiWave is an open-source, domain-agnostic physics simulation framework built on **NVIDIA Newton**. It provides a unified engine core, pluggable simulation modules, and a shared telemetry system — so you can simulate anything from ocean cleanup boats to aerospace vehicles to climate systems, all using the same foundation.

---

## 🧭 Vision

Most physics simulators are built for one domain and locked there. RiWave is different — it's a **framework first**, with simulations as self-contained plugins. The RC ocean cleanup boat is the first simulation that ships with it. Many more will follow.

| Domain | Status | First Simulation |
|---|---|---|
| 🌊 Ocean / Fluid Dynamics | `v1.0 — Active` | RC Ocean Cleanup Boat |
| 🤖 Robotics / Mechanical Systems | `Planned` | — |
| ✈️ Aerospace / Aerodynamics | `Planned` | — |
| 🌍 Climate / Environmental | `Planned` | — |

---

## 🏗️ How It Works

```
┌─────────────────────────────────────────────┐
│              RiWave Framework               │
│                                             │
│  core/engine.py   ←   Newton Physics        │
│  core/registry.py ←   Sim Plugin System     │
│  core/telemetry.py←   Shared Data Layer     │
│  core/base_sim.py ←   Sim Contract          │
└──────────────┬──────────────────────────────┘
               │  registers
    ┌──────────▼──────────┐
    │     sims/           │
    │  ocean_cleanup/ ✅  │   ← Sim 01 (active)
    │  robotics/      🔜  │   ← Sim 02 (planned)
    │  aerospace/     🔜  │   ← Sim 03 (planned)
    │  climate/       🔜  │   ← Sim 04 (planned)
    └─────────────────────┘
```

Each simulation in `sims/` is a **self-contained plugin** — it subclasses `BaseSim`, registers with the RiWave core, and gets a physics world, timestep, and telemetry pipeline handed to it automatically.

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Physics Engine | NVIDIA Newton (open-source) |
| Fluid Simulation | SPH (Smoothed Particle Hydrodynamics) |
| Rigid Body / Constraints | Newton rigid body solver |
| Scripting / Orchestration | Python 3.10+ |
| Visualization & Plots | Matplotlib, NumPy |
| Build Tool | Claude Code (Anthropic) |
| Config | YAML |
| CI | GitHub Actions |

---

## 📁 Repository Structure

```
riwave/
├── README.md
├── ARCHITECTURE.md              ← Framework design & physics model
├── SETUP.md                     ← Installation & Newton setup
├── ROADMAP.md                   ← Milestone plan
├── requirements.txt
│
├── core/                        ← Framework engine (domain-agnostic)
│   ├── engine.py                ← Newton world, main loop, timestep
│   ├── registry.py              ← Simulation plugin registry
│   ├── telemetry.py             ← Shared data recorder
│   └── base_sim.py              ← Abstract base class all sims inherit
│
├── sims/                        ← Simulation plugins
│   └── ocean_cleanup/           ← Sim 01: RC Ocean Cleanup Boat
│       ├── __init__.py
│       ├── world.py             ← Scene: fluid domain, bounds, gravity
│       ├── boat.py              ← RC boat rigid body + propulsion
│       ├── fluid.py             ← SPH water particle system
│       ├── debris.py            ← Floating debris spawner
│       ├── collector.py         ← Collection zone logic
│       └── config.yaml          ← Sim-specific parameters
│
├── plots/                       ← Shared plotting utilities
│   ├── velocity_plot.py
│   ├── pressure_plot.py
│   ├── density_heatmap.py
│   ├── energy_plot.py
│   └── generate_all.py
│
├── config/
│   └── riwave.yaml              ← Global framework config
│
├── tests/
│   ├── core/
│   │   ├── test_engine.py
│   │   ├── test_registry.py
│   │   └── test_telemetry.py
│   └── sims/
│       └── ocean_cleanup/
│           ├── test_fluid.py
│           ├── test_boat.py
│           └── test_collector.py
│
└── .github/
    └── workflows/
        └── ci.yml
```

---

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/YOUR_USERNAME/riwave.git
cd riwave

# 2. Install dependencies
pip install -r requirements.txt

# 3. Install NVIDIA Newton (see SETUP.md)

# 4. List available simulations
python -m riwave list

# 5. Run a simulation
python -m riwave run ocean_cleanup

# 6. Generate plots from last run
python -m riwave plot ocean_cleanup
```

---

## 🔌 Adding a New Simulation

```bash
# Scaffold a new sim
python -m riwave new my_sim_name

# Creates sims/my_sim_name/ with boilerplate
# Implement world.py by subclassing core/base_sim.py
```

Full guide in `ARCHITECTURE.md`.

---

## 📊 Telemetry & Plots

Every simulation automatically gets RiWave's shared telemetry pipeline:

| Plot | Description |
|---|---|
| **Velocity over Time** | Object speed (m/s) vs simulation time |
| **Pressure Distribution** | Pressure map across surfaces |
| **Particle Density Heatmap** | Spatial density of fluid/particles |
| **Energy Conservation** | KE + PE balance — validates physics accuracy |

---

## 🗺️ Roadmap

See [ROADMAP.md](ROADMAP.md) for the full milestone plan.

- [x] Framework design & documentation
- [ ] Core engine — Newton world, plugin registry, telemetry
- [ ] CLI — `python -m riwave`
- [ ] Sim 01 — Ocean Cleanup (RC boat + SPH fluid + debris)
- [ ] Sim 02 — Robotics (TBD)
- [ ] Sim 03 — Aerospace (TBD)
- [ ] Sim 04 — Climate (TBD)

---

## 📄 License

MIT — see `LICENSE` for details.
