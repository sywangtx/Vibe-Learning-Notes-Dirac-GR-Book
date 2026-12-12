Section 8 is where the geometric machinery of Sections 6–7 turns into physics: a geodesic is a curve whose tangent vector parallel-transports itself, replacing Newton's first law in curved spacetime.

1. Building the curve step by step

Parameterize a world line $x^\mu(\tau)$ with tangent vector $u^\mu = \frac{dx^\mu}{d\tau}$. Starting from an initial point $x^{\mu}$ and initial direction $u^{\mu}$:
1. Step to $x^\mu + u^\mu\, d\tau$.
2. Parallel-displace $u^{\mu}$ to that new point so it points in the "same" direction.
3. Step again along the new $u^{\mu}$, and repeat.
Because parallel displacement preserves vector length (proved in Section 7), $`u^{\mu}u_{\mu}`$ stays constant along the entire track. That divides geodesics into three permanent classes:
• Timelike ($``u^\mu u_\mu > 0``$): Massive particles (using Dirac's mostly-minus signature from Section 5).
• Null ($``u^\mu u_\mu = 0``$): Light rays.
• Spacelike ($``u^\mu u_\mu < 0``$): Spatial curves (not particle paths).

2. Deriving the geodesic equation (8.1)–(8.2)

For a general vector field $B^\nu(x(\tau))$ to be parallel-displaced along $dx^{\sigma}$, its actual change along the path must equal the parallel-transport change from (7.11):

$$
dB^{\nu}=-\Gamma ^{\nu}{}_{\mu \sigma}B^{\mu}\,dx^{\sigma}
$$

Set $B^\nu = u^\nu = \frac{dx^\nu}{d\tau}$ and $dx^\sigma = u^\sigma\, d\tau = \frac{dx^\sigma}{d\tau}\, d\tau$, then divide by $d\tau$:

$$
\frac{du^{\nu}}{d\tau}+\Gamma ^{\nu}{}_{\mu \sigma}u^{\mu}\frac{dx^{\sigma}}{d\tau}=0\qquad \text{(8.1)}
$$

Substitute $u^\nu = \frac{dx^\nu}{d\tau}$ to write it purely in coordinates:

$$
\frac{d^{2}x^{\nu}}{d\tau ^{2}}+\Gamma ^{\nu}{}_{\mu \sigma}\frac{dx^{\mu}}{d\tau}\frac{dx^{\sigma}}{d\tau}=0\qquad \text{(8.2)}
$$

3. Affine parameters vs. proper time $s$

Notice Dirac's subtle remark: "Not only is the track determined, but also the parameter along it."
• Why $\tau$ is special (affine parameter): Equation (8.2) only holds for parameters proportional to the step-by-step parallel transport scale ($\tilde{\tau} = a\tau + b$ for constants $a, b$). If you reparameterize nonlinearly, an extra $\frac{d^2\tilde{\tau}}{d\tau^2}\frac{dx^\nu}{d\tilde{\tau}}$ term pops up on the right-hand side.
• Timelike case—switching to proper time $s$: Since $`u^\mu u_\mu = \text{const} > 0`$, rescale $\tau \to s$ so the tangent vector $v^\mu = \frac{dx^\mu}{ds}$ has unit length ($`v^\mu v_\mu = 1`$, matching $`ds^2 = g_{\mu\nu} dx^\mu dx^\nu`$). Then (8.1)–(8.2) become (8.3)–(8.4):

$$
\frac{dv^{\nu}}{ds}+\Gamma ^{\nu}{}_{\mu \sigma}v^{\mu}v^{\sigma}=0\qquad \text{(8.3)}
$$


$$
\frac{d^{2}x^{\nu}}{ds^{2}}+\Gamma ^{\nu}{}_{\mu \sigma}\frac{dx^{\mu}}{ds}\frac{dx^{\sigma}}{ds}=0\qquad \text{(8.4)}
$$

• Null case: Along a light ray, $ds^2 = 0$, so $ds$ cannot sit in the denominator. You must keep a non-zero affine parameter $\tau$ and use (8.2).

4. The physical leap (Newton's first law $\rightarrow$ gravity)

Dirac ends Section 8 with two postulates:
• Free massive particles follow timelike geodesics (8.4).
• Light rays follow null geodesics (8.2).
Look at what happened to gravity: there is no gravitational force term on the right-hand side of (8.4). In locally flat coordinates where $`\Gamma^\nu{}_{\mu\sigma} = 0`$, (8.4) collapses to $\frac{d^2 x^\nu}{ds^2} = 0$ (uniform straight-line motion). In curved spacetime or accelerated coordinates, $`-\Gamma^\nu{}_{\mu\sigma} v^\mu v^\sigma`$ produces the apparent acceleration—so gravity is absorbed completely into the geometry of the path.
Would you like to:
Check the Newtonian limit of (8.4) (seeing how $`\Gamma^i{}_{00} \approx -\frac{1}{2}\partial_i g_{00}`$ recovers $\mathbf{a} = -\nabla\Phi$)See why a nonlinear reparameterization $\tau \to \lambda(\tau)$ adds a nonzero right-hand side to (8.2)Move to Section 9 when you upload the next scan (where Dirac shows geodesics also maximize proper time via the variational principle)

---

