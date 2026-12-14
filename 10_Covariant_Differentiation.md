In Section 10, Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) solves a fundamental problem: ordinary partial derivatives of vectors and tensors are not tensors because subtracting vectors at neighboring points compares objects sitting in different local coordinate frames. By subtracting the parallel-displaced vector instead, he defines the covariant derivative, denoted with a colon (:), which restores tensor transformation laws.

1. Why Ordinary Differentiation Fails

For a scalar field $S$, the partial derivative $`S_{,\mu}`$ is already a covariant vector. However, differentiating a covariant vector field $`A_{\mu}`$ produces an extra second-derivative term under a coordinate transformation $x^\alpha \to x^{\mu'}$:

$$
A_{\mu ^{\prime},\nu ^{\prime}}=(A_{\rho}x^{\rho}{}_{,\mu ^{\prime}})_{,\nu ^{\prime}}=A_{\rho ,\sigma}x^{\rho}{}_{,\mu ^{\prime}}x^{\sigma}{}_{,\nu ^{\prime}}+A_{\rho}x^{\rho}{}_{,\mu ^{\prime}\nu ^{\prime}}
$$

Because of that trailing $`A_\rho x^\rho{}_{,\mu'\nu'}`$ term, $`A_{\mu ,\nu}`$ is a nontensor.

2. Defining the Covariant Derivative of a Vector

To compare vectors at the same point $x + dx$, take $`A_\mu(x)`$, parallel-displace it to $x + dx$ using (7.10) to get $`A_\mu(x) + \Gamma^\alpha{}_{\mu\nu} A_\alpha\, dx^\nu`$, and subtract it from the actual field value $`A_\mu(x + dx)`$:

$$
A_{\mu}(x+dx)-\bigl[A_{\mu}(x)+\Gamma ^{\alpha}{}_{\mu \nu}A_{\alpha}\,dx^{\nu}\bigr]=\bigl(A_{\mu ,\nu}-\Gamma ^{\alpha}{}_{\mu \nu}A_{\alpha}\bigr)\,dx^{\nu}
$$

Since the difference of two vectors at the same point is a vector for any $dx^{\nu}$, the Quotient Theorem guarantees that the coefficient is a rank-2 tensor—the covariant derivative (10.1):

$$
A_{\mu :\nu}=A_{\mu ,\nu}-\Gamma ^{\alpha}{}_{\mu \nu}A_{\alpha}\qquad \text{(10.1)}
$$

For a contravariant vector $A^{\mu}$, Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) enforces the standard product rule on the scalar $`A^{\mu}B_{\mu}`$ (using $`(A^\mu B_\mu)_{:\sigma} = (A^\mu B_\mu)_{,\sigma}`$) and uses (10.1) to isolate $`A^\mu{}_{:\sigma}`$ (10.7):

$$
A^{\mu}{}_{:\sigma}=A^{\mu}{}_{,\sigma}+\Gamma ^{\mu}{}_{\alpha \sigma}A^{\alpha}\qquad \text{(10.7)}
$$

(Notice the sign flip: covariant indices get $-\Gamma$, while contravariant indices get $+\Gamma$.)

3. General Rule for Higher-Rank Tensors & Product Law

Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) generalizes (10.1) and (10.7) to any tensor using two rules:
• One $\Gamma$ term per index: Start with the ordinary partial derivative, then add $+\Gamma$ for every upstairs index and $-\Gamma$ for every downstairs index, matching free and dummy indices consistently:

$$
T_{\mu \nu :\sigma}=T_{\mu \nu ,\sigma}-\Gamma ^{\alpha}{}_{\mu \sigma}T_{\alpha \nu}-\Gamma ^{\alpha}{}_{\nu \sigma}T_{\mu \alpha}\qquad \text{(10.3)}
$$

• Leibniz product rule (10.8): Covariant differentiation obeys the exact same product rule as ordinary differentiation for any two tensors $X$ and $Y$:

$$
(XY)_{:\sigma}=X_{:\sigma}Y+XY_{:\sigma}\qquad \text{(10.8)}
$$

• Contraction commutes with differentiation: If you contract an upper and lower index in a tensor, their $+\Gamma$ and $-\Gamma$ terms cancel out identically.

4. Metric Compatibility ($``g_{\mu\nu:\sigma} = 0``$)

Applying (10.3) directly to the metric tensor $`g_{\mu \nu}`$ yields (10.5):

$$
g_{\mu \nu :\sigma}=g_{\mu \nu ,\sigma}-\Gamma ^{\alpha}{}_{\mu \sigma}g_{\alpha \nu}-\Gamma ^{\alpha}{}_{\nu \sigma}g_{\mu \alpha}=g_{\mu \nu ,\sigma}-\Gamma _{\nu \mu \sigma}-\Gamma _{\mu \nu \sigma}=0\qquad \text{(10.5)}
$$

which vanishes identically by (7.6). Because $`g_{\mu \nu}`$ (and similarly $g^{\mu \nu}$) has zero covariant derivative, the metric acts as a constant under covariant differentiation—you can raise and lower indices freely either before or after taking a covariant derivative.

5. Physical Payoff: Minimal Coupling

Because physical laws must hold in all coordinate systems, they must be written as tensor equations. Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) states the recipe for moving from flat-space special relativity to curved spacetime (or even curvilinear coordinates in flat space): replace every ordinary comma derivative (,) with a covariant colon derivative (:).
For example, the flat-space scalar wave (d'Alembert) equation $`\square V = \eta^{\mu\nu} V_{,\mu\nu} = 0`$ becomes (10.9):

$$
g^{\mu \nu}V_{:\mu \nu}=g^{\mu \nu}(V_{,\mu \nu}-\Gamma ^{\alpha}{}_{\mu \nu}V_{,\alpha})=0\qquad \text{(10.9)}
$$

(Note: Keep in mind that covariant differentiation of a nontensor is undefined, and unlike ordinary partial derivatives, second covariant derivatives $`A_{\mu :\nu \sigma}`$ do not commute in curved space—which leads directly into Section 11 on the curvature tensor.)

---

