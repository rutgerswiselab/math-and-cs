# Boolean tensor geometry

**Yongfeng Zhang** · December 18, 2026

[Read the paper (PDF)](./paper.pdf) · [LaTeX source](./build/paper.tex)

**How much wire capacity does it take to check that three strings agree?** Place one $n$-bit string at each vertex of a unit equilateral triangle. Each vertex can inspect its own string and the symbols on its two incident wires. The strings pass the test if some choice of wire symbols makes all three vertices accept.

Using two sides to compare the strings costs $2n$ bits. Using all three sides brings the optimal cost down to $3n/2+O(\sqrt{n})$. Now add the centroid as a fourth site that must agree. Charging each bit the length of its wire, the asymptotic cost per bit rises from $3/2$ to $1+1/\sqrt{3}$, even though the convex hull stays the same (Figure 2).

## From local tests to geometry

A **Boolean tensor** records which tuples pass the tests. Local tests are unrestricted. A wire with $d$ possible symbols has capacity $\log_2 d$ bits, and its cost is its length times its capacity.

Fix a partition of the sites. A **box** is a Cartesian product, with one factor per block, whose tuples all pass the tests. Given a random accepted tuple, how little can a box containing it reveal about that tuple? The paper calls the minimum mutual information **box entropy**. Optimizing over distributions of the tuple gives the exponential growth rate of the number of boxes needed to cover tensor powers (Sections 3–4).

- **One shared label (Theorems 7.1 and 8.1).** On a connected graph, the asymptotic cost per bit is the minimum cost of assigning capacities so that every nontrivial cut has capacity at least one. For a complete Euclidean graph in the plane, this equals half the convex hull perimeter exactly when every site lies on its boundary.
- **Several shared labels (Theorems 9.2 and 10.1).** At what rate can local tests convert one pattern of shared labels into another? In examples built from binary trees of height $h$, every partition bound permits one target copy per source copy. Conditional entropy on the tree gives the exact asymptotic rate, $2/(h+2)$, which tends to zero.

## Application to 3-SAT

When an AND gate combines two functions on disjoint input bits, any accepted input on one side can be paired with any accepted input on the other. The resulting set is a rectangle, the two-block case of a box. By fixing selected bits of the formula description, the paper obtains affine binary relations for which Theorem 4.4 gives the exact minimum number of rectangles in a cover.

**Theorem 12.1** concerns the minimum size of a decomposable negation normal form (DNNF), where every AND gate has this disjointness property. The circuit reads the **formula description**. Each of the $3m$ literal positions contains a variable identifier and a sign bit, giving $N=3m(\lceil\log_2(m+1)\rceil+1)$ input bits.

| Decision problem | Bits varied in the lower-bound construction | Minimum DNNF size |
| --- | --- | --- |
| Is the formula satisfiable? | Literal signs | $2^{\Theta(m)} = 2^{\Theta(N/\log N)}$ |
| Is the formula unsatisfiable? | Bits of variable identifiers | $2^{\Theta(N)}$ |

These bounds are unconditional for this encoding and circuit model. The disjointness condition matters. Theorem 13.1 gives two functions with linear-size DNNFs whose conjunction requires exponential DNNF size. Section 14 gives a separate conditional result for XOR/AND circuits with disjoint products. The paper leaves unrestricted Boolean circuit lower bounds for 3-SAT and the P versus NP question open.

## Build the paper

With a TeX distribution that includes pdfLaTeX, TikZ, and `latexmk`, run the following from the repository root. The source contains all figures and bibliography entries.

```sh
latexmk -pdf paper.tex
```

## Citation

```bibtex
@misc{zhang2026booleantensorgeometry,
  author = {Zhang, Yongfeng},
  title  = {{Boolean} tensor geometry},
  year   = {2026},
  month  = Dec,
  note   = {Manuscript dated December 18, 2026},
  url    = {https://github.com/rutgerswiselab/pnp-series/blob/main/Boolean-tensor-geometry-December-18-2026/paper.pdf}
}
```
