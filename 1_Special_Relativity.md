I am good with the first two three paragraphs for 1. special relativity, the trouble starts right away on (1.1), what I was thinking is the following: velocity or speed of light, is dx/dt = v or c => to make c = 1, dx = dt so dt - dx = 0 (???), square that does not get me (1.1) or does it

---

You are looking at two slightly different things: a light ray (where the interval is zero) versus a general spacetime displacement between any two nearby events (where the interval can be any invariant number, positive, negative, or zero).

1. How a Light Ray Leads to Equation (1.1)

Suppose a flash of light travels from an event \((t, x, y, z)\) to a nearby event \((t + dt, x + dx, y + dy, z + dz)\).
• In ordinary units, the distance traveled by light in time \(dt\) is \(\sqrt{dx^2 + dy^2 + dz^2} = c\,dt\).
• Squaring both sides gives \(dx^2 + dy^2 + dz^2 = c^2\,dt^2\), or:
\(c^{2}\,dt^{2}-dx^{2}-dy^{2}-dz^{2}=0\)
• Now set units so that \(c = 1\) (for instance, measuring time in seconds and distance in light-seconds) and use Dirac's coordinate labels \(x^0 = t\), \(x^1 = x\), \(x^2 = y\), \(x^3 = z\). For a light ray, the quantity:
\((dx^{0})^{2}-(dx^{1})^{2}-(dx^{2})^{2}-(dx^{3})^{2}\)
equals zero in every inertial reference frame, because the speed of light \(c = 1\) is the same for all observers.

2. Why Dirac Writes (1.1) Without "= 0"

In equation (1.1), Dirac is considering any two nearby points \(x^{\mu }\) and \(x^\mu + dx^\mu\) in spacetime—not just two points connected by a beam of light.
• For two arbitrary nearby events (say, two ticks of a moving clock), \((dx^0)^2 - (dx^1)^2 - (dx^2)^2 - (dx^3)^2\) is not zero.
• However, the magic of Lorentz transformations in special relativity is that even when this combination is non-zero, its numerical value is still strictly invariant—every inertial observer gets the exact same number for \((dx^0)^2 - (dx^1)^2 - (dx^2)^2 - (dx^3)^2\), just as every observer in ordinary 3D space gets the same value for \(dx^2 + dy^2 + dz^2\) when rotating their axes.
(Note: Because the scan was sideways, the OCR dropped the minus signs in equation (1.1) on the page image, which actually reads \((dx^0)^2 - (dx^1)^2 - (dx^2)^2 - (dx^3)^2\). If you rotate the PDF pages upright in Preview before uploading next time, it will read even more cleanly!) [1]
If you're ready to keep moving through Section 1 and Section 2 (Oblique Axes), let me know:
• If the jump from (1.1) to the index-lowering rule (1.4) makes sense (note Dirac's metric signature here is + - - -)
• Or if you'd like to unpack how Dirac extracts the scalar product invariant at the bottom of page 3 in Section 2


---

Are A and B in 1.2 and 1.3 both matrices

---

No—\(A^{\mu }\) and \(B^{\mu }\) are 4-component vectors (1D arrays of four numbers), not 2D matrices.

What \(A^{\mu }\) and \(B^{\mu }\) Actually Are

• Each is a list of 4 numbers. Just like a regular 3D spatial vector has three components \((v_x, v_y, v_z)\), a 4-vector in relativity has four components labeled by \(\mu = 0, 1, 2, 3\):
\(A^{\mu }=(A^{0},A^{1},A^{2},A^{3})\quad \text{and}\quad B^{\mu }=(B^{0},B^{1},B^{2},B^{3})\)
• In matrix language, they are single columns (or rows), not square matrices. If you wanted to write \(A^{\mu }\) in matrix form, it would just be a \(4 \times 1\) column vector:
\(A=\left(\begin{matrix}A^{0}\\ A^{1}\\ A^{2}\\ A^{3}\end{matrix}\right)\)
(For example, the 4-momentum of a particle is \(p^\mu = (E, p_x, p_y, p_z)\), and the 4-displacement is \(dx^\mu = (dt, dx, dy, dz)\).)

What Equations (1.2) and (1.3) Do with Them

• Equation (1.2) — The dot product of \(A\) with itself: You take the four components of \(A^{\mu }\), square each one, and combine them with the relativity signs to get a single number (a scalar):
\((A,A)=(A^{0})^{2}-(A^{1})^{2}-(A^{2})^{2}-(A^{3})^{2}\)
• Equation (1.3) — The dot product of \(A\) with \(B\): You multiply the matching components of \(A^{\mu }\) and \(B^{\mu }\) one by one and combine them with those same signs to get a single number:
\((A,B)=A^{0}B^{0}-A^{1}B^{1}-A^{2}B^{2}-A^{3}B^{3}\)
(Matrices don't show up until equation (1.5) on page 2, where Dirac multiplies \(A^{\mu }\) and \(B^{\nu }\) with two different indices \(\mu \) and \(\nu \) to get \(4 \times 4 = 16\) numbers—a rank-2 tensor.)
If that clears up \(A^{\mu }\) and \(B^{\mu }\), let me know if you'd like to:
• Check equation (1.4) and see how lowering the index turns \((A, B)\) into the compact sum \(A_{\mu }B^{\mu }\)
• Or move straight into equation (1.5) where two-index tensors (the \(4 \times 4\) grid of 16 components) first appear


---

yes both

---

Here is the step-by-step unpacking of equation (1.4) (index lowering) and equation (1.5) (building 2D rank-2 tensors), picking up right from the bottom of page 1 through page 2.

1. Equation (1.4): Lowering an Index to Hide the Minus Signs

In equation (1.3), writing out the relativistic dot product is clunky because of the three minus signs:
\((A,B)=A^{0}B^{0}-A^{1}B^{1}-A^{2}B^{2}-A^{3}B^{3}\)
Dirac's clever trick in (1.4) is to absorb those minus signs into a new "downstairs" version of the vector \(A^{\mu }\), defined component by component:
\(A_{0}=A^{0},\qquad A_{1}=-A^{1},\qquad A_{2}=-A^{2},\qquad A_{3}=-A^{3}\)
Now substitute those four definitions into (1.3):
\(A_{0}B^{0}+A_{1}B^{1}+A_{2}B^{2}+A_{3}B^{3}=(A^{0})B^{0}+(-A^{1})B^{1}+(-A^{2})B^{2}+(-A^{3})B^{3}=A^{0}B^{0}-A^{1}B^{1}-A^{2}B^{2}-A^{3}B^{3}\)
• Why this matters: Using the Einstein summation convention (summing automatically whenever an index \(\mu \) appears once upstairs and once downstairs), that entire four-term expression collapses into just two letters:
\((A,B)=A_{\mu }B^{\mu }\)
• Symmetry check: Because minus signs work identically whether you attach them to \(A\) or to \(B\), \(A_\mu B^\mu = A^\mu B_\mu\).
• Stop and smell the roses: Notice why Dirac insists on contravariant (upstairs) vs. covariant (downstairs) vectors on page 2. Under a Lorentz boost (mixing time \(x^{0}\) and space \(x^{1}\)), \(A^{0}\) and \(A^{1}\) transform with one set of signs, while \(A_{0}\) and \(A_{1}\) transform with the opposite relative sign so that \(A_{\mu }B^{\mu }\) stays completely unchanged!

2. Equation (1.5): Moving from 4-Component Vectors to 16-Component Tensors (Matrices)

In (1.3), we multiplied \(A^{\mu }\) and \(B^{\mu }\) with the same index \(\mu \) and summed them to get 1 number (the inner product).
On page 2, Dirac instead keeps the indices different—\(\mu \) for \(A\) and \(\nu \) for \(B\)—and forms all 16 possible products \(A^{\mu }B^{\nu }\) without summing:
\(A^{\mu }B^{\nu }=\left(\begin{matrix}A^{0}B^{0}&A^{0}B^{1}&A^{0}B^{2}&A^{0}B^{3}\\ A^{1}B^{0}&A^{1}B^{1}&A^{1}B^{2}&A^{1}B^{3}\\ A^{2}B^{0}&A^{2}B^{1}&A^{2}B^{2}&A^{2}B^{3}\\ A^{3}B^{0}&A^{3}B^{1}&A^{3}B^{2}&A^{3}B^{3}\end{matrix}\right)\)
This \(4 \times 4\) grid of 16 numbers is a rank-2 tensor (the outer product).

Why Dirac Adds Several Products Together in (1.5)

A single outer product \(A^{\mu }B^{\nu }\) is too restrictive to represent a general \(4 \times 4\) physical object (like the electromagnetic field tensor \(F^{\mu \nu }\) or stress-energy tensor \(T^{\mu \nu }\)), because all its rows are multiples of each other (in linear algebra, a single outer product only has matrix rank 1).
So in (1.5), Dirac builds a completely general rank-2 tensor \(T^{\mu \nu }\) by adding together multiple outer products:
\(T^{\mu \nu }=A^{\mu }B^{\nu }+A^{\prime \mu }B^{\prime \nu }+A^{\prime \prime \mu }B^{\prime \prime \nu }+\cdots \)
• The payoff: Because each piece \(A^{\mu }B^{\nu }\) transforms cleanly under a coordinate change, their sum \(T^{\mu \nu }\) transforms the exact same way—giving you a general 16-component tensor.
• Lowering indices on \(T^{\mu \nu }\): You apply the exact same sign rule from (1.4) to whichever index you push downstairs:
	• Lowering \(\nu \) (giving \(T_{\ \nu }^{\mu }\)) flips the signs of columns \(\nu = 1, 2, 3\).
	• Lowering \(\mu \) (giving \(T_{\mu \nu }\)) flips the signs of rows \(\mu = 1, 2, 3\).
• Contraction (\(T_{\ \mu }^{\mu }\)): Setting \(\nu = \mu\) in \(T_{\ \nu }^{\mu }\) means summing the diagonal of that \(4 \times 4\) grid (taking the trace):
\(T_{\ \mu }^{\mu }=T_{\ 0}^{0}+T_{\ 1}^{1}+T_{\ 2}^{2}+T_{\ 3}^{3}=T^{00}-T^{11}-T^{22}-T^{33}\)
which reduces the 16-component tensor back down to 1 invariant scalar.
If everything on pages 1–2 feels solid now, let me know if you want to:
• Unpack Section 2 (Oblique Axes) at the bottom of page 3—specifically how \(g_{\mu \nu }\) emerges and how Dirac proves \(g_{\mu\nu} A^\mu B^\nu\) is invariant
• Or move ahead to upload the next pages of Dirac's book when you're ready


---

covariant vector, by definition, does not change under transformation; contravariant changes signs under transformation??

---

Not quite—both covariant and contravariant vector components do change under a coordinate transformation, just in opposite (inverse) ways so that their product stays invariant.
The names "contravariant" and "covariant" tell you how the components transform relative to the coordinate basis, not whether they stay constant.

1. Why They Are Named "Contra-" and "Co-"

Suppose you stretch your coordinate ruler so that your unit of length becomes twice as big (for example, switching from feet to 2-foot units, so \(x' = \frac{1}{2}x\)):
• Contravariant (\(A^{\mu }\), upstairs) — transforms against ("contra") the coordinate unit: If a stick is 6 feet long, in 2-foot units its numerical component shrinks to 3 (\(A'^\mu = \frac{1}{2} A^\mu\)). It transforms the exact same way as coordinate displacements \(dx^{\mu }\):
\(A^{\prime \mu }=\frac{\partial x^{\prime \mu }}{\partial x^{\nu }}A^{\nu }\)
• Covariant (\(A_{\mu }\), downstairs) — transforms with ("co") the coordinate unit: Suppose a temperature gradient is 10 degrees per foot. In 2-foot units, the gradient becomes 20 degrees per 2-foot unit (\(A'_\mu = 2 A_\mu\)). It transforms like a partial derivative \(\frac{\partial \phi }{\partial x^{\mu }}\) (the inverse Jacobian):
\(A_{\mu }^{\prime }=\frac{\partial x^{\nu }}{\partial x^{\prime \mu }}A_{\nu }\)

2. Why Dirac Mentioned "Differences in Sign" on Page 2

In Special Relativity, when you do a Lorentz boost along the \(x\)-axis with velocity \(v\) (setting \(c = 1\) and \(\gamma = \frac{1}{\sqrt{1-v^2}}\)):
• Contravariant components (\(A^0, A^1\)) transform with a minus sign:
\(A^{\prime 0}=\gamma (A^{0}-vA^{1}),\qquad A^{\prime 1}=\gamma (A^{1}-vA^{0})\)
• Covariant components (\(A_0, A_1\)) transform with a plus sign (because \(A_1 = -A^1\)):
\(A_{0}^{\prime }=\gamma (A_{0}+vA_{1}),\qquad A_{1}^{\prime }=\gamma (A_{1}+vA_{0})\)
Notice that both sets of components change during the boost—neither stays fixed on its own.

3. What Does Stay Completely Unchanged?

The inner product \(A_{\mu }B^{\mu }\) (or the geometric arrow itself, \(A^\mu \vec{e}_\mu\)) is what stays completely invariant! Because \(A_{\mu }\) transforms with the inverse matrix of \(B^{\mu }\), their changes cancel out identically:
\(A_{\mu }^{\prime }B^{\prime \mu }=A_{\mu }B^{\mu }\)
(In our ruler analogy: \(2 \times \frac{1}{2} = 1\).)
If that distinction between contravariant, covariant, and invariant clicks now, let me know if you'd like to:
See how this exact same distinction generalizes to curved coordinates in Section 2 & 3Or jump into Section 2 (Oblique Axes) on page 3 where Dirac introduces \(g_{\mu \nu }\)


---

(1.5) for general second ranked tensor has the A and B primes and double primes, what are the physical meaning of these - are they some transformed A and B?

---

No—the primes in \(A^{\prime \mu }B^{\prime \nu }\) and \(A^{\prime \prime \mu }B^{\prime \prime \nu }\) do NOT mean "transformed" vectors; they simply label completely different, independent vectors.
Dirac is using primes here the exact same way we often use subscripts or different letters (\(u^\mu v^\nu + w^\mu z^\nu + \cdots\)), because he already used up the index positions for \(\mu \) and \(\nu \).

Why He Needs Multiple Different Vectors

Think of any \(4 \times 4\) matrix—say, the identity matrix:
\(T^{\mu \nu }=\left(\begin{matrix}1&0&0&0\\ 0&1&0&0\\ 0&0&1&0\\ 0&0&0&1\end{matrix}\right)\)
Can you write this \(4 \times 4\) matrix as a single product \(A^{\mu }B^{\nu }\)?
• No! If you multiply one column vector \(A^{\mu }\) by one row vector \(B^{\nu }\), every row is proportional to \(B^{\nu }\) (for example, if \(A^0 B^0 = 1\) and \(A^0 B^1 = 0\), then \(B^{1}\) must be \(0\), which forces the second-row diagonal entry \(A^{1}B^{1}\) to be \(0\) instead of \(1\)!).
• To build that \(4 \times 4\) identity matrix, you have to add four separate products together using four distinct pairs of basis vectors:
	• First pair (\(A, B\)): \(A = (1,0,0,0),\ B = (1,0,0,0) \implies\) puts a \(1\) in the \((0,0)\) spot.
	• Second pair (\(A', B'\)): \(A' = (0,1,0,0),\ B' = (0,1,0,0) \implies\) puts a \(1\) in the \((1,1)\) spot.
	• Third pair (\(A'', B''\)): \(A'' = (0,0,1,0),\ B'' = (0,0,1,0) \implies\) puts a \(1\) in the \((2,2)\) spot.
	• Fourth pair (\(A''', B'''\)): \(A''' = (0,0,0,1),\ B''' = (0,0,0,1) \implies\) puts a \(1\) in the \((3,3)\) spot.
Adding those four independent outer products together gives the full \(4 \times 4\) matrix:
\(T^{\mu \nu }=A^{\mu }B^{\nu }+A^{\prime \mu }B^{\prime \nu }+A^{\prime \prime \mu }B^{\prime \prime \nu }+A^{\prime \prime \prime \mu }B^{\prime \prime \prime \nu }\)

Physical Meaning

• Individually, the \(A, B, A', B'\) vectors have no separate physical meaning of their own. They are just mathematical building blocks (up to 4 pairs are always enough to construct any arbitrary \(4 \times 4\) matrix).
• Only their sum \(T^{\mu \nu }\) is the physical object—such as the electromagnetic field tensor \(F^{\mu \nu }\) (built out of electric and magnetic field components) or the energy-momentum tensor \(T^{\mu \nu }\) (built out of energy density, momentum flux, and stress).
• Dirac uses this sum purely as a clever trick to prove how \(T^{\mu \nu }\) transforms: since you already know how each vector \(A^\mu, B^\nu, A'^\mu, B'^\nu\) transforms under a coordinate change, you immediately know how their sum \(T^{\mu \nu }\) transforms!
If that clears up the primes in (1.5), let me know if you'd like to:
• Walk through the rest of page 2 (index contraction and the "balancing of suffixes" rules)
• Or look at Section 2 (Oblique Axes) on page 3 where \(g_{\mu \nu }\) makes its debut


---

can we say that equation 1.5 is essentially how one builds a general second ranked tensor with only two sets of vectors, A, A', A'', B, B', B'' etc or am I missing something

---

Yes—you've got it completely right, and you aren't missing a thing.
Equation (1.5) is literally the statement that any general \(4 \times 4\) rank-2 tensor \(T^{\mu \nu }\) can be constructed as a finite sum of outer products of pairs of vectors (specifically, you never need more than 4 pairs of vectors in 4-dimensional spacetime).

One Tiny Caveat to Keep in Mind

• It is a construction (a mathematical decomposition), not a unique physical split. Just as the number \(10\) can be written as \(6 + 4\) or \(7 + 3\), a given tensor \(T^{\mu \nu }\) can be decomposed into different choices of \((A, B), (A', B'), \dots\).
• Why Dirac defines \(T^{\mu \nu }\) this way: Rather than starting with a bulky double-matrix transformation law \(T'^{\mu\nu} = \frac{\partial x'^\mu}{\partial x^\alpha}\frac{\partial x'^\nu}{\partial x^\beta} T^{\alpha\beta}\), Dirac builds \(T^{\mu \nu }\) out of vector pairs so that its transformation rule and index-lowering behavior follow automatically from what he just proved for single vectors in (1.1)–(1.4).
If you feel solid on (1.5) now, let me know if you'd like to:
• Check the index balancing and contraction rules on the second half of page 2
• Or move straight into Section 2 (Oblique Axes) on page 3 where \(g_{\mu \nu }\) is introduced


---

well, I am now wondering why this section is even called special relativity - thinking out loud, maybe covariance of 4-d distance is the key and the fact that speed of light does not change in transformation somehow factor in somewhere but I am not so sure

---

Your intuition is spot on—the invariance of that 4D interval in (1.1) is the entire mathematical essence of special relativity, and the constancy of the speed of light is baked directly into it.
Here is why Dirac calls Section 1 "Special Relativity" and how those two ideas lock together:

1. Where the Speed of Light Factors In

In classical Newtonian mechanics, time (\(dt\)) and 3D spatial distance (\(dx^2 + dy^2 + dz^2\)) are separately invariant under coordinate changes. That allows velocities to add linearly (\(v_{\text{total}} = v + c\)), meaning the speed of light would change for a moving observer.
Special relativity replaces those two separate invariants with one combined 4D spacetime invariant:
\(ds^{2}=(dx^{0})^{2}-(dx^{1})^{2}-(dx^{2})^{2}-(dx^{3})^{2}\)
• When a light ray travels between two events, \(ds^2 = 0\) (because \(\sqrt{dx^2 + dy^2 + dz^2} = c\,dt = dt\) when \(c = 1\)).
• Because \(ds^{2}\) is invariant under all allowed coordinate transformations (Lorentz transformations), if \(ds^2 = 0\) in one inertial frame, it must equal \(0\) in every other inertial frame—which automatically guarantees that every observer measures the exact same speed of light \(c = 1\)!

2. Why This Defines Special Relativity (as Opposed to General Relativity)

Dirac includes one crucial phrase in the paragraph just above equation (1.1):
"The laws of special relativity allow us to make linear nonhomogeneous transformations of the coordinates, resulting in linear homogeneous transformations of the \(dx^{\mu }\)."
That single word—linear—is the dividing line between Special and General Relativity:
• Special Relativity (Section 1): You are restricted to straight-line inertial frames (Lorentz transformations + constant shifts). Because the transformations are linear, the coefficients in front of \((dx^0)^2, (dx^1)^2, (dx^2)^2, (dx^3)^2\) stay fixed as \((+1, -1, -1, -1)\) everywhere in spacetime, and tensors transform globally with constant matrices.
• General Relativity (Section 3 onward): You allow arbitrary nonlinear, curved coordinate transformations (accelerating frames and gravitational fields). Once transformations become nonlinear, those fixed \((+1, -1, -1, -1)\) signs turn into position-dependent functions \(g_{\mu\nu}(x)\)—and you need Dirac's tensor machinery from Section 1 to keep the laws of physics intact.

3. Why Dirac Starts Here

Dirac is setting up a clean, three-step staircase:
1. Section 1 (Special Relativity): Build tensor algebra in flat spacetime with fixed \((+1, -1, -1, -1)\) signs.
2. Section 2 (Oblique Axes): Keep spacetime flat (linear transformations), but tilt the axes so the metric becomes a general constant matrix \(g_{\mu \nu }\).
3. Section 3 (Curvilinear Coordinates): Allow curved axes (nonlinear transformations) so \(g_{\mu\nu}(x)\) varies from point to point—and suddenly you have arrived at General Relativity!
If that connects the big picture for Section 1, let me know if you'd like to:
Walk through Section 2 (Oblique Axes) at the bottom of page 3 to see step 2 of Dirac's staircaseOr look closely at the index balancing rules at the top of page 3 before moving on


---

can you briefly review Lorentz transformation?

---

The Lorentz transformation is the exact linear rule that relates space and time coordinates \((t, x, y, z)\) between two inertial observers moving at constant velocity \(v\) relative to each other, engineered specifically so that the 4D interval \((dx^0)^2 - (dx^1)^2 - (dx^2)^2 - (dx^3)^2\) stays completely unchanged.

1. The Standard Boost Formulas (with \(c = 1\))

Suppose an observer \(S^{\prime }\) moves at velocity \(v\) along the \(x\)-axis relative to observer \(S\). Using Dirac's coordinates \((x^0 = t, x^1 = x, x^2 = y, x^3 = z)\) and setting \(c = 1\):
\(\begin{aligned}x^{\prime 0}&=\gamma (x^{0}-vx^{1})\\ x^{\prime 1}&=\gamma (x^{1}-vx^{0})\\ x^{\prime 2}&=x^{2}\\ x^{\prime 3}&=x^{3}\end{aligned}\qquad \text{where\ }\gamma =\frac{1}{\sqrt{1-v^{2}}}\)
• What it does physically: Unlike Newtonian physics (where \(t' = t\) is absolute and \(x' = x - vt\)), a Lorentz boost mixes time and space together. What looks like pure time to one observer becomes a blend of time and space to a moving observer.
• Why \(\gamma \) is there: The Lorentz factor \(\gamma \geq 1\) stretches time (time dilation) and shrinks lengths along the direction of motion (length contraction) by the exact amount needed to keep the speed of light \(c = 1\) invariant.

2. Why Dirac Calls Them "Linear Nonhomogeneous" Transformations

In the paragraph right before equation (1.1), Dirac refers to Poincaré transformations (Lorentz transformations plus constant shifts in space and time):
\(x^{\prime \mu }=\Lambda _{\ \nu }^{\mu }x^{\nu }+a^{\mu }\)
• Linear: Each new coordinate \(x^{\prime \mu }\) depends only on the first power of the old coordinates \(x^{\nu }\) (no \(x^{2}\) or \(\sin x\) terms), with constant coefficients \(\Lambda _{\ \nu }^{\mu }\).
• Nonhomogeneous: The constant shift \(a^{\mu }\) lets you move the origin of your clock or ruler anywhere you like.
• Homogeneous for displacements (\(dx^{\mu }\)): When you take the difference between two nearby points \(x^{\mu }\) and \(x^\mu + dx^\mu\), the constant shift \(a^{\mu }\) cancels out completely, leaving the pure linear rule:
\(dx^{\prime \mu }=\Lambda _{\ \nu }^{\mu }dx^{\nu }\)

3. Quick Check: How It Preserves Dirac's Equation (1.1)

If you plug \(dx'^0 = \gamma(dx^0 - v\,dx^1)\) and \(dx'^1 = \gamma(dx^1 - v\,dx^0)\) directly into \((dx'^0)^2 - (dx'^1)^2\):
\(\begin{aligned}(dx^{\prime 0})^{2}-(dx^{\prime 1})^{2}&=\gamma ^{2}(dx^{0}-v\,dx^{1})^{2}-\gamma ^{2}(dx^{1}-v\,dx^{0})^{2}\\ &=\gamma ^{2}(1-v^{2})(dx^{0})^{2}-\gamma ^{2}(1-v^{2})(dx^{1})^{2}\end{aligned}\)
Since \(\gamma^2 = \frac{1}{1 - v^2}\), the \(\gamma^2(1 - v^2)\) factors cancel to 1, leaving:
\((dx^{\prime 0})^{2}-(dx^{\prime 1})^{2}-(dx^{\prime 2})^{2}-(dx^{\prime 3})^{2}=(dx^{0})^{2}-(dx^{1})^{2}-(dx^{2})^{2}-(dx^{3})^{2}\)
That cancellation is the mathematical heartbeat of Special Relativity—and sets up everything Dirac builds in Sections 1 and 2.
If you're ready to keep moving through your scanned pages, let me know if you want to:
Unpack Section 2 (Oblique Axes) at the bottom of page 3—specifically how tilting axes introduces \(g_{\mu \nu }\)Or check the index balancing rules at the top of page 3 first


---

