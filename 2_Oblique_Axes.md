In Section 2 (Oblique Axes) on page 3, Dirac introduces $`g_{\mu \nu}`$ (the metric tensor) by keeping spacetime completely flat, but letting you tilt your coordinate grid so the axes are no longer perpendicular.

1. How Tilting Axes Creates Cross-Terms ($`g_{\mu\nu}\,dx^\mu dx^\nu`$)

In Section 1, your coordinate axes were orthogonal (perpendicular), so the invariant 4D interval in (1.1) had only squared terms and no cross-terms like $dx^{0}dx^{1}$:

$$
ds^{2}=(dx^{0})^{2}-(dx^{1})^{2}-(dx^{2})^{2}-(dx^{3})^{2}
$$

Now suppose you switch to oblique rectilinear axes—straight lines that meet at arbitrary angles instead of $90^{\circ}$. Because the axes are still straight lines, each old coordinate displacement $`dx_{\text{old}}^{\alpha}`$ is simply a linear combination of the new oblique displacements $`dx_{\text{new}}^{\mu}`$:

$$
dx_{\text{old}}^{\alpha}=C_{\ \mu}^{\alpha}\,dx_{\text{new}}^{\mu}
$$

where $`C_{\ \mu}^{\alpha}`$ is just a matrix of constant numbers describing how much the axes are tilted.
When you plug those linear combinations into (1.1) and square them, you no longer just get $(dx^0)^2, (dx^1)^2, \dots$ —you get all possible cross-products like $dx^{0}dx^{1}$, $dx^{1}dx^{2}$, and so on. Dirac collects all the resulting constant coefficients in front of every pair $dx^{\mu}dx^{\nu}$ and calls them $`g_{\mu \nu}`$:

$$
ds^{2}=g_{\mu \nu}\,dx^{\mu}dx^{\nu}\qquad (2.1)
$$

(Remember: with double Einstein summation over $\mu = 0,1,2,3$ and $\nu = 0,1,2,3$, this single compact expression stands for a sum of 16 terms.)

2. Why $`g_{\mu\nu} = g_{\nu\mu}`$ (And Why There Are 10 Independent Numbers)

Notice that in the double sum $`g_{\mu\nu}\,dx^\mu dx^\nu`$, the product $dx^{1}dx^{2}$ appears twice:

$$
g_{12}\,dx^{1}dx^{2}+g_{21}\,dx^{2}dx^{1}=(g_{12}+g_{21})\,dx^{1}dx^{2}
$$

Because ordinary numbers commute ($dx^1 dx^2 = dx^2 dx^1$), only the sum $`g_{12} + g_{21}`$ ever enters the distance formula—any antisymmetric difference $`(g_{12} - g_{21})`$ cancels out completely. So by convention, we split the coefficient evenly and set $`g_{\mu\nu} = g_{\nu\mu}`$.
• Counting the 10 components: A symmetric $4 \times 4$ matrix has 4 diagonal entries ($`g_{00}, g_{11}, g_{22}, g_{33}`$) plus 6 off-diagonal pairs ($`g_{01}=g_{10}`$, $`g_{02}=g_{20}`$, $`g_{03}=g_{30}`$, $`g_{12}=g_{21}`$, $`g_{13}=g_{31}`$, $`g_{23}=g_{32}`$), giving $4 + 6 = \mathbf{10}$ independent numbers.
• Stop and smell the roses: In flat special relativity, those 10 numbers $`g_{\mu \nu}`$ are constants everywhere in spacetime. Later, when Dirac curves the axes in Section 3, those exact same 10 numbers become functions of position $`g_{\mu\nu}(x)`$ —and become Einstein's gravitational field potentials!

3. Dirac's Clever $\lambda$-Trick at the Bottom of Page 3

Once Dirac knows that $`g_{\mu\nu}\,A^\mu A^\nu`$ is the invariant squared length of a single vector $A^{\mu}$, he wants to prove that $`g_{\mu\nu}\,A^\mu B^\nu`$ is the invariant dot product of two different vectors $A^{\mu}$ and $B^{\mu}$. Instead of doing messy coordinate-transformation algebra, he uses a classic algebraic trick:
1. Form a combined vector: For any ordinary number $\lambda$, the combination $A^\mu + \lambda B^\mu$ is also a valid contravariant vector, so its squared length must be invariant.
2. Expand the quadratic form: Multiply out $`g_{\mu\nu}(A^\mu + \lambda B^\mu)(A^\nu + \lambda B^\nu)`$ term by term:

$$
g_{\mu \nu}A^{\mu}A^{\nu}+\lambda \big(g_{\mu \nu}A^{\mu}B^{\nu}+g_{\mu \nu}B^{\mu}A^{\nu}\big)+\lambda ^{2}g_{\mu \nu}B^{\mu}B^{\nu}
$$

3. Simplify the middle term using symmetry: In the second term inside the parentheses, $`g_{\mu\nu}B^\mu A^\nu`$, relabel the dummy indices $\mu \leftrightarrow \nu$ (so it becomes $`g_{\nu\mu}B^\nu A^\mu`$) and use $`g_{\nu\mu} = g_{\mu\nu}`$. Both terms inside the parentheses become identical:

$$
g_{\mu \nu}A^{\mu}B^{\nu}+g_{\mu \nu}A^{\mu}B^{\nu}=2\,g_{\mu \nu}A^{\mu}B^{\nu}
$$

4. Match powers of $\lambda$: Because this whole polynomial in $\lambda$ gives the exact same invariant value for every choice of $\lambda$ (whether $\lambda = 0, 1, 2, \dots$), each coefficient must separately be an invariant—proving immediately that $`g_{\mu\nu}A^\mu B^\nu`$ is invariant!
Whenever you scan and upload the next pages (the rest of Section 2 and Section 3: Curvilinear Coordinates), we can unpack:
• How $`g_{\mu \nu}`$ is used to lower indices in general axes ($`A_\mu = g_{\mu\nu}A^\nu`$) and how its inverse $g^{\mu \nu}$ raises them back up
• How Dirac transitions from straight oblique axes to curved coordinates in Section 3

---

