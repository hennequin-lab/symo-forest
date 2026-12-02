+++
id = "e2dee3bd"
title = "Wedderburn decomposition and isotypic blocks — trailhead"
created = 2026-11-25T10:14:02Z
updated = 2026-11-25T10:14:02Z
tags = ["meta", "algebra"]
aliases = ["Wedderburn trailhead", "isotypic blocks trailhead"]
+++

# Wedderburn decomposition and isotypic blocks — trailhead

The diagram basis of [[756b0592|the partition algebra]] explains *how many* parameters describe an operator $bold(S) in cal(C)(W_R, W_L)$ ($sum_lambda m_lambda^L m_lambda^R f_L f_R$), and allows $bold(S)$ to be projected from outer products and applied to vectors via einsums. However, diagram tensors do not commute with matrix inversion or spectral functions: multiplying two diagram tensors mixes all $B_(2k)$ patterns.

To diagonalize $bold(S)$, compute spectral matrix functions $f(bold(S))$ (such as $(bold(S) + gamma bold(I))^(-1)$), or transport $bold(S)$ across widths $n$, we split the tensor power $V^(⊗k)$ into minimal permutation-closed subspaces. Every symmetry-commuting matrix then simultaneously block-diagonalizes into small **Wedderburn blocks** $bold(B)_lambda$ — one per subspace pattern ("isotypic kind") $lambda$ — while its action along the width-dependent directions of $cal(S)_lambda$ is forced to be the identity matrix $bold(I)_(cal(S)_lambda)$.

## Linear-algebra translation (no group theory required)

| representation-theory term | plain linear-algebra meaning | concrete neural-network example |
| --- | --- | --- |
| **Isotypic kind $lambda$** (Specht module $S^([n - |lambda|, lambda])$) | A minimal **symmetry-closed subspace pattern** that cannot be split any further without breaking coordinate-permutation invariance. | For $k = 1$ ($RR^n$): $lambda = emptyset$ (`[]`) is the $1$-D **mean line** $op("span")(bold(1)_n)$; $lambda = [1]$ is the $(n - 1)$-D **zero-sum contrast hyperplane** $bold(1)_n^perp$. |
| **Carrier space $cal(S)_lambda$** (dimension $d_lambda(n)$) | The **internal directions of one copy** of kind $lambda$ — the part whose dimension grows with layer width $n$. | For $lambda = [1]$, $cal(S)_([1]) = bold(1)_n^perp$ has $d_([1])(n) = n - 1$ orthogonal unit-contrast directions; $bold(B)_([1])$ repeats $n - 1$ times along the diagonal. |
| **Multiplicity space $cal(M)_lambda$** (dimension $m_lambda$) | **How many independent copies** of $cal(S)_lambda$ sit inside the tensor (before free axes and multiple leaves are stacked). | Inside an $n times n$ matrix ($k = 2$), $bold(1)_n^perp$ appears $m_([1]) = 3$ ways: row contrasts, column contrasts, and centered diagonal entries. |
| **Schur's lemma** | Symmetry forbids mixing different subspace types ($lambda != mu$) and forces **identical scaling on all $d_lambda(n)$ carrier directions** ($bold(I)_(cal(S)_lambda)$). | No contrast direction in $bold(1)_n^perp$ can have a distinct eigenvalue without singling out specific hidden units. |
| **Wedderburn block $bold(B)_lambda$** | The **small width-independent matrix** coupling all copies (and free channels / leaves) that share kind $lambda$. | On a [[26df7a45|two-layer MLP]], $bold(S)_g$ reduces to one $5 times 5$ mean block $bold(B)_emptyset$ ($times 1$) and one $4 times 4$ contrast block $bold(B)_([1])$ ($times (n - 1)$). |

## Notes in this trail

- [[35cc480f|Isotypic decomposition of V^⊗k under the symmetric group]] — elementary matrix derivation of $V^(⊗k) ≅ ⊕_lambda cal(S)_lambda ⊗ cal(M)_lambda$ for $k = 0, 1, 2$, carrier dimensions $d_lambda (n)$, copy counts $m_lambda in {2, 3, 1, 1}$, and the identities $sum_lambda d_lambda (n) m_lambda = n^k$ and $sum_lambda m_lambda^2 = B_(2k)$.
- [[46af9ff5|Schur's lemma and the Wedderburn decomposition of the commutant]] — elementary intuition and proof that every intertwiner $bold(S) in cal(C)(W_R, W_L)$ block-diagonalizes uniquely as $bold(S) = ⊕_lambda (bold(I)_(cal(S)_lambda) ⊗ bold(B)_lambda)$, preserving matrix multiplication and transposition when $W_L = W_R$.
- [[b50cfe81|Semisimplicity of the partition algebra and the stable range n ≥ 2k]] — why all $B_(2k)$ diagram tensors are linearly independent for $n >= 2k$, and how `symo` handles sub-stable dimensions (such as $n = 3$ for $k = 2$) when a carrier vanishes.
- [[a575e53a|Product kinds across multiple groups and block assembly over parameter trees]] — how independent symmetry groups form tuple kinds $bold(lambda) = (lambda^((1)), dots, lambda^((G)))$, and how `Second_order.blocks_of_factors` stacks per-leaf slices into one square matrix $bold(B)_(bold(lambda))$ per kind across a parameter tree (illustrated end to end in [[26df7a45|the two-layer MLP walkthrough]]).

The explicit conversion between diagram factor coordinates and Wedderburn blocks via canonical test vectors is developed in [[38beecad|Test vectors, block functional calculus, and width transport]]. Return to the [[index|map of the vault]].
