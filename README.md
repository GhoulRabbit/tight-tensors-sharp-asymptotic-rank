# The sharp asymptotic rank exponent of tight tensors

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 29 December 2026

[Paper](https://ghoulrabbit.github.io/tight-tensors-sharp-asymptotic-rank/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/tight-tensors-sharp-asymptotic-rank/) · [Version 1.0](https://github.com/GhoulRabbit/tight-tensors-sharp-asymptotic-rank/tree/v1.0)

## Main result

How large can asymptotic rank be under Strassen's tightness condition? The sharp limiting exponent over **every field** is $\rho=2/\sqrt{3}$, the unrestricted value. Theorem 1.1 proves

$$
\lim_{n\to\infty}\ \sup_{T\ \mathrm{concise,\ tight\ in}\ (K^n)^{\otimes 3}}
\log_n\widetilde{\mathrm R}_K(T)=\frac{2}{\sqrt{3}}.
$$

A single explicit sequence $B_n$ of symmetric binary tight tensors works over all fields, with full asymptotic subrank $n$. An entry can be computed in time polynomial in the bit length of $n$. The conclusion for the limiting exponent extends to the larger classes of oblique and free tensors.

[Strassen's contribution to the First European Congress of Mathematics](https://www.math.uni-konstanz.de/~strassen/paris.ps), Conjecture 5.3 on printed page 13 (file page 14), proposed a spectral description implying exponent one. See also [Conner, Gesmundo, Landsberg, Ventura and Wang, Conjecture 1.4 and Questions 1.5–1.6](https://arxiv.org/abs/1811.05511), and [Kaski and Michałek, ITCS 2025, Conjecture 1 and Theorems 4–5](https://doi.org/10.4230/LIPIcs.ITCS.2025.64). [OpenAI's matrix multiplication theorem, Corollary 1.2](https://raw.githubusercontent.com/openai/math/92b516ef8e2abf66c3db7aa31438d3010bc7956f/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf) already gave a counterexample with exponent $9/8$. Section 8.1 explains the same upper limit for extracting direct sums of rectangular matrix products. The paper determines the sharp extremal exponent with tightness imposed.

## Coefficients on one support

For odd $n=2m+1$, the centered integer addition table
$\Lambda_m=\{(i,j,k)\in\{-m,\ldots,m\}^3:i+j+k=0\}$
has the largest size of a tight support. Its all-ones indicator $J_m$ has asymptotic rank between $n$ and $2n-1$. For $\lambda\in K\setminus\{0,1\}$, the tensor $J_m+(\lambda-1)B_n$ has the same support, the same full asymptotic subrank and asymptotic rank $n^{\rho-o(1)}$. This gives the largest possible limiting exponent gap for concise tensors of the same side.

Theorem 1.2 also allows an independent fair choice from $\{1,\lambda\}$ on each orbit under permutation of the three indices. For signs take $\lambda=-1$ in characteristic different from two. The random binary mask version works in every characteristic. For a common sequence $\eta_n\to0$, the bound for each field and allowed alphabet is

$$
\Pr\!\left[\widetilde{\mathrm R}_K(Y)< n^{\rho-\eta_n}\right]
\le \exp\!\left(-n^{2\rho-2-\eta_n}\right).
$$

Over nonzero commutative rings with identity, Corollary 9.1 distinguishes two coefficients $a,b$ by their difference. If $b-a$ is nilpotent, every mask $X$ has the same asymptotic rank for $aJ_m+(b-a)X$ as for $aJ_m$. Otherwise the explicit mask $B_n$ and the random masks attain the sharp limiting exponent, with the probability bound above for the random case.

## Spectral evaluations in Euclidean planes

For an ordered triple $x=(x_1,x_2,x_3)$ of positive diameter in a spectral Euclidean plane, let $\delta_x$ be its half-perimeter and put

$$
\kappa(x)=\frac{\min_z\sum_{i=1}^3 |x_i-z|}{\delta_x}.
$$

Theorem 2.1 proves that the normalized evaluation $F_x$ satisfies $\log_n F_x(B_n)=\kappa(x)+o(1)$ uniformly over all fields, planes and such triples. Even binary tensors supported on the relation $i+j=k$ attain the unrestricted planar exponent in the limit. An equilateral triangle gives $\rho$. The proof keeps the two inputs and their sum correlated at one auxiliary site. It uses interpolation to separate two labels, cancels half-perimeters and compares the resulting price with that at the nearest point of the closed triangle.

Proposition 8.1 proves that projecting one extra site to a spectral plane weakly decreases the price of a shared bit on that site and a finite subset of the plane. Theorem 8.2 computes the optimal planar exponent for arbitrary coefficients on supports defined by independent hyperedge labels. For matrix multiplication support, Corollary 8.3 gives $(1+\kappa(x))/2$, measured in the side $q^2$ for $q$ labels per edge. This formula concerns the indicated planar evaluations. Asymptotic rank involves the entire spectrum.

## Inputs and scope

- [OpenAI, Euclidean geometry in the asymptotic spectrum of tensors](https://raw.githubusercontent.com/openai/math/92b516ef8e2abf66c3db7aa31438d3010bc7956f/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026/paper.pdf) supplies spectral planes, joint convexity, nonpositive curvature, copying and the planar half-perimeter formula.
- [OpenAI, The matrix multiplication exponent is nine fourths](https://raw.githubusercontent.com/openai/math/92b516ef8e2abf66c3db7aa31438d3010bc7956f/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf), Theorem 5.1, treats a prescribed tensor with correlated indices. [Zhou, Theorem 3.14](https://arxiv.org/abs/2611.38525v3) states the ordinary-field version. Appendix A supplies the finite one-site proof used here.
- [Alman, Michałek and Vassilevska Williams, Lemma 5.2](https://hexagonmath.org/2611.01211v1) supplies the tangent-cone limit. Section 4 includes its derivation in the setting used here.
- [Alman, Conner, Michałek and Vassilevska Williams, Theorem 1.1](https://hexagonmath.org/2612.05793v1) gives the universal field upper bound. [Yan and Gan, Theorem 1.1](https://hexagonmath.org/2612.05934v1) covers commutative rings. Their constructions for unrestricted supports are compared in Section 1.
- The subrank argument uses [Christandl, Vrana and Zuiddam, Theorem 1.37 and Corollary 3.22](https://ir.cwi.nl/pub/28609/28609.pdf). For ring descent see also [Sheshadri, Theorem 2.11 and Lemma 4.4](https://arxiv.org/abs/2612.00999v1).

The manuscript uses these cited results, including recent preprints. It gives mathematical proofs and claims no formal verification.

## Search terms

Strassen asymptotic rank conjecture, tight three-tensors, worst tight tensor exponent, symmetric binary tensors, full asymptotic subrank, oblique tensors, free tensors, fixed support, signed addition table, tensor spectral geometry, hypergraph supports.

紧张量的最大渐近秩指数是多少？整数加法表支撑能达到一般三张量的最优指数吗？固定支撑改系数能使渐近秩相差多少？斯特拉森渐近秩猜想，紧张量，斜张量，自由张量，满渐近子秩，张量渐近谱，超图张量，矩阵乘法支撑。

## 紧张量的最优渐近秩指数

边长为 n 的紧三阶张量，其渐近秩指数最高能达到多少？矩阵乘法张量已给出 9/8。本文证明，对每个域，最优极限指数恰为 2/√3。一个与域无关的显式对称零一张量序列同时达到该指数和满渐近子秩。对同一个最大紧支撑，特征异于二时，按坐标置换轨道独立选取正负号，以高概率实现相对全一系数的最大极限指数差。定理 8.2 还给出独立超边标号支撑上任意系数的最优平面谱指数。

## Citation

Zirun Nie. The sharp asymptotic rank exponent of tight tensors. Preprint, version 1.0, 29 December 2026. https://github.com/GhoulRabbit/tight-tensors-sharp-asymptotic-rank/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@misc{Nie2026TightExponent,
  author = {Nie, Zirun},
  title = {The sharp asymptotic rank exponent of tight tensors},
  year = {2026},
  month = dec,
  note = {Preprint, version 1.0, 29 December 2026},
  url = {https://github.com/GhoulRabbit/tight-tensors-sharp-asymptotic-rank/tree/v1.0}
}
```

## Build

Run `xelatex -halt-on-error -interaction=nonstopmode paper.tex` three times in this directory. The source uses Times New Roman, TeX Gyre Termes Math and TikZ. The figure is drawn in the source.
