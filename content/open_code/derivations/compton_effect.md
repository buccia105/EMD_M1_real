---
publish: true
created: 2026-12-04T16:16:42.217Z
modified: 2026-12-04T17:50:19.193Z
---

# Compton Effect — Full Derivation

## Setup

A photon of energy $E = hf$ and momentum $p = E/c = h/\lambda$ collides with a stationary electron of mass $m_e$. After the collision, the photon is scattered at angle $\phi$ with new wavelength $\lambda'$, and the electron recoils at angle $\theta$ with momentum $p_e$.

## Conservation laws

**Energy conservation:**

$$hf = hf' + \sqrt{(p_e c)^2 + (m_e c^2)^2}$$

**Momentum conservation (x and y components):**

$$\frac{h}{\lambda} = \frac{h}{\lambda'} \cos\phi + p_e \cos\theta$$

$$0 = \frac{h}{\lambda'} \sin\phi - p_e \sin\theta$$

## Eliminating the electron variables

From momentum conservation:

$$p_e \cos\theta = \frac{h}{\lambda} - \frac{h}{\lambda'} \cos\phi$$

$$p_e \sin\theta = \frac{h}{\lambda'} \sin\phi$$

Squaring and adding:

$$p_e^2 = h^2 \left[ \frac{1}{\lambda^2} + \frac{1}{\lambda'^2} - \frac{2}{\lambda\lambda'} \cos\phi \right]$$

From energy conservation (isolating the electron energy term and squaring):

$$(hf - hf')^2 = (p_e c)^2 + (m_e c^2)^2 - 2 m_e c^2 hf' + (hf')^2 \quad \text{(after rearrangement)}$$

A cleaner approach: use the energy–momentum invariant. The electron's energy after collision is:

$$E_e = hf - hf' + m_e c^2$$

and $E_e^2 = (p_e c)^2 + (m_e c^2)^2$. Substituting $p_e^2$ and simplifying (detailed algebra omitted for brevity):

## Compton shift formula

$$\boxed{\Delta\lambda = \lambda' - \lambda = \frac{h}{m_e c} (1 - \cos\phi)}$$

where:

$$\lambda_C = \frac{h}{m_e c} \approx 2.43\ \text{pm}$$

is the **Compton wavelength** of the electron.

## Key limits

- **Forward scattering** ($\phi = 0$): $\Delta\lambda = 0$ — no wavelength change (photon passes through undeflected).
- **Backward scattering** ($\phi = \pi$): $\Delta\lambda = 2h/m_e c = 2\lambda_C \approx 4.86\ \text{pm}$ — maximum wavelength shift.

## Physical interpretation

The photon transfers part of its energy and momentum to the electron, so the scattered photon has lower energy (longer wavelength). This confirms the **particle (photon) nature of light** — classical wave theory predicts no wavelength shift at all.

[[Electornic_Materials_M1_Summary#1.4 Compton Effect|Back to summary]]
