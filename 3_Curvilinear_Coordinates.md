is the 'quantity' Q just an arbitrary function with the 4 dimensions of space time as variables?

---

Yes— $Q$ is simply an arbitrary smooth function of the four spacetime coordinates $x^\mu = (x^0, x^1, x^2, x^3)$, which may either be a single scalar field or one individual component of a vector or tensor field (such as $A^\alpha(x^0, x^1, x^2, x^3)$ or $`g_{\alpha\beta}(x^0, x^1, x^2, x^3)`$). 

Why Dirac Introduces $Q$ So Broadly on Page 5

• A single mathematical object at every spacetime point: In Section 3, Dirac transitions from flat spacetime with global straight axes to curved or general curvilinear coordinates, where the coordinate grid can bend and stretch from point to point. A "field quantity" is simply something that takes a definite value at each point $(x^0, x^1, x^2, x^3)$. 
• Scalar or single tensor component: Dirac specifically notes "such a quantity $Q$ (or one of its components if it has several)". For example:
	• If $Q$ is a scalar field (like temperature or a scalar potential $`\phi(x)`$), $Q$ itself is the whole quantity.
	• If you have a vector field $A^\nu(x)$, then $Q$ stands for just one chosen component—say $A^0(x^0, x^1, x^2, x^3)$ —treated purely as an ordinary real-valued function of four variables so you can take its partial derivative. 
• Introducing the comma notation ($`Q_{,\mu}`$): Because $Q$ is a function of the four coordinates $(x^0, x^1, x^2, x^3)$, we can take its partial derivative with respect to any one coordinate $x^{\mu}$:

$$
Q_{,\mu}\equiv \frac{\partial Q}{\partial x^{\mu}}
$$

If $Q$ is already a tensor component with indices, say $A^{\nu}$, then $`Q_{,\mu}`$ becomes $`A^\nu_{,\mu} \equiv \frac{\partial A^\nu}{\partial x^\mu}`$. 

The Crucial Caveat Dirac Sets Up Next

Notice why Dirac is careful to say "or one of its components" rather than calling $`Q_{,\mu}`$ a tensor right away: while $`Q_{,\mu}`$ is always a valid partial derivative of a function of four variables, when $Q$ is a component of a vector or tensor ($`A_{,\mu}^{\nu}`$), the ordinary partial derivative $`A_{,\mu}^{\nu}`$ does not transform like a tensor in curvilinear coordinates—which is the exact problem that forces Dirac to invent the covariant derivative ($`A_{\,;\mu}^{\nu}`$) and Christoffel symbols in the very next section!
Would you like to upload the scan of pages 6–7 to see how Dirac tests the transformation law of $`Q_{,\mu}`$ and $`A_{,\mu}^{\nu}`$, or unpack any remaining detail from page 5 first?

---

go on to pages 6-7. They get pretty involved. I am taking it as indices without the primes are flat oblique space and curvy space with primes. Correct?

---

Not quite—both unprimed ($x^{\mu}$) and primed ($x^{\mu ^{\prime}}$) coordinates represent arbitrary curvilinear coordinate systems covering the exact same underlying space.
Dirac is not comparing a flat space to a curved space here. Instead, he is taking a single space (which already has curvilinear coordinates $x^{\mu}$, where $`g_{\mu \nu}`$ varies from point to point) and switching to a second, completely arbitrary curvilinear coordinate grid $x^{\mu ^{\prime}}$ (for instance, switching from spherical coordinates to cylindrical coordinates, or from one warped grid to another).

Why Dirac Puts the Prime on the Index ($x^{\mu ^{\prime}}$)

Normally, authors write $x^{\prime \mu}$ for new coordinates. Dirac attaches the prime to the Greek index itself ($x^{\mu ^{\prime}}$) so that his comma-derivative notation stays visually self-balancing:

$$
x_{,\nu}^{\mu ^{\prime}}\equiv \frac{\partial x^{\mu ^{\prime}}}{\partial x^{\nu}}\qquad \text{and}\qquad x_{,\mu ^{\prime}}^{\lambda}\equiv \frac{\partial x^{\lambda}}{\partial x^{\mu ^{\prime}}}
$$

Notice how cleanly the indices line up: an upstairs primed index $\mu ^{\prime}$ on top of the derivative corresponds to $\mu ^{\prime}$ upstairs on the right, and a downstairs unprimed index $\nu$ in the denominator corresponds to $,\nu$ downstairs on the right.

Step-by-Step Roadmap of Pages 6–7

Because Dirac compresses almost all of tensor transformation theory into these two pages, it helps to group equations (3.1)–(3.7) into four logical steps:

1. Contravariant Vectors: Equations (3.1)–(3.3)

• Chain rule (3.1): Moving from $x^{\mu}$ to a neighboring point $x^\mu + \delta x^\mu$ changes any smooth function $Q$ by $`\delta Q = Q_{,\mu}\,\delta x^\mu`$.
• Prototype contravariant vector (3.2): Applying (3.1) to the new coordinates $x^{\mu'}(x^0, x^1, x^2, x^3)$ gives $`\delta x^{\mu'} = x^{\mu'}_{,\nu}\,\delta x^\nu`$. Any 4-component object $A^{\nu}$ that transforms the same way as a coordinate displacement $\delta x^\nu$ is defined as a contravariant vector:

$$
A^{\mu ^{\prime}}=x_{,\nu}^{\mu ^{\prime}}\,A^{\nu}\qquad (3.2)
$$

• Reverse transformation (3.3): Swapping primed and unprimed labels gives the inverse rule:

$$
A^{\lambda}=x_{,\mu ^{\prime}}^{\lambda}\,A^{\mu ^{\prime}}\qquad (3.3)
$$

2. Consistency Check via the Chain Rule: Equation (3.4)

If you differentiate the old coordinates with respect to the new ones, and then back to the old ones, the multivariable chain rule gives:

$$
\frac{\partial x^{\lambda}}{\partial x^{\alpha ^{\prime}}}\frac{\partial x^{\alpha ^{\prime}}}{\partial x^{\nu}}=\frac{\partial x^{\lambda}}{\partial x^{\nu}}=g_{\nu}^{\lambda}\quad \implies \quad x_{,\alpha ^{\prime}}^{\lambda}\,x_{,\nu}^{\alpha ^{\prime}}=g_{\nu}^{\lambda}\qquad (3.4)
$$

Plugging (3.2) into (3.3) uses (3.4) to recover $`g^\lambda_\nu A^\nu = A^\lambda`$, proving the forward and backward transformations are exact inverses.

3. Covariant Vectors & General Tensors: Equations (3.5)–(3.6)

• Covariant vector rule (3.5): Requiring the scalar product $`A^{\mu'} B_{\mu'} = A^\lambda B_\lambda`$ to be invariant forces downstairs indices to transform with the inverse Jacobian matrix:

$$
B_{\mu ^{\prime}}=x_{,\mu ^{\prime}}^{\lambda}\,B_{\lambda}\qquad (3.5)
$$

• Master tensor definition (3.6): Any multi-index object is a tensor if every upstairs index transforms with $`x_{,\text{old}}^{\text{new}}`$ (like (3.2)) and every downstairs index transforms with $`x_{,\text{new}}^{\text{old}}`$ (like (3.5)):

$$
T_{\gamma ^{\prime}}^{\alpha ^{\prime}\beta ^{\prime}}=x_{,\lambda}^{\alpha ^{\prime}}\,x_{,\mu}^{\beta ^{\prime}}\,x_{,\gamma ^{\prime}}^{\nu}\,T_{\nu}^{\lambda \mu}\qquad (3.6)
$$

4. Two Crucial Payoffs at the Bottom of Page 7: Equation (3.7)

• $`g_{\mu \nu}`$ is a true tensor (3.7): Because $`g_{\alpha'\beta'} A^{\alpha'} B^{\beta'} = g_{\mu\nu} A^\mu B^\nu`$ holds for all vectors, $`g_{\alpha'\beta'} = g_{\mu\nu}\,x^\mu_{,\alpha'}\,x^\nu_{,\beta'}`$. Even though $`g_{\mu \nu}`$ now varies from point to point, it transforms according to the exact tensor law (3.6).
• Gradient of a scalar is a covariant vector: For a single scalar field $S(x)$, the chain rule gives $`S_{,\lambda'} = \frac{\partial S}{\partial x^{\lambda'}} = \frac{\partial S}{\partial x^\mu}\frac{\partial x^\mu}{\partial x^{\lambda'}} = S_{,\mu}\,x^\mu_{,\lambda'}`$. Because this matches (3.5) with no extra terms, $`S_{,\mu}`$ is automatically a covariant vector—setting up the big surprise on the next page when Dirac differentiates a vector instead of a scalar!
Would you like to unpack one of the specific derivations on page 7 in more explicit step-by-step algebra (such as how (3.5) or (3.7) falls out from equating coefficients), or are you ready to upload pages 8–9 to see what happens when we differentiate a vector?

---

the master waited until equation (3.6) to finally define a tensor; and casually proved that the derivative of a scalar field is a covariant vector. Could he have defined a tensor earlier?

---

Yes, Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) could have defined tensors earlier—in fact, he already wrote down the linear transformation rules in Section 1 and Section 2—but he deliberately waited until curvilinear coordinates (Section 3) so that the definition would survive the leap from flat spacetime to curved spacetime without needing to be rewritten.
This is one of the best examples of Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist)'s surgical economy as an author. Here is why he held off until equation (3.6):

1. In Sections 1 & 2, Only Linear Transformations Existed

• Section 1 (Special Relativity): Coordinate changes were restricted to global Lorentz transformations ($``x'^\mu = a^\mu_\nu x^\nu``$) with constant coefficients $`a_{\nu}^{\mu}`$.
• Section 2 (Oblique Axes): Coordinate changes were restricted to global linear (affine) transformations ($``y^\alpha = c^\alpha_\mu x^\mu``$) with constant coefficients $`c_{\mu}^{\alpha}`$.
• If Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) had defined a tensor back in Section 1 or 2 using constant transformation matrices $`c_{\mu}^{\alpha}`$, that definition would have broken immediately on page 6 the moment he introduced arbitrary curvilinear coordinates $x^{\mu'}(x^0, x^1, x^2, x^3)$.

2. Why Curvilinear Coordinates Force Partial Derivatives ($``x_{,\nu}^{\mu ^{\prime}}``$)

In general curvilinear coordinates, the transformation between $x^{\mu}$ and $x^{\mu ^{\prime}}$ is nonlinear, so there is no global matrix relating coordinates themselves—only a local linear relationship between infinitesimal displacements $\delta x^\mu$ and $\delta x^{\mu'}$ at each point:

$$
\delta x^{\mu ^{\prime}}=x_{,\nu}^{\mu ^{\prime}}\,\delta x^{\nu}
$$

By waiting until Section 3 to introduce the Jacobian partial derivatives $`x^{\mu'}_{,\nu} \equiv \frac{\partial x^{\mu'}}{\partial x^\nu}`$ and their inverses $`x^\lambda_{,\mu'} \equiv \frac{\partial x^\lambda}{\partial x^{\mu'}}`$, Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) gives one single, permanent definition in (3.6) that covers flat Lorentz frames, oblique axes, accelerating frames, and full curved Riemannian spacetime all at once. (Notice that when the transformation happens to be linear, $`x_{,\nu}^{\mu ^{\prime}}`$ automatically reduces to the constant matrix $`c_{\nu}^{\mu ^{\prime}}`$ of Section 2!)

3. Why He Casually Proved $`S_{,\mu}`$ is a Covariant Vector Right After (3.7)

That casual four-line proof at the bottom of page 7 is actually a deliberate narrative trap—or setup—for Section 4:
1. First, he shows how effortless differentiation is for a scalar field $S$: the ordinary partial derivative $`S_{,\mu}`$ transforms cleanly via the chain rule $`S_{,\lambda'} = S_{,\mu} x^\mu_{,\lambda'}`$, so $`S_{,\mu}`$ is already a bona fide covariant vector.
2. Naturally, the reader thinks: "Great, differentiating a tensor just adds a downstairs index ,\mu!"
3. Then, on the very next page (Section 4), Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) differentiates a vector field $`A_{\mu}`$ instead of a scalar $S$ —and shows that the second derivative $`x_{,\mu ^{\prime}\nu ^{\prime}}^{\alpha}`$ pops out from the product rule, destroying the tensor transformation law and proving that ordinary partial derivatives of vectors are non-tensors.
In short: Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) delayed the formal definition until (3.6) so it would be completely general, and then immediately gave us the "easy" case ($``S_{,\mu}``$) at the bottom of page 7 to sharpen the contrast when partial differentiation fails for vectors on page 8.
Would you like to upload pages 8–9 now to watch Dirac spring that exact trap with non-tensors and covariant differentiation, or linger on any detail from Section 3 first?

---

