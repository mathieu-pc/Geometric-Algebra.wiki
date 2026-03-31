Here, I try to lay the fundamental arguments for the geometric product as an extension of an isotropic vector space.

# Contraction

Let us assume we have an isotropic vector space. Isotropic can here be understood as meaning that no vector is special. We can then try to understand the product of two vectors.
First, let us start by the product of a vector by itself.

$$
\mathbf{x}
\mathbf{x}
=?
$$

The square of a vector can only give one of three things:
1. an independent vector
2. the vector itself scaled by a scalar
3. a scalar

Let us go over each case. The first case is a violation of isotropy.
The second case leads to an immediate contradiction.

$$
\mathbf{x}\mathbf{x} = a\mathbf{x}
$$

$$
\mathbf{x} = a \quad \mathrm{Contradiction!}
$$

Since $\mathbf{x}$ is a vector and $a$ a scalar, our assumption on the vector product by itself was wrong.

Then, we can associate the vector product by itself to a quantity $\alpha$ times some scalar $x$ squared.

$$
\mathbf{x}^2 = \pm x^2
$$

We will refer to this property as contraction.

Contraction: the square of a vector is a scalar.

# Unit Vectors

We can define a unit vector which will give $\pm 1$ when its product by itself is taken.

$$
\hat{\mathbf{x}}^2 \equiv \pm 1
$$

A unit vector can be obtained by scaling any vector.

$$
\hat{\mathbf{x}} = \mathbf{x}/x
$$

# Anti-Commutativity

Now let us assume that there exists independent dimensions. This can be expressed in terms of optimization.
Let us say we have a vector $\mathbf{u}$ we try to represent using our known vector $\hat{\mathbf{x}}$ by scaling with a scalar $u_x$.

Essentially, we are trying to find the scalar the minimizes

$$
\left|\left(\mathbf{u} - u_x\hat{\mathbf{x}}\right)^2\right| = \chi^2
$$

If no scalar $u_x$ gives $\chi^2=0$, then $\mathbf{u}$ is not wholly aligned with $\hat{\mathbf{x}}$. If the best solution is $u_x = 0$, then $\mathbf{u}$ is orthogonal.

Let us consider $\hat{\mathbf{y}}$ an orthogonal unit vector to $\hat{\mathbf{x}}$. Then, let us construct $\mathbf{u}=\hat{\mathbf{x}}+\hat{\mathbf{y}}$. The square of this new vector must obey the contraction property. If we expand its product, we get

$$
\mathbf{u}^2 = \left(\hat{\mathbf{x}} + \hat{\mathbf{y}}\right)^2
$$

$$
\mathbf{u}^2 = \hat{\mathbf{x}}^2 +\hat{\mathbf{x}}\hat{\mathbf{y}} + \hat{\mathbf{y}}\hat{\mathbf{x}} + \hat{\mathbf{y}}^2
$$

We already know that $\hat{\mathbf{x}}^2$ and $\hat{\mathbf{y}}^2$ are scalars. It follows that $\hat{\mathbf{x}}\hat{\mathbf{y}} + \hat{\mathbf{y}}\hat{\mathbf{x}}$ is a scalar.

This is possible if $\hat{\mathbf{x}}\hat{\mathbf{y}}$ anti commutes ($\hat{\mathbf{x}}\hat{\mathbf{y}}=-\hat{\mathbf{y}}\hat{\mathbf{x}})$ or if both $\hat{\mathbf{x}}\hat{\mathbf{y}}$ and $\hat{\mathbf{y}}\hat{\mathbf{x}}$ are scalars.

We can apply $\hat{\mathbf{x}}$ on the left side of $\hat{\mathbf{x}}\hat{\mathbf{y}}$ to obtain $\hat{\mathbf{y}}$.

$$
\hat{\mathbf{x}}\hat{\mathbf{x}}\hat{\mathbf{y}}= \pm \hat{\mathbf{y}}
$$

However, we stated that $\hat{\mathbf{y}}$ is orthogonal to $\hat{\mathbf{x}}$ and thus no scalar multiplication of $\hat{\mathbf{x}}$ can yield it. It follows that the product of two orthogonal vectors is not a scalar. Consequently, their product, or their bivector, anti-commutes.

# Euclidean Metric

Let $\mathbf{u}=u_x \hat{\mathbf{x}} + u_y \hat{\mathbf{y}}$. Then,

$$
\mathbf{u}^2 = u_x^2 \hat{\mathbf{x}}^2 + u_y^2 \hat{\mathbf{y}}^2
$$