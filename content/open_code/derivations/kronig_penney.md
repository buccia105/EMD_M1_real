---
publish: true
created: 2026-12-04T15:12:52.532Z
modified: 2026-12-04T17:50:21.305Z
---

# Kronig–Penney Model — Band Structure Derivation

## Model

A 1D periodic potential consisting of rectangular barriers:

- Region I (well, width $a - b$): $U = 0$
- Region II (barrier, width $b$): $U = V$

Repeated with period $a$. In the limit $V \to \infty$, $b \to 0$ with $Vb = \text{const}$.

## Wavefunctions

For energy $E < V$:

- Well region: $\psi_I = A e^{ikx} + B e^{-ikx}$, where $k = \frac{\sqrt{2mE}}{\hbar}$
- Barrier region: $\psi_{II} = C e^{\Gamma x} + D e^{-\Gamma x}$, where $\Gamma = \frac{\sqrt{2m(V-E)}}{\hbar}$

## Bloch theorem

In a periodic potential, solutions have the form:

$$\psi(x + a) = e^{iKa} \psi(x)$$

where $K$ is the crystal wavevector (Bloch wavevector).

## Dispersion relation

Applying continuity of $\psi$ and $\psi'$ at the boundaries and the Bloch condition leads to the **Kronig–Penney equation**:

$$\cos(Ka) = \cos(ka) + P \frac{\sin(ka)}{ka}$$

where $P = \frac{m V b a}{\hbar^2}$ is a dimensionless barrier-strength parameter, and in the delta-barrier limit $ka = \alpha a$ with $\alpha = \frac{\sqrt{2mE}}{\hbar}$.

## Allowed bands and gaps

Since $|\cos(Ka)| \leq 1$, solutions exist only where:

$$\left| \cos(ka) + P \frac{\sin(ka)}{ka} \right| \leq 1$$

- Where this holds: **allowed energy bands**
- Where it fails: **forbidden band gaps**

## Physical consequences

- Energy spectrum splits into bands separated by gaps.
- Band widths increase with energy.
- As $P \to 0$ (no barrier): single continuous free-particle band.
- As $P \to \infty$ (isolated wells): discrete levels of an infinite square well.
- Each band accommodates $2N$ electrons ($N$ = number of primitive cells, factor of 2 from spin).

## Classification

- **Metal**: partially filled band (or overlapping bands).
- **Insulator**: full band separated by large gap ($E_g \gtrsim 5\ \text{eV}$).
- **Semiconductor**: full band separated by small gap ($E_g \lesssim 3\ \text{eV}$).

[[Electornic_Materials_M1_Summary#4.6 Bloch Theorem & Band Theory|Back to summary]]
