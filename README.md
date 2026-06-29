# Guo SoK: BLS Signature Security Proofs

This repository contains three worked examples that apply the security proof methodology from the Guo et al. SoK paper to BLS signatures. The documents are written as pedagogical deep-dives, tracing each proof from its cryptographic foundations through its security reduction to its place in the broader landscape of signature scheme research.

**Reference paper**: Guo, Susilo, Chen, Jiang, Lai, Zhao — *SoK: Research Motivations of Public-Key Cryptography* (April 2024). The SoK introduces a framework of 3 Ways → 6 Types → 17 Benefit Areas → 40 Research Strategies for categorising cryptographic contributions.

---

## Repository Contents

| File | Topic |
|------|-------|
| `BLS_EUF_CMA_Proof.tex/.pdf` | Classical BLS EUF-CMA security proof in the Random Oracle Model (ROM), reducing to co-CDH |
| `BLS_AGM_DL_Proof.tex/.pdf` | Tight BLS EUF-CMA security proof in the Algebraic Group Model + ROM, reducing to DL |
| `Linear_Sig_EUF_CMA_Analysis.tex/.pdf` | Security analysis of a structurally similar but broken linear signature scheme |

---

## Background: The SoK Security Proof Methodology

### 3-Step Proof Process (§3.1)

Every cryptographic construction in the SoK framework is built and evaluated in three steps:

1. **Definition** — Specify the algorithm syntax (KeyGen, Sign, Verify) and the formal security definition (game-based, e.g. EUF-CMA).
2. **Foundation** — Identify the mathematical and cryptographic building blocks: the hard problem, the algebraic setting (group, pairing), and the proof model (ROM, AGM, standard model).
3. **Construction + Proof** — Design the scheme and prove it secure via a security reduction: show that any efficient adversary breaking the scheme can be used to solve the hard problem.

### Evaluation Factors for Security Proofs (§3.2)

When comparing proof quality, four factors matter:

| Factor | What it measures |
|--------|-----------------|
| **Security model strength** | EUF-NMA < EUF-1CMA < EUF-CMA; stronger model = stronger guarantee |
| **Hard problem** | Standard (CDH, DL) preferred over non-standard or q-type assumptions |
| **Proof model** | Standard model > AGM > ROM (less idealisation = stronger result) |
| **Tightness** | Loss factor between adversary advantage and reduction advantage; tight (loss ≈ 1) is better |

### Key Proof-Improvement Strategies (§5.1.2)

Three SoK strategies directly apply to the documents in this repo:

- **Strategy 4 — Weaker Assumption**: Prove security from a strictly weaker (more falsifiable) assumption, e.g. from co-CDH down to DL.
- **Strategy 5 — Tighter Reduction**: Remove the losing factor from the reduction so the proof is tight; motivated by real-world key sizes being set from tight bounds.
- **Strategy 6 — Stricter Proof Model**: Eliminate an idealised model (e.g. move from ROM to AGM or standard model) for a stronger security guarantee.

---

## Document Summaries

### 1. `BLS_EUF_CMA_Proof` — Classical ROM Proof

**Scheme** (Boneh-Lynn-Shacham 2001): Key generation samples $x \leftarrow \mathbb{Z}_p$; public key $\mathsf{pk} = g^x$. Signing computes $\sigma = H(m)^x$ where $H : \{0,1\}^* \to \mathbb{G}_1$ is a hash function. Verification checks $e(\sigma, g) = e(H(m), \mathsf{pk})$.

**Security proof**: EUF-CMA in the ROM, reducing to the **co-CDH problem** (given $g, X = g^x \in \mathbb{G}_1$, $g, Y \in \mathbb{G}_2$, compute $Y^x$). The simulator:
1. Guesses a random index $j^* \in [q_H]$ — the hash query corresponding to the forgery message.
2. Programs $H(m_{j^*}) = Y$ (the co-CDH target); for all other queries, programs $H(m_i) = g^{r_i}$ with known $r_i$.
3. Signs non-target messages as $\sigma_i = X^{r_i} = H(m_i)^x$ (valid, using known exponents).
4. A valid forgery $\sigma^*$ on $m^* = m_{j^*}$ directly yields $\sigma^* = Y^x$, solving co-CDH.

**Tightness loss**: The guess of $j^*$ is correct with probability $1/(q_H + 1)$, giving loss factor $q_H + 1$.

**SoK strategies identified**: Strategy 7 (bilinear pairings as new foundation enabling short signatures), and motivates further work via Strategy 5 (tightening the reduction) and Strategy 6 (removing the ROM).

---

### 2. `BLS_AGM_DL_Proof` — Tight AGM+ROM Proof

**Proof setting**: The same BLS scheme, proved EUF-CMA in the **Algebraic Group Model (AGM)** (Fuchsbauer-Kiltz-Loss 2018) combined with the ROM. In the AGM, any adversary that outputs a group element must also supply an algebraic representation — a coefficient vector over all group elements it has seen.

**Security proof**: Reduces to the **Discrete Logarithm (DL) problem** (strictly weaker than co-CDH). The simulator:
1. Sets $\mathsf{pk} = X := Y = g^a$ where $Y$ is the DL challenge (find $a$ given $g, Y$).
2. Programs random oracle responses as $H(m_i) = g^{h_i}$ with known exponents $h_i$.
3. Signs as $\sigma_j = X^{h_j}$ (valid since $= H(m_j)^x$ with $x = a$).
4. The algebraic adversary produces forgery $(m^*, \sigma^*)$ with representation coefficients $(\alpha_0, \alpha_{2,i}, \alpha_1, \alpha_{3,j})$.

**Extraction**: Taking discrete logs of the forgery representation yields the linear equation:
$$a(h^* - \theta) \equiv \hat{\theta} \pmod{p}$$
where $\theta = \alpha_1 + \sum_j h_j \cdot \alpha_{3,j}$ and $\hat{\theta} = \alpha_0 + \sum_i h_i \cdot \alpha_{2,i}$. Solving gives $a = \hat{\theta} \cdot (h^* - \theta)^{-1} \bmod p$, unless $h^* = \theta$ (probability $1/p$).

**Main theorem**:
$$\mathbf{Adv}^{\mathsf{DL}}_B \geq \mathbf{Adv}^{\mathsf{EUF\text{-}CMA}}_{\mathsf{BLS},A} - q_H/p$$

This is a **tight** reduction (loss negligible in the security parameter).

**SoK strategies applied**: Strategy 4 (DL is weaker than co-CDH) and Strategy 5 (tight reduction removes the $q_H$ factor). Also discusses BLS-IBS (Loh, Guo, Susilo, Yang 2023), an identity-based extension requiring two simulation passes with loss factor 2.

---

### 3. `Linear_Sig_EUF_CMA_Analysis` — A Broken Scheme

**Scheme**: KeyGen samples $x, y, z \leftarrow \mathbb{Z}_p$; public key $\mathsf{pk} = (G, X=xG, Y=yG, Z=zG)$. Signing computes $\sigma(m) = x(y + mz)G$. Verification checks $e(G, \sigma) = e(X, Y + mZ)$.

**Security analysis**:

| Model | Result | Reason |
|-------|--------|--------|
| EUF-NMA | Secure (CDH) | No signing oracle; pairing-based CDH reduction applies |
| EUF-1CMA | Secure (CDH) | One signing query does not break affine structure |
| EUF-2CMA | **Broken** | Trivial interpolation attack |

**The interpolation attack**: The signing function $\sigma(m) = x(y + mz)G$ is **affine in $m$**. Given two signing queries $(m_1, \sigma_1)$ and $(m_2, \sigma_2)$, any forgery on $m^*$ follows by Lagrange interpolation:
$$\sigma^* = \lambda_1 \cdot \sigma_1 + \lambda_2 \cdot \sigma_2, \quad \lambda_1 = \frac{m^* - m_2}{m_1 - m_2}, \quad \lambda_2 = \frac{m_1 - m^*}{m_1 - m_2}$$
This requires no knowledge of $x$, $y$, or $z$.

**Root cause and fix**: The signing function is linear in the message; the adversary can combine signing oracle responses algebraically. The fix is to replace $Y + mZ$ with a random oracle $H(m)$, which destroys the affine structure — this recovers exactly the BLS scheme.

---

## Connections Between Documents

```
Linear_Sig (broken)
    |
    | Fix: replace Y+mZ with H(m)
    v
BLS Scheme
    |
    |--- ROM proof (BLS_EUF_CMA_Proof)
    |     reduces to co-CDH, loss q_H+1
    |
    |--- AGM+ROM proof (BLS_AGM_DL_Proof)
          reduces to DL (weaker), tight (loss 1/p)
          Strategy 4 (weaker assumption) + Strategy 5 (tighter)
```

The progression from the broken linear scheme → classical BLS ROM proof → tight AGM proof illustrates the SoK framework's three proof-improvement strategies in action: designing schemes that are actually secure (Strategy 6 — non-idealised structure), reducing from strong to weak assumptions (Strategy 4), and tightening the reduction (Strategy 5).

---

## Prerequisites

To compile the `.tex` files, a standard LaTeX distribution (TeX Live or MiKTeX) with the `amsmath`, `amsthm`, `amssymb`, and `cryptobib`/`biblatex` packages is required.

```bash
pdflatex <filename>.tex
bibtex <filename>
pdflatex <filename>.tex
pdflatex <filename>.tex
```

Pre-compiled PDFs are included in the repository.
