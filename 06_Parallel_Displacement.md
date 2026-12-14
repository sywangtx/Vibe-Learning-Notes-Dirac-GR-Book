The master switches to derivation heavy approach in Sec 6 - I get that he defines space time as a 4-d surface in a flat N-dimensional space and am good till equation (6.4). I get the physical intuition of a flat higher dimensional space to embed the 4-d space time surface, but can you explain the physical intuition of why 'parallel displacement' is necessary on the space time surface?

---

Parallel displacement is needed because calculus requires subtracting vectors at different points, and on a curved surface those vectors do not live in the same vector space. [1]

1. Why ordinary differentiation breaks

In flat space with rectilinear axes, a vector $A^{\mu}$ at $P$ and a vector $A^{\mu}$ at $P^{\prime}$ live in the same flat space, so "constant vector" just means constant components. [1]
On a curved surface (think of a 2D sphere in 3D space), a tangent vector at the equator and a tangent vector at the north pole sit in different tangent planes. Comparing $A^\mu(x + dx)$ with $A^\mu(x)$ by raw subtraction mixes two separate things: [1]
• Genuine change in the physical vector.
• Tilting of the surface and coordinate net between $x$ and $x + dx$.
Parallel displacement gives you a reference copy of $A^\mu(x)$ brought over to $x + dx$ so you finally have two vectors in the same tangent space to compare. [1]

2. Why Dirac slides in flat $N$-space, then projects

Right after (6.4), Dirac does the cleanest possible trick: [1]
1. In the ambient flat $N$-space, shifting $A^{n}$ from $x$ to $x + dx$ with constant components really is parallel transport.
2. Because the 4D surface bends away, that shifted arrow pokes slightly out of the surface.
3. A creature confined to spacetime cannot see the normal piece $`A_{\mathrm{nor}}^{n}`$, so Dirac throws it away in (6.5) and keeps only the shadow $`A_{\mathrm{tan}}^{n}`$ lying in the new tangent space. [1]
That "move without turning, then drop the piece sticking out of the surface" is the whole geometric meaning of parallel displacement. A bug walking on a sphere tries to keep its spear pointed straight ahead—it cannot stop the spear from pitching to stay tangent to the sphere, so it only refuses to turn it left or right within the surface.

3. What physics actually needs this for

• Straightest possible motion (Section 8): Without a rule for carrying a vector forward without turning it, you cannot say what "keep your 4-velocity $u^{\mu}$ pointing in the same direction" means. Free fall—replacing Newton's first law—is literally parallel-transporting $u^{\mu}$ along itself. [1]
• Field equations and conservation laws: Taking derivatives of vector and tensor fields (like $T^{\mu \nu}$) only makes coordinate-independent sense once you subtract the parallel-displaced value instead of the raw value.
• Detecting real gravity vs. fake coordinate bending: In flat space with polar coordinates, moving a vector around a closed loop brings it back unchanged. On a curved spacetime, the surface tilts differently along different routes, so loop transport rotates the vector—and that mismatch is curvature, independent of the ambient $N$-space Dirac used as scaffolding. [1]

4. One quiet reassurance about the embedding

The ambient $N$-space is only training wheels. By (7.7), every $y^{n}$ disappears into $`\Gamma _{\mu \nu \sigma}`$, built solely from $`g_{\mu \nu}`$ and its first derivatives. Two observers living inside the surface never need to know what $N$ is—or whether the ambient space exists at all. [1]

---

1. From (6.5) to (6.7): why $`K_{\nu}`$ pops out with a lower index

At $x$, the ambient vector is $`A^n = A^\mu y^n{}_{,\mu}(x)`$ from (6.4). Slide $A^{n}$ to $x + dx$ without changing its ambient components, then split it in (6.5):

$$
A^{n}=A_{\mathrm{tan}}^{n}+A_{\mathrm{nor}}^{n}=K^{\mu}y^{n}{}_{,\mu}(x+dx)+A_{\mathrm{nor}}^{n}
$$

You want the surface components $K^{\mu}$ at $x + dx$, not $`A_{\mathrm{nor}}^{n}`$. Projecting onto the new tangent basis $`y_{n,\nu}(x + dx)`$ kills $`A_{\mathrm{nor}}^{n}`$ because $`A^n_{\mathrm{nor}} y_{n,\nu}(x + dx) = 0`$:

$$
A^{n}y_{n,\nu}(x+dx)=K^{\mu}\,y^{n}{}_{,\mu}(x+dx)\,y_{n,\nu}(x+dx)
$$

By (6.3), $`y^n{}_{,\mu} y_{n,\nu} = g_{\mu\nu}`$ —your position-dependent Gram matrix—evaluated at $x + dx$:

$$
K^{\mu}g_{\mu \nu}(x+dx)=K_{\nu}(x+dx)
$$

That is why the lower index appears automatically: dotting with a basis vector is index lowering. Solving directly for $K^{\mu}$ would require multiplying by the inverse Gram matrix $g^{\mu\nu}(x + dx)$, which Dirac skips for now.
Now expand $`y_{n,\nu}(x + dx)`$ to first order in $dx^{\sigma}$ and substitute $`A^n = A^\mu y^n{}_{,\mu}(x)`$:

$$
K_{\nu}(x+dx)=A^{\mu}y^{n}{}_{,\mu}(x)\bigl[y_{n,\nu}(x)+y_{n,\nu ,\sigma}(x)\,dx^{\sigma}\bigr]
$$

Split the two terms:
1. $`A^\mu y^n{}_{,\mu}(x)\, y_{n,\nu}(x) = A^\mu g_{\mu\nu}(x) = A_\nu(x)`$.
2. The leftover piece is the parallel-transport change $`dA_\nu \equiv K_\nu(x + dx) - A_\nu(x)`$:

$$
dA_{\nu}=A^{\mu}y^{n}{}_{,\mu}\,y_{n,\nu ,\sigma}\,dx^{\sigma}\qquad \text{(6.7)}
$$

Notice what $`y^n{}_{,\mu} y_{n,\nu,\sigma}`$ measures: how the $\nu$-th tangent vector bends as you step along $x^{\sigma}$, projected back onto the $\mu$-th tangent direction. Anything bending out of the surface is orthogonal to $`y^n{}_{,\mu}`$ and vanishes.

2. Why $`dA_{\nu}`$ in (7.10) and $dB^{\nu}$ in (7.11) have opposite signs

From (7.4)–(7.5), $`\Gamma_{\mu\nu\sigma} = y^n{}_{,\mu} y_{n,\nu,\sigma}`$, so (6.7) becomes (7.7):

$$
dA_{\nu}=A^{\mu}\Gamma _{\mu \nu \sigma}\,dx^{\sigma}
$$

Rewrite $`A^\mu = g^{\mu\alpha} A_\alpha`$ and raise the first index of $\Gamma$:

$$
dA_{\nu}=\bigl(g^{\mu \alpha}\Gamma _{\mu \nu \sigma}\bigr)A_{\alpha}\,dx^{\sigma}=\Gamma ^{\alpha}{}_{\nu \sigma}A_{\alpha}\,dx^{\sigma}\qquad \text{(7.10)}
$$

Now take any second vector $B^{\nu}$ parallel-displaced along the same step $dx^{\sigma}$. Because projection preserves inner products to first order, $`d(A_\nu B^\nu) = 0`$:

$$
A_{\nu}\,dB^{\nu}+B^{\nu}\,dA_{\nu}=0\implies A_{\nu}\,dB^{\nu}=-B^{\nu}\Gamma ^{\alpha}{}_{\nu \sigma}A_{\alpha}\,dx^{\sigma}
$$

Relabel dummy indices on the right ($`\nu \leftrightarrow \alpha`$) so $`A_{\nu}`$ factors out cleanly:

$$
A_{\nu}\,dB^{\nu}=-B^{\alpha}\Gamma ^{\nu}{}_{\alpha \sigma}A_{\nu}\,dx^{\sigma}
$$

By the Quotient Theorem logic (arbitrary $`A_{\nu}`$), strip $`A_{\nu}`$:

$$
dB^{\nu}=-\Gamma ^{\nu}{}_{\alpha \sigma}B^{\alpha}\,dx^{\sigma}\qquad \text{(7.11)}
$$

The intuition is bookkeeping, not mystery:
• $B^{\nu}$ expands in basis vectors $`\mathbf{e}_{\nu}`$, while $`A_\nu = \mathbf{A} \cdot \mathbf{e}_\nu`$ tracks projections onto $`\mathbf{e}_{\nu}`$.
• If $`\mathbf{e}_{\nu}`$ tilts toward a fixed geometric vector, the projection $`A_{\nu}`$ grows ($`+`$), so the contravariant coordinate $B^{\nu}$ must shrink ($`-`$) to keep $`B^\nu \mathbf{e}_\nu`$ pointing the same way.
• Later, when you form covariant derivatives, those same signs flip again because you compute $\text{(field at} x+dx) - (\text{parallel-displaced value})$: $`A_{\nu;\sigma} = A_{\nu,\sigma} - \Gamma^\alpha{}_{\nu\sigma} A_\alpha`$ and $`B^\nu{}_{;\sigma} = B^\nu{}_{,\sigma} + \Gamma^\nu{}_{\alpha\sigma} B^\alpha`$.

3. Closed loop on a unit sphere: path dependence by hand

Take a unit 2-sphere with $(\theta, \phi)$ = (colatitude from North Pole, longitude), where $ds^2 = d\theta^2 + \sin^2\theta\, d\phi^2$. Start at $P = (\frac{\pi}{2}, 0)$ on the equator with a unit tangent vector $\mathbf{V}$ pointing due south (along $`+\^{\mathbf{e}}_{\theta}`$).
Each leg is a great circle, so parallel transport simply keeps constant length and constant angle to the path:
1. $P(\frac{\pi}{2}, 0) \to Q(\frac{\pi}{2}, \frac{\pi}{2})$ along the equator (red): $\mathbf{V}$ starts at $90^{\circ}$ to the equator (due south), so it stays due south all the way to $Q$.
2. $Q(\frac{\pi}{2}, \frac{\pi}{2}) \to N$ up the $\phi = \frac{\pi}{2}$ meridian (green): $\mathbf{V}$ points backward along that meridian ($180^{\circ}$ to motion). Keeping that angle brings it to $N$ pointing along $-\^{\mathbf{y}}$.
3. $N \to P(\frac{\pi}{2}, 0)$ down the $\phi = 0$ meridian (purple): At $N$, the new path leaves along $+\^{\mathbf{x}}$, which is $90^{\circ}$ from $\mathbf{V} = -\hat{\mathbf{y}}$. Keeping that $90^{\circ}$ angle lands back at $P$ pointing due west ($`-\^{\mathbf{y}}`$), not due south ($`-\^{\mathbf{z}}`$).
That $90^\circ = \frac{\pi}{2}$ rotation equals the spherical triangle's area (on a sphere of radius $R$, area $/R^{2}$). Check it against (7.11) too: for $ds^2 = d\theta^2 + \sin^2\theta\, d\phi^2$, the nonzero symbols are $`\Gamma^\theta{}_{\phi\phi} = -\sin\theta\cos\theta`$ and $`\Gamma^\phi{}_{\theta\phi} = \cot\theta`$. Along the equator ($\theta = \frac{\pi}{2}$, $d\theta = 0$), both $\cos\frac{\pi}{2} = 0$ and $\cot\frac{\pi}{2} = 0$, so $dV^\theta = dV^\phi = 0$ —confirming algebraically why the red arrows never turn.
Comparing two routes from $P$ to $N$ makes path dependence immediate: going straight up $\phi = 0$ arrives pointing along $-\^{\mathbf{x}}$, whereas going $P \to Q \to N$ arrives pointing along $-\^{\mathbf{y}}$.

