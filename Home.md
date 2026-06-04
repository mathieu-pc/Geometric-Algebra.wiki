The goal of this wiki is to compile a document I can refer to. Geometric algebra (GA) is a notation for physics which abandons tensors and cross products. I favour it because I find its writing closer to interpretation. I also prefer GA equations as the avoid the numerous indices which populate so many physics equations in standard notation.

GA is effectively another name for Clifford Algebra given by David Hestenes who is by all appearances a rather eccentric personality. It's unfortunate that one of the premiere physics applications (GA) of the mathematical theory (Clifford Algebra) to physics bears a different name.

# Using This wiki

If you want to use this wiki, you may read the rest of the basics section of this page for a general idea. I then recommend reading the [[Foundations]] page and moving your way through until you have completed [[Rotation]]. Rotation is perhaps the single most important concept to Geometric Algebra. Once it is mastered, you may tackle the different physics topics as you want. You may also skip the foundations and jump directly into the physics topic of your interest. I try to include in the header of the pages a list of recommended readings you may refer to.

# Basics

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

Following these properties, we can define a symmetric product.

$$
a \cdot b \equiv \frac{ab+ba}{2}
$$

Note that the " $\cdot$ " operation here is the symmetric product not to be confused with the inner product. Both the inner and symmetric products act as the scalar product when $a$ and $b$ are vectors.

We can also define an anti-symmetric product.

$$
a \wedge b \equiv \frac{ab-ba}{2}
$$

Together, these products complete the geometric product.

$$
ab = a \cdot b + a \wedge b
$$

# Notation and Convention

Several choices of convention must be made such as the sign of the sign of the metric (-1,1,1,1) or (1,-1,-1,-1). These choices do not impact the retrieved physics. Where possible, conventions and notation choices will be taken to allow consistency with classical physics.

## Classical Vectors

Classical vectors are written with the vector arrow $\rightarrow$. Example: $\vec{F}$. These vectors are purely spatial ($\hat{\mathbf{x}},\hat{\mathbf{y}},\hat{\mathbf{z}}$) and usually cannot be space-time rotated into physically meaningful quantities.

## Geometric Algebra Multivectors

Geometric Algebra multivectors can be scalars, vectors, bivectors, trivectors or quadrivectors. Usually, the highest order necessary for physics is that of bivectors. They are noted in bold without the vector arrow. For example, the electric field bivector is noted $\mathbf{E}$.

## Metric

We have three spacial dimensions $\hat{\mathbf{x}},\hat{\mathbf{y}},\hat{\mathbf{z}}$ and a temporal dimension $\hat{\mathbf{t}}$. By definition, unit vectors must have a real square and a unit absolute square.

$$
\hat{e}^2 \in \mathbb{R}
\quad \mathrm{and} \quad 
\left|\hat{e}^2\right|=1
$$

For the temporal dimension to be unique, its unit vector square must therefore be the negative of the square of the spatial unit vectors.

$$
-\hat{\mathbf{t}}^2=\hat{\mathbf{x}}^2 = \hat{\mathbf{y}}^2 = \hat{\mathbf{z}}^2
$$

Then, we have the choice to either set the temporal unit square as negative or positive unity. I tried writing using $\pm$ symbols where this choice applied, but found it to overly muddy the writing. I choose to set $\hat{\mathbf{t}}^2=-1$ such that the notation remains compatible with classical physics. For example, the power equation remains true and its interpretation unchanged.

$$
p= \vec{F}\cdot\vec{v}
$$

# Useful Identities

These are true for both $\pm (-1, 1, 1, 1)$ metrics.
- $\hat{\mathbf{x}}^2=\hat{\mathbf{y}}^2=\hat{\mathbf{z}}^2=-\hat{\mathbf{t}}^2=-(\hat{\mathbf{x}}\hat{\mathbf{y}}\hat{\mathbf{z}})^2=(\hat{\mathbf{t}}\hat{\mathbf{x}}\hat{\mathbf{y}})^2$
- $(\hat{\mathbf{x}}\hat{\mathbf{y}})^2=-1$
- $(\hat{\mathbf{t}}\hat{\mathbf{x}})^2=1$
- $(\hat{\mathbf{t}}\hat{\mathbf{x}}\hat{\mathbf{y}}\hat{\mathbf{z}})^2=-1$