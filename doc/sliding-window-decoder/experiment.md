# Sliding-Window Decoding for qLDPC Codes: Experimental Plan

**Research Question:** Does sliding-window decoding generalize from surface codes to qLDPC codes?

---

## Phase 0: Infrastructure & Code Selection

### 0A. Select target codes

| Code Family | Parameters $[[n, k, d]]$ | Why |
|---|---|---|
| Generalized Bicycle (GB) | $[[144, 12, 12]]$ (Bravyi et al.) | Best-known small qLDPC code, IBM's target |
| GB at higher distance | $[[288, 12, 18]]$ or $[[360, 12, \leq 24]]$ | Needed to extract scaling behavior |
| Bivariate Bicycle (BB) | Various from Bravyi, Cross, Gambetta 2024 | Structured subfamily with known circuits |
| Surface code (control) | $[[2d^2, 1, d]]$ for $d \in \{5, 7, 9, 13, 17\}$ | Reproduce P2/P3 results as validation |

You need **at least 3 distances** within the same code family to fit the scaling of logical error rate $p_L(d, W)$. The GB family is ideal because Bravyi et al. tabulate parameters at multiple distances.

### 0B. Build the simulation stack

- **Stim** (Gidney, 2021) for circuit-level noise simulation — but Stim natively supports surface codes, not arbitrary qLDPC codes. You'll need to:
  1. Construct the syndrome extraction circuit for each qLDPC code (see Phase 1)
  2. Express it as a Stim circuit with `DETECTOR` and `OBSERVABLE_INCLUDE` annotations
  3. Generate the **detector error model (DEM)** from the circuit

- **Alternative**: Use **QECSIM** or write a custom Monte Carlo sampler that:
  1. Takes a parity-check matrix $H_X, H_Z$
  2. Generates circuit-level noise samples
  3. Outputs syndrome histories

- **Decoder**: BP + OSD (ordered statistics decoding) as the inner decoder. MWPM does not apply to qLDPC codes because the syndrome graph is hypergraph-structured (each error can trigger $> 2$ checks). Use:
  - **LDPC** Python library (Roffe) for BP + OSD
  - Or **BP + Union-Find** (Delfosse's generalization)

### 0C. Validation checkpoint

Before any new science, **reproduce known results**:
- Surface code, batch MWPM: verify threshold $\approx 0.7\%$ under circuit-level noise
- Surface code, sliding-window MWPM: verify threshold $\approx 0.68\%$ at $W = 2d$
- GB $[[144,12,12]]$, batch BP+OSD: verify $p_L$ matches published values (Bravyi et al. 2024, Panteleev & Kalachev)

This catches bugs before the parameter sweeps.

---

## Phase 1: Circuit-Level Syndrome Extraction for qLDPC Codes

This is the **hardest engineering step** and a sub-contribution in itself.

### 1A. The problem

Surface code stabilizers are weight-4 and geometrically local → CNOT schedule is straightforward (Fowler et al. 2012). GB code checks are weight-6 to weight-8 and **non-local** → the CNOT schedule is non-trivial.

Each check $S_i = \prod_{j \in \text{supp}(S_i)} P_j$ (where $P \in \{X, Z\}$) requires a sequence of CNOTs from an ancilla to all qubits in its support. The order of CNOTs matters because:
- Different checks sharing qubits can create **hook errors** (correlated multi-qubit errors from single faults)
- Parallelizing CNOTs requires that no data qubit participates in two CNOTs simultaneously

### 1B. Construct the CNOT schedule

Use the **greedy coloring** approach:
1. Build the **conflict graph**: vertices = (check, qubit) pairs for each CNOT; edges connect pairs that share a data qubit or ancilla
2. Color the conflict graph → each color is one time step
3. The number of colors = circuit depth per syndrome round

For GB $[[144,12,12]]$ with weight-6 checks, expect circuit depth $\approx 6$–$10$ CNOT layers per round (vs. 4 for the surface code).

### 1C. Characterize hook errors

For each possible single-fault location in the circuit:
1. Propagate the fault through subsequent CNOTs
2. Record the resulting data error + syndrome signature
3. Build the **detector error model** (generalization of Fowler's detector graph to hypergraph structure)

This gives you the circuit-level DEM needed for accurate decoding.

### 1D. Deliverable

A function: `build_qldpc_circuit(H_X, H_Z, schedule) → Stim_circuit` that takes parity-check matrices and outputs a Stim circuit with detector annotations. This is reusable infrastructure.

---

## Phase 2: Batch Decoding Baseline

### 2A. Monte Carlo simulation

For each code and each physical error rate $p \in \{10^{-4}, 3 \times 10^{-4}, 10^{-3}, 3 \times 10^{-3}, 10^{-2}\}$:

1. Sample $N_{\text{shots}} = 10^5$ to $10^7$ syndrome histories of $T = d$ rounds (standard choice: $T = d$ ensures enough temporal redundancy)
2. Decode each with **batch BP+OSD** on the full $(2+1)$D decoding graph
3. Record logical error rate $p_L$ with confidence intervals

### 2B. Measure batch decoder runtime

For each $(n, d, T)$:
- Record wall-clock time per shot: $t_{\text{batch}}(n, d, T)$
- Fit the scaling: expect $t_{\text{batch}} \sim n^{\alpha} T^{\beta}$ for some exponents $\alpha, \beta$

This establishes the **baseline** that sliding-window decoding must match in accuracy and beat in throughput.

### 2C. Determine the batch threshold

Plot $p_L$ vs. $p$ for multiple distances. The crossing point gives the batch threshold $p_{\text{th}}^{\text{batch}}$. For GB codes under circuit-level noise, this number is **not yet known** for BP+OSD — establishing it is itself a publishable result.

---

## Phase 3: Sliding-Window Decoder Implementation

### 3A. Architecture

Implement the streaming decoder from P3, generalized to qLDPC codes:

```
Input:  syndrome stream s_1, s_2, s_3, ...  (one per QEC round)

State:  buffer of W rounds of syndrome data

At round t ≥ W:
  1. Window ← syndromes from rounds [t − W + 1, t]
  2. Decode Window using BP+OSD on the (2+1)D sub-graph for these W rounds
  3. Commit correction for round (t − W + 1)
  4. Discard round (t − W + 1) from buffer
  5. Append round (t + 1) when it arrives
```

### 3B. The overlap parameter

In P2/P3, the overlap $\delta$ between consecutive committed regions ensures boundary errors are handled. For the sliding-window variant (P3-style), the "overlap" is implicit: the window always extends $W - 1$ rounds beyond the committed round. The effective overlap is $\delta = W - 1$.

For qLDPC codes, the key question is whether errors near the commitment boundary are correctly decoded despite the truncated view. This depends on the **temporal correlation length** $\xi_t$ of the decoding problem — how far in the time direction a single error's influence extends.

### 3C. Boundary handling

At the window boundaries (first and last rounds in the window), you must choose boundary conditions for the decoder:
- **Open boundaries**: treat the window as if the code starts/ends there (add virtual perfect round)
- **Periodic boundaries**: wrap (not physical, but can test)
- **Soft boundaries**: add a "padding" region with assumed-zero syndrome

P3 uses open boundaries with a virtual perfect round. Implement all three to test sensitivity.

---

## Phase 4: The Core Experiment — Window Size Sweep

This is the **central result** of the paper.

### 4A. Sweep parameters

For each code $[[n, k, d]]$:

| Parameter | Values |
|---|---|
| Physical error rate $p$ | $\{5 \times 10^{-4}, 10^{-3}, 2 \times 10^{-3}, 5 \times 10^{-3}\}$ |
| Window size $W$ | $\{d, 2d, 3d, 4d, 6d, 10d, \infty\}$ where $\infty$ = batch |
| Total rounds $T$ | $100d$ (long enough to see steady-state behavior) |
| Shots | $10^5$ minimum per $(p, W, d)$ point |

### 4B. Primary metric: logical error rate ratio

For each $(p, W, d)$, compute:

$$r(W) = \frac{p_L^{\text{window}}(W)}{p_L^{\text{batch}}}$$

- If $r(W) \to 1$ for moderate $W$, sliding windows work for qLDPC
- If $r(W) \gg 1$ even at large $W$, the non-local structure fundamentally breaks windowing

### 4C. Identify the critical window size $W^*(d)$

Define $W^*(d)$ as the smallest $W$ where $r(W) \leq 1.05$ (within 5% of batch performance). Plot $W^*(d)$ vs. $d$:

- **Surface code prediction**: $W^* \approx 2d$ (linear in $d$)
- **Optimistic qLDPC outcome**: $W^* = O(d)$ with a modest constant (e.g., $W^* \approx 3d$–$5d$)
- **Pessimistic outcome**: $W^* = \Omega(d^2)$ or worse → windowing requires enormous windows, negating the throughput benefit

This single plot is the **key figure** of the paper.

### 4D. Extract the window threshold

For each fixed $W/d$ ratio (e.g., $W = 2d, 3d, 4d$), plot $p_L$ vs. $p$ across distances and extract the threshold:

$$p_{\text{th}}^{\text{window}}(W/d)$$

Compare to $p_{\text{th}}^{\text{batch}}$. The gap $\Delta p_{\text{th}} = p_{\text{th}}^{\text{batch}} - p_{\text{th}}^{\text{window}}$ as a function of $W/d$ quantifies the cost of windowing.

---

## Phase 5: Throughput Analysis

### 5A. Measure per-window decode time

For each $(n, d, W)$, record $t_{\text{window}}(n, d, W)$ — the wall-clock time to decode one window.

### 5B. Compute throughput

$$\text{Throughput} = \frac{1}{t_{\text{window}}} \quad \text{(committed rounds per second per processor)}$$

With $P$ parallel processors (each handling one window):

$$\text{Total throughput} = \frac{P}{t_{\text{window}}}$$

The **real-time constraint** is: total throughput $\geq 1/\Delta t$ (one committed round per QEC cycle). So:

$$P_{\min} = \left\lceil \frac{t_{\text{window}}}{\Delta t} \right\rceil$$

### 5C. Resource scaling plot

Plot $P_{\min}(d)$ for qLDPC codes vs. surface codes at the same logical error rate. This answers: **does the encoding advantage of qLDPC codes ($k/n$ much better) survive after accounting for the decoder's processor cost?**

The total physical resource is:

$$R = n \cdot P_{\min}(d) \quad \text{(qubit-processors)}$$

If $R_{\text{qLDPC}} < R_{\text{surface}}$ at the same logical error rate, the qLDPC advantage is real end-to-end.

---

## Phase 6: Diagnostic Experiments

### 6A. Temporal correlation length measurement

Directly measure $\xi_t$ for qLDPC codes:
1. Inject a single error at round $t_0$
2. Decode with batch decoder
3. Record the furthest round $t_{\max}$ where the correction differs from the zero-error correction
4. $\xi_t = t_{\max} - t_0$
5. Average over random error locations and error types

Compare $\xi_t^{\text{qLDPC}}$ vs. $\xi_t^{\text{surface}} \approx d$.

### 6B. Failure mode analysis

When the sliding-window decoder makes a logical error but the batch decoder doesn't:
1. Record the error pattern
2. Identify whether the failure is due to:
   - (a) An error chain straddling the window boundary
   - (b) A long-range correlation in the decoding graph that extends beyond $W$
   - (c) BP convergence failure within the truncated window

This classifies failures and guides improvements.

### 6C. Inner decoder comparison

Repeat Phase 4 with different inner decoders:
- BP alone (no OSD) — fastest, worst accuracy
- BP + OSD-0 — moderate
- BP + OSD-$w$ for $w \in \{5, 10, 20\}$ — increasing accuracy, increasing time
- BP + Union-Find — if implemented for qLDPC

This determines whether the inner decoder choice interacts with the window size requirement.

---

## Phase 7: Write-Up Targets

| Result | Where It Goes |
|---|---|
| Circuit-level syndrome extraction for GB codes | Section II (standalone contribution) |
| Batch BP+OSD threshold for GB codes under circuit-level noise | Section III (new number) |
| $W^*(d)$ scaling plot | **Main result**, Section IV, Figure 1 |
| Window threshold $p_{\text{th}}(W/d)$ curves | Section IV, Figure 2 |
| Temporal correlation length $\xi_t$ | Section V (explains the $W^*$ result) |
| Failure mode classification | Section V |
| Throughput / processor count $P_{\min}(d)$ | Section VI |
| End-to-end resource comparison qLDPC vs. surface | Section VI, Table (the punchline) |

---

## Estimated Compute Requirements

| Phase | CPU-hours (rough) |
|---|---|
| Phase 0 (validation) | ~100 |
| Phase 1 (circuit construction) | Engineering time, minimal compute |
| Phase 2 (batch baseline) | ~1,000–5,000 (Monte Carlo at $10^6$ shots × multiple $(p, d)$ points) |
| Phase 4 (window sweep) | ~10,000–50,000 (many $(p, W, d)$ combinations) |
| Phase 5 (throughput) | ~500 (timing runs, fewer shots needed) |
| Phase 6 (diagnostics) | ~2,000 |

Total: **~15,000–60,000 CPU-hours**, feasible on a university cluster over 2–4 weeks.

---

## Risk Mitigation

| Risk | Mitigation |
|---|---|
| BP+OSD too slow for large Monte Carlo | Use BP-only for initial sweeps; add OSD only for final data points near threshold |
| Circuit construction for GB codes has subtle hook-error bugs | Compare DEM-predicted $p_L$ against brute-force enumeration at small $d$ |
| Only 2–3 distances available → can't fit scaling | Use multiple code families (GB + BB + lifted-product) to get more data points |
| $W^*$ turns out to be trivially $\approx 2d$ (boring result) | Pivot to optimizing the constant: what's the smallest $W$ that achieves $r < 1.01$? Practical value for hardware teams |
| $W^*$ turns out to be enormous (discouraging result) | Investigate hybrid approaches: local predecoder (Smith et al.) + global window, or adaptive window sizing |
