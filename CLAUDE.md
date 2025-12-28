# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Common Development Tasks
**Environment setup**
```
# Install dependencies
pip install -r requirements.txt
# (Optional) Activate Conda environment
conda create -n qml4africa python=3.12
conda activate qml4africa
```

**Running the workshop notebooks**
```
# Launch JupyterLab or Jupyter Notebook
jupyter notebook
# Open the following notebooks to start:
# 1. lab0_setup.ipynb (activation and environment check)
# 2. AIMS_workshop.ipynb (full workshop content)
```
If you prefer a command‑line approach, you can convert or run a single notebook using `nbconvert`:
```
jupyter nbconvert --execute --to notebook --inplace AIMS_workshop.ipynb
```

**Running a single cell or script**
```bash
python -m qiskit qasm
echo "You can also run individual .py files if present"
```

**Testing** – this repository does not include automated tests.  If you add `pytest` or `unittest` files, run them with:
```
pytest
```

## High‑Level Architecture
- The codebase is structured around a **Jupyter notebook workshop** that introduces quantum computing concepts and a simple quantum machine‑learning (QML) workflow using the Iris dataset.
- Key directories / files:
  - `AIMS_workshop.ipynb` – the main lecture notebook.
  - `lab0_setup.ipynb` – preliminary setup, checks for required Python version and installs packages.
  - `requirements.txt` – lists `qiskit`, `qiskit-machine-learning`, and other libraries required for the workshop.
  - `tokens.json` – stores IBM Quantum API tokens needed to run real‑hardware circuits.
- The workshop follows this order:
  1. **Lab 0 – Setup** – verifies Python version, installs packages, sets up virtual environment.
  2. **Lab 1 – Basic Quantum Circuits** – covers Bell, GHZ, and superposition states.
  3. **Lab 2 – QML on the Iris Dataset** – demonstrates loading classical data, building a variational quantum classifier, and evaluating it.
- The notebooks are run in a single Python 3.12 environment and rely on IBM Quantum providers (Aer simulators or IBM Quantum devices).  The tokens file gives access to the appropriate back‑ends.

## Important Files and Their Roles
- **README.md** – provides workshop overview, prerequisites, and high‑level instructions.
- **AIMS_workshop.ipynb** – the full workshop script; it imports Qiskit and the machine‑learning libraries, constructs circuits, and trains a VQC.
- **lab0_setup.ipynb** – initial notebook to ensure the correct Python environment.
- **requirements.txt** – ensures that the environment contains `qiskit`, `qiskit-machine-learning`, `qiskit-aer`, and other dependencies.
- **tokens.json** – JSON file with IBM Quantum API tokens; keep it secure and do not commit publicly.

## Notes for Future Claude Code Instances
- The repository primarily uses Jupyter notebooks; for standard code review or refactoring, focus on cells that contain Python code, especially the VQC training cells.
- When editing the notebook, ensure you maintain the notebook's JSON structure by using the `Write` or `Edit` tools, not by manual editing via text editors.
- If adding new notebooks or Python modules, include corresponding entries in `requirements.txt` if they use new packages.
- Keep the *tokens.json* secure; do not expose it.
- For any additional helper scripts you create (e.g., a test harness), add it to the repository root and update the section above accordingly.

## Authoring Guidance
- Use plain Markdown and minimal additional notes; the core of the workshop is in the Jupyter notebooks.
- Stick to the instructions in `README.md` for environment setup.
- Avoid adding generic practices unrelated to the provided code.
