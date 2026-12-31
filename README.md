# Curvature gaps and asymptotic quantization for minimal submanifolds in spheres

Zirun Nie · Qiuzhen College, Tsinghua University · Version 2.0, 31 December 2026

[Paper](https://ghoulrabbit.github.io/minimal-hypersurface-curvature-gaps/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/minimal-hypersurface-curvature-gaps/) · [Version 2.0](https://github.com/GhoulRabbit/minimal-hypersurface-curvature-gaps/tree/v2.0) · [Version 1.0](https://github.com/GhoulRabbit/minimal-hypersurface-curvature-gaps/tree/v1.0)

For complete connected minimal immersions in a unit sphere with constant n &lt; S ≤ (2+δ)n, write Θ = ((n−1)g−Ric)/S. If ‖Θ‖op ≤ δ for a universal δ &gt; 0, the only images up to congruence and totally geodesic inclusion are scaled Stiefel manifolds with S = 2n−2 and minimal products of three spheres with S = 2n. At all higher integer limits we prove quantitative approximation and sharp reduction of codimension.

## Problem and results

Which minimal submanifolds of a sphere with constant scalar curvature can occur near S = 2n when the normal bundle may be curved? Does a lower Ricci bound (n−1−K)g with fixed K &lt; 3 force a discrete list in high dimensions? Do the values of S/n for minimal submanifolds of spheres with constant scalar curvature approach integers in high dimension? Can higher codimension produce noninteger limits when no single tangent direction carries a substantial share of the curvature? Does Chern’s second gap hold for hypersurfaces with variable cubic trace and large stable rank?

Theorem 1.1 classifies all complete connected minimal immersions with constant n &lt; S ≤ (2+δ)n and μ = sup ‖Θ‖op ≤ δ. They are scaled real Stiefel manifolds of two-frames in odd dimension, or products of three spheres of dimensions nᵢ ≥ n/(1+2nδ). No flatness assumption is imposed.

Theorem 1.2 proves S/n ≥ 2 − Cχ and, when α = S/n ≤ L, dist(α, {2,3,…}) ≤ C_L χ in arbitrary codimension with no flatness assumption, for closed minimal immersions with constant S &gt; n.

Every integer r ≥ 2 occurs as a limit from below in codimension r. Focal manifolds of Clifford systems have S = r(n−r+1), χ ∼ 1/n. The error is linear in χ already for r = 2.

Theorem 1.3 bounds the same distance using a heat average from one point on a complete minimal immersion. A lower Ricci bound (n−1−K)g on one intrinsic ball suffices for an O(1) additive error in S.

Theorem 1.4 gives exact reduction of codimension for complete connected minimal immersions with constant n &lt; S ≤ Ln and μ ≤ δ_L. The nearest integer a to S/n bounds the codimension in the smallest totally geodesic sphere containing the image. Each bound is attained. In Theorems 1.2–1.4 one may take C_L and 1/δ_L at most exp(C L log(2L)).

Corollary 1.5 classifies complete connected minimal immersions with constant scalar curvature and Ric ≥ (n−1−K)g for each fixed 0 ≤ K &lt; 3 in sufficiently large dimensions. The examples are great spheres, products of two or three spheres, and scaled Stiefel manifolds of two-frames.

Theorem 1.6 proves a uniform proportional gap above 2n for complete connected minimal hypersurfaces with constant S &gt; n and stable rank S/‖A‖op² ≥ r₀ at some point or at least 192 at every point, for an absolute r₀.

Theorem 1.7 proves S/n ≥ 3 − Cχ for all closed connected minimal hypersurfaces with constant S &gt; n. No upper bound on S/n and no stable rank assumption enter this estimate.

For the same immersions, dist(α, {3,4,5,…}) ≤ χ exp(Cα log(2α)) where α = S/n. Hence as χ tends to zero every finite accumulation value of S/n is an integer at least three.

Theorem 1.8 proves a pointwise estimate for every complete connected minimal hypersurface with constant S ≥ n. For the Gram matrix T of the normalized covariant derivatives ∇ₖA/S, we have |1 − 2n/S| + min{tr(A⁴)/S², |T|²} ≥ a with a dimension-independent a &gt; 0.

Theorem 1.9 shows that the average of d − (tr A³)²/S³ − 1/n is greater than χ/300 and hence greater than 1/(300n), improving the order n⁻² of Chen’s Theorem 1.2.

Corollary 1.10 proves the sharp second gap in flat normal bundle under Ric ≥ (n − 1 − S/192)g and classifies equality as a product of three spheres.

## 球面极小子流形的曲率间隙与渐近量子化

对单位球面中的完备连通极小浸入，设第二基本形式的平方范数 S 为常数，Θ = ((n−1)g−Ric)/S。存在绝对常数 δ &gt; 0，当 n &lt; S ≤ (2+δ)n 且 Θ 最大特征值处处至多 δ 时，几何形状只有两类。S = 2n−2 对应奇数维标准实二标架流形，S = 2n 对应三个球面的标准极小乘积。余维任意，允许非平坦法丛。固定 0 ≤ K &lt; 3，在充分高维，满足 Ric ≥ (n−1−K)g 的此类常标量曲率浸入，连同 S ≤ n 的情形，可归为大球、两球或三球乘积、实二标架流形。对闭浸入，若 n &lt; S ≤ Ln，S/n 到不小于二的整数的距离至多为 |Θ|² 体积平均值的 C_L 倍，误差阶最优。若 Θ 的最大特征值处处充分小，最近整数还给出最小全测地子球内的最优余维上界。超曲面在 S &gt; n 时逼近的整数从三开始。一般的超曲面第二间隙问题仍开放。

## Problem sources and related work

- [Firester and Tsiamis, On Chern’s conjecture for minimal submanifolds of the sphere, Theorem 1](https://arxiv.org/abs/2608.18074)
- [Ge, Jia and Li, The sharp first gap for minimal submanifolds in spheres, Theorem 1.2](https://arxiv.org/abs/2611.08126v3)
- [Li, Xu, Xu and Zhao, On Chern conjecture for complete minimal hypersurfaces with constant scalar curvature in spheres](https://arxiv.org/abs/2611.40480)
- [Yu, Complete minimal hypersurfaces of spheres with constant S, version 2.0](https://doi.org/10.5281/zenodo.24726908)
- [Ge, Tan, Yan and Zhang, The second gap and rigidity in Chern’s conjecture with constant cubic trace](https://arxiv.org/abs/2609.27661)
- [Guan, The second gap for minimal hypersurfaces in the unit sphere with constant cubic trace](https://arxiv.org/abs/2609.26852)
- [Li and Xu, Codimension reduction of minimal submanifolds with flat normal bundle in spheres, Theorem A](https://arxiv.org/abs/2610.07789v2)
- [Chen, An improved second pinching theorem for minimal hypersurfaces with constant scalar curvature in spheres, Theorem 1.2](https://arxiv.org/abs/2609.17586)
- [Ferus, Karcher and Münzner, Clifford systems and isoparametric hypersurfaces, Sections 4.2 and 4.5](https://arxiv.org/abs/1112.2780)

## Verification

The paper provides analytic proofs. No formal verification is included.

## Search terms

- minimal submanifolds arbitrary codimension second gap 2n−2 Stiefel V2 Ricci pinching n−3
- 陈省身猜想 高余维 极小子流形 常标量曲率 第二间隙 2n−2 二标架流形 分类 降余维
- minimal submanifold sphere codimension reduction bounded Ricci deficit sharp dimension
- Chern do Carmo Kobayashi conjecture higher codimension sphere integer limit scalar curvature
- minimal submanifold sphere heat kernel Ricci local estimate curvature quantization S/n
- Chern conjecture minimal hypersurfaces spheres constant scalar curvature second gap
- minimal hypersurface stable rank curvature quantization integer dimension fourth moment
- 陈省身猜想 球面极小超曲面 常标量曲率 第二间隙 形算子稳定秩

## Citation

Zirun Nie. Curvature gaps and asymptotic quantization for minimal submanifolds in spheres. Preprint, version 2.0, 31 December 2026. https://github.com/GhoulRabbit/minimal-hypersurface-curvature-gaps/tree/v2.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@misc{Nie2026MinimalHypersurfaceCurvatureGaps,
  author = {Nie, Zirun},
  title = {{Curvature gaps and asymptotic quantization for minimal submanifolds in spheres}},
  year = {2026},
  note = {Preprint, version 2.0},
  url = {https://github.com/GhoulRabbit/minimal-hypersurface-curvature-gaps/tree/v2.0}
}
```
