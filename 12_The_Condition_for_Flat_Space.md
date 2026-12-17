In Section 12, Dirac proves the if-and-only-if condition for flat space: a Riemannian space admits global rectilinear coordinates with constant $`g_{\mu \nu}`$ if and only if the Riemann curvature tensor $`R_{\mu \nu \rho \sigma}`$ vanishes identically everywhere.

1. The Easy Direction (Flat $`\implies R_{\mu\nu\rho\sigma} = 0`$)

• If space is flat, you can pick global rectilinear coordinates where the metric components $`g_{\mu \nu}`$ are constants.
• All first derivatives $`g_{\mu \nu ,\sigma}`$ vanish, so all Christoffel symbols $`\Gamma^\alpha{}_{\mu\nu}`$ vanish identically.
• By (11.3), every term in $`R^\beta{}_{\nu\rho\sigma}`$ contains $\Gamma$, so $`R_{\mu\nu\rho\sigma} = 0`$ in that frame—and because $`R_{\mu \nu \rho \sigma}`$ is a tensor, it vanishes in all coordinate systems.

2. The Converse ($`R_{\mu\nu\rho\sigma} = 0 \implies`$ Flat): Step-by-Step Proof

Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) constructs an explicit coordinate transformation $x^\mu \to x^{\alpha'}$ in which the transformed metric $`g_{\alpha ^{\prime}\beta ^{\prime}}`$ is strictly constant.
1. Path-independent parallel transport: Start with a covector $`A_{\mu}`$ at point $x$ and parallel-displace it along two different paths to $x + dx + \delta x$ (first $dx$ then $\delta x$, versus first $\delta x$ then $dx$). From Section 11, the mismatch around that closed parallelogram is governed by $`R^\beta{}_{\nu\rho\sigma}`$. When $`R_{\mu\nu\rho\sigma} = 0`$, the mismatch vanishes, so parallel displacement to any distant point is independent of the path.
2. Global covariantly constant vector field: Because the result depends only on the endpoint, parallel-transporting $`A_{\mu}`$ from $x$ to every point in space defines a single-valued vector field $`A_\mu(x)`$ whose covariant derivative vanishes everywhere ($``A_{\mu:\nu} = 0``$), which expands via (10.1) to (12.1):

$$
A_{\mu ,\nu}=\Gamma ^{\sigma}{}_{\mu \nu}A_{\sigma}\qquad \text{(12.1)}
$$

3. Integrability into a scalar potential $S$: Can $`A_{\mu}`$ be written as the gradient of a scalar ($``A_\mu = S_{,\mu}``$)? Substituting $`A_\mu = S_{,\mu}`$ into (12.1) yields (12.2):

$$
S_{,\mu \nu}=\Gamma ^{\sigma}{}_{\mu \nu}S_{,\sigma}\qquad \text{(12.2)}
$$

For a scalar $S$ to exist locally, mixed partial derivatives must commute ($``S_{,\mu\nu} = S_{,\nu\mu}``$). Because $`\Gamma^\sigma{}_{\mu\nu}`$ is symmetric in $(\mu, \nu)$, the right-hand side of (12.2) is automatically symmetric, guaranteeing that (12.2) is integrable.
4. Using four independent scalars as new coordinates: Pick four linearly independent solutions $S^{(0)}, S^{(1)}, S^{(2)}, S^{(3)}$ to (12.2) (by choosing four linearly independent initial covectors $`A_\mu(x_0)`$ at a starting point $`x_{0}`$) and define the new coordinates $x^{\alpha'} \equiv S^{(\alpha')}$. Each new coordinate obeys (12.2):

$$
x^{\alpha ^{\prime}}{}_{,\mu \nu}=\Gamma ^{\sigma}{}_{\mu \nu}x^{\alpha ^{\prime}}{}_{,\sigma}
$$

5. Proving $`g_{\alpha ^{\prime}\beta ^{\prime}}`$ is constant: Write the metric transformation law (3.7) as $`g_{\mu\lambda} = g_{\alpha'\beta'} x^{\alpha'}{}_{,\mu} x^{\beta'}{}_{,\lambda}`$ and differentiate with respect to $x^{\nu}$:

$$
g_{\mu \lambda ,\nu}=g_{\alpha ^{\prime}\beta ^{\prime},\nu }x^{\alpha ^{\prime}}{}_{,\mu}x^{\beta ^{\prime}}{}_{,\lambda}+g_{\alpha ^{\prime}\beta ^{\prime}}\bigl(x^{\alpha ^{\prime}}{}_{,\mu \nu}x^{\beta ^{\prime}}{}_{,\lambda}+x^{\alpha ^{\prime}}{}_{,\mu}x^{\beta ^{\prime}}{}_{,\lambda \nu}\bigr)
$$

Substitute $`x^{\alpha'}{}_{,\mu\nu} = \Gamma^\sigma{}_{\mu\nu} x^{\alpha'}{}_{,\sigma}`$ and $`x^{\beta'}{}_{,\lambda\nu} = \Gamma^\sigma{}_{\lambda\nu} x^{\beta'}{}_{,\sigma}`$ into the parenthetical term:

$$
\begin{aligned}g_{\alpha ^{\prime}\beta ^{\prime}}\bigl(\Gamma ^{\sigma}{}_{\mu \nu}x^{\alpha ^{\prime}}{}_{,\sigma}x^{\beta ^{\prime}}{}_{,\lambda}+x^{\alpha ^{\prime}}{}_{,\mu}\Gamma ^{\sigma}{}_{\lambda \nu}x^{\beta ^{\prime}}{}_{,\sigma}\bigr)&=g_{\sigma \lambda}\Gamma ^{\sigma}{}_{\mu \nu}+g_{\mu \sigma}\Gamma ^{\sigma}{}_{\lambda \nu}\\ &=\Gamma _{\lambda \mu \nu}+\Gamma _{\mu \lambda \nu}=g_{\mu \lambda ,\nu}\end{aligned}
$$

where the last equality uses identity (7.6). Subtracting $`g_{\mu \lambda ,\nu}`$ from both sides leaves:

$$
g_{\alpha ^{\prime}\beta ^{\prime},\nu }x^{\alpha ^{\prime}}{}_{,\mu}x^{\beta ^{\prime}}{}_{,\lambda}=0
$$

Since the coordinate transformation is invertible ($``\det(x^{\alpha'}{}_{,\mu}) \neq 0``$), we can cancel the Jacobians to get $`g_{\alpha'\beta',\nu} = 0`$, proving $`g_{\alpha ^{\prime}\beta ^{\prime}}`$ is strictly constant everywhere.

Two Subtle Points to Watch Out For

• Local vs. global topology: Vanishing $`R_{\mu \nu \rho \sigma}`$ proves the space is locally isometric to flat Minkowski/Euclidean space (you can lay down rectilinear coordinates over any simply connected patch). Global topology can still differ—for example, a flat cylinder or flat torus has $`R_{\mu\nu\rho\sigma} = 0`$ everywhere, yet a vector carried around a non-contractible loop can still fail to be globally single-valued if the identification twists it.
• Why $`\Gamma^\sigma{}_{\mu\nu}`$ symmetry matters: Step 3 relies directly on torsion-free geometry ($``\Gamma^\sigma{}_{\mu\nu} = \Gamma^\sigma{}_{\nu\mu}``$). If torsion were present, $`S_{,\mu\nu} = S_{,\nu\mu}`$ would fail even when $`R^\beta{}_{\nu\rho\sigma} = 0`$.

---

