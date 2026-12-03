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

The determinant $`g = \det(g_{\mu\nu})`$ is always strictly less than zero because the metric tensor of flat spacetime has Lorentzian signature $(+,-,-,-)$, and switching to oblique axes is simply a real linear coordinate transformation that preserves the sign of the determinant.
Dirac packs this into a single crisp sentence in Section 2 by invoking Sylvester's law of inertia (or simply the transformation law of determinants). Here is how it works step by step in index notation:

1. Start with the Standard Minkowski Metric ($`\eta _{\alpha \beta}`$)

In the original rectangular (inertial) coordinates $y^\alpha = (y^0, y^1, y^2, y^3)$, the metric tensor is diagonal:

$$
\eta _{\alpha \beta}=\left(\begin{matrix}1&0&0&0\\\\ 0&-1&0&0\\\\ 0&0&-1&0\\\\ 0&0&0&-1\end{matrix}\right)
$$

Its determinant is immediately:

$$
\det (\eta _{\alpha \beta})=(1)(-1)(-1)(-1)=-1<0
$$

2. Tilt to Oblique Axes via a Linear Transformation

Switching to oblique coordinates $x^{\mu}$ means expressing the old coordinates $y^{\alpha}$ as linear combinations of the new ones:

$$
y^{\alpha}=c_{\;\mu}^{\alpha}x^{\mu}
$$

where $`c^\alpha_{\;\mu} = \frac{\partial y^\alpha}{\partial x^\mu}`$ is a real $4 \times 4$ matrix of constants. For the four oblique axes to be linearly independent (spanning all 4 dimensions without collapsing onto a lower-dimensional hyperplane), this transformation matrix must be invertible, meaning its determinant is non-zero:

$$
J=\det (c_{\;\mu}^{\alpha})\ne 0
$$

3. Compute the Determinant $g$ in Oblique Coordinates

Substituting $`dy^\alpha = c^\alpha_{\;\mu} dx^\mu`$ into the invariant interval $`ds^2 = \eta_{\alpha\beta} dy^\alpha dy^\beta`$ gives the new metric tensor components $`g_{\mu \nu}`$:

$$
g_{\mu \nu}=\eta _{\alpha \beta}c_{\;\mu}^{\alpha}c_{\;\nu}^{\beta}
$$

In matrix notation, this is $G = C^T \eta C$. Taking the determinant of both sides uses the product rule $\det(AB) = \det(A)\det(B)$ and $\det(C^T) = \det(C)$:

$$
g=\det (g_{\mu \nu})=\det (C^{T})\det (\eta )\det (C)=J^{2}\det (\eta )
$$

Since $\det(\eta) = -1$, this simplifies to:

$$
g=-J^{2}
$$

4. Why $g < 0$ Always Holds

• Because $`c_{\;\mu}^{\alpha}`$ are real numbers and the axes are linearly independent, $J$ is a real, non-zero number, so $J^2 > 0$.
• Multiplying by $-1$ forces $g = -J^2 < 0$ for any choice of real oblique axes in 4D spacetime.
• Geometric intuition: No matter how much you tilt or stretch the coordinate axes (as long as they remain independent real axes), you can never turn a timelike direction into three spacelike ones or vice versa—spacetime always retains one positive eigenvalue and three negative eigenvalues, keeping $g$ strictly negative (which also guarantees that $\sqrt{-g}$ is always a real number later on when Dirac defines invariant volume elements!).
Would you like to continue unpacking the rest of Section 2 (such as how Dirac defines the reciprocal/contravariant metric $g^{\mu \nu}$ from $g \neq 0$), or move on to Section 3 (Curvilinear Coordinates)?

---

Expanding the dummy index $\nu = 0, 1, 2, 3$ in equation (2.4) ($`g_{\mu\nu} g^{\nu\rho} = g_\mu^\rho`$) when $\mu = \rho$ reproduces the cofactor expansion of the determinant $g$ along row $\mu$ divided by $g$ itself, which equals $1$ and gives the first line of equation (2.5). [1]
(Note Dirac's signature notation on page 4: instead of writing $`\delta _{\mu}^{\rho}`$ for the Kronecker delta, Dirac writes $`g_{\mu}^{\rho}`$.) [1]

1. Dirac's Setup on Page 4

Right above (2.4), Dirac defines each contravariant component $g^{\mu \nu}$ as: [1]

$$
g^{\mu \nu}=\frac{\text{cofactor}(g_{\mu \nu})}{g}
$$

where $`g = \det(g_{\alpha\beta}) \neq 0`$, and notes that $g^{\mu\nu} = g^{\nu\mu}$ because $`g_{\mu \nu}`$ is symmetric. [1]
Equation (2.4) states: [1]

$$
g_{\mu \nu}g^{\nu \rho}=g_{\mu}^{\rho}\qquad (2.4)
$$

2. Expanding the Four $\nu$ Terms When $\mu = \rho$

Set $\rho = \mu$ (holding $\mu$ fixed as a single row index—no sum over $\mu$). Expanding the repeated dummy index $\nu$ across its four values $0, 1, 2, 3$ gives:

$$
g_{\mu}^{\mu}=g_{\mu 0}g^{0\mu}+g_{\mu 1}g^{1\mu}+g_{\mu 2}g^{2\mu}+g_{\mu 3}g^{3\mu}
$$

Using the symmetry $g^{\nu\mu} = g^{\mu\nu}$ and substituting Dirac's cofactor definition $`g^{\mu\nu} = \frac{\text{cofactor}(g_{\mu\nu})}{g}`$: [1]

$$
g_{\mu}^{\mu}=\frac{1}{g}\Big[g_{\mu 0}\,\text{cofactor}(g_{\mu 0})+g_{\mu 1}\,\text{cofactor}(g_{\mu 1})+g_{\mu 2}\,\text{cofactor}(g_{\mu 2})+g_{\mu 3}\,\text{cofactor}(g_{\mu 3})\Big]
$$

• Concrete example ($\mu = \rho = 0$):

$$
g_{0}^{0}=\frac{1}{g}\Big[g_{00}\,\text{cofactor}(g_{00})+g_{01}\,\text{cofactor}(g_{01})+g_{02}\,\text{cofactor}(g_{02})+g_{03}\,\text{cofactor}(g_{03})\Big]
$$

By Laplace's cofactor expansion rule for determinants, multiplying every entry in row $\mu$ by its own cofactor and summing across all four columns equals the determinant $g$ itself:

$$
g_{\mu}^{\mu}=\frac{g}{g}=1\qquad (\text{for\}\mu =\rho )
$$

3. Why $\mu \neq \rho$ Gives $0$ (Second Line of (2.5))

If instead $\mu \neq \rho$, expanding $\nu = 0, 1, 2, 3$ multiplies the entries of row $\mu$ by the cofactors of a different row $\rho$:

$$
g_{\mu}^{\rho}=\frac{1}{g}\Big[g_{\mu 0}\,\text{cofactor}(g_{\rho 0})+g_{\mu 1}\,\text{cofactor}(g_{\rho 1})+g_{\mu 2}\,\text{cofactor}(g_{\rho 2})+g_{\mu 3}\,\text{cofactor}(g_{\rho 3})\Big]
$$

That bracketed sum is the determinant of a matrix where row $\rho$ has been replaced by a duplicate copy of row $\mu$. Because any determinant with two identical rows vanishes, the numerator is $0$, giving: [1]

$$
\begin{aligned}g_{\mu}^{\rho}&=1\quad \text{for\}\mu =\rho ,\\ &=0\quad \text{for\}\mu \ne \rho .\end{aligned}\qquad (2.5)
$$

Bonus Check: Dirac's Physical Argument for $g < 0$ on Page 4

Notice how cleanly Dirac proves $g < 0$ in the second paragraph of page 4 without even writing out a Jacobian matrix: in orthogonal axes, $g = (1)(-1)(-1)(-1) = -1$. Because you can tilt orthogonal axes into oblique axes continuously without the axes ever becoming linearly dependent ($g = 0$), $g$ varies continuously and can never cross zero—so it must remain strictly negative ($g < 0$). [1]




