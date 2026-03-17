# ⚙️ RiWave — Setup & Installation

## Prerequisites

| Requirement | Version |
|---|---|
| Python | 3.10+ |
| pip | 23+ |
| Git | Any |
| NVIDIA Newton | Latest |

---

## Step 1 — Clone RiWave

```bash
git clone https://github.com/YOUR_USERNAME/riwave.git
cd riwave  # 🌊 Welcome to RiWave
```

---

## Step 2 — Install NVIDIA Newton

### From Source (Recommended)

```bash
# Dependencies
sudo apt install cmake build-essential libgl1-mesa-dev   # Ubuntu/Debian
# brew install cmake                                      # macOS

# Clone and build
git clone https://github.com/newton-physics/newton.git
cd newton
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)

# Install Python bindings
cd ../python && pip install .

# Verify
python -c "import newton; print('Newton:', newton.__version__)"
```

---

## Step 3 — Install Python Dependencies

```bash
pip install -r requirements.txt
```

---

## Step 4 — Verify Everything

```bash
python -c "
import newton, numpy, matplotlib, yaml
print('✅ Newton OK')
print('✅ NumPy OK')
print('✅ Matplotlib OK')
print('✅ PyYAML OK')
"

# Verify RiWave CLI
python -m riwave list
```

---

## Step 5 — Run a Simulation

```bash
# Run the ocean cleanup simulation
python -m riwave run ocean_cleanup

# With custom duration
python -m riwave run ocean_cleanup --duration 10

# Generate plots after run
python -m riwave plot ocean_cleanup
```

---

## Step 6 — Add Your Own Simulation

```bash
# Scaffold a new sim
python -m riwave new my_sim

# Edit sims/my_sim/world.py
# Register it in sims/my_sim/__init__.py
# Configure sims/my_sim/config.yaml
```

See `ARCHITECTURE.md` for the full developer guide.

---

## Troubleshooting

**`ModuleNotFoundError: No module named 'newton'`**
Newton not installed or not on Python path. Re-run Step 2.

**`python -m riwave` — command not found**
Make sure you're in the `riwave/` root directory.

**Simulation runs very slowly**
Reduce `particle_count` in `sims/ocean_cleanup/config.yaml`. Start with 1000.

**`Segmentation fault` during Newton init**
Build Newton with `-DCMAKE_BUILD_TYPE=Release`, not Debug.

---

## Running Tests

```bash
pip install pytest
pytest tests/ -v
```

---

## Claude Code

RiWave is built with **Claude Code** (Anthropic's agentic coding CLI):

```bash
npm install -g @anthropic-ai/claude-code
cd riwave
claude
```
