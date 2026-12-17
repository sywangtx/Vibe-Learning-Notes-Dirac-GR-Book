In Section 14, Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) reduces the 4-index Riemann tensor down to the 2-index Ricci tensor $`R_{\nu \rho}`$ and the scalar curvature $R$, and then contracts the Bianchi relations twice to discover the divergence-free Einstein tensor $G^{\sigma\alpha} = R^{\sigma\alpha} - \frac{1}{2} g^{\sigma\alpha} R$.

1. Defining the Ricci Tensor and Scalar Curvature

To simplify $`R_{\mu \nu \rho \sigma}`$ by contracting two indices:
• Contracting the first two $(\mu, \nu)$ or the last two $(\rho, \sigma)$ gives zero identically because $`R_{\mu \nu \rho \sigma}`$ is antisymmetric in those pairs.
• Contracting any one index from the first pair with any one from the second pair gives the exact same tensor (up to sign, due to symmetries (11.4), (11.7), and (11.8)).
Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) contracts the first and last indices of $`R^\alpha{}_{\nu\rho\sigma}`$ to define the Ricci tensor:

$$
R_{\nu \rho}=R^{\alpha}{}_{\nu \rho \alpha}
$$

Multiplying the pair-exchange symmetry $`R_{\mu\nu\rho\sigma} = R_{\rho\sigma\mu\nu}`$ (11.8) by $g^{\mu \sigma}$ proves that the Ricci tensor is symmetric (14.1):

$$
R_{\nu \rho}=R_{\rho \nu}\qquad \text{(14.1)}
$$

Contracting one final time with $g^{\nu \rho}$ yields the scalar curvature (or Ricci scalar) $R$:

$$
R=g^{\nu \rho}R_{\nu \rho}=R^{\nu}{}_{\nu}
$$

(Note: With Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist)'s conventions, $R > 0$ for an ordinary 2-sphere embedded in 3D Euclidean space.)

2. Twice-Contracted Bianchi Identity $\rightarrow$ Einstein Tensor

Start with the differential Bianchi relation (13.4):

$$
R^{\alpha}{}_{\mu \rho \sigma :\tau}+R^{\alpha}{}_{\mu \sigma \tau :\rho}+R^{\alpha}{}_{\mu \tau \rho :\sigma}=0
$$

To reduce its five indices down to one free index, set $\tau = \alpha$ (summing over $\alpha$) and multiply by $g^{\mu \rho}$. Because $g^{\mu \rho}$ acts as a constant under covariant differentiation ($``g^{\mu\rho}{}_{:\nu} = 0``$), you can pull it inside every colon derivative (14.2):

$$
(g^{\mu \rho}R^{\alpha}{}_{\mu \rho \sigma})_{:\alpha}+(g^{\mu \rho}R^{\alpha}{}_{\mu \sigma \alpha})_{:\rho}-(g^{\mu \rho}R^{\alpha}{}_{\mu \rho \alpha})_{:\sigma}=0\qquad \text{(14.2)}
$$

(Note the minus sign on the third term: swapping the last two indices $\alpha$ and $\rho$ in $`R^\alpha{}_{\mu\alpha\rho}`$ flips its sign via (11.4) so that $`R^\alpha{}_{\mu\rho\alpha} = R_{\mu\rho}`$.)
Evaluate each of the three contracted pieces inside (14.2):
1. First term: Raise the second index of $`R_{\beta \mu \rho \sigma}`$ and use pair symmetry (11.8):

$$
g^{\mu \rho}R^{\alpha}{}_{\mu \rho \sigma}=g^{\mu \rho}g^{\alpha \beta}R_{\beta \mu \rho \sigma}=g^{\alpha \beta}(g^{\mu \rho}R_{\rho \sigma \beta \mu})=g^{\alpha \beta}R_{\sigma \beta}=R^{\alpha}{}_{\sigma}
$$

2. Second term: $`g^{\mu\rho} R^\alpha{}_{\mu\sigma\alpha} = g^{\mu\rho} R_{\mu\sigma} = R^\rho{}_\sigma`$.
3. Third term: $`g^{\mu\rho} R^\alpha{}_{\mu\rho\alpha} = g^{\mu\rho} R_{\mu\rho} = R`$.
Substituting all three back into (14.2) gives:

$$
R^{\alpha}{}_{\sigma :\alpha}+R^{\rho}{}_{\sigma :\rho}-R_{:\sigma}=0\implies 2R^{\alpha}{}_{\sigma :\alpha}-R_{:\sigma}=0
$$

Divide by 2, rewrite $`R_{:\sigma} = (g^\alpha{}_\sigma R)_{:\alpha}`$, and raise the free index $\sigma$ using $g^{\sigma \beta}$ to obtain the contracted Bianchi identity (14.3):

$$
\bigl(R^{\sigma \alpha}-\tfrac{1}{2}g^{\sigma \alpha}R\bigr)_{:\alpha}=0\qquad \text{(14.3)}
$$

This symmetric, identically divergence-free combination $G^{\sigma\alpha} \equiv R^{\sigma\alpha} - \frac{1}{2} g^{\sigma\alpha} R$ is the Einstein tensor—the exact geometric tensor Einstein needed to match the conserved stress–energy tensor $T^{\sigma \alpha}$ ($``T^{\sigma\alpha}{}_{:\alpha} = 0``$).

3. Explicit Component Formula for $`R_{\mu \nu}`$ and $`\Gamma^\rho{}_{\nu\rho}`$

Contracting $\beta = \sigma = \alpha$ in (11.3) gives $`R_{\mu \nu}`$ directly in terms of Christoffel symbols (14.4):

$$
R_{\mu \nu}=\Gamma ^{\alpha}{}_{\mu \alpha ,\nu}-\Gamma ^{\alpha}{}_{\mu \nu ,\alpha}-\Gamma ^{\alpha}{}_{\mu \nu}\Gamma ^{\beta}{}_{\alpha \beta}+\Gamma ^{\alpha}{}_{\mu \beta}\Gamma ^{\beta}{}_{\nu \alpha}\qquad \text{(14.4)}
$$

At first glance, the first term $`\Gamma^\alpha{}_{\mu\alpha,\nu}`$ does not look symmetric in $(\mu, \nu)$. Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) proves it is symmetric using the derivative of the metric determinant $`g \equiv \det(g_{\mu\nu})`$:
• Differentiating $g$ with respect to $x^{\nu}$ multiplies each derivative $`g_{\lambda \mu ,\nu}`$ by its cofactor $gg^{\lambda \mu}$ (14.5):

$$
g_{,\nu}=g\,g^{\lambda \mu}g_{\lambda \mu ,\nu}\qquad \text{(14.5)}
$$

• Contracting the first two indices of $`\Gamma^\rho{}_{\nu\rho}`$ causes the $`g_{\lambda \nu ,\rho}`$ and $`-g_{\rho \nu ,\lambda}`$ terms to cancel by symmetry of $g^{\lambda \rho}$, leaving (14.6):

$$
\Gamma ^{\rho}{}_{\nu \rho}=\frac{1}{2}g^{\lambda \rho}g_{\lambda \rho ,\nu}=\frac{1}{2}g^{-1}g_{,\nu}=\frac{1}{2}(\log |{}g|{})_{,\nu}\qquad \text{(14.6)}
$$

Substituting (14.6) into $`\Gamma^\alpha{}_{\mu\alpha,\nu}`$ gives $`\frac{1}{2} (\log \vert{}g\vert{})_{,\mu\nu}`$, which is visibly symmetric in $(\mu, \nu)$ because ordinary partial derivatives commute. (Note: Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) writes $\log g$, though in Lorentzian spacetime $g < 0$, so $\log \vert{}g\vert{}$ or $\log(-g)$ keeps the logarithm real.)

---

