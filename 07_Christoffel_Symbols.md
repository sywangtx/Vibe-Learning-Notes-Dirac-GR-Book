Are the Christoffel symbols of the first kind defined in (7.5) then the second kind later with raised first suffix introduced to simplify parallel displacements for covariant and contravariant components in (7.10) and (7.11)?

---

Yes—that is the exact reason Dirac introduces them in that order. Each kind does a specific job in his derivation:

1. Why the first kind ($``\Gamma _{\mu \nu \sigma}``$) comes first in (7.5)

• Direct output of the embedding algebra: Combining the cyclic derivatives of $`g_{\mu\nu} = y^n{}_{,\mu} y_{n,\nu}`$ in (7.1)–(7.4) yields $`y^n{}_{,\mu} y_{n,\nu,\sigma}`$ purely in terms of first derivatives of $`g_{\mu \nu}`$, with no inverse metric $g^{\mu \lambda}$ needed yet.
• Eliminates the ambient $N$-space: Defining $`\Gamma_{\mu\nu\sigma} = \frac{1}{2}(g_{\mu\nu,\sigma} + g_{\mu\sigma,\nu} - g_{\nu\sigma,\mu})`$ turns (6.7) into (7.7),

$$
dA_{\nu}=A^{\mu}\Gamma _{\mu \nu \sigma}\,dx^{\sigma},
$$

proving immediately that parallel transport depends only on the intrinsic metric $`g_{\mu \nu}`$.
• Clean length-preservation proof: Having $`\Gamma _{\mu \nu \sigma}`$ with all lower indices makes (7.6) ($``\Gamma_{\mu\nu\sigma} + \Gamma_{\nu\mu\sigma} = g_{\mu\nu,\sigma}``$) effortless, which is the exact identity used in (7.8) to prove $`d(g^{\mu\nu} A_\mu A_\nu) = 0`$.

2. Why the second kind ($``\Gamma^\mu{}_{\nu\sigma}``$) is introduced before (7.10)

• Unmatching index types in (7.7): Equation (7.7) has a covariant change $`dA_{\nu}`$ on the left, but requires the contravariant components $A^{\mu}$ on the right.
• Purely covariant transport in (7.10): Raising the first index via $`\Gamma^\mu{}_{\nu\sigma} = g^{\mu\lambda}\Gamma_{\lambda\nu\sigma}`$ absorbs $g^{\mu \lambda}$ into $\Gamma$ so (7.7) becomes self-contained in covariant components:

$$
dA_{\nu}=\Gamma ^{\alpha}{}_{\nu \sigma}A_{\alpha}\,dx^{\sigma}\qquad \text{(7.10)}
$$

• Purely contravariant transport in (7.11) and geodesics in Section 8: Once $`\Gamma^\mu{}_{\nu\sigma}`$ is defined, (7.11) becomes self-contained in contravariant components ($``dB^\nu = -\Gamma^\nu{}_{\mu\sigma} B^\mu\, dx^\sigma``$), which plugs straight into $B^\nu = u^\nu = dx^\nu / d\tau$ to give the geodesic equation (8.2) without dragging $g^{\mu \lambda}$ along.

---

