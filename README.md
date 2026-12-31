# The theory of slow change

**From classical adiabatic invariants to the quantum adiabatic theorem**

Bachelor's thesis in Physics, University of Pavia, A.Y. 2024/25.
Supervisor: Prof. Alessandro Tosini.

**[Read the thesis (PDF)](thesis_Tatulli.pdf)**

<br>

<p align="center">
  <img src="figures/cover.svg" width="100%">
  <br>
  <em>Right: a pendulum whose length is slowly increased. Left: its energy as the length is increased, for three values of the rate of change ε. The slower the change, the closer the energy stays to the adiabatic prediction (dashed line).</em>
</p>



## Overview

What happens to a physical system when its parameters change very slowly in time? The adiabatic theory answers this question both in classical and in quantum mechanics, and makes precise what "slowly" actually means.

The thesis presents the main results of the theory with a bottom-up approach: it starts from concrete examples and builds up to the general statements and their proofs.

<br>

## Contents

### 1. Classical mechanics

In classical mechanics, a formal definition of adiabatic invariant is often overlooked in favor of its quantum counterpart. The first chapter aims to fill this gap with a clear, step-by-step introduction to classical adiabatic theory, before moving on to the quantum case.

It starts from the concrete example of the Rayleigh-Lorentz pendulum, whose length $\ell$ increases slowly at a rate $\varepsilon$. Its energy $H$ and its frequency $\nu$ both change in time, but their ratio $I = H/\nu$ stays almost constant: it is a so-called *adiabatic invariant*. The result is then extended to periodic systems, where the invariant is the action variable, and leads to a rigorous definition of adiabatic invariant. The chapter also explores the geometric interpretation of adiabatic invariants as areas in phase space, and its relation to Liouville's theorem.

<br>

<p align="center">
  <img src="figures/adiabatic_invariant.svg" width="75%">
  <br>
  <em>Adiabatic invariant of the pendulum for three values of ε. The slower the change, the smaller the oscillations around the initial value.</em>
</p>

<br>

### 2. Quantum mechanics

A quantum system that starts in an eigenstate of a slowly varying Hamiltonian remains, up to a phase, in the corresponding instantaneous eigenstate. The thesis derives this approximation, a criterion for its validity, and the quantum adiabatic theorem, which gives a lower bound on the evolution time needed to keep the error of the adiabatic approximation below a given threshold.

<br>

### 3. Applications

The last chapter applies the adiabatic theorem to two different scenarios: a physical scenario where it is important to know when the evolution fails to be adiabatic, and one where adiabaticity is used as a computational tool.



#### Landau-Zener transitions

When the evolution of a physical system under a time-dependent Hamiltonian is not slow enough, the system can jump from one energy level to the other near an avoided crossing. The thesis studies how the probability of this transition  for a two-level system depends on the speed of the evolution and on the energy gap.

<br>

<p align="center">
  <img src="figures/landau_zener_levels.svg" width="75%">
  <br>
  <em>Energy levels of the Landau-Zener model (thick curves). An adiabatic evolution stays on the same curve (instantaneous energy eigenvalue) and goes from one diabatic state to the other, while a non-adiabatic evolution jumps from one instantaneous eigenstate to the other, following the straight lines.</em>
</p>

<br>

#### The MaxCut problem

MaxCut asks how to split the nodes of a graph into two groups so that as many edges as possible connect one group to the other. The solution is encoded in the ground state of a Hamiltonian, which is found with the Quantum Approximate Optimization Algorithm (QAOA), inspired by the adiabatic theorem.

<br>

## Repository structure

```text
adiabatic-theory/
├── README.md
├── thesis_Tatulli.pdf                  # thesis (in English)
├── requirements.txt
├── notebooks/
│   ├── 01_pendulum_trajectory.ipynb    # Figs. 1.3, 1.4, 1.7, 1.8
│   ├── 02_adiabatic_invariant.ipynb    # Figs. 1.5, 1.6, 1.9, 1.10
│   └── 03_landau_zener.ipynb           # Figs. 3.2, 3.3
└── figures/                            # figures used in this README
```
<br>

## Code and figures

The notebooks compute the data behind the plots of the thesis and save them as CSV files in `notebooks/data/`. The plots were then drawn in [TikZ](https://tikz.dev/) from these files, so the ones in the notebooks are only previews. The other figures are original illustrations made directly in TikZ and need no data.

To run the notebooks:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

If you wish to use the figures, please ask for permission by [opening an issue](../../issues/new) or by e-mail (the address is on my [GitHub profile](https://github.com/albertotatulli)).

<br>

## Main references

The full bibliography is in the thesis.

- L. L. Sánchez-Soto and J. Zoido, *Variations on the adiabatic invariance: the Lorentz pendulum*, [arXiv:1210.4241](https://arxiv.org/abs/1210.4241) (2012).
- C. G. Wells and S. T. C. Siklos, *The adiabatic invariance of the action variable in classical dynamics*, [Eur. J. Phys. **28**, 105 (2007)](https://doi.org/10.1088/0143-0807/28/1/011).
- A. M. Childs, *Quantum algorithms, lecture 18: The quantum adiabatic theorem*, [University of Waterloo (2008)](https://www.cs.umd.edu/~amchilds/teaching/w08/l18.pdf).
- C. Zener, *Non-adiabatic crossing of energy levels*, [Proc. R. Soc. Lond. A **137**, 696 (1932)](https://doi.org/10.1098/rspa.1932.0165).
- E. Farhi, J. Goldstone and S. Gutmann, *A quantum approximate optimization algorithm*, [arXiv:1411.4028](https://arxiv.org/abs/1411.4028) (2014).
