# Curvature gaps and asymptotic quantization for minimal hypersurfaces in spheres

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 31 December 2026

[Paper](https://ghoulrabbit.github.io/minimal-hypersurface-curvature-gaps/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/minimal-hypersurface-curvature-gaps/) · [Version 1.0](https://github.com/GhoulRabbit/minimal-hypersurface-curvature-gaps/tree/v1.0)

For a minimal hypersurface of the unit sphere, let $A$ be the shape operator and $S=|A|^2$ its squared Hilbert–Schmidt norm. The second gap problem in Chern's conjecture asks whether constant $S>n$ forces $S$ to be at least $2n$.

## A uniform gap at large stable rank

Theorem 1.1 concerns complete connected minimal hypersurfaces with constant $S>n$. There are absolute constants $c>0$ and $r_0<\infty$ such that either of the following hypotheses implies $S\ge(2+c)n$.

- The stable rank $S/\|A\|_{\mathrm{op}}^2$ is at least $r_0$ at one point.
- The stable rank is at least $192$ everywhere.

The cubic trace may vary. The unrestricted second gap remains open. The argument estimates the derivative of the cubic trace using a tensorial integration by parts. At a proposed limit $S/n\to2$, the three curvature clusters would produce a family of matrices whose first and third products give incompatible bounds on the same operator.

Corollary 1.5 treats complete minimal immersions with flat normal bundle, constant $S>n$ and $\operatorname{Ric}\ge(n-1-S/192)g$. The sharp lower bound is $2n$. Equality occurs precisely for the standard products of three spheres with dimensions $n_i\ge 96n/(n+96)$ and radii $\sqrt{n_i/n}$ in a totally geodesic unit sphere.

## Approximation by integer multiples of the dimension

For a closed connected minimal hypersurface with constant $S>n$, put $\alpha=S/n$ and let $\chi$ be the volume average of $\operatorname{tr} A^4/S^2$. Theorem 1.2 proves

$$
\alpha\ge 3-C\chi,\qquad
\operatorname{dist}(\alpha,\{3,4,5,\ldots\})\le \chi\exp(C\alpha\log(2\alpha)).
$$

In particular, when $\chi\to0$ the lower limit of $S/n$ is at least three and every finite accumulation point is an integer. A bound on the principal curvatures independent of dimension puts $S$ within bounded additive distance of an integer multiple of $n$ at least $3n$.

Theorem 1.3 treats complete connected minimal hypersurfaces with constant $S\ge n$. For the Gram matrix $\mathcal T$ of the tensors $\nabla_k A/S$ in an orthonormal frame, the following inequality holds at every point with an absolute constant $a>0$.

$$
|1-2n/S|+\min\left\{\frac{\operatorname{tr} A^4}{S^2},|\mathcal T|^2\right\}\ge a.
$$

A heat kernel with a potential controls the shape operator and its first derivative near a point where the normalized Gram matrix is small. At $S=2n$, the stable rank is bounded by an absolute constant everywhere.

To prove approximation by integers, we control all matrix splittings of the higher derivatives of $A$ in the Schatten fourth norm. This gives a recurrence for the squared derivative norms. No formal proof assistant is used.

## The average quadratic defect

Theorem 1.4 strengthens the order of the lower bound in [Chen’s Theorem 1.2](https://arxiv.org/abs/2609.17586). For every closed connected minimal hypersurface of the unit sphere with constant $S>n$, the volume average satisfies

$$
\mathbb E_M\left[\frac{\operatorname{tr} A^4}{S^2}-\frac{(\operatorname{tr} A^3)^2}{S^3}-\frac1n\right]
>\frac{\chi}{300}\ge\frac1{300n}.
$$

The ratio of this average to $\chi$ approaches $1/3$ on a sequence of minimal isoparametric hypersurfaces in the families of [Ferus, Karcher and Münzner](https://arxiv.org/abs/1112.2780).

Compile `paper.tex` with XeLaTeX, Times New Roman and XITS Math. Run XeLaTeX until the references stabilize.

## 球面极小超曲面的曲率间隙与渐近量子化

记 S 为第二基本形式的平方范数。对单位球面中的完备连通极小超曲面，设 S 为常数且 S &gt; n。若形算子在一点的稳定秩足够大，或处处至少为 192，则 S ≥ (2 + c)n，其中 c &gt; 0 为绝对常数。特别地，S = 2n 时稳定秩处处有绝对上界。对闭连通极小超曲面，记 χ 为 tr(A⁴)/S² 的体积平均。只要 S 为常数且 S &gt; n，就有 S ≥ (3 − Cχ)n。χ 趋于零时，S/n 的每个有限聚点都是至少为 3 的整数。归一化二次缺陷的体积平均大于 χ/300，因而大于 1/(300n)。一般第二间隙问题仍开放。

## Citation

Zirun Nie. Curvature gaps and asymptotic quantization for minimal hypersurfaces in spheres. Preprint, version 1.0, 31 December 2026. https://github.com/GhoulRabbit/minimal-hypersurface-curvature-gaps/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@unpublished{Nie2026CurvatureGaps,
  author = {Nie, Zirun},
  title = {{Curvature gaps and asymptotic quantization for minimal hypersurfaces in spheres}},
  year = {2026},
  note = {Preprint, version 1.0, 31 December 2026},
  url = {https://github.com/GhoulRabbit/minimal-hypersurface-curvature-gaps/tree/v1.0}
}
```
