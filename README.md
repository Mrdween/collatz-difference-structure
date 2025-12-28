# Self-similarity in Collatz Difference Function

Research on exact self-similarity patterns in the Collatz difference function 
`D(n) = |T(n) - n|`, where `T(n) = (3n+1)/2^k` is the Syracuse function.

## Key Results
1. **Self-similarity lemma:** For `n = 2^{m-1} + t`, the behavior of `D(n)` depends only on `t mod 8` with explicit recurrence formulas.
2. **Bound for class C:** `D(n) ≤ 0.75n` for numbers not in special classes (A: powers of 2, B: 3n+1 = 2^k).
3. **Cyclic structure:** Growth-allowing residue classes follow a deterministic permutation cycle `7 → 3 → 1 → 5 → ...`.

## Structure
- `paper/` – LaTeX source and PDF of the preprint
- `code/` – Python scripts for generating plots and computations
- `data/` – Computational data and results
- `figures/` – Visualizations of self-similarity patterns

## Links
- **MathOverflow discussion:** [https://mathoverflow.net/questions/506429/can-the-self-similarity-of-the-collatz-difference-function-dn-tn-n-lea]
- **arXiv preprint:** [link when available]
- **Author:** [Mrdween]

## License
MIT License - see LICENSE file. 
