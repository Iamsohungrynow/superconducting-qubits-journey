# 11 · Calibration & Benchmarking

> **Study companion:** [what to run and chapter checkpoints](learning-path.md) · [notation](00-notation.md) · [paper map](paper-map.md)

We now have a transmon at frequency $\omega_q$, a dispersive readout (Ch. 6), and pulses that implement gates (Ch. 7). But "implement a gate" hides a question: *how good is it, really?* A pulse that looks perfect on an oscilloscope can still leave the qubit slightly over-rotated, slightly off-resonance, or leaking into the $|2\rangle$ state. **Calibration** is the loop that tunes the knobs; **benchmarking** is how we assign an honest number to what we built. This chapter is about both, and about how to read the resulting fidelities without fooling yourself.

## Calibration is a feedback loop, not a checklist

Every gate depends on a handful of physical parameters, each found by a dedicated *sweep-and-fit* experiment. Crucially, these parameters **drift**: frequencies wander with temperature and two-level-system noise on hour-to-day timescales, so the whole set is re-run periodically. Calibration and benchmarking are one closed cycle: you tune, you grade, and if the grade slips you tune again.

```mermaid
flowchart TD
    A["Spectroscopy<br/>coarse w_q (~MHz)"] --> B["Ramsey<br/>fine w_q + T2*<br/>(~kHz)"]
    B --> C["Rabi<br/>pi amplitude"]
    C --> D["DRAG / AllXY<br/>drive phase,<br/>leakage"]
    D --> E["Readout cal<br/>chi, freq,<br/>power, IQ"]
    E --> F["RB / IRB<br/>grade the gates"]
    F --> G{"r within target<br/>and near<br/>coherence floor?"}
    G -->|"NO: drift<br/>re-tune"| B
    G -->|"YES"| H["Run circuits"]
```

The individual steps:

- **Qubit frequency $\omega_q$: coarse.** Drive continuously while sweeping the drive frequency and watch the excited-state population. You get a Lorentzian; its center is $\omega_q/2\pi$ to ~MHz precision when quoted in Hz.
- **Qubit frequency $\omega_q$: fine, plus $T_2^*$ (Ramsey).** Two $\pi/2$ pulses separated by a delay $\tau$ convert a small detuning into a beat. If the fitted beat is $\Delta f$ in Hz, then $\delta\omega=2\pi\Delta f$. This is kHz-level and is how you track drift.
- **Pulse amplitude (Rabi).** Sweep drive amplitude (or duration), fit the Rabi oscillation, pick the amplitude giving exactly a $\pi$ rotation.
- **DRAG & leakage.** A transmon is only weakly anharmonic ($\alpha/2\pi \sim -200$ MHz, illustrative), so a fast pulse has spectral weight at the $1\!\leftrightarrow\!2$ transition and *leaks* into $|2\rangle$. The **DRAG** technique adds a quadrature component proportional to the derivative of the main pulse to cancel that leakage and the associated phase error; the DRAG coefficient is itself a calibrated knob.
- **AllXY fine-tuning.** A fixed sequence of 21 pulse pairs, each drawn from the identity and $\pi$ and $\pi/2$ rotations about the $X$ and $Y$ axes, whose ideal outcome is a known staircase. Different error types (amplitude, detuning, DRAG phase) deform the staircase in characteristic, distinguishable ways, which makes AllXY a cheap, sensitive diagnostic for the residuals Rabi/Ramsey miss.
- **Readout.** Calibrate $\chi$, choose the readout frequency and power that best separate the $|0\rangle$/$|1\rangle$ pointer states in the IQ plane, and fit the discrimination boundary. (More below: the full story is the *assignment matrix*.)

### The engine underneath: error amplification

A 1% amplitude error is invisible in one $\pi$ pulse but obvious after 50. If a gate over-rotates by a small angle $\epsilon$ per application, repeating it $N$ times grows the residual as $N\epsilon$, so you read the error off the **slope/curvature of survival vs $N$**, far below the single-shot noise floor. Repeated-gate tune-ups amplify coherent errors deliberately. AllXY diagnoses errors with pulse pairs, while RB randomizes gates to estimate average decay; they are complementary protocols.

> **Intuition.** Tuning a gate by eye is like checking a clock against one tick. Run it for an hour (apply the gate hundreds of times) and a tiny rate error becomes minutes of visible drift you can correct.

### The Ramsey fringe, derived

$$
\begin{aligned}
P_{\text{Ramsey}}(\tau)
&= \tfrac{1}{2}\left[1 + e^{-\tau/T_2^*}\cos(\delta\omega\,\tau + \phi)\right] \\
&= \tfrac{1}{2}\left[1 + e^{-\tau/T_2^*}\cos(2\pi\Delta f\,\tau + \phi)\right].
\end{aligned}
$$

![Ramsey fringe: probability oscillating at the detuning frequency inside a decaying envelope, with the envelope dashed and annotations showing that the fringe period gives the detuning and the envelope gives T2 star](figures/11-ramsey-fringe.png)

*A Ramsey fringe ($\Delta f = 250$ kHz, $T_2^* = 10\,\mu$s): the oscillation period reads out the detuning (frequency calibration), the decaying envelope (dashed) reads out $T_2^*$. One experiment, two numbers.*

Step by step:

1. The first $\pi/2$ pulse maps $|0\rangle$ to an equator superposition: $(|0\rangle+|1\rangle)/\sqrt{2}$ for a Y90, or $(|0\rangle-i|1\rangle)/\sqrt{2}$ for the X90 of Chapter 07, which only shifts the phase reference $\phi$.
2. During the delay $\tau$ the Bloch vector precesses in the rotating frame at the detuning $\delta\omega = \omega_{\text{drive}} - \omega_q = 2\pi\Delta f$, accumulating phase $\delta\omega\,\tau$.
3. Dephasing randomizes that phase across the ensemble; averaging gives a contrast factor $e^{-\tau/T_2^*}$ (or a *Gaussian* $e^{-(\tau/T_2^*)^2}$ when slow $1/f$ noise dominates).
4. The second $\pi/2$ pulse converts accumulated phase into population: projecting back gives $P=\tfrac12[1+e^{-\tau/T_2^*}\cos(\delta\omega\tau+\phi)]$.
5. **Fit:** the oscillation frequency $\to |\Delta f|$ unless the IQ phase convention or a deliberately signed offset supplies the sign; the envelope $\to T_2^*$. With $\delta\omega=\omega_{\text{drive}}-\omega_q$, estimate $\omega_q=\omega_{\text{drive}}-\delta\omega$, so set $f_{d,\mathrm{new}}=f_d-\Delta f_{\rm signed}$. If the sign is unknown, test both directions or use phase-sensitive Ramsey.

## Randomized benchmarking (RB)

The naive way to grade a gate (run it, do tomography, compare to ideal) is contaminated by *state-preparation and measurement* (SPAM) errors, which can dwarf the gate error. RB sidesteps this.

**The recipe.** Choose a set of sequence lengths $m$. For each $m$, draw $K$ random Clifford sequences; append the unique recovery Clifford that inverts the sequence (ideally returning to $|0\rangle$). Measure ground-state survival, average over the $K$ sequences, and fit

$$ F(m) = A\,p^{\,m} + B. $$

Here $A$ and $B$ absorb time-independent SPAM into *offset and amplitude*, so the **decay rate $p$ is SPAM-robust** under the RB model.

![Two circuit diagrams on one qubit starting in |0>. Standard RB: random Clifford gates C1, C2, C3 through Cm followed by a green recovery Clifford and a measurement of survival probability. Interleaved RB: the same, with an orange gate G inserted after every random Clifford](figures/11-rb-sequence.png)

*Randomized benchmarking in two lines. Because the recovery gate undoes the whole random sequence, an ideal device always returns to $|0\rangle$; errors make the survival probability decay with length $m$. Interleaving the gate $G$ under test makes the decay faster by approximately the amount $G$ contributes, which interleaved RB (below) extracts.*

### Why one number? The twirl

The deep reason RB works is *twirling*: for time-stationary, Markovian, trace-preserving errors that remain in the computational subspace and are gate-independent (or only weakly gate-dependent), averaging $\Lambda$ over the Clifford group collapses it to a **depolarizing channel** described by a single parameter $p$.

$$ \Lambda_{\text{dep}}(\rho) = p\,\rho + (1-p)\,\frac{\mathbb{I}}{d}, \qquad \overline{\Lambda}(\rho) = \int d\mu(C)\, C^{\dagger}\,\Lambda\!\left(C\rho C^{\dagger}\right)C $$

1. A general channel has many parameters (write it as a **Pauli transfer matrix**: the matrix recording how each of $I, X, Y, Z$ maps under the channel).
2. Average it over the group (twirl).
3. By construction the twirled channel commutes with every group element. Because the Clifford group is a **unitary 2-design**, the traceless subspace is irreducible under this action, so by Schur's lemma the twirled channel can only be a scalar multiple of the identity there.
4. Hence, under those assumptions, $\overline{\Lambda}$ is fixed by *one* number $p$: keep $\rho$ with probability $p$, replace it by $\mathbb{I}/d$ with probability $1-p$.
5. Composing $m$ such steps multiplies the $p$'s $\Rightarrow p^m$. SPAM enters only as the constants $A$ (initial-state/readout contrast) and $B$ (asymptote, $\sim 1/d$).
6. Leakage is outside this model; it must be measured separately, for example with leakage/seepage RB. With qutrit-sensitive readout, one often fits the leakage population as
   $$P_{\rm leak}(m)=P_\infty+[P_{\rm leak}(0)-P_\infty](1-L-S)^m,\qquad P_\infty=\frac{L}{L+S},$$
   where $L$ is leakage out of the computational subspace and $S$ is seepage back. AllXY is useful for phase/amplitude/DRAG residuals, but it is not a substitute for $P_2$ readout or leakage/seepage RB.

The average error per Clifford follows:

$$ r = \frac{(d-1)(1-p)}{d}, \qquad d = 2^{n}, \qquad F_{\text{avg}} = p + \frac{1-p}{d} = 1 - r. $$

> **Pitfall.** $r$ is per **Clifford**, not per physical gate. How many native pulses a single-qubit Clifford takes depends on the compiler: 1.875 on average for the gate set $\{I,\pm X/2,\pm Y/2,X,Y\}$, but exactly 1.0 X90 when $Z$ rotations are virtual (Chapter 07). The native-gate error is roughly $r$ divided by that number, so always state which one you used.

![Randomized benchmarking decay curves: two curves with identical decay constant but different SPAM offsets, plus a faster-decaying interleaved curve, showing that SPAM moves only the amplitude and offset while gate error alone sets the decay](figures/11-rb-decay.png)

*Three RB decays. The solid and dashed curves have **the same $p$** (same gate error $r$); they differ only in SPAM, which rescales $A$ and shifts $B$ but cannot mimic a different decay rate. The dotted curve is an interleaved experiment (Section below): the extra per-step error of the interleaved gate shows up as a genuinely faster decay.*

### Interleaved RB (IRB): isolating one gate

Run reference RB (decay $p_{\text{ref}}$), then a second experiment with the **target gate (a Clifford) inserted after every random Clifford** (decay $p_{\overline{C}}$):

$$ r_{\text{gate}} = \frac{d-1}{d}\left(1 - \frac{p_{\overline{C}}}{p_{\text{ref}}}\right), \qquad \left|\,r_{\text{gate}}^{\text{est}} - r_{\text{gate}}\,\right| \le E. $$

The point estimate divides out the Clifford "carrier" error. But real errors aren't exactly depolarizing, so Magesan *et al.* (2012) give an explicit **systematic bound $E$** (a function of $p_{\text{ref}}, p_{\overline{C}}$). If $E$ is comparable to $r_{\text{gate}}$, quote the result with that caveat, not to three significant figures.

## Cross-entropy benchmarking (XEB)

RB needs a group structure; for generic gates on many qubits it gets unwieldy. XEB, the metric behind "quantum supremacy", runs **random circuits** and compares the measured bitstring distribution to one an ideal simulator predicts:

$$ F_{\text{XEB}} = 2^{n}\,\big\langle P_{\text{ideal}}(x_{\text{meas}})\big\rangle_{x\sim\text{exp}} - 1 \;\approx\; \prod_{g}(1-e_g). $$

1. A random circuit produces a **Porter-Thomas** output distribution: ideal probabilities are exponentially distributed, so a few bitstrings are strongly favored ("speckle" from constructive interference).
2. Ideal sampling lands preferentially on those favored strings: $\sum_x P_{\text{ideal}}(x)^2 \approx 2/2^n$. Uniform noise gives $\sum_x (1/2^n)P_{\text{ideal}}(x) = 1/2^n$.
3. Defining $F_{\text{XEB}} = 2^n\langle P_{\text{ideal}}\rangle - 1$ sends ideal $\to 1$, uniform noise $\to 0$.
4. Under a **digital error model**, each faulty gate scrambles weight into the uniform background, so surviving coherent weight *multiplies*: $F_{\text{XEB}} \approx \prod_g (1-e_g) \approx e^{-\sum_g e_g}$. This per-cycle product lets you predict full-circuit fidelity from individual gate errors and cross-check.

> **Pitfall.** XEB needs a *trusted classical simulation* of the ideal amplitudes, assumes the digital error model, and shallow-circuit linear-XEB spoofing results are known. It is a statistical test, not a proof of correctness.

## Readout: the assignment (confusion) matrix

The scalar readout fidelity is only the one-qubit shadow of a matrix. Prepare each computational basis state, histogram the discriminated outcomes, and stack those histograms as columns:

$$ M_{ij} = \Pr(\text{measure } i \mid \text{prepared } j), \qquad \vec{p}_{\text{true}} = M^{-1}\,\vec{p}_{\text{meas}}, \qquad F_a = 1 - \tfrac12\big[P(1|0)+P(0|1)\big]. $$

| $M$ | prepared $0$ | prepared $1$ |
|-----|------|------|
| **measured 0** | $0.97$ | $0.06$ |
| **measured 1** | $0.03$ | $0.94$ |

With raw measured $\vec p_{\text{meas}}=[0.55,\,0.45]$, inverting gives $\vec p_{\text{true}}=M^{-1}\vec p_{\text{meas}}\approx[0.538,\,0.462]$, and $F_a = 1-\tfrac12(0.03+0.06)=0.955$ (illustrative).

> **Pitfall.** Naive $M^{-1}$ can return **negative probabilities** and amplifies statistical noise, and the full matrix is $2^n\times 2^n$, exponential to calibrate. Use constrained least-squares / iterative unfolding (keep counts $\ge 0$) and tensor-product or subset approximations. And note: $F_a$ is reported **separately**; RB deliberately removes readout error from the gate number.

## Coherent vs incoherent errors, the deepest trap

Two gates with identical $r$ can behave completely differently in a deep circuit.

![Three panels. (a) A dashed unit circle with a smaller solid blue circle inside and inward arrows: a stochastic error shrinks the Bloch sphere. (b) A red unit circle with a state arrow tilted by an angle N epsilon from the vertical: a coherent error rotates the sphere rigidly. (c) Log-log plot of average infidelity versus number of gates for an error per gate of ten to the minus four: the depolarizing curve rises with slope one, the over-rotation curve with slope two, reaching about 0.6 after 100 gates](figures/11-coherent-vs-incoherent.png)

*Same average error per gate, very different futures. A depolarizing error (a) loses a little information every time, and infidelity grows linearly with depth. A small systematic over-rotation (b) loses nothing, but its angles add coherently, so infidelity grows quadratically (c): after 100 gates at $r=10^{-4}$ the depolarizing qubit is at 1% infidelity while the over-rotated one is past 50%.*

- **Incoherent** errors randomize rather than apply a fixed rotation. Depolarization shrinks the Bloch sphere uniformly; dephasing shrinks the transverse components. In average fidelity they add roughly **linearly** with depth.
- **Coherent** (calibration/over-rotation) errors *rotate* the sphere rigidly; amplitudes can interfere constructively, so worst-case error can be much larger and accumulate **quadratically**. For a fixed average $r$, coherent errors are generally the more dangerous.

Standard RB reports coherent errors only through their average infidelity; it does not by itself tell you whether the error was coherent, stochastic, or dangerous in worst case. The SPAM-robust tool that separates them is **unitarity (purity) RB**: instead of survival probability, it tracks the *purity* of the output state vs sequence length. For the unital block $T$ of the Pauli-transfer matrix,

$$u=\frac{1}{d^2-1}\mathrm{Tr}(T^\dagger T).$$

Purity RB fits a decay $A u^{m-1}+B$. Depolarization drains purity; a pure over-rotation has $u\simeq1$ even when $r>0$, so a high $r$ with high unitarity flags a *coherent* error you can calibrate away. Unitarity flags coherent/unitary-like error but does not identify the error axis by itself.

## The coherence floor

Even with perfect control, $T_1$ and $T_2$ cap the fidelity:

$$ F_{\lim} = \frac{1}{6}\left[\,3 + e^{-\tau_g/T_1} + 2\,e^{-\tau_g/T_2}\,\right] \;\Longrightarrow\; r_{\lim} \approx \frac{\tau_g}{6}\left(\frac{1}{T_1} + \frac{2}{T_2}\right). $$

Model the gate as ideal unitary plus relaxation and total transverse decay over duration $\tau_g$; $T_2$ already includes the $T_1$ contribution via $1/T_2=1/(2T_1)+1/T_\phi$. Averaging the channel fidelity over the Bloch sphere (longitudinal axis $\propto e^{-\tau_g/T_1}$, two transverse axes $\propto e^{-\tau_g/T_2}$) gives $F_{\lim}$. Comparing measured $r$ to $r_{\lim}$ tells you whether you are **control-limited** ($r \gg r_{\lim}$, keep tuning) or **coherence-limited** ($r \approx r_{\lim}$, only longer $T_1/T_2$ or shorter gates help).

## Worked example (all values illustrative)

Single qubit, $n=1$, $d=2$. Fit $F(m)=A\,p^m+B$ → $A=0.49$, $B=0.50$, $p=0.999$.

- **Error per Clifford:** $r=\dfrac{(d-1)(1-p)}{d}=\dfrac{(1)(0.001)}{2}=5\times10^{-4}$, a "99.95%" Clifford. Check: $F_{\text{avg}}=p+(1-p)/d=0.999+0.0005=0.9995=1-r$. ✓
- **Per physical gate:** if the compiler averages ~1.5 native gates/Clifford, per-gate error $\approx r/1.5 = 3.3\times10^{-4}$.
- **Coherence-limited?** Take $T_1=80\,\mu$s, $T_2=60\,\mu$s, $\tau_g=30$ ns: $r_{\lim}\approx\frac{30\text{ ns}}{6}\left(\frac{1}{80\,\mu s}+\frac{2}{60\,\mu s}\right)=(5.0\times10^{-9})(45833)=2.3\times10^{-4}$ per 30 ns physical gate. Compare like with like: the inferred per-gate error $3.3\times10^{-4}$ is $\sim1.4\times$ this per-gate coherence floor. Equivalently, a 1.5-pulse Clifford has $r_{\lim,C}\approx1.5(2.3\times10^{-4})=3.5\times10^{-4}$, so the measured $5\times10^{-4}$ per Clifford is also $\sim1.4\times$ the Clifford floor. Further calibration of the same pulse buys little; longer $T_1/T_2$ (or a shorter gate, leakage permitting) is the lever.
- **IRB add-on:** $p_{\text{ref}}=0.999$, interleaved $X$-gate $p_{\overline C}=0.9982$ → $r_{\text{gate}}=\frac12\left(1-\frac{0.9982}{0.999}\right)=\frac12(0.0008)=4.0\times10^{-4}$. Here the smaller Magesan bound is $E=\frac12\left[\left|p_{\text{ref}}-p_{\overline C}/p_{\text{ref}}\right|+(1-p_{\text{ref}})\right]\approx6\times10^{-4}$, larger than the estimate itself, so quote $r_{\text{gate}}$ with that caveat.
- **XEB sketch:** $n=20$, $2^n=1{,}048{,}576$. If $\langle P_{\text{ideal}}\rangle=1.9\times10^{-6}$, then $F_{\text{XEB}}=1{,}048{,}576\times1.9\times10^{-6}-1\approx1.992-1=0.992$. Uniform sampling ($\langle P\rangle=1/2^n$) gives exactly $0$.

## Disambiguating the fidelity zoo

For an ideal target unitary $U$, process fidelity usually means the entanglement fidelity of $U^\dagger\circ\mathcal E$, equivalently $\chi_{00}$ in the ideal Pauli-process basis. It is related to average gate fidelity by

$$
F_{\rm avg}=\frac{dF_{\rm pro}+1}{d+1}, \qquad
F_{\rm pro}=\frac{(d+1)F_{\rm avg}-1}{d}.
$$

| Symbol | Name | Formula | Note |
|--------|------|---------|------|
| $p$ | depolarizing / decay parameter | fit of $A p^m+B$ | **SPAM-robust** under the RB model |
| $F_{\text{avg}}$ | average gate fidelity | $p+(1-p)/d$ | $=1-r$ |
| $F_{\text{pro}}$ | process / entanglement fidelity | $\frac{(d+1)F_{\text{avg}}-1}{d}$ | not directly equal to $F_{\text{avg}}$ |
| $r$ | avg error per **Clifford** | $(d-1)(1-p)/d$ | per Clifford, not per gate |
| per-gate error | physical-gate error | $\approx r\,/\,(\text{native pulses per Clifford})$ | divide by compiling factor |
| $F_a$ | readout assignment fidelity | $1-\tfrac12[P(1\vert 0)+P(0\vert 1)]$ | reported **separately** from RB |
| $F_{\text{XEB}}$ | linear-XEB estimator | $2^n\langle P_{\text{ideal}}\rangle-1$ | approximates circuit fidelity under the XEB noise model |

| Method | Measures | Needs | Scales? | Blind spots |
|--------|----------|-------|---------|-------------|
| **Standard RB** | avg error/Clifford $r$ | Clifford group + recovery | partial | coherent & worst-case errors |
| **Interleaved RB** | one gate's $r_{\text{gate}}$ | reference RB + interleaving | partial | systematic bound $E$ |
| **XEB** | full-circuit $F_{\text{XEB}}$ | random circuits + ideal sim | yes (until sim infeasible) | trusts error model; spoofable |
| **Unitarity/Purity RB** | coherence of the noise | purity estimation | partial | complements, not replaces, $r$ |

## Common pitfalls

- **"RB gives THE gate error."** No: it is an *average* over the Clifford group, not a single physical gate and not worst-case. Divide by the average native-gates-per-Clifford for a rough per-gate error.
- **"High fidelity = safe gate."** RB alone does not diagnose coherent accumulation; two gates with the same $r$ can diverge in deep circuits. Use unitarity RB and remember the diamond norm exists.
- **"$p$ is just readout error."** In the standard RB model, static SPAM lives in $A$ and $B$, not in $p$. Drift, leakage, or model failure still need residual checks.
- **"Readout fidelity is part of RB."** It is separate ($F_a$ / the assignment matrix).
- **"Just invert $M$."** Constrained least-squares / unfolding, not naive $M^{-1}$.
- **"Good single-qubit RB ⇒ good multi-qubit."** Isolated RB hides crosstalk; run **simultaneous/correlated RB**.

## Key takeaways

- Calibration is a **closed loop**: spectroscopy → Ramsey → Rabi → DRAG/AllXY → readout → RB/IRB, re-run to track drift; **error amplification** exposes errors below the noise floor.
- RB reports a **SPAM-robust** average error per Clifford because the **twirl** (Clifford = unitary 2-design) collapses in-subspace Markovian error to one depolarizing $p$.
- **IRB** isolates one gate (with a systematic bound $E$); **XEB** scales to large random circuits via the Porter-Thomas product model (but needs simulation and is spoofable).
- A fidelity is meaningful only with context: averaged not worst-case, floored by $T_1/T_2$ ($r_{\lim}$), separate from readout ($F_a$) and crosstalk, and not diagnostic of **coherent vs stochastic** errors unless you run unitarity RB.

## Go deeper

- E. Magesan, J. M. Gambetta, J. Emerson, *Scalable and Robust Randomized Benchmarking of Quantum Processes*, Phys. Rev. Lett. **106**, 180504 (2011), [arXiv:1009.3639](https://arxiv.org/abs/1009.3639).
- E. Magesan *et al.*, *Efficient Measurement of Quantum Gate Error by Interleaved Randomized Benchmarking*, Phys. Rev. Lett. **109**, 080505 (2012), [arXiv:1203.4550](https://arxiv.org/abs/1203.4550).
- J. Wallman, C. Granade, R. Harper, S. T. Flammia, *Estimating the Coherence of Noise*, New J. Phys. **17**, 113020 (2015), [arXiv:1503.07865](https://arxiv.org/abs/1503.07865) (unitarity / purity RB).
- S. Boixo *et al.*, *Characterizing Quantum Supremacy in Near-Term Devices*, Nat. Phys. **14**, 595 (2018), [arXiv:1608.00263](https://arxiv.org/abs/1608.00263) (XEB).
- F. Arute *et al.* (Google AI Quantum), *Quantum supremacy using a programmable superconducting processor*, Nature **574**, 505 (2019), [DOI:10.1038/s41586-019-1666-5](https://doi.org/10.1038/s41586-019-1666-5).
- P. Krantz *et al.*, *A Quantum Engineer's Guide to Superconducting Qubits*, Appl. Phys. Rev. **6**, 021318 (2019), [arXiv:1904.06560](https://arxiv.org/abs/1904.06560).
- B. Barak, C.-N. Chou, X. Gao, *Spoofing Linear Cross-Entropy Benchmarking in Shallow Quantum Circuits*, [arXiv:2005.02421](https://arxiv.org/abs/2005.02421).

---

← Back to [project README](../README.md) · [Tutorial index](./README.md)
