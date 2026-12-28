# Atomistic Plasticity and Fracture of a Ni/Ni₃Al Superalloy with a Parallel Twin Boundary: Temperature and Strain-Rate Effects

**Authors:** Hamed Heydari, Mojtaba Zolfaghari\*  
**Affiliation:** Department of Mechanical Engineering, Arak University, Arak, Iran  
**Corresponding Author:** Dr. Mojtaba Zolfaghari (m-zolfaghari@araku.ac.ir | ORCID: 0000-0002-3965-4154)  
**Journal:** *Computational Materials Science* (Manuscript No.: COMMAT-D-26-05919)  
**Repository:** https://github.com/hamedheydari9922/Ni-Ni3Al-Parallel-Twin-MD

---

## Overview

This repository provides the LAMMPS input scripts, initial atomistic structure file, and extracted stress–strain, DXA dislocation, and CNA local-structure datasets supporting the manuscript:

> H. Heydari, M. Zolfaghari, *Atomistic Plasticity and Fracture of a Ni/Ni₃Al Superalloy with a Parallel Twin Boundary: Temperature and Strain-Rate Effects*, Computational Materials Science (submitted).

The molecular dynamics (MD) simulations investigate uniaxial tensile deformation of a 1,525,631-atom two-phase γ-Ni/γ′-Ni₃Al bicrystal (72.9 vol.% γ′) containing a 0° parallel coherent Σ3(111) twin boundary across temperatures (300–1100 K at $1 \times 10^9\text{ s}^{-1}$) and strain rates ($6 \times 10^7$ to $2 \times 10^{10}\text{ s}^{-1}$ at 300 K), benchmarked against a 1,492,564-atom twin-free reference model.

---

## Repository Contents

### 1. LAMMPS Input Scripts (`lammps_scripts.rar`)
Extract `lammps_scripts.rar` to access all ten LAMMPS `.in` scripts. Each script executes conjugate-gradient minimization, 120 ps NVT thermal equilibration (Nosé–Hoover thermostat, 0.2 ps damping, $\Delta t = 2\text{ fs}$), and uniaxial tensile loading along the z-axis (`p p s` boundaries):

| File | Simulation Series | Thermostat Setpoint (K) | Strain Rate ($\text{s}^{-1}$) |
| :--- | :--- | :---: | :---: |
| `twin0D300K.in` | Temperature sweep (T1 / shared baseline) | 300 | $1 \times 10^9$ |
| `twin0D500K.in` | Temperature sweep (T2) | 500 | $1 \times 10^9$ |
| `twin0D700K.in` | Temperature sweep (T3) | 700 | $1 \times 10^9$ |
| `twin0D900K.in` | Temperature sweep (T4) | 900 | $1 \times 10^9$ |
| `twin0D1100K.in` | Temperature sweep (T5) | 1100 | $1 \times 10^9$ |
| `twin0D6E107.in` | Strain-rate sweep (R1) | 300 | $6 \times 10^7$ |
| `twin0D2E108.in` | Strain-rate sweep (R2) | 300 | $2 \times 10^8$ |
| `twin0D1E109.in` | Strain-rate sweep (R3 / shared baseline) | 300 | $1 \times 10^9$ |
| `twin0D1E1010.in` | Strain-rate sweep (R4) | 300 | $1 \times 10^{10}$ |
| `twin0D2E1010.in` | Strain-rate sweep (R5) | 300 | $2 \times 10^{10}$ |

### 2. Initial Atomistic Configuration (`twin0D.rar`)
- **`twin0D.lmp`** (compressed as `twin0D.rar` to stay within GitHub's file-size limit): Relaxed 1,525,631-atom two-phase γ-Ni/γ′-Ni₃Al bicrystal containing the 0° parallel coherent Σ3(111) twin boundary, constructed via Atomsk. Extract `twin0D.rar` before running LAMMPS.

### 3. Processed Stress–Strain, DXA Dislocation & CNA Datasets (`data.rar`)
Extract `data.rar` to access all six Excel datasets:
- `twin0D-less-temp-stress.xlsx`: Axial engineering stress–strain datasets for the 0° parallel-twin temperature sweep (300–1100 K) and 300 K twin-free reference (used for Table 2 and Fig. 2).
- `twin0D-less-rate-stress.xlsx`: Axial engineering stress–strain datasets for the 0° parallel-twin strain-rate sweep ($6 \times 10^7$–$2 \times 10^{10}\text{ s}^{-1}$) and twin-free reference (used for Table 4 and Fig. 5).
- `twin0D-temp-dislocation- number-atom.xlsx`: OVITO DXA dislocation line lengths/densities and adaptive CNA atomic populations (FCC, HCP, Other) across 300–1100 K (used for Table 3 and Fig. 3).
- `twin0D-rate-dislocation- number-atom.xlsx`: OVITO DXA dislocation line lengths/densities and adaptive CNA atomic populations across $6 \times 10^7$–$2 \times 10^{10}\text{ s}^{-1}$ (used for Table 5 and Fig. 6).
- `dislocation-twinless.xlsx`: OVITO DXA dislocation line lengths/densities for the 300 K twin-free reference model.
- `tiwnless-atom number.xlsx`: OVITO adaptive CNA atomic structure populations for the 300 K twin-free reference model.

---

## Software & Interatomic Potential Requirements

- **LAMMPS** (Plimpton, *J. Comput. Phys.* 117, 1–19, 1995)
- **Atomsk** (Hirel, *Comput. Phys. Commun.* 197, 212–219, 2015)
- **OVITO** (Stukowski, *Model. Simul. Mater. Sci. Eng.* 18, 015012, 2010) — DXA, adaptive CNA, and surface-mesh modifiers
- **Interatomic Potential:** Ni–Al EAM alloy potential by Purja Pun & Mishin (*Philos. Mag.* 89, 3245–3267, 2009), available from the NIST Interatomic Potentials Repository (`Mishin-Ni-Al-2009.eam.alloy`).

---

## How to Reproduce the Simulations

1. Download the Purja Pun & Mishin (2009) Ni–Al EAM potential file and place it in the working directory (or update the `pair_coeff` path in the `.in` scripts).
2. Extract `twin0D.lmp` from `twin0D.rar` and the `.in` scripts from `lammps_scripts.rar` into the working directory.
3. Run any LAMMPS input script, for example:
   ```bash
   mpirun -np 16 lmp -in twin0D300K.in
   ```
4. Analyze trajectories in OVITO using DXA and adaptive CNA, or extract `data.rar` to inspect the numerical datasets used for Tables 2–5 and Figures 2, 3, 5, and 6.

---

## License

This repository is shared for academic and research reproducibility (MIT License for scripts; CC-BY 4.0 for datasets).
