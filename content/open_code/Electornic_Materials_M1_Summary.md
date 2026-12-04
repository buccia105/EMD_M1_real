---
publish: true
permalink:
  - /
created: 2026-12-04T15:14:13.989Z
modified: 2026-12-04T18:03:30.975Z
---

# Electronic Materials M1 — Comprehensive Summary

**Course:** Electronic Materials (EMD_M1)  
**Sources:** Giancoli *Physics for Scientists & Engineers with Modern Physics*, 4th ed., Ch. 37–40 + lecture slides Quantum 1–3  
**Format:** Obsidian-compatible Markdown (LaTeX math `$...$` / `$$...$$`, callouts, wikilinks)  
**Graphs:** `graphs/*.png` | **Derivations:** `derivations/*.md`
**Session ID:** opencode -s ses_dbe707818ffeqxjmlrlujwVyTU

---

## Table of Contents

-  [[#1. Early Quantum Theory (Ch. 37)]]
-  [[#2. Quantum Mechanics Formalism (Ch. 38)]]
- [[#3. Quantum Mechanics of Atoms (Ch. 39)]]
- [[#4. Molecules and Solids (Ch. 40)]]
- [[#5. Key Formulas Reference (Symbols & SI Units)]]

---

# 1. Early Quantum Theory (Ch. 37)

## 1.1 Blackbody Radiation & Planck's Hypothesis

Hot dense objects emit a continuous electromagnetic spectrum. Classical theories (Wien 1896, Rayleigh–Jeans 1900) failed to match experiment — the Rayleigh–Jeans law predicts infinite intensity at short wavelengths (the "ultraviolet catastrophe").

**Max Planck (1900)** resolved this by proposing that the energy of molecular oscillators is quantized:

$$E = n \, h \, f, \qquad n = 1, 2, 3, \dots$$

Planck treated this as a mathematical device; its physical significance was recognized only after \~1905 (Einstein et al.).

**Planck's radiation formula** (spectral radiance per wavelength):

$$I(\lambda, T) = \frac{2 h c^2}{\lambda^5} \cdot \frac{1}{e^{hc/(\lambda k_B T)} - 1}$$

**Wien's displacement law** — peak wavelength shifts with temperature:

$$\lambda_P \cdot T = 2.898 \times 10^{-3}\ \text{m·K}$$

![[open_code/graphs/01_blackbody_radiation.png]]

> [!note] Planck's constant
> $h = 6.626 \times 10^{-34}\ \text{J·s}$. The reduced Planck constant $\hbar = h / 2\pi = 1.055 \times 10^{-34}\ \text{J·s}$.

---

## 1.2 Photon Theory & the Photoelectric Effect

**Einstein (1905)** extended quantization to light itself: light consists of energy quanta (photons) with

$$E = h \, f$$

When light shines on a metal, electrons are ejected (photoelectric effect). Energy conservation gives:

$$K_{\max} = h f - W_0 = e \, V_0$$

where $W_0$ is the **work function** (minimum energy to remove an electron from the surface) and $V_0$ is the **stopping potential**.

### Key experimental facts explained by the photon theory

1. $K_{\max}$ depends on **frequency**, not intensity.
2. Increasing intensity increases the **number** of ejected electrons, not their energy.
3. There is a **cutoff frequency** $f_0 = W_0 / h$; below it, no emission occurs regardless of intensity.
4. No measurable time delay — one photon ejects one electron immediately if $hf > W_0$.

Confirmed by Millikan (1913–1914). Einstein received the 1921 Nobel Prize for this.

![[open_code/graphs/02_photoelectric_effect.png|449]]

> [!note] Work function typical values
> $W_0 \approx 2\text{–}5\ \text{eV}$ for most metals. $1\ \text{eV} = 1.602 \times 10^{-19}\ \text{J}$.

> [!tip] Supplementary: Full derivation
> See [[derivations/photoelectric_effect]] for the step-by-step derivation of $K_{\max} = hf - W_0$ and the cutoff frequency.

---

## 1.3 Energy, Mass, and Momentum of a Photon

A photon is massless ($m = 0$) but carries momentum and energy. From special relativity ($E^2 = p^2 c^2 + m^2 c^4$ with $m = 0$):

$$E = p \, c$$

Combining with $E = hf = hc / \lambda$:

$$p = \frac{E}{c} = \frac{h}{\lambda}$$

This governs radiation pressure and photon momentum transfer in Compton scattering.

---

## 1.4 Compton Effect

X-rays scattered from electrons emerge with a longer wavelength (lower energy). Applying conservation of energy and momentum to the photon–electron collision:

$$\Delta\lambda = \lambda' - \lambda = \frac{h}{m_e c} (1 - \cos\phi)$$

where $\phi$ is the scattering angle and $\lambda_C = h / m_e c = 2.43\ \text{pm}$ is the **Compton wavelength** of the electron.

This confirms the particle (photon) nature of light — classical wave theory predicts no wavelength shift.

> [!tip] Supplementary: Full derivation
> See [[derivations/compton_effect]] for the step-by-step derivation of the Compton shift formula $\Delta\lambda = \frac{h}{m_e c}(1 - \cos\phi)$.

---

## 1.5 Photon Interactions & Pair Production

When a photon passes through matter, four interaction types dominate:

1. **Photoelectric effect** — photon knocks out an electron, photon disappears.
2. **Absorption** — photon excites an electron to a higher bound state, photon disappears.
3. **Compton effect** — photon scatters off an electron, loses energy, continues with lower frequency.
4. **Pair production** — photon creates an electron–positron pair (energy → matter):

$$E_{\min} = 2 m_e c^2 = 1.02\ \text{MeV}$$

Pair production requires a nearby nucleus to conserve momentum. The inverse process is electron–positron annihilation.

---

## 1.6 Wave–Particle Duality & Complementarity

Light shows both wave behavior (interference, diffraction) and particle behavior (photoelectric effect, Compton effect). **Niels Bohr's principle of complementarity**: both aspects are needed for a full understanding, but they are not simultaneously observable in a single experiment.

Similarly, matter exhibits wave behavior (see de Broglie below).

---

## 1.7 Wave Nature of Matter — de Broglie Hypothesis

**Louis de Broglie (1923)** proposed that material particles also have a wavelength:

$$\lambda = \frac{h}{p} = \frac{h}{m v}$$

Confirmed by electron diffraction (Davisson–Germer, G. P. Thomson, 1927). Ordinary macroscopic objects have unimaginably small de Broglie wavelengths; electrons have $\lambda \sim 10^{-10}\ \text{m}$, comparable to atomic spacing — detectable via crystal diffraction.

**Electron microscopes** (TEM/SEM) exploit short electron wavelengths for resolution \~1000× better than visible-light microscopes.

---

## 1.8 Atomic Models & the Bohr Model

Rutherford's nuclear atom replaced the plum-pudding model. However, classical physics predicts orbiting electrons should radiate and spiral into the nucleus — atoms would be unstable.

**Bohr's model** introduced stationary states with quantized angular momentum:

$$L = m_e v r = n \frac{h}{2\pi} = n\hbar$$

This yields:

- **Orbit radii:** $r_n = n^2 a_0$ for hydrogen ($a_0 = 0.0529\ \text{nm}$ Bohr radius)
- **Energy levels:** $E_n = -(13.6\ \text{eV}) / n^2$
- **Spectral transitions:** photon emitted when $n_i \to n_f$ with $hf = E_{n_i} - E_{n_f}$

The de Broglie interpretation: allowed orbits are closed standing matter waves, $2\pi r_n = n\lambda$.

![[open_code/graphs/03_bohr_energy_levels.png|478]]

> [!warning] Limitations
> The Bohr model works only for hydrogen and one-electron ions. It cannot explain multi-electron atoms, fine structure, line brightness, or molecular bonding — motivating full quantum mechanics (Ch. 38).

> [!tip] Supplementary: Full derivation
> See [[derivations/bohr_model]] for the derivation of $r_n$ and $E_n$.

---

# 2. Quantum Mechanics Formalism (Ch. 38)

## 2.1 The Wave Function & Born Interpretation

A quantum particle is described by a wave function $\Psi(x, t)$ (or $\psi(x)$ for stationary states). **Max Born's interpretation** (1926):

$$|\Psi(x,t)|^2 = \text{probability density of finding the particle at } x \text{ at time } t$$

$\Psi$ is generally complex and not directly observable; $\lvert\Psi\rvert^2$ is real and physical.

**Normalization condition** — total probability is 1:

$$\int_{-\infty}^{\infty} |\psi(x)|^2 \, dx = 1$$

In the double-slit experiment with electrons sent one at a time, individual localized hits accumulate into a wave-like interference pattern governed by $\lvert\Psi\rvert^2$.

---

## 2.2 Heisenberg Uncertainty Principle

Position and momentum along the same axis cannot be simultaneously known with arbitrary precision:

$$\Delta x \cdot \Delta p_x \geq \frac{\hbar}{2} \approx \hbar \quad \text{(order of magnitude)}$$

There is also an energy–time form:

$$\Delta E \cdot \Delta t \geq \frac{\hbar}{2} \approx \hbar$$

This limit is **inherent in nature**, not a restriction on instrument precision. Negligible at macroscopic scales ($\hbar \sim 10^{-34}\ \text{J·s}$), crucial at atomic scales.

> [!note] Probability vs. determinism
> Quantum probability is inherent in nature (Copenhagen interpretation), unlike classical statistical probability which reflects ignorance of many particles.

---

## 2.3 The Schrödinger Equation

The time-independent Schrödinger equation (TISE) in 1D:

$$-\frac{\hbar^2}{2m} \frac{d^2\psi(x)}{dx^2} + U(x)\psi(x) = E\psi(x)$$

The time-dependent form (TDSE):

$$i\hbar \frac{\partial\Psi(x,t)}{\partial t} = -\frac{\hbar^2}{2m} \frac{\partial^2\Psi(x,t)}{\partial x^2} + U(x)\Psi(x,t)$$

> [!tip] Supplementary: Full derivation
> See [[derivations/schrodinger_equation]] for the derivation from energy conservation and the de Broglie wave ansatz.

---

## 2.4 Free Particles & Wave Packets

For a free particle ($U = 0$), the TISE gives plane-wave solutions:

$$\psi(x) = A e^{ikx} + B e^{-ikx}, \qquad E = \frac{\hbar^2 k^2}{2m} = \frac{p^2}{2m}$$

A single plane wave extends to infinity and cannot be normalized — it represents a particle with definite momentum but completely unknown position (consistent with the uncertainty principle).

A **wave packet** — a superposition of many plane waves — localizes the particle in space at the cost of a spread in momentum.

---

## 2.5 Particle in an Infinite Square Well

A particle trapped in $0 < x < L$ with infinitely high walls:

$$\psi_n(x) = \sqrt{\frac{2}{L}} \sin\left(\frac{n\pi x}{L}\right), \qquad n = 1, 2, 3, \dots$$

$$E_n = \frac{n^2 h^2}{8 m L^2} = \frac{n^2 \pi^2 \hbar^2}{2 m L^2}$$

The ground state ($n=1$) has **nonzero zero-point energy** — the particle cannot be at rest.

![[open_code/graphs/04_infinite_square_well.png]]

---

## 2.6 Finite Potential Well & Tunneling

In a finite well ($E < U_0$), the wave function penetrates into the classically forbidden region as a decaying exponential. The particle has a nonzero probability of being found outside the well — impossible classically.

For a barrier of width $l$ and height $U_0 > E$, the transmission coefficient is approximately:

$$T \approx \exp\left(-\frac{2l}{\hbar}\sqrt{2m(U_0 - E)}\right)$$

This is **quantum tunneling** — applications: $\alpha$-decay, tunnel diodes, scanning tunneling microscope (STM).

![[open_code/graphs/05_tunneling_transmission.png]]

> [!tip] Supplementary: Full derivation
> See [[derivations/tunneling]] for the transmission coefficient derivation.

---

# 3. Quantum Mechanics of Atoms (Ch. 39)

## 3.1 The Hydrogen Atom & Quantum Numbers

Solving the 3D Schrödinger equation for hydrogen ($U(r) = -e^2 / 4\pi\epsilon_0 r$) yields the same energies as Bohr's model but with **four quantum numbers**:

| Quantum number | Symbol | Values | Meaning |
|---|---|---|---|
| Principal | $n$ | $1, 2, 3, \dots$ | Energy level, size |
| Orbital | $\ell$ | $0, 1, \dots, n-1$ | Orbital angular momentum shape |
| Magnetic | $m_\ell$ | $-\ell, \dots, +\ell$ | $z$-component of angular momentum |
| Spin | $m_s$ | $+1/2, -1/2$ | Electron spin projection |

$$E_n = -\frac{13.6\ \text{eV}}{n^2}$$

$$L = \sqrt{\ell(\ell+1)}\,\hbar, \qquad L_z = m_\ell \hbar$$

$$S = \sqrt{s(s+1)}\,\hbar = \frac{\sqrt{3}}{2}\hbar, \qquad S_z = m_s \hbar$$

Selection rule for electric dipole transitions:

$$\Delta\ell = \pm 1$$

---

## 3.2 Hydrogen Wave Functions

The ground state ($1s$, $n=1,\ell=0,m_\ell=0$) is spherically symmetric:

$$\psi_{100}(r) = \frac{1}{\sqrt{\pi a_0^3}} e^{-r/a_0}$$

The **radial probability density** (probability of finding the electron in a shell $r$ to $r+dr$):

$$P(r) = 4\pi r^2 |\psi|^2$$

For 1s, $P(r)$ peaks at $r = a_0$ (the Bohr radius).

![[open_code/graphs/06_hydrogen_radial.png]]

---

## 3.3 Complex Atoms & the Pauli Exclusion Principle

The Schrödinger equation can be solved analytically only for hydrogen. For multi-electron atoms:

- Energies depend on both $n$ and $\ell$ (due to inter-electron repulsion and shielding).
- **Pauli Exclusion Principle:** no two electrons in an atom can have the same set of four quantum numbers $(n, \ell, m_\ell, m_s)$.
- Each orbital holds at most 2 electrons (spin up/down).

Electrons are **fermions** (half-integer spin, Fermi–Dirac statistics). Photons are **bosons** (integer spin, Bose–Einstein statistics).

---

## 3.4 The Periodic Table of Elements

Shell capacity: $2n^2$ electrons. Subshell capacities: $2(2\ell+1)$ (s: 2, p: 6, d: 10, f: 14).

- **Noble gases:** closed shells — chemically inert.
- **Halogens (column VII):** one electron short of a closed shell — highly reactive, valence $-1$.
- **Alkali metals (column I):** one outer $s$ electron — easily removed, valence $+1$.
- **Transition elements:** $4s$ fills before $3d$ (due to subshell energy ordering); properties determined by valence electrons.

**Hund's rule:** for degenerate orbitals, electrons fill singly with parallel spins first.

**Electron configuration example:** Na = $1s^2 2s^2 2p^6 3s^1$.

---

## 3.5 X-Ray Spectra & Moseley's Law

High-energy electron bombardment produces:
- **Continuous bremsstrahlung spectrum** with cutoff wavelength:

$$\lambda_0 = \frac{hc}{eV}$$

- **Characteristic peaks** ($K_\alpha, K_\beta$) from inner-shell transitions.

**Moseley's law:** $\sqrt{1/\lambda} \propto (Z - 1)$ — characteristic X-ray frequency depends on atomic number $Z$, confirming $Z$ as the fundamental ordering principle of the periodic table.

---

## 3.6 Fluorescence & Phosphorescence

- **Fluorescence:** allowed transition, short lifetime (ns–10s of ns), emitted photon has lower energy than absorbed.
- **Phosphorescence:** partially forbidden transition via metastable states, long lifetime ($\mu$s–minutes).
- **Lasers:** population inversion + stimulated emission in a resonant cavity → coherent, monochromatic light.

---

# 4. Molecules and Solids (Ch. 40)

## 4.1 Bonding in Molecules

### Covalent bonds
Valence electrons shared between atoms. Formed when spins are opposite (constructive interference of wave functions between nuclei). Example: H₂ bond energy ≈ 4.5 eV.

### Ionic bonds
Electrons transferred unequally (e.g., NaCl). Electrostatic attraction between ions holds the crystal together.

### Metallic bonds
Outer electrons form a "sea" delocalized over all positive metal ions. Responsible for high electrical/thermal conductivity and shininess. Bond energy \~1–3 eV (vs. 5–10 eV ionic/covalent).

**Bond energy** = energy required to break the bond.

---

## 4.2 Molecular Spectra

Molecules have additional quantized energy modes:
- **Rotational:** $E_\ell = \frac{\ell(\ell+1)\hbar^2}{2I}$, $\Delta\ell = \pm 1$ (\~10⁻³–10⁻¹ eV, microwave)
- **Vibrational:** $E_\nu = (\nu + \tfrac{1}{2})hf_0$, $\Delta\nu = \pm 1$ (\~0.1 eV, infrared), with zero-point energy $\tfrac{1}{2}hf_0$

Combined electronic–vibrational–rotational levels produce **band spectra**.

---

## 4.3 Bonding in Solids — Crystal Lattices

- **Bravais lattice:** infinite array generated by primitive translation vectors $\vec a_1, \vec a_2, \vec a_3$:

$$\vec r = n_1 \vec a_1 + n_2 \vec a_2 + n_3 \vec a_3$$

- **Crystal = Bravais lattice + basis** (motif of atoms repeated at each lattice point).
- **Miller indices** $(hkl)$ identify crystal planes.

---

## 4.4 Free-Electron Theory of Metals

Outer electrons roam freely among positive metal ions (electron gas). Trapped in a potential well of size ≈ crystal dimensions.

**Density of states** (3D free electron gas):

$$g(E) = \frac{1}{2\pi^2} \left(\frac{2m}{\hbar^2}\right)^{3/2} \sqrt{E}$$

![[open_code/graphs/08_density_of_states.png]]

---

## 4.5 Fermi Energy & Fermi–Dirac Statistics

At $T = 0$, states fill up to the **Fermi energy** $E_F$ (2 electrons per state, spin up/down):

$$E_F = \frac{\hbar^2}{2m} \left(3\pi^2 \frac{N}{V}\right)^{2/3}$$

For copper: $E_F \approx 7.0\ \text{eV}$, average energy ≈ 4.2 eV — vastly larger than thermal energy $k_B T \approx 0.04\ \text{eV}$ at room temperature.

**Fermi–Dirac occupation probability:**

$$f(E) = \frac{1}{e^{(E - E_F)/k_B T} + 1}$$

At $E = E_F$, $f = 0.5$ at any temperature — this defines $E_F$ even in semiconductors (within the band gap).

![[open_code/graphs/07_fermi_dirac.png]]

> [!note] Why metals don't freeze out
> Only electrons near $E_F$ can be thermally excited; most are locked by Pauli exclusion. This explains why electron contribution to heat capacity is tiny at room temperature.

---

## 4.6 Bloch Theorem & Band Theory

In a crystal, electrons move in a periodic potential $U(x + a) = U(x)$. **Bloch's theorem:**

$$\psi(x) = e^{iKx} u(x), \qquad u(x + a) = u(x)$$

where $u(x)$ has the lattice periodicity. The allowed energies form **bands** separated by **gaps**.

The **Kronig–Penney model** (periodic square wells) gives the dispersion relation:

$$\cos(Ka) = \cos(ka) + P\frac{\sin(ka)}{ka}$$

where $P$ measures barrier strength. Solutions exist only where $|\text{RHS}| \le 1$ — producing allowed bands and forbidden gaps.

![[open_code/graphs/09_kronig_penney_bands.png]]

Each band holds $2N$ electrons ($N$ = number of primitive cells, ×2 for spin).

> [!tip] Supplementary: Full derivation
> See [[derivations/kronig_penney]] for the band-structure derivation and classification.

---

## 4.7 Metals, Insulators, Semiconductors

| Material | Band filling | Gap | Conductivity |
|---|---|---|---|
| **Metal** | Partially filled band (or overlapping bands) | 0 or bands overlap | High |
| **Semiconductor** | Full valence band, small gap | $E_g \lesssim 3\ \text{eV}$ | Moderate (doping-dependent) |
| **Insulator** | Full valence band, large gap | $E_g \gtrsim 5\ \text{eV}$ | Very low |

At room temperature, $k_B T \approx 0.026\ \text{eV}$ — too small to excite electrons across a 5 eV insulator gap. Semiconductors require **doping** to shift $E_F$ near band edges.

![[open_code/graphs/10_band_diagrams.png]]

---

## 4.8 Direct vs Indirect Band Gap Semiconductors

- **Direct gap:** valence band maximum and conduction band minimum occur at the same crystal momentum $k$. A photon alone can create an electron–hole pair — efficient light emission/absorption (LEDs, laser diodes).
- **Indirect gap:** extrema occur at different $k$ values. A photon must be accompanied by a **phonon** (lattice vibration) to conserve momentum — a three-particle process, much less likely (Si, Ge — not good for light emission).

![[open_code/graphs/11_direct_indirect_gap.png]]

---

# 5. Key Formulas Reference (Symbols & SI Units)

| Formula                                                   | Symbol          | Meaning                                  | SI Unit                     |
| --------------------------------------------------------- | --------------- | ---------------------------------------- | --------------------------- |
| $\lambda_P T = 2.898\times10^{-3}$                        | $\lambda_P$     | Peak blackbody wavelength                | m                           |
| $\lambda_P T = 2.898\times10^{-3}$                        | $T$             | Absolute temperature                     | K                           |
| $E = nhf$                                                 | $n$             | Quantum number                           | dimensionless               |
| $E = nhf$                                                 | $h$             | Planck constant                          | J·s ($6.626\times10^{-34}$) |
| $E = nhf$                                                 | $f$             | Frequency                                | Hz                          |
| $E = hf = hc/\lambda$                                     | $E$             | Photon energy                            | J                           |
| $E = hf = hc/\lambda$                                     | $c$             | Speed of light                           | m/s ($3\times10^8$)         |
| $E = hf = hc/\lambda$                                     | $\lambda$       | Wavelength                               | m                           |
| $K_{\max} = hf - W_0 = eV_0$                              | $K_{\max}$      | Max photoelectron kinetic energy         | J or eV                     |
| $K_{\max} = hf - W_0 = eV_0$                              | $W_0$           | Work function                            | J or eV                     |
| $K_{\max} = hf - W_0 = eV_0$                              | $V_0$           | Stopping potential                       | V                           |
| $f_0 = W_0/h$                                             | $f_0$           | Cutoff (threshold) frequency             | Hz                          |
| $p = E/c = h/\lambda$                                     | $p$             | Photon momentum                          | kg·m/s                      |
| $\Delta\lambda = \frac{h}{m_e c}(1-\cos\phi)$             | $\Delta\lambda$ | Compton wavelength shift                 | m                           |
| $\Delta\lambda = \frac{h}{m_e c}(1-\cos\phi)$             | $\phi$          | Scattering angle                         | rad                         |
| $\Delta\lambda = \frac{h}{m_e c}(1-\cos\phi)$             | $m_e$           | Electron mass                            | kg ($9.11\times10^{-31}$)   |
| $E_{\min} = 2m_e c^2$                                     | —               | Pair-production threshold energy         | J ($1.02\ \text{MeV}$)      |
| $\lambda = h/p$                                           | $\lambda$       | de Broglie wavelength                    | m                           |
| $\lambda = h/p$                                           | $p$             | Particle momentum                        | kg·m/s                      |
| $L = n\hbar$                                              | $L$             | Quantized angular momentum               | J·s                         |
| $L = n\hbar$                                              | $\hbar$         | Reduced Planck constant                  | J·s ($1.055\times10^{-34}$) |
| $r_n = n^2 a_0$                                           | $r_n$           | Bohr orbit radius                        | m                           |
| $r_n = n^2 a_0$                                           | $a_0$           | Bohr radius                              | m ($5.29\times10^{-11}$)    |
| $E_n = -13.6/n^2$ eV                                      | $E_n$           | Bohr energy level                        | eV                          |
| $1/\lambda = R(1/n_f^2 - 1/n_i^2)$                        | $R$             | Rydberg constant                         | m⁻¹ ($1.097\times10^7$)     |
| $\lvert\Psi\rvert^2$                                      | $\Psi$          | Wave function                            | m⁻¹/² (1D)                  |
| $\int\lvert\psi\rvert^2 dx = 1$                           | —               | Normalization condition                  | dimensionless               |
| $\Delta x\,\Delta p_x \geq \hbar/2$                       | $\Delta x$      | Position uncertainty                     | m                           |
| $\Delta x\,\Delta p_x \geq \hbar/2$                       | $\Delta p_x$    | Momentum uncertainty                     | kg·m/s                      |
| $-\frac{\hbar^2}{2m}\frac{d^2\psi}{dx^2} + U\psi = E\psi$ | $U$             | Potential energy                         | J                           |
| $-\frac{\hbar^2}{2m}\frac{d^2\psi}{dx^2} + U\psi = E\psi$ | $E$             | Total energy                             | J                           |
| $E_n = \frac{n^2 h^2}{8mL^2}$                             | $L$             | Infinite-well width                      | m                           |
| $T \approx e^{-2\Gamma l}$                                | $T$             | Transmission coefficient                 | dimensionless               |
| $T \approx e^{-2\Gamma l}$                                | $\Gamma$        | Decay constant, $\sqrt{2m(U_0-E)}/\hbar$ | m⁻¹                         |
| $T \approx e^{-2\Gamma l}$                                | $l$             | Barrier width                            | m                           |
| $P(r) = 4\pi r^2 \lvert\psi\rvert^2$                      | $P(r)$          | Radial probability density               | m⁻¹                         |
| $L = \sqrt{\ell(\ell+1)}\hbar$                            | $\ell$          | Orbital quantum number                   | dimensionless               |
| $L_z = m_\ell \hbar$                                      | $m_\ell$        | Magnetic quantum number                  | dimensionless               |
| $S_z = m_s \hbar$                                         | $m_s$           | Spin quantum number                      | $\pm 1/2$                   |
| $\Delta\ell = \pm 1$                                      | —               | Electric-dipole selection rule           | dimensionless               |
| $g(E) \propto \sqrt{E}$                                   | $g(E)$          | Density of states (3D free electron gas) | J⁻¹·m⁻³                     |
| $E_F = \frac{\hbar^2}{2m}(3\pi^2 N/V)^{2/3}$              | $E_F$           | Fermi energy                             | J or eV                     |
| $f(E) = [e^{(E-E_F)/k_BT}+1]^{-1}$                        | $f(E)$          | Fermi–Dirac occupation probability       | dimensionless               |
| $f(E) = [e^{(E-E_F)/k_BT}+1]^{-1}$                        | $k_B$           | Boltzmann constant                       | J/K ($1.381\times10^{-23}$) |
| $\cos(Ka) = \cos(ka) + P\frac{\sin(ka)}{ka}$              | $K$             | Bloch wavevector (crystal momentum)      | m⁻¹                         |
| $\cos(Ka) = \cos(ka) + P\frac{\sin(ka)}{ka}$              | $a$             | Lattice constant                         | m                           |
| $\lambda_0 = hc/eV$                                       | $\lambda_0$     | X-ray cutoff (bremsstrahlung) wavelength | m                           |
| $\lambda_0 = hc/eV$                                       | $V$             | Accelerating voltage                     | V                           |

# 6. Graphs Index

| # | File | Topic | Chapter |
|---|------|-------|---------|
| 1 | `graphs/01_blackbody_radiation.png` | Planck vs Rayleigh–Jeans blackbody spectra | 37 |
| 2 | `graphs/02_photoelectric_effect.png` | $K_{\max}$ vs frequency, cutoff | 37 |
| 3 | `graphs/03_bohr_energy_levels.png` | Hydrogen energy levels & transitions | 37–39 |
| 4 | `graphs/04_infinite_square_well.png` | Wavefunctions & probability densities | 38 |
| 5 | `graphs/05_tunneling_transmission.png` | Tunneling $T$ vs barrier width | 38 |
| 6 | `graphs/06_hydrogen_radial.png` | H radial probability (1s, 2s, 2p) | 39 |
| 7 | `graphs/07_fermi_dirac.png` | Fermi–Dirac occupation vs $T$ | 40 |
| 8 | `graphs/08_density_of_states.png` | Free-electron $g(E) \propto \sqrt{E}$ | 40 |
| 9 | `graphs/09_kronig_penney_bands.png` | Allowed bands & forbidden gaps | 40 |
| 10 | `graphs/10_band_diagrams.png` | Metal / insulator / semiconductor bands | 40 |
| 11 | `graphs/11_direct_indirect_gap.png` | Direct vs indirect band gap | 40 |

---

# 7. Supplementary Derivations

| File | Topic |
|------|-------|
| `derivations/photoelectric_effect.md` | Full derivation of $K_{\max} = hf - W_0$ |
| `derivations/bohr_model.md` | Derivation of Bohr radii and energies |
| `derivations/schrodinger_equation.md` | Derivation of the 1D TISE |
| `derivations/tunneling.md` | Transmission coefficient derivation |
| `derivations/compton_effect.md` | Full derivation of the Compton shift formula |
| `derivations/kronig_penney.md` | Band-structure derivation |

---

> [!summary] How to use this summary
> - **Main concepts** are in the chapter sections above.
> - **Key formulas with symbols and SI units** are in Section 5.
> - **Full mathematical derivations** are linked as wikilinks in the `derivations/` folder.
> - **Visualizations** are embedded as PNG graphs; the generation script is `generate_graphs.py`.

