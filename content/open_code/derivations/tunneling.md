---
publish: true
created: 2026-12-04T15:12:42.378Z
modified: 2026-12-04T17:50:28.151Z
---

# Quantum Tunneling — Full Derivation

## Setup

A particle of energy $E$ encounters a potential barrier of height $U_0 > E$ and width $l$:

- Region I ($x < 0$): $U = 0$
- Region II ($0 < x < l$): $U = U_0$
- Region III ($x > l$): $U = 0$

## Wavefunctions in each region

Region I and III ($E > U = 0$): oscillatory solutions

$$\psi_I = A e^{ikx} + B e^{-ikx}, \qquad \psi_{III} = F e^{ikx}$$

where $k = \frac{\sqrt{2mE}}{\hbar}$.

Region II ($E < U_0$): exponentially decaying/growing solutions

$$\psi_{II} = C e^{\Gamma x} + D e^{-\Gamma x}$$

where $\Gamma = \frac{\sqrt{2m(U_0 - E)}}{\hbar}$.

## Boundary conditions

Continuity of $\psi$ and $\frac{d\psi}{dx}$ at $x = 0$ and $x = l$ gives four equations. Solving for the transmission coefficient $T = |F/A|^2$:

$$T = \left[1 + \frac{U_0^2 \sinh^2(\Gamma l)}{4E(U_0 - E)}\right]^{-1}$$

## Thick-barrier approximation

When $\Gamma l \gg 1$, $\sinh(\Gamma l) \approx \frac{1}{2} e^{\Gamma l}$, so:

$$T \approx \frac{16E(U_0 - E)}{U_0^2} e^{-2\Gamma l}$$

The dominant dependence is exponential:

$$\boxed{T \propto e^{-2\Gamma l} = \exp\left(-\frac{2l}{\hbar}\sqrt{2m(U_0 - E)}\right)}$$

## Interpretation

- $T$ decreases exponentially with barrier **width** $l$ and with $\sqrt{U_0 - E}$.
- Heavier particles tunnel less easily.
- Applications: $\alpha$-decay, tunnel diodes, scanning tunneling microscope (STM).

[[Electornic_Materials_M1_Summary#2.6 Finite Potential Well & Tunneling|Back to summary]]
