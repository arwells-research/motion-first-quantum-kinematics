# Motion-First Reconstruction of Quantum Kinematics
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18646221.svg)](https://doi.org/10.5281/zenodo.18646221)

**Author:** A. R. Wells  
**Affiliation:** Dual-Frame Research Group  
**License:** CC BY 4.0 (paper), MIT (repository)  
**Contact:** No solicitation for correspondence or media contact  
**Paper email:** arwells.research@proton.me  

---

## Overview

This repository contains the LaTeX source and supporting documentation for the paper:

**_Motion-First Reconstruction of Quantum Kinematics_**

The paper provides a structural reconstruction of Hilbert-space kinematics from primitive motion distinguishability relations, without invoking probabilities, measurement postulates, or dynamical laws.

The central result is that a real Hilbert space representation arises as a canonical and unavoidable representational structure once specific algebraic distinguishability constraints are satisfied.

---

## Central Result

The paper proves that when distinguishability functionals satisfy:

- third-order obstruction,
- signed residual nonnegativity,
- and basic compositional consistency,

they induce a positive semidefinite quadratic kernel and therefore admit a unique Hilbert-space representation (up to isometric equivalence).

This establishes Hilbert space not as an arbitrary assumption, but as the canonical representation of distinguishability structure within this algebraic regime.

---

## Scope and Interpretation

This work derives representational structure only. It does **not** assume or derive:

- measurement postulates,
- the Born rule,
- Hamiltonian dynamics,
- spacetime structure,
- or probabilistic interpretation.

The results establish kinematic representation, not full physical dynamics.

---

## Conceptual Contribution

The reconstruction demonstrates that:

- Hilbert space structure emerges from motion distinguishability relations,
- kernel positivity and Hilbert embedding follow from explicit algebraic constraints,
- tensor product structure emerges under subsystem independence,
- complex structure emerges under cyclic distinguishability symmetry.

These results clarify the precise algebraic boundary separating Hilbert-representable distinguishability theories from more general alternatives.

---

## What This Paper Does and Does Not Claim

### Claims (in scope)

- Hilbert space representation follows from explicit distinguishability axioms.
- The representation is canonical and unique up to isometric equivalence.
- Tensor and complex structure emerge conditionally from additional symmetry.

### Non-claims (explicit)

- No probabilistic interpretation is assumed or derived.
- No measurement theory is introduced.
- No dynamical laws are derived.
- No empirical claims beyond representational structure are made.

This is a representational reconstruction, not a complete physical theory.

---

## Repository Contents

```
motion-first-quantum-kinematics/
├── README.md
├── LICENSE
├── LICENSE-CCBY
├── CITATION.cff
├── build.sh
├── paper/
│   ├── motion_first_quantum_kinematics.tex
│   ├── references.bib
│   ├── sections/
│   └── figures/
└── handoff/    (ignored by git)
```

---

## Build Instructions

Requirements: latexmk with standard LaTeX installation.

Build paper:

```
./build.sh
```

Or manually:

```
cd paper
latexmk -pdf -interaction=nonstopmode -halt-on-error motion_first_quantum_kinematics.tex
```

Clean build artifacts:

```
latexmk -C
```

Output PDF:

```
paper/motion_first_quantum_kinematics.pdf
```

---

## Status

- Representational reconstruction complete
- Kernel and Hilbert embedding proven
- Tensor and complex structure characterized
- Representational scope clarified

Version DOIs:

Version 1 DOI:  
https://doi.org/10.5281/zenodo.18646222  

All versions DOI:  
https://doi.org/10.5281/zenodo.18646221  

---

## Citation

Recommended citation:

Wells, A. R. (2026).  
*Motion-First Reconstruction of Quantum Kinematics*.  
Zenodo. https://doi.org/10.5281/zenodo.18646222  

This work is released under Creative Commons Attribution 4.0 (CC BY 4.0).
