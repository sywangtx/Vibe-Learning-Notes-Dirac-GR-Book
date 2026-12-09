Section 4 is a short section about nontensors and the quotient theorem. It is pretty self-explanatory. Anything to watch out for?

---

Section 4 looks deceptively easy, and the traps are mostly about what index algebra does and does not prove. [1]

1. Index gymnastics do not make something a tensor

Dirac points out that for a nontensor $`N^\mu{}_{\nu\rho}`$, you can still raise/lower with $g^{\mu \nu}$, contract, and balance free/dummy indices. That works purely because $g^{\mu \nu}$ and $`g_{\mu \nu}`$ are inverses in one coordinate system ($``g^{\mu\alpha} g_{\alpha\nu} = \delta^\mu_\nu``$). [1]
The trap is assuming an equation like $`g^{\mu\nu} N^\rho{}_{\nu\sigma} = N^{\rho\mu}{}_\sigma`$ is coordinate-independent. If $N$ is a nontensor, raising an index is just a definition inside one chart—transforming first and raising second need not match. [1]

2. "Vanishes in one frame $\ne$ vanishes in all frames"

This is the whole reason Dirac defines nontensors right before Christoffel symbols $`\Gamma _{\nu \rho}^{\mu}`$. In locally flat (free-fall) coordinates at a point, $`\Gamma^\mu_{\nu\rho} = 0`$, yet $`\Gamma^\mu_{\nu\rho} \neq 0`$ in general coordinates—which immediately proves $`\Gamma _{\nu \rho}^{\mu}`$ cannot be a tensor. [1]
The flip side catches people too: a tensor equation $`T_{\mu\nu} = S_{\mu\nu}`$ holds everywhere if $`T_{\mu\nu} - S_{\mu\nu} = 0`$ in one frame, because the difference is a tensor. Two nontensors can agree in one coordinate system and disagree in another. [1]

3. The Quotient Theorem requires an arbitrary vector

In Dirac's proof, stripping off $A^{\alpha}$ from

$$
A^{\alpha}P_{\alpha \beta \gamma}=A^{\alpha}x^{\lambda ^{\prime}}{}_{,\alpha}P_{\lambda ^{\prime}\mu ^{\prime}\nu ^{\prime}}x^{\mu ^{\prime}}{}_{,\beta}x^{\nu ^{\prime}}{}_{,\gamma}
$$

works only because $A^{\alpha}$ can be any vector. [1]
• One fixed vector fails: Knowing $`A^{\alpha}P_{\alpha \beta \gamma}`$ is a tensor for a single vector field (like a 4-velocity $u^{\alpha}$) does not determine $`P_{\alpha \beta \gamma}`$.
• Restricted classes can hide parts: If you only test with symmetric $S^{\alpha \beta}$ in $`S^{\alpha\beta} P_{\alpha\beta} = \text{scalar}`$, you only prove the symmetric part $`P_{(\alpha \beta )}`$ is a tensor; the antisymmetric part $`P_{[\alpha \beta ]}`$ drops out completely.
• Watch the primed vs. unprimed dummy index: In Dirac's proof, $`A^{\lambda'} = A^\alpha x^{\lambda'}{}_{,\alpha}`$ substitutes into $`A^{\lambda'} P_{\lambda'\mu'\nu'}`$ so both sides carry the same free $A^{\alpha}$. If you invert the Jacobian direction by mistake, you get the wrong transformation law. [1]

4. Dirac's comma notation in the proof

Here $`x^{\lambda'}{}_{,\alpha} \equiv \frac{\partial x^{\lambda'}}{\partial x^\alpha}`$. Notice the placement of primes: [1]
• Upper primed index + lower unprimed index ($``x^{\lambda'}{}_{,\alpha}``$) maps unprimed contravariant components to primed ones: $`A^{\lambda'} = A^\alpha x^{\lambda'}{}_{,\alpha}`$.
• Because $`P_{\alpha \beta \gamma}`$ has lower indices, its transformation uses the same partial derivative $`x^{\mu'}{}_{,\beta} = \frac{\partial x^{\mu'}}{\partial x^\beta}`$, not the inverse $\frac{\partial x^{\beta}}{\partial x^{\mu ^{\prime}}}$. That matches covariant transformation without needing extra minus signs or inverses. [1]

5. Quick sanity check on Section 5 at the bottom

Not Section 4, but worth flagging before tomorrow's next page: Dirac writes $`ds^2 = g_{\mu\nu} dx^\mu dx^\nu`$ with $ds$ real for timelike and imaginary for spacelike. That locks in his mostly-minus signature $(+,-,-,-)$ —keep that in mind whenever you compare signs with mostly-plus books. [1]
If you want to keep moving within your 30 minutes, we can:
Check the Quotient Theorem on a concrete nontensor trap (like $`\partial _{\mu}A_{\nu}`$)Unpack Section 5's last sentence on how $`g_{\mu\nu}(x)`$ encodes both coordinates and curvatureJump straight to your scan of Section 6–7 (where $`\Gamma _{\nu \rho}^{\mu}`$ shows up as your first real nontensor)

---

