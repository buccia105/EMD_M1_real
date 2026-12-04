---
publish: true
created: 2026-12-04T15:12:28.261Z
modified: 2026-12-04T17:50:15.444Z
---

# Bohr Model — Full Derivation

## Quantization postulates

Bohr postulated two conditions for the hydrogen atom:

1. **Stationary states**: electron moves in a circular orbit without radiating energy.
2. **Quantized angular momentum**:

$$L = m_e v r = n \frac{h}{2\pi} = n\hbar, \qquad n = 1, 2, 3, \dots$$

## Force balance

The Coulomb attraction provides the centripetal force:

$$\frac{1}{4\pi\epsilon_0} \frac{e^2}{r^2} = \frac{m_e v^2}{r}$$

## Solving for orbit radius

From angular momentum: $v = \frac{n\hbar}{m_e r}$. Substituting into the force balance:

$$\frac{e^2}{4\pi\epsilon_0 r^2} = \frac{m_e}{r} \left(\frac{n\hbar}{m_e r}\right)^2 = \frac{n^2 \hbar^2}{m_e r^3}$$

Solving for $r$:

$$r_n = \frac{4\pi\epsilon_0 n^2 \hbar^2}{m_e e^2} = n^2 a_0$$

where $a_0 = \frac{4\pi\epsilon_0 \hbar^2}{m_e e^2} \approx 5.29 \times 10^{-11}\ \text{m}$ is the **Bohr radius**.

For hydrogen-like ions with nuclear charge $Ze$:

$$r_n = \frac{n^2}{Z} a_0$$

## Energy levels

Total energy $E = K + U$:

- Kinetic: $K = \frac{1}{2} m_e v^2$
- Potential: $U = -\frac{1}{4\pi\epsilon_0} \frac{e^2}{r}$

From the force balance: $\frac{m_e v^2}{r} = \frac{e^2}{4\pi\epsilon_0 r^2}$, so $K = \frac{e^2}{8\pi\epsilon_0 r} = -\frac{1}{2} U$.

Therefore:

$$E = K + U = \frac{1}{2} U = -\frac{e^2}{8\pi\epsilon_0 r}$$

Substituting $r_n$:

$$E_n = -\frac{m_e e^4}{8\epsilon_0^2 h^2} \frac{Z^2}{n^2} = -(13.6\ \text{eV}) \frac{Z^2}{n^2}$$

For hydrogen ($Z=1$): $E_1 = -13.6\ \text{eV}$ (ground state).

## Spectral transitions

When an electron drops from level $n_i$ to $n_f$ ($n_i > n_f$), a photon is emitted:

$$hf = E_{n_i} - E_{n_f} = 13.6\ \text{eV} \left(\frac{1}{n_f^2} - \frac{1}{n_i^2}\right)$$

Equivalently in wavelength:

$$\frac{1}{\lambda} = R Z^2 \left(\frac{1}{n_f^2} - \frac{1}{n_i^2}\right)$$

where $R \approx 1.097 \times 10^7\ \text{m}^{-1}$ is the Rydberg constant.

- **Lyman series**: $n_f = 1$ (UV)
- **Balmer series**: $n_f = 2$ (visible)
- **Paschen series**: $n_f = 3$ (IR)

[[Electornic_Materials_M1_Summary#1.8 Atomic Models & the Bohr Model|Back to summary]]
