In Section 9, Dirac proves that a non-null geodesic is a curve of stationary proper time (or proper length) between two fixed endpoints $P$ and $Q$:

$$
\delta \int _{P}^{Q}ds=0
$$

1. Varying the path $x^\mu \to x^\mu + \delta x^\mu$

Keep the endpoints $P$ and $Q$ fixed ($\delta x^\mu = 0$ at $P$ and $Q$), and vary the interval $`ds^2 = g_{\mu\nu}\, dx^\mu\, dx^\nu`$:

$$
2\,ds\,\delta (ds)=dx^{\mu}\,dx^{\nu}\,\delta g_{\mu \nu}+g_{\mu \nu}\,dx^{\mu}\,\delta dx^{\nu}+g_{\mu \nu}\,dx^{\nu}\,\delta dx^{\mu}
$$

Because $`g_{\mu \nu}`$ is symmetric, the last two terms are identical—just relabel dummy indices $\mu \leftrightarrow \nu$ in one of them to get $`2 g_{\mu\lambda}\, dx^\mu\, \delta dx^\lambda`$. Expand $`\delta g_{\mu\nu} = g_{\mu\nu,\lambda}\, \delta x^\lambda`$:

$$
2\,ds\,\delta (ds)=dx^{\mu}\,dx^{\nu}\,g_{\mu \nu ,\lambda}\,\delta x^{\lambda}+2g_{\mu \lambda}\,dx^{\mu}\,\delta dx^{\lambda}
$$

2. Dividing by $2\, ds$ and swapping $\delta$ with $d$

Since $dx^\mu = v^\mu\, ds$ (with $`v^\mu v_\mu = 1`$ for timelike, or $-1$ for spacelike) and $\delta dx^\lambda = d\,\delta x^\lambda$:

$$
\delta (ds)=\left(\frac{1}{2}g_{\mu \nu ,\lambda}v^{\mu}v^{\nu}\,\delta x^{\lambda}+g_{\mu \lambda}v^{\mu}\frac{d\,\delta x^{\lambda}}{ds}\right)ds
$$

Integrate along the curve from $P$ to $Q$, then integrate the second term by parts:

$$
\int _{P}^{Q}g_{\mu \lambda}v^{\mu}\frac{d\,\delta x^{\lambda}}{ds}\,ds=\Bigl[g_{\mu \lambda}v^{\mu}\,\delta x^{\lambda}\Bigr]_{P}^{Q}-\int _{P}^{Q}\frac{d}{ds}(g_{\mu \lambda}v^{\mu})\,\delta x^{\lambda}\,ds
$$

The boundary term vanishes because $\delta x^\lambda = 0$ at $P$ and $Q$, leaving (9.1):

$$
\delta \int ds=\int \left[\frac{1}{2}g_{\mu \nu ,\lambda}v^{\mu}v^{\nu}-\frac{d}{ds}(g_{\mu \lambda}v^{\mu})\right]\delta x^{\lambda}\,ds\qquad \text{(9.1)}
$$

3. Euler–Lagrange equation (9.2) $\rightarrow$ Geodesic equation (8.3)

Because $\delta x^\lambda$ is arbitrary in the interior of the path, the bracket must vanish identically (9.2):

$$
\frac{d}{ds}(g_{\mu \lambda}v^{\mu})-\frac{1}{2}g_{\mu \nu ,\lambda}v^{\mu}v^{\nu}=0\qquad \text{(9.2)}
$$

Expand the total derivative $`\frac{d}{ds}(g_{\mu\lambda} v^\mu) = g_{\mu\lambda}\frac{dv^\mu}{ds} + g_{\mu\lambda,\nu} v^\nu v^\mu`$. Now use Dirac's symmetrization trick on the $v^{\mu}v^{\nu}$ term: since $v^{\mu}v^{\nu}$ is symmetric in $(\mu, \nu)$, replacing $`g_{\mu \lambda ,\nu}`$ with its symmetric part $`\frac{1}{2}(g_{\mu\lambda,\nu} + g_{\nu\lambda,\mu})`$ leaves the sum unchanged:

$$
g_{\mu \lambda}\frac{dv^{\mu}}{ds}+\frac{1}{2}(g_{\mu \lambda ,\nu}+g_{\nu \lambda ,\mu}-g_{\mu \nu ,\lambda})v^{\mu}v^{\nu}=0
$$

Recognize the bracket from (7.5) as $`\Gamma _{\lambda \mu \nu}`$:

$$
g_{\mu \lambda}\frac{dv^{\mu}}{ds}+\Gamma _{\lambda \mu \nu}v^{\mu}v^{\nu}=0
$$

Multiply by $g^{\sigma \lambda}$ (using $`g^{\sigma\lambda} g_{\mu\lambda} = \delta^\sigma_\mu`$ and $`g^{\sigma\lambda}\Gamma_{\lambda\mu\nu} = \Gamma^\sigma{}_{\mu\nu}`$):

$$
\frac{dv^{\sigma}}{ds}+\Gamma ^{\sigma}{}_{\mu \nu}v^{\mu}v^{\nu}=0\qquad \text{(8.3)}
$$

Three Practical Caveats to Keep in Mind

• "Stationary" means maximal proper time in relativity: In Euclidean geometry, a straight line minimizes distance. In Lorentzian spacetime, a timelike geodesic maximizes elapsed proper time $\int ds$ (the twin paradox: the stay-at-home inertial twin ages the most). Dirac carefully writes stationary rather than "minimum" so it covers both signatures.
• Why null geodesics are excluded: For light, $ds = 0$ along the entire path, so dividing by $ds$ in $\delta(ds) = \frac{1}{2\, ds}\delta(ds^2)$ blows up. To get null geodesics from a variational principle, you vary $`\int g_{\mu\nu} \frac{dx^\mu}{d\tau}\frac{dx^\nu}{d\tau}\, d\tau`$ instead—which works cleanly for all geodesics (timelike, spacelike, and null).
• Huge computational shortcut: In practice, computing $`\Gamma^\sigma{}_{\mu\nu}`$ from (7.5) can be tedious. Writing out (9.2) directly for a given metric $`g_{\mu \nu}`$ lets you read off all the nonzero Christoffel symbols in a few lines of algebra.

---

In 2D polar coordinates, equation (9.2) immediately yields the only non-zero Christoffel symbols: $`\Gamma^r{}_{\theta\theta} = -r`$ and $`\Gamma^\theta{}_{r\theta} = \Gamma^\theta{}_{\theta r} = \frac{1}{r}`$.
Using the variational Euler–Lagrange equation (9.2) avoids calculating all $2^3 = 8$ components of $`\Gamma^\sigma{}_{\mu\nu}`$ from partial derivatives of $`g_{\mu \nu}`$ and its inverse.

1. Set Up the Metric and Velocity Squared

In 2D polar coordinates $x^\mu = (r, \theta)$, the line element is:

$$
ds^{2}=dr^{2}+r^{2}\,d\theta ^{2}\implies g_{\mu \nu}=\mathrm{diag}(1,r^{2})
$$

Let dots denote derivatives with respect to arc length $s$ (so $v^r = \dot{r}$ and $v^\theta = \dot{\theta}$). The quantity $`g_{\mu\nu} v^\mu v^\nu`$ is:

$$
g_{\mu \nu}v^{\mu}v^{\nu}=\.{r}^{2}+r^{2}\.{\theta}^{2}
$$

Recall Dirac's equation (9.2) for each free index $\lambda \in \{r, \theta\}$:

$$
\frac{d}{ds}(g_{\mu \lambda}v^{\mu})-\frac{1}{2}g_{\mu \nu ,\lambda}v^{\mu}v^{\nu}=0\qquad \text{(9.2)}
$$

2. Evaluate (9.2) for $\lambda = r$

• First term: Since $`g_{rr} = 1`$ and $`g_{\theta r} = 0`$, $`g_{\mu r} v^\mu = \dot{r}`$. Differentiating with respect to $s$ gives $\"{r}$.
• Second term: Differentiating $`g_{\mu\nu} v^\mu v^\nu = \dot{r}^2 + r^2 \dot{\theta}^2`$ with respect to $r$ gives $`g_{\mu\nu,r} v^\mu v^\nu = 2r \dot{\theta}^2`$. Multiplying by $-\frac{1}{2}$ yields $-r \dot{\theta}^2$.
Substitute both into (9.2):

$$
\"{r}-r\.{\theta}^{2}=0
$$

Compare this directly with the geodesic equation $`\ddot{r} + \Gamma^r{}_{\mu\nu} v^\mu v^\nu = 0`$:
• The $\.{r}^{2}$ and $\dot{r}\dot{\theta}$ terms are absent, so $`\Gamma^r{}_{rr} = 0`$ and $`\Gamma^r{}_{r\theta} = \Gamma^r{}_{\theta r} = 0`$.
• The coefficient of $\.{\theta}^{2}$ gives $`\Gamma^r{}_{\theta\theta} = -r`$.

3. Evaluate (9.2) for $\lambda = \theta$

• First term: Since $`g_{\theta\theta} = r^2`$ and $`g_{r\theta} = 0`$, $`g_{\mu\theta} v^\mu = r^2 \dot{\theta}`$. Differentiating with respect to $s$ via the product rule gives:

$$
\frac{d}{ds}(r^{2}\.{\theta})=r^{2}\"{\theta}+2r\.{r}\.{\theta}
$$

• Second term: The metric components $1$ and $r^{2}$ do not depend on $\theta$, so $`g_{\mu\nu,\theta} = 0`$.
Substitute into (9.2) and divide through by $r^{2}$ to put $\"{\theta}$ in standard form:

$$
r^{2}\"{\theta}+2r\.{r}\.{\theta}=0\implies \"{\theta}+\frac{2}{r}\.{r}\.{\theta}=0
$$

Compare this with $`\ddot{\theta} + \Gamma^\theta{}_{\mu\nu} v^\mu v^\nu = \ddot{\theta} + \Gamma^\theta{}_{rr}\dot{r}^2 + 2\Gamma^\theta{}_{r\theta}\dot{r}\dot{\theta} + \Gamma^\theta{}_{\theta\theta}\dot{\theta}^2 = 0`$:
• The $\.{r}^{2}$ and $\.{\theta}^{2}$ terms vanish, so $`\Gamma^\theta{}_{rr} = 0`$ and $`\Gamma^\theta{}_{\theta\theta} = 0`$.
• Matching $`2\Gamma^\theta{}_{r\theta} = \frac{2}{r}`$ (and using lower-index symmetry) gives $`\Gamma^\theta{}_{r\theta} = \Gamma^\theta{}_{\theta r} = \frac{1}{r}`$.
(Note: That factor of $2$ in the cross-term $`2\Gamma^\sigma{}_{r\theta}\dot{r}\dot{\theta}`$ is the one spot to watch carefully whenever reading off off-diagonal Christoffel symbols from geodesic equations.)

---

