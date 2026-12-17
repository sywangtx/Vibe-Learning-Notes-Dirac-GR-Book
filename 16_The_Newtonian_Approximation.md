In Section 16, Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) connects his curved-spacetime machinery back to classical physics, proving that under three everyday conditions—static field, slow motion, and weak gravity—the geodesic equation and Einstein's vacuum law $`R_{\mu\nu} = 0`$ reduce cleanly to Newton's second law ($`\mathbf{a} = -\nabla V`$) and Laplace's equation (∇² V = 0).

1. Setting Up a Static Coordinate System

Assume a time-independent gravitational field referred to static coordinates (x⁰ = ct, and Roman indices $m, n \in \{1, 2, 3\}$ for space):
• Time independence: $`g_{\mu\nu,0} = 0`$ for all components.
• No time–space cross terms: $`g_{m0} = 0`$ (otherwise shifting t → -t flips the sign of $`g_{m0}\, dx^m\, dx^0`$, introducing frame-dragging/rotation).
• Block-diagonal inverse metric: $g^{m0} = 0$, g⁰⁰ = (g₀₀)⁻¹, and $g^{mn}$ is the 3× 3 matrix inverse of $`g_{mn}`$.
From (7.5), computing $`\Gamma_{m00} = \frac{1}{2}(g_{m0,0} + g_{m0,0} - g_{00,m})`$ immediately gives:

$$
\Gamma _{m00}=-\frac{1}{2}g_{00,m}\implies \Gamma ^{n}{}_{00}=g^{nm}\Gamma _{m00}=-\frac{1}{2}g^{nm}g_{00,m}
$$

(Note: In Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist)'s printed text on page 26, there is a slight typo $`\Gamma_{m00} = 0`$ in the prose at the bottom of the page, which he immediately corrects on page 27 where $`\Gamma_{n00} = -\frac{1}{2} g_{00,n}`$ drives the acceleration.)

2. Geodesic Equation → Newton's Equation of Motion (16.1)–(16.3)

Consider a particle moving slowly compared to light, so its spatial 4-velocity components $v^m = dx^m/ds$ are first-order small quantities. Dropping second-order terms ($v^{m}v^{n}$ and $v^{m}v^{0}$) in $`g_{\mu\nu} v^\mu v^\nu = 1`$ gives (16.1):

$$
g_{00}(v^{0})^{2}=1\implies v^{0}=g_{00}^{-1/2}\qquad \text{(16.1)}
$$

Keeping only the dominant μ = σ = 0 term in the spatial geodesic equation (8.3) gives:

$$
\frac{dv^{m}}{ds}=-\Gamma ^{m}{}_{00}(v^{0})^{2}=-g^{mn}\Gamma _{n00}(v^{0})^{2}=\frac{1}{2}g^{mn}g_{00,n}(v^{0})^{2}
$$

Convert the proper-time derivative to a coordinate-time derivative using $\frac{dv^m}{ds} = \frac{dv^m}{dx^0} v^0$ and substitute $`v^0 = g_{00}^{-1/2}`$ from (16.1) to obtain (16.2):

$$
\frac{dv^{m}}{dx^{0}}=\frac{1}{2}g^{mn}g_{00,n}g_{00}^{-1/2}=g^{mn}(g_{00}^{1/2})_{,n}\qquad \text{(16.2)}
$$

Lowering the index m (valid because $`g_{mn,0} = 0`$) yields (16.3):

$$
\frac{dv_{m}}{dx^{0}}=(g_{00}^{1/2})_{,m}\qquad \text{(16.3)}
$$

Notice that (16.3) comes purely from the geodesic postulate—Einstein's field equations haven't been used yet. The quantity $`g_{00}^{1/2}`$ already acts as the effective Newtonian potential.

3. Weak-Field Einstein Equation → Laplace's Equation (16.4)–(16.6)

Now assume gravity is weak, so coordinates exist where $`g_{\mu\nu} \approx \eta_{\mu\nu} = \mathrm{diag}(1, -1, -1, -1)`$ and first derivatives $`g_{\mu \nu ,\alpha}`$ (and thus $`\Gamma^\alpha{}_{\mu\nu}`$) are small. Dropping quadratic ΓΓ terms in $`R_{\mu\nu} = 0`$ (14.4) leaves:

$$
\Gamma ^{\alpha}{}_{\mu \alpha ,\nu}-\Gamma ^{\alpha}{}_{\mu \nu ,\alpha}=0
$$

Evaluating via (11.6) contracted with ρ and μ interchanged gives the linearized vacuum equation (16.4):

$$
g^{\rho \sigma}(g_{\rho \sigma ,\mu \nu}-g_{\nu \sigma ,\mu \rho}-g_{\mu \rho ,\nu \sigma}+g_{\mu \nu ,\rho \sigma})=0\qquad \text{(16.4)}
$$

Set μ = ν = 0 and apply the static condition ($``g_{\alpha\beta,0} = 0``$). The first three terms in (16.4) all differentiate with respect to x⁰ and vanish, leaving only the fourth term (16.5):

$$
g^{mn}g_{00,mn}=0\qquad \text{(16.5)}
$$

Since $g^{mn} \approx -\delta^{mn}$ in nearly flat Cartesian coordinates, (16.5) is Laplace's equation ∇² g₀₀ = 0.

4. Identifying the Newtonian Potential V and Orders of Magnitude

Write g₀₀ as a small perturbation around unity (16.6):

$$
g_{00}=1+2V\qquad \text{(16.6)}
$$

Expanding to first order in V gives $`g_{00}^{1/2} \approx 1 + V`$. Because g₀₀ satisfies Laplace's equation (16.5), V also satisfies ∇² V = 0 (so $V = -GM/(c^2 r) = -m/r$ in geometric units for a central mass m). Plugging $`g_{00}^{1/2} = 1 + V`$ and $g^{mn} \approx -\delta^{mn}$ into (16.2) gives:

$$
\frac{d^{2}x^{m}}{(dx^{0})^{2}}=-\delta ^{mn}V_{,n}\implies \mathbf{a}=-\nabla V
$$

Dirac (https://www.google.com/search?kgmid=%2Fm%2F065wt&q=Paul+Dirac+Theoretical+physicist) closes by highlighting the dramatic scale contrast at Earth's surface:
• Dimensionless potential: 2V ~ 10⁻⁹, so $`g_{00} = 1 + \mathcal{O}(10^{-9})`$ —spacetime curvature is extraordinarily tiny.
• Spatial gradient: Over Earth's radius $`R_\oplus \sim 10^9\ \mathrm{cm}`$, $`g_{00,m} \sim 10^{-18}\ \mathrm{cm}^{-1}`$.
• Observable acceleration: Multiplying by $c^2 \approx 9 \times 10^{20}\ \mathrm{cm}^2/\mathrm{s}^2$ boosts that tiny metric slope up to $g \approx 10^3\ \mathrm{cm}/\mathrm{s}^2$ ($`9.8\ \mathrm{m}/\mathrm{s}^2`$). Because c² is so huge, an imperceptible warp in the time-time component g₀₀ governs everyday terrestrial gravity.

---

