---
publish: true
created: 2026-12-04T15:12:35.637Z
modified: 2026-12-04T17:50:25.795Z
---

# Schrödinger Equation — Full Derivation (1D Time-Independent)

## From energy conservation to the TISE

Classical energy conservation for a particle of mass $m$ in potential $U(x)$:

$$E = \frac{p^2}{2m} + U(x)$$

Using the de Broglie relation $p = \hbar k$:

$$E = \frac{\hbar^2 k^2}{2m} + U(x)$$

## Matter wave ansatz

For a free particle ($U = \text{const}$), a traveling matter wave of definite wavelength is:

$$\psi(x) = A e^{ikx} + B e^{-ikx}$$

Differentiating twice with respect to $x$:

$$\frac{d^2\psi}{dx^2} = -k^2 \psi$$

Multiplying by $-\frac{\hbar^2}{2m}$:

$$-\frac{\hbar^2}{2m} \frac{d^2\psi}{dx^2} = \frac{\hbar^2 k^2}{2m} \psi = \frac{p^2}{2m} \psi = K\psi$$

## The TISE

Replacing $K = E - U(x)$:

$$-\frac{\hbar^2}{2m} \frac{d^2\psi}{dx^2} + U(x)\psi = E\psi$$

This is the **one-dimensional time-independent Schrödinger equation (TISE)**:

$$\boxed{-\frac{\hbar^2}{2m} \frac{d^2\psi(x)}{dx^2} + U(x)\psi(x) = E\psi(x)}$$

## Requirements on $\psi$

1. **Continuity**: $\psi$ and $\frac{d\psi}{dx}$ must be continuous (so that second derivatives exist).
2. **Normalization**: total probability of finding the particle somewhere is 1:

$$\int_{-\infty}^{\infty} |\psi(x)|^2 \, dx = 1$$

## Time-dependent form

The full time-dependent Schrödinger equation (TDSE):

$$i\hbar \frac{\partial \Psi(x,t)}{\partial t} = -\frac{\hbar^2}{2m} \frac{\partial^2 \Psi(x,t)}{\partial x^2} + U(x)\Psi(x,t)$$

Separating variables $\Psi(x,t) = \psi(x)e^{-iEt/\hbar}$ recovers the TISE.

[[Electornic_Materials_M1_Summary#2.3 The Schrödinger Equation|Back to summary]]
