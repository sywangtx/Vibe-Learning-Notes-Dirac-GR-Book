Section 5 is even shorter than Section 4. Here the master finally mentions the Great Man's name. But the section itself only introduces the concept of locally flat Riemann space and the great man assumed that physical universe is of this nature. $ds^2$ is a rehash of section 3. The last sentence points out $g_{\mu\nu} determine both the coordinate system and the curvature of the space. 

---

You're pointing at Dirac's punchline at the end of Section 5:
"With a network of curvilinear coordinates the $`g_{\mu \nu}`$, given as functions of the coordinates, fix all the elements of distance; so they fix the metric. They determine both the coordinate system and the curvature of the space."
That one sentence packs the central headache of GR: $`g_{\mu\nu}(x)`$ mixes coordinate artifacts with genuine geometry, and staring at the components alone won't separate them.

1. Same space, wildly different $`g_{\mu\nu}(x)`$

Take ordinary flat 2D Euclidean space:
• Cartesian $(x, y)$: $`g_{\mu\nu} = \operatorname{diag}(1, 1)`$
• Polar $(r, \theta)$: $`g_{\mu\nu} = \operatorname{diag}(1, r^2)`$
The functions $`g_{\mu\nu}(x)`$ now depend on position, $`\partial_\rho g_{\mu\nu} \neq 0`$, and the Christoffel symbols won't all vanish—yet the curvature is identically zero. Changing $x^\mu \to x^{\mu'}(x)$ transforms $`g_{\mu \nu}`$ by

$$
g_{\mu ^{\prime}\nu ^{\prime}}=g_{\alpha \beta}\,x^{\alpha}{}_{,\mu ^{\prime}}x^{\beta}{}_{,\nu ^{\prime}}
$$

which scrambles the components without bending the space at all.

2. Why "fixes the coordinate system" is slightly loose

Given a space, picking coordinates fixes $`g_{\mu\nu}(x)`$. Going the other way is not one-to-one:
• An isometry (like a translation, rotation, or Lorentz boost) gives a different coordinate net with the exact same functions $`g_{\mu\nu}(x)`$.
• Still, $`g_{\mu\nu}(x)`$ pins down the local grid geometry everywhere—axis lengths ($`\sqrt{|{}g_{\mu \mu}|{}}`$ with no sum) and angles between coordinate lines ($`g_{\mu \nu}`$ for $\mu \neq \nu$, your position-dependent Gram matrix).

3. Why "locally flat" doesn't kill curvature

At a single point $P$, you can always choose coordinates so that

$$
g_{\mu \nu}(P)=\eta _{\mu \nu}\qquad \text{and}\qquad g_{\mu \nu ,\rho}(P)=0
$$

Count the freedom in $x^{\mu'}(x)$ expanded around $P$:
• First derivatives $`x^\alpha{}_{,\mu'}(P)`$: $4 \times 4 = 16$ numbers. The symmetric $`g_{\mu\nu}(P)`$ has $10$ components; the leftover $16 - 10 = 6$ are Lorentz transformations.
• Second derivatives $`x^\alpha{}_{,\mu'\nu'}(P)`$: symmetric in $(\mu', \nu')$, so $4 \times 10 = 40$ numbers. The first derivatives $`g_{\mu\nu,\rho}(P)`$ also have $10 \times 4 = 40$ components—exact match.
• Third derivatives $`x^\alpha{}_{,\mu'\nu'\sigma'}(P)`$: symmetric in 3 lower indices, so $4 \times \binom{4+3-1}{3} = 4 \times 20 = 80$ numbers. Meanwhile $`g_{\mu\nu,\rho\sigma}(P)`$ has $10 \times 10 = 100$ components.
That gap— $100 - 80 = 20$ —is the exact number of independent components of the Riemann tensor $`R_{\mu \nu \rho \sigma}`$ in 4D. First derivatives of $`g_{\mu \nu}`$ can always be gauged away at a point; second derivatives cannot.

4. One tiny caveat on Dirac's embedding remark

Dirac introduces a Riemann space as a 4D surface immersed in a higher-dimensional flat space. That's a great picture, and it's why $`ds^2 = g_{\mu\nu} dx^\mu dx^\nu`$ feels so concrete—but nothing in the index machinery actually needs the ambient space. Everything physical lives inside $`g_{\mu\nu}(x)`$ and its derivatives. 
---

