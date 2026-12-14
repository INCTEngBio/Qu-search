# ⚛️ Qu-search: Foundational Purely Quantum DNA Pattern Search Primitive

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Qiskit](https://img.shields.io/badge/Qiskit-Grover%20Oracle-6929C4?logo=qiskit&logoColor=white)](https://qiskit.org/)
[![Qiskit Aer](https://img.shields.io/badge/Simulator-qasm__simulator-0F766E)](https://github.com/Qiskit/qiskit-aer)
[![Scope](https://img.shields.io/badge/Scope-Proof--of--Concept%20Primitive-D97706)](#overview)

**Qu-search** (`QuSearch.py`) is the foundational purely quantum proof-of-concept primitive of the **QuRAM Genomics** software suite. It demonstrates localized nucleotide pattern identification via a monolithic **Grover amplitude amplification** circuit with pre-compute/uncompute phase-kickback oracles and real-time visualization of amplification curves and quantum measurement distributions.

> **Need whole-genome scalability (kb, Mb, Gb+)?** Check out the scalable hybrid QRAM successor: **[QuRAM-search](https://github.com/INCTEngBio/QuRAM-search)**, which adds constant-memory $O(1)$ disk streaming, strictly orthogonal 2-qubit-per-base QROM encoding, blind Hamming-threshold oracles, and NISQ noise benchmarking.

---

## 🏗️ Quantum Workflow

```mermaid
flowchart LR
    A[4-Base Target Sample<br/>target_sequence&#91;:4&#93;] --> B[Hadamard Superposition<br/>4 Qubits]
    B --> C[Grover Iterations 1..5<br/>Nucleotide Oracle + Diffuser]
    C --> D[Aer qasm_simulator<br/>1,024 Shots / Iteration]
    D --> E[Amplification Curve &<br/>Frequency Histogram]
```

---

## ✨ Key Features

* **Monolithic Grover Search Circuit:** Initializes a 4-qubit register in uniform superposition and applies iterative phase-kickback oracles (`nucleotide_oracle` with pre-compute, `MCXGate`, and uncompute stages) followed by Grover's diffusion operator (`diffuser`).
* **Iterative Amplification Tracking:** Benchmarks measurement success across `k = 1..5` iterations (`MAX_ITER = 5`, `1,024` shots each) on Qiskit Aer.
* **Integrated Visual Diagnostics:** Automatically renders two Matplotlib figures:
  1. **Grover Amplification Curve** (target measurement probability vs. iteration count).
  2. **Quantum State Frequency Distribution** (shot-count histogram across measured bitstrings at the final iteration).

---

## 📦 Requirements & Dependencies

| Dependency | Role |
| :--- | :--- |
| **Python 3.8+** | Runtime environment |
| **Qiskit** | Quantum circuits, `MCXGate`, and transpilation |
| **Qiskit Aer** (`qiskit-aer`) | Local `qasm_simulator` execution |
| **NumPy** | Numerical utilities |
| **Matplotlib** | Amplification curve and state-distribution plotting |

---

## 💻 Installation

### 1. Clone the Repository (All Platforms)
```bash
git clone [https://github.com/INCTEngBio/Qu-search.git](https://github.com/INCTEngBio/Qu-search.git)
cd Qu-search
```

### 2. Environment Setup & Dependency Installation

#### 🐧 Ubuntu / Debian Linux
```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv python3-tk

python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install qiskit qiskit-aer numpy matplotlib
```
*(Note: `python3-tk` enables interactive Matplotlib plot windows on desktop Linux.)*

#### 🐧 Other Linux Distributions (Fedora / Arch)
```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install qiskit qiskit-aer numpy matplotlib
```

#### 🪟 Windows (PowerShell)
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install qiskit qiskit-aer numpy matplotlib
```

#### 🪟 Windows (Command Prompt / CMD)
```cmd
python -m venv venv
venv\Scripts\activate.bat
python -m pip install --upgrade pip
pip install qiskit qiskit-aer numpy matplotlib
```

---

## 🚀 Step-by-Step Execution Guide

### Step 1 — Configure Target Sequence (Optional)
Open `QuSearch.py` and edit the configuration variables at the top of the script if you wish to test a custom motif or iteration depth:
```python
target_sequence = 'GCAGCAGACTTTCGGTCGTGGCGGCCAGCACCAGTGCATCTACTGCGTGG'
sample_target = target_sequence[:4]  # 4-base quantum sample (4 qubits)
MAX_ITER = 5                         # Number of Grover iterations to sweep
```

### Step 2 — Run the Script
```bash
# Linux / Ubuntu
python3 QuSearch.py

# Windows
python QuSearch.py
```

### Step 3 — Inspect Inputs & Outputs
* **Input:** Configured directly inside `QuSearch.py` (default 4-base prefix `GCAG` extracted from `target_sequence`).
* **Visual Outputs (Matplotlib Windows):**
  1. **Graph 1 — Grover Amplification Curve:** Plots peak measured probability across iterations `1` through `5`. Close Window 1 to display Window 2.
  2. **Graph 2 — QuSearch Frequency Distribution:** Displays measured shot counts per quantum basis state at iteration `MAX_ITER`.
* **Console Output:** Prints the peak probability achieved at each Grover iteration (`Iteração 1..5`).

---

## 🔗 Related Repositories

* **Scalable Hybrid Version:** [QuRAM-search](https://github.com/INCTEngBio/QuRAM-search)
* **Companion Purely Quantum Primitive:** [Qu-assembly](https://github.com/INCTEngBio/Qu-assembly)
* **Scalable Hybrid Genome Assembler:** [QuRAM-assembly](https://github.com/INCTEngBio/QuRAM-assembly)

---

## 👥 Authors

* **Deborah Bambil**
* **Patrícia Verdugo Pascoal**
* **Elíbio Leopoldo Rech Filho**
* **Rayane Nunes Lima**
* **Marco Antônio de Oliveira**
* **Luisa Mayumi Arake de Tacca**
