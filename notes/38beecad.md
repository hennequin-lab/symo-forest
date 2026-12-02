+++
id = "38beecad"
title = "Test vectors, block functional calculus, and width transport — trailhead"
created = 2026-11-12T09:21:46Z
updated = 2026-11-12T09:21:46Z
tags = ["meta", "scale", "algebra"]
aliases = ["scale trailhead", "computation trailhead", "transport trailhead"]
+++

# Test vectors, block functional calculus, and width transport — trailhead

From [[e176661b|the compile-time projection solve]], an orbit average $bold(S) = cal(R)_2(bold(u), bold(v)) in cal(C)(W_R, W_L)$ is produced as a list of **factor coordinates** $bold(c) = (bold(C)_1, dots, bold(C)_d)$ in the diagram basis ${bold(T)_1, dots, bold(T)_d}$. From [[46af9ff5|the Wedderburn theorem]], $bold(S)$ is algebraically isomorphic to a tuple of width-independent **Wedderburn blocks** $(bold(B)_lambda)_lambda$.

This trail constructs the exact linear dictionary $bold(Phi)_n : bold(c) mapsto (bold(B)_lambda)_lambda$ connecting these two representations via **canonical test vectors**, proves the **block functional calculus** for spectral matrix functions $f(bold(S))$, and defines **width transport** $tau_(n -> n') = bold(Phi)_(n')^(-1) compose bold(Phi)_n$ across permuted dimensions.

## Road map: direct block calculus versus width transport

A common intuition from model reduction is: *"map the high-$D$ operator down to a tiny surrogate width $n'$, run `eigh` there, and map back to width $n$."* Comparing the three ways one might try this clarifies the exact role of every map in this trail:

1. **Direct Wedderburn block round trip (`symo`'s runtime path, [[93e6cfab|block functional calculus]]):**
   ```typst
   bold(c)_n arrow.r^(bold(Phi)_n) (bold(B)_lambda)_lambda arrow.r^(op("eigh")) (f(bold(B)_lambda))_lambda arrow.r^(bold(Phi)_n^(-1)) bold(c)'_n.
   ```
   Decode factors directly into the width-independent Wedderburn blocks $(bold(B)_lambda)_lambda$ (`blocks_of_factors`), apply $f$ via `eigh` once per kind, and re-encode (`factors_of_blocks`). **No surrogate width $n'$ is needed** because $(bold(B)_lambda)_lambda$ is already minimal at native width $n$.
2. **Width transport $tau_(n -> n') = bold(Phi)_(n')^(-1) compose bold(Phi)_n$ ([[be071dc0|width transport]]):**
   Decodes to $(bold(B)_lambda)_lambda$ at width $n$ and re-encodes those *same* blocks at another width $n'$ (`Second_order.transport`) — used to transfer a curvature estimate across widths or materialize a small dense matrix at $n'$ for verification.
3. **Naive coordinate reuse ($bold(c)_(n') := bold(c)_n$, [[3862bdb6|the surrogate pitfall]]):**
   Plugging the raw numbers $bold(c)_n$ into the diagram basis at $n' != n$ without $tau_(n -> n')$ changes the blocks $bold(Phi)_(n')(bold(c)_n) != bold(Phi)_n(bold(c)_n)$ and distorts the spectrum whenever $k >= 2$.

*(Terminology note: in `symo`, a **diagram factor** $bold(C)_k$ is a coefficient tensor in the pattern basis; a **tile** $bold(S)_(i j)$ is a dense leaf-to-leaf submatrix; and a **Wedderburn block** $bold(B)_lambda$ is the small symmetry-decoupled matrix for kind $lambda$.)*

## Notes in this trail

- [[26df7a45|Worked example: end-to-end preconditioning of a two-layer MLP]] — complete trace from GGN gradient samples $->$ $41$ factors $->$ $5 times 5$ and $4 times 4$ blocks $->$ `eigh` damped inverse $->$ $O(D)$ parameter step.
- [[790ac25a|Factor coordinates are width-dependent; Wedderburn blocks are width-independent]] — why diagram coefficients $bold(c)$ are coordinates in an $n$-dependent basis whereas the matrices $bold(B)_lambda$ are the size-free operator representation.
- [[0c051391|Canonical test vectors and the pairing theorem]] — why compile-time witness vectors $bold(z)_(lambda a) = bold(e)_lambda ⊗ bold(m)_a$ extract $bold(B)_lambda$ via $⟨bold(z)_(lambda a)^L, bold(S) bold(z)_(mu b)^R⟩ = delta_(lambda mu)(bold(G)_lambda^L bold(B)_lambda)_(a b)$ without runtime probing.
- [[7ee7cea7|Explicit canonical test vectors for k = 1 and k = 2]] — the concrete orthonormal witnesses in `Kind.test_vectors` ($2$ vectors in $RR^n$ for $k = 1$; $7$ matrices in $RR^(n times n)$ for $k = 2$), their norms, and their orthogonality proofs.
- [[f914d5ad|The compile-time dictionary between factor coordinates and Wedderburn blocks]] — the pairing table $bold(P)$ (`Blocks.table`) defining $bold(Phi)_n(bold(c)) = bold(P) bold(c)$ and its pseudoinverse $bold(P)^dagger$ (`Blocks.inverse`).
- [[93e6cfab|Block functional calculus and the four-step round trip]] — proof that $f(bold(S)) = ⊕_lambda (bold(I)_(cal(S)_lambda) ⊗ f(bold(B)_lambda))$, preservation of global damping $bold(S) + gamma bold(I)_W$, and `Solve.damped_inverse_blocks`.
- [[be071dc0|Transporting invariant operators across widths]] — definition of $tau_(n -> n') = bold(Phi)_(n')^(-1) compose bold(Phi)_n$, preservation of blocks and distinct eigenvalues, and scaling of $op("tr")$, $det$, $op("rank")$, and $norm(dot)_F$ via $d_lambda(n')$.
- [[3862bdb6|Why evaluating fixed factor coordinates at a surrogate width changes the operator]] — quantitative comparison showing why holding diagram coordinates $bold(c)$ fixed while changing $n$ shifts the spectrum for $k >= 2$.

The realization of these algorithms in OCaml is described in [[07ef8651|The symo compiler and orbit architecture]]. Return to the [[index|map of the vault]].
