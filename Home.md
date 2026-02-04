The goal of this wiki is to compile a document I can refer to.

Geometric algebra (GA) is a formalism for physics which abandons tensors and cross products. I favour it because I find its writing closer to interpretation.
Instead of these different mathematical objects, GA allows the multiplication of vectors.
A bivector (two orthogonal vectors stuck together) anti-commutes.

$$
\hat{e}_1 \hat{e}_2 = - \hat{e}_2 \hat{e}_1 \quad \forall \hat{e}_1 \perp \hat{e}_2.
$$

Two same direction vectors gives their metric.

$$
\hat{e}_1 ^2 = M(1)
$$

Generally, the metric gives $1$.

Following these properties, we can define the scalar, or "inner", product as the symmetrized product.

$$
a\cdot b \equiv \frac{ab+ba}{2}
$$

We can also define an anti-symmetric product.

$$
a \wedge b \equiv \frac{ab-ba}{2}
$$

Together, these products generate the complete vector product.

$$
ab = a \cdot b + a \wedge b
$$