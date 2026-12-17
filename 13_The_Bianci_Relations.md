In Section 13, Dirac derives the differential Bianchi identities (which he calls the Bianchi relations)—a set of differential constraints satisfied by the covariant derivatives of the Riemann curvature tensor. These identities are the crucial mathematical stepping stone that will allow him in Section 14 to construct a divergence-free tensor for Einstein's field equations.

1. Commutator of Covariant Derivatives for a Rank-2 Tensor

Before deriving the Bianchi relations, Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) generalizes the Ricci identity (11.2) from vectors to rank-2 tensors. Start with the outer product of two covectors $`A_{\mu}B_{\tau}`$ and take two covariant derivatives in succession using the product rule (10.8):

$$
\begin{aligned}(A_{\mu}B_{\tau})_{:\rho :\sigma}&=(A_{\mu :\rho}B_{\tau}+A_{\mu}B_{\tau :\rho})_{:\sigma}\\ &=A_{\mu :\rho :\sigma}B_{\tau}+A_{\mu :\rho}B_{\tau :\sigma}+A_{\mu :\sigma}B_{\tau :\rho}+A_{\mu}B_{\tau :\rho :\sigma}\end{aligned}
$$

Interchange ρ and σ and subtract. The middle cross-terms ($``A_{\mu:\rho} B_{\tau:\sigma} + A_{\mu:\sigma} B_{\tau:\rho}``$) are symmetric in (ρ, σ) and cancel out completely, leaving:

$$
(A_{\mu}B_{\tau})_{:\rho :\sigma}-(A_{\mu}B_{\tau})_{:\sigma :\rho}=(A_{\mu :\rho :\sigma}-A_{\mu :\sigma :\rho})B_{\tau}+A_{\mu}(B_{\tau :\rho :\sigma}-B_{\tau :\sigma :\rho})
$$

Applying the vector Ricci identity (11.2) to each piece gives:

$$
(A_{\mu}B_{\tau})_{:\rho :\sigma}-(A_{\mu}B_{\tau})_{:\sigma :\rho}=A_{\alpha}R^{\alpha}{}_{\mu \rho \sigma}B_{\tau}+A_{\mu}R^{\alpha}{}_{\tau \rho \sigma}B_{\alpha}
$$

Because any general rank-2 tensor $`T_{\mu \tau}`$ can be written as a sum of outer products like $`A_{\mu}B_{\tau}`$, linearity immediately extends this commutator rule to all rank-2 tensors (13.1):

$$
T_{\mu \tau :\rho :\sigma}-T_{\mu \tau :\sigma :\rho}=T_{\alpha \tau}R^{\alpha}{}_{\mu \rho \sigma}+T_{\mu \alpha}R^{\alpha}{}_{\tau \rho \sigma}\qquad \text{(13.1)}
$$

(Notice the pattern: each lower index of $`T_{\mu \tau}`$ picks up one $`R^\alpha{}_{\dots\rho\sigma}`$ term.)

2. Applying (13.1) to $`T_{\mu\tau} = A_{\mu:\tau}`$ and Cycling Indices

Now substitute $`T_{\mu\tau} = A_{\mu:\tau}`$ (the covariant derivative of a covector) into (13.1):

$$
A_{\mu :\tau :\rho :\sigma}-A_{\mu :\tau :\sigma :\rho}=A_{\alpha :\tau}R^{\alpha}{}_{\mu \rho \sigma}+A_{\mu :\alpha}R^{\alpha}{}_{\tau \rho \sigma}
$$

Take cyclic permutations of the three derivative indices (τ, ρ, σ)—that is, write down the equation for (τ, ρ, σ), (ρ, σ, τ), and (σ, τ, ρ)—and add all three equations together.
• Left-hand side (13.2): Group the six third-derivative terms into three pairs where the first two covariant derivatives are swapped:

$$
\begin{aligned}(A_{\mu :\tau :\rho}-A_{\mu :\rho :\tau})_{:\sigma}+\mathrm{cyc\ perm}&=(A_{\alpha}R^{\alpha}{}_{\mu \tau \rho})_{:\sigma}+\mathrm{cyc\ perm}\\ &=A_{\alpha :\sigma}R^{\alpha}{}_{\mu \tau \rho}+A_{\alpha}R^{\alpha}{}_{\mu \tau \rho :\sigma}+\mathrm{cyc\ perm}\qquad \text{(13.2)}\end{aligned}
$$

(Note: In Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist)'s printed text on page 23, the middle line writes $`(A_\alpha R^\alpha{}_{\mu\rho\sigma})_{:\tau} + \mathrm{cyc\ perm}`$, which is simply the same cyclic sum shifted by one step.)
• Right-hand side (13.3): Summing the two terms cyclically gives:

$$
\bigl(A_{\alpha :\tau}R^{\alpha}{}_{\mu \rho \sigma}+\mathrm{cyc\ perm}\bigr)+A_{\mu :\alpha}\bigl(R^{\alpha}{}_{\tau \rho \sigma}+R^{\alpha}{}_{\rho \sigma \tau}+R^{\alpha}{}_{\sigma \tau \rho}\bigr)
$$

The second group vanishes identically by the first (algebraic) Bianchi identity (11.5), leaving only (13.3):

$$
A_{\alpha :\tau}R^{\alpha}{}_{\mu \rho \sigma}+\mathrm{cyc\ perm}\qquad \text{(13.3)}
$$

3. The Differential Bianchi Relations (13.4)

Compare (13.2) and (13.3): the cyclic sum $`A_{\alpha:\sigma} R^\alpha{}_{\mu\tau\rho} + \mathrm{cyc\ perm}`$ in (13.2) is identical to (13.3) (just a cyclic relabeling of (τ, ρ, σ)) and cancels out completely. That leaves:

$$
A_{\alpha}\bigl(R^{\alpha}{}_{\mu \rho \sigma :\tau}+R^{\alpha}{}_{\mu \sigma \tau :\rho}+R^{\alpha}{}_{\mu \tau \rho :\sigma}\bigr)=0
$$

Because this holds for any arbitrary covector field $`A_{\alpha}`$, we can strip off $`A_{\alpha}`$ (via the Quotient Theorem) to obtain the differential Bianchi relations (13.4):

$$
R^{\alpha}{}_{\mu \rho \sigma :\tau}+R^{\alpha}{}_{\mu \sigma \tau :\rho}+R^{\alpha}{}_{\mu \tau \rho :\sigma}=0\qquad \text{(13.4)}
$$

Why This Matters

• No new assumptions needed: Notice that (13.4) is a pure geometric identity—it holds automatically for any metric $`g_{\mu \nu}`$ without invoking Einstein's field equations.
• How to remember the index order: In (13.4), the first two indices (α and μ) stay fixed in place, while the last three lower indices (ρ, σ, τ) cycle around the colon: (ρσ:τ) + (στ:ρ) + (τρ:σ) = 0.
• Set-up for Section 14: Contracting (13.4) twice in Section 14 produces the contracted Bianchi identity $`(R^{\sigma\alpha} - \frac{1}{2} g^{\sigma\alpha} R)_{:\alpha} = 0`$, which guarantees automatic conservation of energy-momentum ($``T^{\mu\nu}{}_{:\nu} = 0``$) in General Relativity.

---

