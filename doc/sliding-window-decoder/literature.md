# Sliding-Window Decoders for Continuous Operation: Prerequisite Literature & Theoretical Deep-Dive

---

## The Three Core Papers

- **[P1]** Delfosse & Nickerson, "Almost-linear time decoding algorithm for topological codes," *Quantum* 5, 595 (2021). [arXiv:1709.06218](https://arxiv.org/abs/1709.06218)
- **[P2]** Skoric, Browne, Barnes, Gillespie & Campbell, "Parallel window decoding enables scalable fault tolerant quantum computation," *Nature Communications* 14, 7040 (2023). [arXiv:2209.08552](https://arxiv.org/abs/2209.08552)
- **[P3]** Tan, Zhang, Chao, Shi & Chen, "Scalable surface-code decoders with parallelization in time," *PRX Quantum* 5, 010310 (2024). [arXiv:2209.09219](https://arxiv.org/abs/2209.09219)

---

## The 10 Non-Basic Prerequisites

### 1. Dennis, Kitaev, Landahl & Preskill — "Topological quantum memory"

**Citation:** Dennis, E., Kitaev, A., Landahl, A. & Preskill, J., "Topological quantum memory," *J. Math. Phys.* 43(9), 4452–4505 (2002).

**What it provides:**
- Establishes the (2+1)D spacetime picture of surface code decoding. Shows that syndrome measurement over T rounds produces a 3D syndrome graph where errors are edges and syndromes are defect endpoints. All three papers decode this 3D graph.
- Introduces the mapping to a random-bond Ising model that gives the optimal (MLE) threshold, and the MWPM decoding strategy for surface codes.

**Why non-basic:** This isn't a textbook — it's the *foundational* paper that defines the decoding problem all three papers solve. Without understanding its 3D matching formulation, none of the sliding-window approaches make sense.

---

### 2. Tarjan — Union-Find Data Structure

**Citations:**
- Tarjan, R. E., "Efficiency of a good but not linear set union algorithm," *J. ACM* 22(2), 215–225 (1975).
- Tarjan, R. E. & van Leeuwen, J., "Worst-case analysis of set union algorithms," *J. ACM* 31(2), 245–281 (1984).

**What it provides:**
- The Union-Find data structure with path compression and union by rank, achieving O(n · α(n)) amortized time for n operations, where α is the inverse Ackermann function.

**Why non-basic:** **P1** directly builds on this: the entire decoder is a quantum adaptation of Union-Find. The almost-linear time bound O(n·α(n)) in the title comes directly from Tarjan's analysis. Understanding why α(n) ≤ 3 for all practical n (it grows slower than log*) is essential.

---

### 3. Edmonds / Kolmogorov — Minimum-Weight Perfect Matching

**Citations:**
- Edmonds, J., "Paths, trees, and flowers," *Canadian J. Math.* 17, 449–467 (1965).
- Kolmogorov, V., "Blossom V: A new implementation of a minimum cost perfect matching algorithm," *Math. Prog. Comp.* 1, 43–67 (2009).

**What it provides:**
- The O(n³) blossom algorithm for minimum-weight perfect matching (MWPM). This is the *gold standard* decoder for surface codes — the one that both **P2** and **P3** use as their "inner decoder" inside the sliding window.

**Why non-basic:** MWPM is optimal for independent noise but slow (O(n³)). The whole point of **P1** (Union-Find) is to approximate MWPM's quality at almost-linear speed. The whole point of **P2** and **P3** is to parallelize decoders (including MWPM) so that even slow inner decoders become throughput-scalable.

---

### 4. Fowler, Mariantoni, Martinis & Cleland — "Surface codes: Towards practical large-scale quantum computation"

**Citation:** Fowler, A. G., Mariantoni, M., Martinis, J. M. & Cleland, A. N., "Surface codes: Towards practical large-scale quantum computation," *Phys. Rev. A* 86, 032324 (2012).

**What it provides:**
- The definitive engineering paper on surface code QEC. Defines the **circuit-level noise model** (as opposed to phenomenological or code-capacity noise) where syndrome extraction circuits themselves introduce errors.
- All three papers benchmark under circuit-level noise. This paper establishes: (a) the detector graph representation, (b) the correspondence between syndrome rounds and time slices of the 3D decoding graph, (c) the practical constraint that decoding must complete within one QEC cycle time (~1 μs for superconducting qubits).

**Why non-basic:** **P2** and **P3** directly address the "backlog problem" this paper first makes concrete: if the decoder takes longer than one syndrome round, syndromes pile up and the quantum computer halts.

---

### 5. Duclos-Cianci & Poulin — Renormalization Group Decoder

**Citation:** Duclos-Cianci, G. & Poulin, D., "Fast decoders for topological quantum codes," *Phys. Rev. Lett.* 104, 050504 (2010).

**What it provides:**
- Introduces the **renormalization group (RG) decoder** for topological codes. The idea: coarse-grain the syndrome at multiple length scales and decode hierarchically, achieving O(n log n) complexity.

**Why non-basic:** **P1**'s Union-Find decoder is a direct improvement on this approach: it achieves almost-linear time (better than O(n log n)) while maintaining comparable threshold. The conceptual connection is that Union-Find also processes errors at multiple scales (growing clusters until they merge), but does so more efficiently via the Union-Find data structure rather than explicit renormalization.

---

### 6. Delfosse & Zémor — Peeling Decoder for Erasure

**Citation:** Delfosse, N. & Zémor, G., "Linear-time maximum likelihood decoding of surface codes over the quantum erasure channel," *Phys. Rev. Research* 2, 033042 (2020). [arXiv:1703.01517](https://arxiv.org/abs/1703.01517)

**What it provides:**
- Shows that for **erasure errors** (where you know *which* qubit errored but not *how*), optimal decoding reduces to peeling on the Tanner graph in O(n) time.

**Why non-basic:** **P1** generalizes this: Union-Find handles both erasure and Pauli errors in a unified framework. The peeling decoder is a special case of Union-Find where clusters never need to grow (the erasure tells you exactly which edges to peel). Understanding this connection clarifies why Union-Find is the natural generalization of peeling from erasure to depolarizing noise.

---

### 7. Higgott / Higgott & Gidney — PyMatching and Sparse Blossom

**Citations:**
- Higgott, O., "PyMatching: A Python package for decoding quantum codes with minimum-weight perfect matching," *ACM Trans. Quantum Computing* 3(3), 1–16 (2022).
- Higgott, O. & Gidney, C., "Sparse Blossom: correcting a million errors per core second with minimum-weight matching," *Quantum* 9, 1600 (2025).

**What it provides:**
- The practical implementation that **P2** and **P3** benchmark against. PyMatching/Sparse Blossom is the state-of-the-art MWPM decoder, achieving ~10⁶ errors/second/core.

**Why non-basic:** Understanding Sparse Blossom's architecture is key because **P2** and **P3** use it (or similar) as the "inner decoder" inside each window. The question both papers answer is: even if Sparse Blossom is fast enough for distance-d at small d, it won't keep up at large d — so how do you parallelize?

---

### 8. Fowler — "Minimum weight perfect matching of fault-tolerant topological QEC in average O(1) parallel time"

**Citation:** Fowler, A. G., "Minimum weight perfect matching of fault-tolerant topological quantum error correction in average O(1) parallel time," *Quant. Inf. Comp.* 15, 0145 (2015). [arXiv:1307.1740](https://arxiv.org/abs/1307.1740)

**What it provides:**
- The first proposal for parallelizing MWPM decoding across space (not time). Shows that with local pre-processing, the average decoding time can be made O(1) by parallelizing across the spatial lattice.

**Why non-basic:** **P2** and **P3** extend this idea to the **temporal** direction: instead of just parallelizing across space, they parallelize across time (syndrome rounds). This is the conceptual leap: Fowler parallelized within a single time slice; Skoric/Tan parallelize across time slices via sliding windows.

---

### 9. Smith, Brown & Bartlett — Local Pre-Decoding

**Citation:** Smith, S. C., Brown, B. J. & Bartlett, S. D., "Local predecoder to reduce the bandwidth and latency of quantum error correction," *Phys. Rev. Applied* 19, 034050 (2023).

**What it provides:**
- Introduces **local pre-decoding**: a fast, local algorithm processes syndromes first, resolving easy errors and passing only the hard cases to the global decoder. This reduces the data bandwidth and latency.

**Why non-basic:** This is architecturally important for **P2** and **P3** because in a sliding-window scheme, the boundary effects between windows are the hard part. A local predecoder can resolve most errors within each window quickly, leaving only the inter-window correlations for the global correction pass.

---

### 10. Higgott, Bohdanowicz, Kubica, Flammia & Campbell — Modular Decoding

**Citation:** Higgott, O., Bohdanowicz, T. C., Kubica, A., Flammia, S. T. & Campbell, E. T., "Improved decoding of circuit noise and fragile boundaries of tailored surface codes," *Phys. Rev. X* 13, 031007 (2023).

**Also:** Bombin, H., "Modular decoding: parallelizable real-time decoding for topological codes." (Concept.)

**What it provides:**
- Proposes **modular decoding**: decomposing the decoding graph into spatial modules that can be decoded in parallel, with boundary information exchanged between modules. This complements **P2**/**P3**'s temporal parallelization with spatial parallelization.

**Why non-basic:** The combined picture (temporal windowing from **P2**/**P3** + spatial modularization from this paper) gives the full architecture for a scalable decoder: split the (2+1)D decoding problem into blocks in both space and time, decode blocks in parallel, and stitch corrections together.

---

---

## Deep-Dive: The Theoretical Core

### The Central Problem All Three Papers Solve

The surface code generates one syndrome per stabilizer per QEC cycle. For n physical qubits at distance d (so n ≈ 2d² for the rotated surface code), there are ~n syndrome bits per round, and rounds occur every Δt ~ 1 μs (superconducting) to ~ 1 ms (trapped ions).

The decoder must process the syndrome stream and output corrections. If it takes time T_decode to decode one round's worth of data, and T_decode > Δt, then a **backlog** forms. After R rounds, the backlog is R · (T_decode − Δt). This grows linearly, meaning the quantum computer must **pause** to let the decoder catch up. During the pause, qubits decohere, destroying the quantum information. This is the **backlog problem** that **P2** first clearly articulated as a fundamental scalability threat.

The key insight is that for conventional batch decoding, T_decode grows with both n (code size) and T (number of rounds). For MWPM on the full (2+1)D matching graph, T_decode = O((nT)³). Even Union-Find (**P1**) is O(nT · α(nT)), which grows with T. For a long computation, T → ∞, so any batch decoder eventually falls behind.

---

### Paper 1: Union-Find — The Algorithmic Foundation

**P1** adapts Tarjan's Union-Find to quantum decoding. The decoder works on the **syndrome graph** G = (V, E):
- Vertices V: syndrome locations (space × time positions)
- Edges E: possible single-qubit errors connecting syndromes

An error pattern E_actual ⊂ E produces syndrome σ ⊂ V (the odd-degree vertices of E_actual in the syndrome graph). The decoder must find E_correction ⊂ E with the same syndrome σ.

**The algorithm:**
1. Initialize each syndrome defect as its own cluster (Union-Find tree of size 1).
2. **Grow** all clusters by one edge simultaneously (expanding their boundary by one lattice spacing).
3. When two cluster boundaries meet, **merge** them using Union-Find's `Union` operation (with union by rank).
4. Use `Find` with path compression to determine cluster roots.
5. Once all odd-parity clusters are merged into even-parity clusters, extract a correction by finding a spanning forest of each cluster and peeling.

The complexity: each `Union` and `Find` operation takes amortized O(α(n)), and there are O(n) operations total, giving O(n · α(n)).

**The key theoretical guarantee** (Theorem 1 of **P1**): for adversarial errors of weight ≤ (d−1)/2, Union-Find decodes correctly. This is **optimal** (matching the error-correction capability of the code). The proof uses the fact that clusters grown from a low-weight error pattern never reach the "boundaries" of the code (the non-trivial homology cycles), so they can always be corrected locally.

**For circuit-level noise**, the same algorithm works on the 3D syndrome graph. The O(n·α(n)) per time slice gives a per-round decoding time that is almost independent of code size — this is what makes Union-Find attractive as an inner decoder for the sliding-window schemes.

---

### Paper 2: Parallel Windows — The Scalability Framework

**P2**'s key contribution is formalizing **why** conventional decoding isn't scalable and providing a general parallelization framework.

**The backlog theorem** (implicit in **P2**): For a batch decoder with per-round time T_d(d) that grows with distance d, there exists a critical distance d* where T_d(d*) = Δt. For d > d*, the decoder cannot keep up, and the quantum computer enters exponential slowdown (must idle qubits while waiting, during which time errors accumulate).

**The parallel window solution:**

Divide the syndrome stream into **windows** of W consecutive rounds:

```
Window i:  rounds [(i−1)W + 1,  iW]
```

Each window is decoded independently by a separate processor. Windows overlap by δ rounds to handle errors spanning window boundaries:

```
Overlap:  Window i and i+1 share rounds [iW − δ + 1,  iW]
```

The critical theoretical result: corrections are only "committed" from the interior of each window (not the overlap region). The overlap δ must be large enough that errors near the boundary of the committed region are still correctly decoded — i.e., their influence doesn't leak past the overlap.

**How large must δ be?** For the surface code under independent noise, an error creates a syndrome pair separated by at most ~d lattice spacings. In the temporal direction, a measurement error at round t creates a defect pair (t, t+1) — local in time. But **correlated** decoding errors (where the decoder's choice in one region affects the optimal choice in another) propagate further. Empirically, **P2** finds δ = O(d) suffices (and even δ ≈ d/2 works well).

**The logical clock slowdown:** Because the decoder commits corrections only after the full window is processed, the logical clock (the rate at which you can perform fault-tolerant logical operations that depend on syndrome outcomes) slows down by a factor of ~W. But crucially, W is polynomial in d, not exponential — so the slowdown is manageable. The fundamental result is:

```
Logical clock rate = 1 / (W · Δt) = O(1 / (d · Δt))
vs.
Physical clock rate = 1 / Δt
```

This is a polynomial overhead, compared to the exponential backlog-induced slowdown without parallelization.

**The processor count:** You need P = ⌈T_d(d, W) / (W · Δt)⌉ processors, where T_d(d, W) is the time to decode one window of W rounds for distance d. Since W = O(d) and T_d depends on the inner decoder, for MWPM you'd need P = O(d⁵ / Δt) processors (since MWPM on a window of size ~d² × d takes O(d⁹) time, divided by window throughput d · Δt). For Union-Find inner decoder, P = O(d²·α(d) / Δt) — much fewer.

---

### Paper 3: Sliding Windows — The Practical Architecture

**P3** develops the engineering-oriented sliding-window scheme:

```
At time t:  decode window [t − W + 1,  t],  commit round t − W + 1
```

The key difference from **P2**: **P3** focuses on a **streaming** architecture where windows slide one round at a time, rather than jumping by W. This means:

- Each new round, a new window starts
- The oldest window commits its corrections
- Intermediate windows are still being decoded

**P3**'s main theoretical contribution is the **formal proof that sliding-window decoding has the same threshold as batch decoding** (up to finite-size effects). The argument:

1. Any error pattern E in the infinite spacetime decoding graph induces, in each window, a **restriction** E|_W.
2. If E has weight ≤ t (the code's error-correction capability), and the window is large enough (W ≥ 2d), then E|_W within the committed region looks identical to the batch decoder's view.
3. Therefore, the sliding-window decoder's committed correction equals the batch decoder's correction within that region.
4. The threshold follows from the batch decoder's threshold.

Numerically, **P3** demonstrates this with MWPM and Union-Find inner decoders:
- MWPM inner: window threshold 0.68% vs. batch threshold 0.70%
- Union-Find inner: window threshold 0.55% vs. batch threshold 0.55%

The tiny gap for MWPM comes from boundary effects at small window sizes; it closes as W increases.

---

---

## The Unexplored Extension: Sliding Windows for qLDPC Codes

This is where the research opportunity lies. All three papers are designed for the **surface code**, which has:
- **2D spatial locality** → the 3D decoding graph has local structure
- **Distance d = O(√n)** → errors propagate ≤ d steps in any direction
- **Correlation length** in the temporal direction scales as O(d)

For **generalized bicycle (GB) codes** at d = 24, the situation is different:
- The Tanner graph is **non-local** (no simple geometric embedding)
- The temporal correlation length for the 3D decoding graph is **unknown**
- The minimum window size W for near-optimal performance is **unknown**
- The "overlap" δ required between windows has never been characterized

The specific numerical experiment — simulate a GB code at d = 24 under circuit-level noise, sweep W, measure p_L(W) vs. p_L(batch) — would answer whether the surface-code intuition (W ≈ 2d suffices) transfers to qLDPC codes, or whether the non-local structure requires fundamentally larger windows. That result would either validate or challenge the Pinnacle Architecture's feasibility.

---

## Reading Order

| Priority | Paper | Estimated Time | What You Get |
|---|---|---|---|
| 1 | Dennis et al. (2002) — Topological quantum memory | 2–3 days | The (2+1)D decoding problem definition |
| 2 | Fowler et al. (2012) — Surface codes engineering | 1–2 days | Circuit-level noise model, backlog problem |
| 3 | Tarjan (1975) — Union-Find | 1 day | The data structure behind P1 |
| 4 | **P1** — Delfosse & Nickerson (2021) | 2 days | The Union-Find decoder algorithm |
| 5 | Edmonds (1965) + Kolmogorov (2009) — MWPM | 1–2 days | The gold-standard inner decoder |
| 6 | **P2** — Skoric et al. (2023) | 2 days | The parallel window framework |
| 7 | **P3** — Tan et al. (2024) | 2 days | The sliding window variant + threshold proof |
| 8 | Duclos-Cianci & Poulin (2010) — RG decoder | 1 day | Historical context for P1 |
| 9 | Smith, Brown & Bartlett (2023) — Local predecoder | 1 day | Architectural enhancement |
| 10 | Higgott et al. (2023) — Modular decoding | 1 day | Spatial parallelization (complements temporal) |
| 11 | Delfosse & Zémor (2020) — Peeling decoder | 1 day | Erasure special case of Union-Find |
| 12 | Higgott & Gidney (2025) — Sparse Blossom | 1 day | State-of-the-art practical MWPM |
| 13 | Fowler (2015) — Spatial parallelization | 0.5 days | Precursor idea to P2/P3 |