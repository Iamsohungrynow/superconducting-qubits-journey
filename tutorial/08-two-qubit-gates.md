# 08 · Two-Qubit Gates

> **Study companion:** [what to run and chapter checkpoints](learning-path.md) · [notation](00-notation.md) · [paper map](paper-map.md)

Single-qubit gates are "easy": drive one qubit with a shaped microwave pulse and you can rotate it anywhere on the Bloch sphere. But a quantum computer needs qubits to *talk* to each other. To create entanglement you need a gate whose action on one qubit depends on the state of another, and that requires a physical interaction between them. Engineering that interaction, turning it on cleanly, and turning it *off* again, is where most of the hard work in superconducting hardware lives. This chapter is about how we get two transmons to interact on purpose.

A theme that runs through everything below: **the same coupling $g$ that lets you build a gate also produces an always-on error.** The same exchange Hamiltonian that gives idle $ZZ$ also creates the avoided crossings used for CZ, but the idle shift and the pulsed gate phase are not the same measured quantity. Different two-qubit gates are mostly different answers to one question: *which* resonance do I bring into play, and *when*?

## Coupling: where $g$ comes from

The simplest way to couple two transmons is to wire them together with a capacitor $C_g$. The shared capacitance produces an electrostatic energy proportional to the *product* of the two charges, $H_c \propto C_g\,V_1 V_2 \propto \hat n_1 \hat n_2$, a charge-charge interaction. Let us turn that into the familiar exchange term, one step at a time. In this chapter $g,\Delta,\alpha,\zeta$ are angular frequencies; Hamiltonians are written as $H/\hbar$ unless stated otherwise.

1. **Start from the charge coupling.** Each transmon is an anharmonic LC mode. Its charge operator in raising/lowering form is $\hat n_i \propto i(a_i^\dagger - a_i)$, with a zero-point amplitude $\propto \sqrt{\omega_i}$. So $\hat n_1 \hat n_2 \propto -(a_1^\dagger - a_1)(a_2^\dagger - a_2)$.
2. **Expand the product.** This gives four terms: $a_1^\dagger a_2$ and $a_1 a_2^\dagger$ (excitation-conserving), plus $a_1^\dagger a_2^\dagger$ and $a_1 a_2$ (excitation non-conserving).
3. **Rotating-wave approximation.** For near-resonant qubits the non-conserving terms oscillate at $\omega_1+\omega_2$ and average to zero, leaving the number-conserving $a_1^\dagger a_2 + a_1 a_2^\dagger$.
4. **Project onto two levels.** Replace $a_i \to \sigma_-^{(i)}$, $a_i^\dagger \to \sigma_+^{(i)}$:

$$\boxed{\frac{H_\text{int}}{\hbar} = g\left(\sigma_+^{(1)}\sigma_-^{(2)} + \sigma_-^{(1)}\sigma_+^{(2)}\right)}, \qquad g \approx \tfrac{1}{2}\,\frac{C_g}{\sqrt{C_1 C_2}}\sqrt{\omega_1 \omega_2}.$$

This is the **exchange** (or "flip-flop") interaction: qubit 1 hands an excitation to qubit 2 and vice versa. The boxed formula matters because it says $g$ is **not a free parameter**; it is set by geometry ($C_g$ relative to the qubit capacitances) and by the frequencies. This is the same Jaynes-Cummings physics as the qubit-resonator $g$ from earlier chapters; here the "cavity" is just a second qubit.

> **Intuition.** Two pendulums on a shared springy beam swap their swinging: that is exchange coupling. The stiffer the shared spring ($C_g$), the faster they trade energy.

The catch: direct capacitive coupling is *always on*. You engineer gates around an interaction you cannot switch off, typically by parking qubits at different frequencies (detuning them) so exchange is suppressed, then acting only when you want a gate.

![Two circuit diagrams. (a) Two transmons, each a junction in parallel with a capacitor, joined at their top nodes by a green coupling capacitor C_g. (b) The same two transmons coupled through a third, flux-tunable transmon (a SQUID loop threaded by flux Phi_c in parallel with C_c) via capacitors C_1c and C_2c, with an additional purple direct capacitor C_12 arching over the coupler](figures/08-coupling-circuits.png)

*Two ways to couple transmons. (a) A single capacitor gives a fixed, always-on $g$. (b) A tunable coupler adds a second, indirect path whose sign and size depend on the coupler flux $\Phi_c$; at the right flux it cancels the direct path through $C_{12}$ (see "Tunable couplers" below).*

## Two regimes: resonant vs. dispersive

Let $\Delta = \omega_1 - \omega_2$ be the qubit-qubit detuning. The exchange term behaves completely differently depending on $\Delta$ versus $g$:

- **Resonant ($|\Delta| \lesssim g$):** energy is exchanged on resonance: the singly-excited states $|01\rangle$ and $|10\rangle$ swap. This is the iSWAP regime (it lives near $\Delta \approx 0$). The CZ gate uses a *different* resonance, the $|11\rangle$-$|02\rangle$ avoided crossing at $\Delta \approx \alpha_2$ (set by the anharmonicity, $|\alpha| \gg g$), covered below, so do not conflate it with this $\Delta \approx 0$ point.
- **Dispersive ($|\Delta| \gg g$):** direct energy exchange is suppressed; coupling acts only at second order through *virtual* excitations. What survives is a static **residual $ZZ$ shift**, a conditional phase that accrues even while you do nothing.

![Two panels. (a) Schematic energy levels of two coupled transmons grouped by excitation number, at two operating points: at the iSWAP point the states |01> and |10> are degenerate and coupled by g; at the CZ point the states |11> and |02> are degenerate and coupled by root 2 g. (b) Populations of |01> and |10> versus dwell angle g t at the iSWAP point, oscillating as cosine squared and sine squared, with square-root-of-iSWAP marked at pi over 4 and iSWAP at pi over 2](figures/08-exchange-levels.png)

*The same exchange coupling, two different resonances. (a) Tuning $\omega_1=\omega_2$ brings $|01\rangle$ and $|10\rangle$ together (iSWAP family); tuning $\omega_1=\omega_2+\alpha_2$ brings $|11\rangle$ and $|02\rangle$ together instead (CZ). Levels are schematic, with $|\alpha|$ exaggerated. (b) What happens at the iSWAP point, discussed in "The iSWAP family" below.*

## Residual $ZZ$, the gate resource *and* the dominant idle error

The residual $ZZ$ is the conditional frequency shift on $|11\rangle$: how much qubit 1's frequency moves depending on whether qubit 2 is excited.

Away from the $|01\rangle$-$|10\rangle$, $|11\rangle$-$|02\rangle$, and $|11\rangle$-$|20\rangle$ avoided crossings, where all relevant detunings are large compared with $g$, the perturbative residual shift is

$$\zeta_{ZZ} = \frac{E_{11}-E_{10}-E_{01}+E_{00}}{\hbar} \approx \frac{2g^2(\alpha_1+\alpha_2)}{(\Delta-\alpha_2)(\Delta+\alpha_1)}.$$

Derivation in words:

1. **Define the conditional part.** $\zeta$ is the energy of $|11\rangle$ *beyond* the sum of the single-excitation energies, the part not explained by single-qubit physics.
2. **Second-order repulsion.** $|11\rangle$ couples to $|02\rangle$ and $|20\rangle$ with matrix element $\sqrt 2\,g$ each (the $\sqrt 2$ is the bosonic $\langle 2|a^\dagger|1\rangle$ enhancement).
3. **Energy denominators.** With $\Delta=\omega_1-\omega_2$, the angular-frequency denominators are $(E_{11}-E_{02})/\hbar=\Delta-\alpha_2$ and $(E_{11}-E_{20})/\hbar=-(\Delta+\alpha_1)$. Thus
   $$\delta \omega_{11}= \frac{2g^2}{\Delta-\alpha_2}-\frac{2g^2}{\Delta+\alpha_1}.$$
   The single-excitation shifts cancel from $\zeta$, leaving the signed conditional shift.
4. **Combine.** The two signed contributions give the compact form with $(\alpha_1+\alpha_2)$ on top.
5. **The crucial limit.** As $|\alpha_{1,2}| \to \infty$ (ideal two-level systems), $\zeta \to 0$. **$ZZ$ is a transmon effect**: it exists precisely *because* transmons are weakly anharmonic. Anharmonicity is essential, not incidental.

![Residual ZZ shift versus qubit-qubit detuning on a symmetric log scale: small far from the poles, diverging at the two avoided crossings where 11 meets 02 and 20, the same curve that is an idle error far away and the CZ resource at the pole](figures/08-zz-vs-detuning.png)

*The chapter's central theme in one curve: $\zeta_{ZZ}(\Delta)$ for $g/2\pi=12$ MHz, $\alpha_{1,2}/2\pi=-300$ MHz. Far from the poles it is a small, always-on idle **error**. It diverges at $\Delta=\alpha_2$ (the $|11\rangle$-$|02\rangle$ crossing, where the CZ gate deliberately operates) and at $\Delta=-\alpha_1$ ($|11\rangle$-$|20\rangle$). The idle nuisance and the gate resource are the same physics at different detunings.*

The same exchange Hamiltonian that gives idle $ZZ$ also creates the avoided crossings used for CZ, but the idle shift and the pulsed gate phase are not the same measured quantity. Near a CZ operating point, compute $\zeta_{ZZ}(t)$ from the instantaneous dressed eigenenergies instead of using the far-detuned perturbative expression above.

## The CZ gate via the $|11\rangle$-$|02\rangle$ avoided crossing

Tune the qubits so $|11\rangle$ and $|02\rangle$ become nearly degenerate. The $\{|11\rangle,|02\rangle\}$ block, coupled by $\sqrt 2\,g$, diagonalizes into an **avoided crossing** with minimum gap

$$\Delta_\text{gap} = 2\sqrt 2\, g \quad\text{at resonance.}$$

(Note the $2\sqrt 2$, not $2g$: the $\sqrt 2$ is the $1\to 2$ bosonic matrix element, easy to drop.)

![Avoided crossing between the two-excitation states 11 and 02: dashed and dotted diabatic lines cross while the coupled solid branches repel with a minimum gap of two root two g, with the flat single-excitation reference levels below and the worked-example dwell point marked](figures/08-cz-crossing.png)

*The $\{|11\rangle,|02\rangle\}$ block vs. the detuning $\delta$ of $|11\rangle$ from $|02\rangle$ ($g/2\pi=12$ MHz). Dashed ($|11\rangle$) and dotted ($|02\rangle$): bare (diabatic) states. Solid: hybridized branches, repelling with minimum gap $2\sqrt2\,g/2\pi\approx34$ MHz. The gate trajectory parks far away, approaches the crossing (the worked example dwells at $\delta/2\pi=50$ MHz, dot), and returns; the level repulsion $\zeta$ picked up along the way integrates to the conditional phase $\pi$. The $|01\rangle,|10\rangle$ references are unaffected.*

Now bring the qubits adiabatically toward the crossing and back. Along the path all computational states acquire dynamical phases, including large one-qubit phases on $|01\rangle$ and $|10\rangle$. Calibration or virtual-Z frame updates remove those single-qubit phases; the entangling content is the signed conditional angular frequency $\zeta_{ZZ}(t)$. The accumulated **conditional phase** includes the Schrodinger phase sign, and the gate condition is

$$\phi_\text{cond} = -\int \zeta_{ZZ}(t)\,dt \pmod{2\pi}, \qquad \phi_\text{cond}=\pi \ \text{for CZ}.$$

It is essential to define the gate phase as the *conditional* phase, not a vague "extra phase." Only the part of $|11\rangle$'s phase **not** explained by single-qubit phases counts:

$$\phi_{11} = \phi_\text{actual} - \phi_{01} - \phi_{10} + \phi_{00} = \pi \;\Rightarrow\; |11\rangle \to -|11\rangle,$$

after compensating the one-qubit phases. That conditional sign flip is the controlled-Z action, $\text{CZ}=\mathrm{diag}(1,1,1,-1)$.

**The central tradeoff.** Going fast risks Landau-Zener leakage into $|02\rangle$. For $H/\hbar=(\epsilon/2)\sigma_z+V\sigma_x$, with $\epsilon$ and $V$ in angular-frequency units,
$$ P_\text{LZ} \approx \exp\!\left[-\frac{\pi \Delta_\text{gap}^2}{2|\dot\epsilon|}\right], \qquad \Delta_\text{gap}=2|V|. $$
Faster gates need a larger conditional shift $\zeta$, so the fixed integrated phase $\pi$ accumulates sooner; it is obtained by larger $g$ or a closer approach to the crossing. For a fixed linear sweep, larger $g$ increases the gap and suppresses Landau-Zener transitions; leakage grows when the trajectory is made faster or closer without adequate shaping. The fix is not raw speed but a **shaped trajectory** (the "fast-adiabatic"/Martinis-style pulse, DRAG-like derivative shaping). Two ways to run CZ in practice: (a) adiabatic flux tuning into the crossing, and (b) diabatic/resonant approaches; refinements include bipolar "net-zero" flux pulses and tunable-coupler CZ gates.

### Worked example, adiabatic CZ (all numbers illustrative)

Two flux-tunable transmons, $g/2\pi = 12$ MHz, $\alpha/2\pi = -300$ MHz each, $T_1=T_2=80\,\mu$s.

| Step | Quantity | Estimate |
|---|---|---|
| 1, avoided-crossing gap | $\Delta_\text{gap}/2\pi = 2\sqrt 2\,g/2\pi$ | $2(1.414)(12) \approx 34$ MHz |
| 2, conditional shift at dwell | $\zeta/2\pi \approx (\sqrt 2 g)^2/\delta$, $\delta/2\pi=50$ MHz | $(16.97)^2/50 \approx 5.8$ MHz |
| 3, gate time for $\pi$ phase | $t_\text{gate}\approx 1/(2\,\zeta_\text{Hz})$ | $1/(2\cdot 5.8\times10^6) \approx 86$ ns |
| 4, leakage (Landau-Zener) | $P_\text{LZ}\sim \exp[-\pi \Delta_\text{gap}^2/(2\vert\dot\epsilon\vert)]$ | requires the actual trajectory; shaping alone does not specify a number |
| 5, decoherence floor | $\varepsilon_\text{dec}\sim \frac{t_\text{gate}}{2}(1/T_1+1/T_2)$ | $86\text{e-}9\cdot 25000/2 \approx 1.1\times10^{-3}$ |

(In step 2, $\delta$ is the *dwell detuning*: how far $|11\rangle$ is parked from $|02\rangle$ at the closest approach, not to be confused with the qubit-qubit detuning $\Delta$. In step 3, $\zeta_\text{Hz}=\zeta/2\pi$ is the conditional shift as an ordinary frequency, which is why the $2\pi$ disappears.)

The dwell estimate is perturbative: the isolated two-state block instead gives $(\sqrt{50^2+4(16.97)^2}-50)/2\approx5.22$ MHz and a dwell of about 96 ns. Neither includes ramp phases, the spectator level, or pulse-dependent leakage.

**Takeaway:** the *same* $g$ sets the gap (1), the conditional shift that powers the gate (2), the gate time (3), and the leakage risk (4); and coherence (5) puts a hard $\sim10^{-3}$ floor under all of it. That is why two-qubit gates dominate the error budget and sit near the surface-code threshold.

## Tunable couplers, making $g$ switchable

Insert a third element (a tunable transmon/SQUID) between the qubits. Now there are **two coupling paths** that *interfere*, the direct one and an indirect one through a virtual coupler excitation (circuit (b) in the coupling figure above):

$$g_\text{eff} \approx g_\text{direct} + \frac{g_1 g_2}{2}\!\left(\frac{1}{\Delta_1} + \frac{1}{\Delta_2} - \frac{1}{\Sigma_1} - \frac{1}{\Sigma_2}\right),\qquad \Sigma_i=\omega_i+\omega_c .$$

The indirect term's *sign* is set by the coupler frequency, where $\Delta_i=\omega_i-\omega_c$ are signed qubit-coupler detunings in this convention, so flux-tuning the coupler can make the two paths cancel. The counter-rotating $1/\Sigma_i$ terms are smaller (Yan *et al.* keep them), but they shift the flux at which the cancellation happens; drop them and you have the rotating-wave form.

```mermaid
flowchart TD
  Q1["Qubit 1"] -->|"g_direct"| Q2["Qubit 2"]
  Q1 -->|"g1"| C["Coupler<br/>(tunable)"]
  C -->|"g2"| Q2
  subgraph ops ["operating points"]
    direction TD
    OFF["flux A:<br/>g_eff = direct<br/>+ indirect = 0"]
    ON["flux B:<br/>g_eff large<br/>(gate on)"]
  end
  C -.-> ops
  note["indirect path<br/>g1*g2*(1/D1+1/D2)/2<br/>sign set by coupler"]
  note -.->|"cancels direct<br/>at OFF"| OFF
```

Crucially, $g_\text{eff}=0$ and $\zeta_{ZZ}=0$ occur at generally *different but engineerable* flux points. The real design problem is making **both** small at the operating point, a high on/off ratio with low idle crosstalk. (A common misconception: the coupler does *not* null $g_\text{eff}$ everywhere, and the $ZZ$ null is nearby but not identical.)

## Cross-resonance: all-microwave entanglement

Tunable approaches need flux lines. The **cross-resonance (CR)** gate avoids them: keep two *fixed-frequency* qubits statically coupled (strength $J$), and drive the **control** qubit at the **target's** frequency. The static coupling transmits a weak resonant tone to the target whose amplitude depends on the control's state (and flips sign in the straddling window $0<\Delta<-\alpha_c$, where the target sits between the control's two lowest transitions): a $ZX$ interaction.

$$H_\text{CR} \approx \underbrace{\Omega_d\,\frac{J\alpha_c}{\Delta(\Delta+\alpha_c)}}_{\mu_{ZX}}\frac{ZX}{2} \;+\; \nu\, IX \;+\;\text{(IY, ZI, ZZ terms)}.$$

Derivation sketch: drive the control off-resonantly; it barely moves, but the dispersive coupling makes the target see a control-state-dependent X drive. Schrieffer-Wolff expansion in $J/\Delta$ and $\Omega_d/\Delta$ gives the leading $ZX$ rate up to sign and frame conventions, where $\alpha_c$ is the driven control qubit's anharmonicity and, in this formula, $\Delta = \omega_\text{control}-\omega_\text{target}$ (the labeling matters: the pole sits at the *control's* $|1\rangle\!\to\!|2\rangle$ collision). The perturbative formula fails near the collision $\Delta+\alpha_c\approx0$.

The raw gate is **not** a clean $ZX$; calibration must remove spurious terms:

| Term | Origin | Useful? | How handled |
|---|---|---|---|
| $ZX$ | conditioned drive via coupling $J$ | **yes** (entangling) | keep, calibrate to $\pi/2$ |
| $IX$ | drive transmitted via $J$ ($\propto J\Omega_d/(\Delta+\alpha_c)$) plus classical crosstalk | no | cancel with target tone or echo |
| $ZI/IZ$ | Stark shifts | no | frame change / calibration |
| $ZZ$ | higher levels | no | echo / tunable detuning |

**Echoed-CR**: insert a control $\pi$-pulse and flip the drive phase halfway. The echo cancels selected single-qubit and drive-odd terms by combining control pi pulses with drive phase reversal; the desired ZX term is retained after choosing the calibrated frame. Because the rate is $\propto J\Omega_d/\Delta$ with all factors small, CR is intrinsically **slower** (hundreds of ns). And the $1/[\Delta(\Delta+\alpha_c)]$ structure makes the rate diverge near $\Delta\approx0$ and $\Delta\approx-\alpha_c$ (where the perturbative picture breaks down and unwanted transitions turn on) and shrink quickly outside the straddling window: this is the **frequency-collision** problem that makes fixed-frequency CR processors demand careful frequency targeting.

A calibrated echoed-CR pulse usually realizes $ZX_{\pi/2}=\exp[-i(\pi/4)Z\otimes X]$ up to echoed terms and frame phases; single-qubit rotations then compile it to CNOT. Likewise, $\mathrm{CNOT}=(I\otimes H)\,\mathrm{CZ}\,(I\otimes H)$.

## The iSWAP family

Instead of routing through $|02\rangle$, bring $|01\rangle$ and $|10\rangle$ onto resonance ($\Delta=0$). Now the exchange acts within the degenerate single-excitation subspace, where $H_\text{int}=g\,\sigma_x$ (with $|01\rangle,|10\rangle$ as the basis), a Rabi-like rotation:

$$U_\text{exch}(t)=\exp\!\big[-i g t\,(\sigma_+^{(1)}\sigma_-^{(2)}+\text{h.c.})\big],\quad |01\rangle \to \cos(gt)\,|01\rangle - i\sin(gt)\,|10\rangle.$$

The only knob is the dwell angle $\theta = gt$, plotted in panel (b) of the two-resonance figure above:

- $gt=\pi/2$: full swap, the `-i` version of iSWAP for the positive-$g$ Hamiltonian above: $|01\rangle\to -i|10\rangle,\;|10\rangle\to -i|01\rangle$. The sign convention for $g$ and single-qubit phases determines whether this is written as iSWAP or iSWAP$^\dagger$.
- $gt=\pi/4$: $\sqrt{\text{iSWAP}}$, maximally entangling, a common native gate on tunable-coupler chips.

This is the **same** $g$ as the CZ avoided crossing. iSWAP and CZ are two corners of one physics: iSWAP uses the $|01\rangle$-$|10\rangle$ resonance, CZ uses $|11\rangle$-$|02\rangle$, and the **fSim** (fermionic-simulation) family continuously interpolates swap angle $\theta$ and conditional phase $\phi$ on tunable-coupler hardware.

## Why entangling gates are the hard part

Frame the two-qubit error as a sum of channels, $\varepsilon_\text{2Q}\approx \varepsilon_\text{coh}+\varepsilon_\text{leak}+\varepsilon_\text{dec}$. For a heuristic error-probability estimate, the decoherence floor scales as

$$\varepsilon_\text{dec}\sim \frac{t_\text{gate}}{2}\left(\frac{1}{T_1}+\frac{1}{T_2}\right).$$

The leading prefactor (here $1/2$) is an order-unity number that depends on the fidelity convention (process vs average) and on the number of qubits involved; we keep it explicit and fixed so the same expression reproduces the worked estimate above and the table below.

| Error channel | Scaling | Illustrative size | Mitigation |
|---|---|---|---|
| Decoherence | $\frac{t_\text{gate}}{2}(1/T_1+1/T_2)$ | $\sim 1\text{ to }3\times10^{-3}$ | shorter gates, better $T_1/T_2$ |
| Leakage to $\vert 02\rangle$ | adiabaticity | $\sim 10^{-4}\text{ to }10^{-3}$ | fast-adiabatic / DRAG pulses |
| Residual $ZZ$ | unwanted phase $\sim \zeta t_\text{gate}$; infidelity $O[(\zeta t_\text{gate})^2]$ | variable | tunable coupler / echo |
| Coherent miscalibration | amplitude/phase error | $\sim 10^{-4}$ | interleaved RB tune-up |

*(All numbers illustrative and hardware-dependent.)* Because $t_\text{gate}$ (tens of ns) is a non-negligible fraction of $T_1,T_2$ (tens-to-hundreds of $\mu$s), the decoherence floor alone is already $\sim10^{-3}$, which is why two-qubit errors dominate the budget and largely decide whether a device operates below the QEC threshold.

**How is the error actually measured?** The quoted $\sim$0.1-1% comes from **interleaved randomized benchmarking (RB)**: run random sequences of Clifford gates with and without the target two-qubit gate interleaved (the target must itself be a Clifford, such as CZ or CNOT; see [Chapter 11](11-benchmarking.md)), fit each decay of survival probability versus sequence length, and take the ratio of the two decay parameters. The fitted decay rates are insensitive to state-prep and measurement errors, and the ratio removes the reference Cliffords' error, isolating the target gate's average error.

## Mechanism comparison

| Gate | Native interaction | Tunable elements | What you sweep/drive | Speed (illustrative) | Main error channel | Platform |
|---|---|---|---|---|---|---|
| CZ (avoided crossing) | $ZZ$ / $\vert 11\rangle$-$\vert 02\rangle$ | flux on qubit/coupler | frequency into crossing | fast (tens of ns) | leakage to $\vert 02\rangle$ | flux-tunable transmons |
| iSWAP / $\sqrt{\text{iSWAP}}$ | exchange | resonant tuning / coupler | $\vert 01\rangle$-$\vert 10\rangle$ resonant | fast | residual $ZZ$ | tunable-coupler chips |
| Cross-resonance | $ZX$ | none (fixed freq) | $\mu$wave on control@target | slower (hundreds of ns) | spurious $IX/ZZ$, collisions | fixed-frequency transmons |

## Common pitfalls

- **"$ZZ$ is separate from CZ."** They share avoided-crossing physics: idle $ZZ$ is the small perturbative always-on conditional phase rate, while CZ deliberately changes the spectrum to accumulate a calibrated conditional phase.
- **"This residual-$ZZ$ and avoided-crossing CZ mechanism would survive in ideal two-level qubits."** No: this transmon mechanism vanishes as the noncomputational levels are pushed away. Exchange-coupled two-level qubits can still make iSWAP-like entanglers, and CZ can then be synthesized from two iSWAP-family entanglers plus one-qubit rotations, or generated directly by a true longitudinal coupling.
- **"The avoided-crossing gap is $2g$."** It is $2\sqrt 2\,g$; the $\sqrt 2$ is the $\langle 2|a^\dagger|1\rangle$ bosonic factor.
- **"Cross-resonance gives a clean $ZX$."** Raw CR also produces $IX$, $ZI/IZ$, and $ZZ$; a usable CNOT needs an echo and calibration.
- **"Faster is always better."** Speed fights adiabaticity: go too fast and you leak into $|02\rangle$. The optimum is a *shaped* trajectory.
- **"A tunable coupler turns $g$ fully off everywhere."** It nulls transverse $g_\text{eff}$ at one flux; the residual-$ZZ$ null is nearby but not identical.

## Key takeaways

- Entanglement requires a real physical interaction; **capacitive coupling** gives an always-on exchange $g(\sigma_+\sigma_-+\sigma_-\sigma_+)$, with $g$ fixed by geometry and frequencies, not a free knob.
- **Residual $ZZ$** is second order in $g$, requires anharmonicity, and is a dominant idle error produced by the same couplings used for entangling gates.
- The **CZ gate** integrates the conditional phase $\phi_{11}=\phi_\text{actual}-\phi_{01}-\phi_{10}+\phi_{00}=\pi$ at the $|11\rangle$-$|02\rangle$ crossing (gap $2\sqrt 2\,g$); speed fights leakage, so trajectories are shaped.
- **Tunable couplers** cancel direct + indirect paths to null $g_\text{eff}$ (and, separately, $ZZ$).
- **Cross-resonance** entangles fixed-frequency qubits via a $ZX$ term ($\propto J\Omega_d/\Delta$ up to convention factors) but needs echoing and frequency-collision avoidance; **iSWAP/$\sqrt{\text{iSWAP}}$** and CZ are two corners of one exchange physics, unified by the fSim family.
- Two-qubit gates dominate the error budget; their rates are measured by **interleaved RB**.

## Go deeper

- DiCarlo et al., "Demonstration of two-qubit algorithms with a superconducting quantum processor," *Nature* (2009), the adiabatic CZ via $|11\rangle$-$|02\rangle$ ([arXiv:0903.2030](https://arxiv.org/abs/0903.2030)).
- Yan et al., "Tunable Coupling Scheme for Implementing High-Fidelity Two-Qubit Gates," *Phys. Rev. Applied* (2018) ([arXiv:1803.09813](https://arxiv.org/abs/1803.09813)), direct+indirect path cancellation that nulls $g_\text{eff}$.
- Magesan & Gambetta, "Effective Hamiltonian models of the cross-resonance gate," *Phys. Rev. A* (2020) ([arXiv:1804.04073](https://arxiv.org/abs/1804.04073)), the $ZX/IX/ZZ$ decomposition and $J\Omega/\Delta\cdot\alpha/(\alpha+\Delta)$ scaling.
- Krantz et al., "A Quantum Engineer's Guide to Superconducting Qubits," *Appl. Phys. Rev.* (2019) ([arXiv:1904.06560](https://arxiv.org/abs/1904.06560)), the lumped-element $g$, the CZ crossing, CR, iSWAP, and the error budget.
- Blais, Grimsmo, Girvin, Wallraff, "Circuit Quantum Electrodynamics," *Rev. Mod. Phys.* (2021) ([arXiv:2005.12667](https://arxiv.org/abs/2005.12667)), rigorous coupling-Hamiltonian, dispersive-shift, and $ZZ$ derivations.

---

Back to [project README](../README.md) · [Tutorial index](./README.md)
