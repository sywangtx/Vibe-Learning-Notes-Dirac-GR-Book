In Section 11, Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) extracts the Riemann curvature tensor $`R^\beta{}_{\nu\rho\sigma}`$ from a single question: what happens when you take two covariant derivatives in different orders? [1]

1. Scalars Commute, Vectors Do Not

For a scalar field $S$, $`S_{:\mu} = S_{,\mu}`$ is a covariant vector, so applying (10.1) gives (11.1): [1]

$$
S_{:\mu :\nu}=S_{,\mu \nu}-\Gamma ^{\alpha}{}_{\mu \nu}S_{,\alpha}\qquad \text{(11.1)}
$$

Because both $`S_{,\mu \nu}`$ and $`\Gamma^\alpha{}_{\mu\nu}`$ are symmetric in $(\mu, \nu)$, $`S_{:\mu:\nu} = S_{:\nu:\mu}`$ —second covariant derivatives of a scalar always commute. [1]
For a covariant vector $`A_{\nu}`$, apply (10.3) to the rank-2 tensor $`T_{\nu\rho} = A_{\nu:\rho}`$: [1]

$$
A_{\nu :\rho :\sigma}=(A_{\nu :\rho})_{,\sigma}-\Gamma ^{\alpha}{}_{\nu \sigma}A_{\alpha :\rho}-\Gamma ^{\alpha}{}_{\rho \sigma}A_{\nu :\alpha}
$$

Expand each covariant derivative using (10.1): [1]

$$
A_{\nu :\rho :\sigma}=A_{\nu ,\rho \sigma}-\Gamma ^{\beta}{}_{\nu \rho ,\sigma}A_{\beta}-\Gamma ^{\beta}{}_{\nu \rho}A_{\beta ,\sigma}-\Gamma ^{\alpha}{}_{\nu \sigma}(A_{\alpha ,\rho}-\Gamma ^{\beta}{}_{\alpha \rho}A_{\beta})-\Gamma ^{\alpha}{}_{\rho \sigma}(A_{\nu ,\alpha}-\Gamma ^{\beta}{}_{\nu \alpha}A_{\beta})
$$

Now subtract the same expression with $\rho$ and $\sigma$ interchanged ($``A_{\nu:\rho:\sigma} - A_{\nu:\sigma:\rho}``$): [1]
• $`A_{\nu ,\rho \sigma}`$ cancels because ordinary partial derivatives commute.
• $`-\Gamma^\alpha{}_{\rho\sigma} A_{\nu:\alpha}`$ cancels because $`\Gamma^\alpha{}_{\rho\sigma}`$ is symmetric in $(\rho, \sigma)$.
• First-derivative terms $`-\Gamma^\beta{}_{\nu\rho} A_{\beta,\sigma} - \Gamma^\alpha{}_{\nu\sigma} A_{\alpha,\rho}`$ are symmetric under $\rho \leftrightarrow \sigma$ (after relabeling dummy indices $\alpha \leftrightarrow \beta$) and cancel completely. [1]
Only the terms proportional to $`A_{\beta}`$ survive, giving the Ricci identity (11.2): [1]

$$
A_{\nu :\rho :\sigma}-A_{\nu :\sigma :\rho}=A_{\beta}R^{\beta}{}_{\nu \rho \sigma}\qquad \text{(11.2)}
$$

where the Riemann–Christoffel (curvature) tensor is defined as (11.3): [1]

$$
R^{\beta}{}_{\nu \rho \sigma}=\Gamma ^{\beta}{}_{\nu \sigma ,\rho}-\Gamma ^{\beta}{}_{\nu \rho ,\sigma}+\Gamma ^{\alpha}{}_{\nu \sigma}\Gamma ^{\beta}{}_{\alpha \rho}-\Gamma ^{\alpha}{}_{\nu \rho}\Gamma ^{\beta}{}_{\alpha \sigma}\qquad \text{(11.3)}
$$

2. Why $`R^\beta{}_{\nu\rho\sigma}`$ Is the True Test of Curvature

• Tensor status via Quotient Theorem: The left-hand side of (11.2) is the difference of two rank-3 tensors, so it is a tensor. Because (11.2) holds for any vector field $`A_{\beta}`$, the Quotient Theorem proves $`R^\beta{}_{\nu\rho\sigma}`$ is a true rank-4 tensor—even though it is built entirely out of the nontensor $`\Gamma^\beta{}_{\nu\sigma}`$ and its derivatives. [1]
• Coordinate-independent flatness test: In flat spacetime with Cartesian coordinates, $`\Gamma^\beta{}_{\nu\sigma} = 0`$, so $`R^\beta{}_{\nu\rho\sigma} = 0`$. Because $`R^\beta{}_{\nu\rho\sigma}`$ is a tensor, if it vanishes in one coordinate system, it vanishes in every coordinate system. Conversely, if $`R^\beta{}_{\nu\rho\sigma} \neq 0`$, no coordinate transformation can ever flatten the metric globally. [1]
• Connection to parallel transport: Subtracting $`A_{\nu :\rho :\sigma}`$ and $`A_{\nu :\sigma :\rho}`$ measures the infinitesimal rotation $`A_{\nu}`$ picks up when parallel-displaced around an infinitesimal closed loop spanned by $dx^{\rho}$ and $dx^{\sigma}$ (just like the spherical triangle in Section 6). [1]

3. Lowering the Index & Symmetries (256 $\rightarrow$ 20 Components)

In 4 dimensions, $`R^\beta{}_{\nu\rho\sigma}`$ has $4^4 = 256$ components. Lowering the first index via $`R_{\mu\nu\rho\sigma} = g_{\mu\beta} R^\beta{}_{\nu\rho\sigma}`$ and expanding with (7.5)–(7.6) gives the fully covariant form (11.6): [1]

$$
R_{\mu \nu \rho \sigma}=\frac{1}{2}(g_{\mu \sigma ,\nu \rho}-g_{\nu \sigma ,\mu \rho}-g_{\mu \rho ,\nu \sigma}+g_{\nu \rho ,\mu \sigma})+\Gamma _{\beta \mu \sigma}\Gamma ^{\beta}{}_{\nu \rho}-\Gamma _{\beta \mu \rho}\Gamma ^{\beta}{}_{\nu \sigma}\qquad \text{(11.6)}
$$

From (11.3) and (11.6), Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) reads off four algebraic symmetries: [1]
1. Antisymmetric in the last pair (11.4): $`R_{\mu\nu\rho\sigma} = -R_{\mu\nu\sigma\rho}`$
2. Antisymmetric in the first pair (11.7): $`R_{\mu\nu\rho\sigma} = -R_{\nu\mu\rho\sigma}`$
3. Pair-exchange symmetry (11.8): $`R_{\mu\nu\rho\sigma} = R_{\rho\sigma\mu\nu}`$
4. First Bianchi (cyclic) identity (11.5): $`R_{\mu\nu\rho\sigma} + R_{\mu\rho\sigma\nu} + R_{\mu\sigma\nu\rho} = 0`$ [1]
These symmetries slash the $256$ components down to just $20$ independent components in 4D—matching the exact $100 - 80 = 20$ second derivatives of $`g_{\mu \nu}`$ that cannot be gauged away at a point in Section 5. [1]

Watch Out for Sign Conventions!

Compare Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist)'s (11.3) carefully if you cross-check with modern textbooks (like Misner–Thorne–Wheeler, Carroll, or Tong):
• Dirac defines $`A_{\nu:\rho:\sigma} - A_{\nu:\sigma:\rho} = +A_\beta R^\beta{}_{\nu\rho\sigma}`$, which puts $`\Gamma^\beta{}_{\nu\sigma,\rho} - \Gamma^\beta{}_{\nu\rho,\sigma}`$ first.
• Many modern books define the commutator with the opposite index order ($``[\nabla_\rho, \nabla_\sigma] A_\nu = -R^\beta{}_{\nu\rho\sigma} A_\beta``$), flipping the overall sign of $`R^\beta{}_{\nu\rho\sigma}`$. Always keep track of which convention a formula uses before contracting into the Ricci tensor $`R_{\mu \nu}`$. [1]

---

