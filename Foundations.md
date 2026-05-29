Here, I try to lay the fundamental arguments for the geometric product as an extension of a vector space $\mathbb{V}$ over the scalar body $\mathbb{S}$ given contraction of the square of a vector.

We define $\mathbb{B}\equiv\mathbb{V}\cap\mathbb{S}$.

# Parallel Vectors

Vectors $\mathbf{u},\mathbf{v}$ are parallel if there exists $s\in\mathbb{S}$ such that $s\mathbf{u}=\mathbf{v}$.

Parallel vectors are noted $\mathbf{u} \parallel \mathbf{v}$.

Vectors that aren't parallel are noted $\mathbf{u} \nparallel \mathbf{v}$.

# Isotropy

Let $\mathbb{V}_p$ be a subset of parallel vectors. Then let us consider the subset $\mathbb{B}_p=\mathbb{V}_p \cap \mathbb{S}$.

A binary operation $f:\mathbb{B}\times\mathbb{B} \rightarrow \mathbb{B}$ is called isotropic if $f:\mathbb{B}_p\times\mathbb{B}_p\rightarrow \mathbb{B}_p$ for all $\mathbb{B}_p$.

This can be understood as a weak form of the statement "an isotropic operation is one which can't involve any vector other than its input." For example, multiplication between reals is isotropic as all real numbers are parallel. Multiplication between functions $f(x)$ is not isotropic because $x\times x =x^2$ and $x\nparallel x^2$.

Addition between vectors in a vector space is definitionally isotropic.

# The Isotropic Vector Product

We will try to define an isotropic product between vectors.

## Contraction of the Square

We can first try to understand the product of a vector by itself. This is the simplest case.

$$
\mathbf{u}
\mathbf{u}
=?
$$

Since we have defined our product as isotropic, the result of this product is either a scalar or a parallel vector. This second case leads to an immediate contradiction if $\mathbb{V}\notin \mathbb{S}$.

$$
\mathbf{u}\mathbf{u} = s\mathbf{u}
$$

$$
\mathbf{u} = s \quad \mathrm{Contradiction!}
$$

Since $\mathbf{u}$ is a vector and $s$ a scalar, our assumption on the vector product by itself was wrong.

Then, we can associate the vector product by itself to a scalar quantity.

$$
\mathbf{u}^2 = \pm u^2
$$

We will refer to this property as contraction.

Contraction: an operation which for $\mathbb{V}$ over $\mathbb{S}$ projects arguments in $\mathbb{V}$ to $\mathbb{S}$.

The square of a vector contracts.

$$
\mathbf{u}^2 \in \mathbb{S} \quad\forall \mathbf{u} \in \mathbb{V}
$$

### Contraction of the Product of Parallel Vectors

Under an isotropic product, one parallel vector can be scaled to another. Their product can then be computed as the square of a single vector.

$$
\mathbf{u}\mathbf{v} = \mathbf{u}s\mathbf{u} \quad \mathrm{if\ } \mathbf{v}=s\mathbf{u} \rightarrow \mathbf{u} \parallel \mathbf{v}
$$

$$
\mathbf{u}\mathbf{v} = s\mathbf{v}^2
$$

It follows that parallel vectors contract.

$$
\mathbf{u}\mathbf{v}\in \mathbb{S} \quad\forall \mathbf{u} \parallel \mathbf{v} \in \mathbb{V}
$$


## Anti-Commutativity
We have so far only found the rules for the product between parallel vectors. Let us consider $\mathbf{u}\nparallel \mathbf{v}$. Then, let us construct $\mathbf{w}=\mathbf{u}+\mathbf{v}$. The square of this new vector must obey the contraction property. If we expand its product, we get

$$
\mathbf{w}^2 = \left(\mathbf{u} + \mathbf{v}\right)^2
$$

$$
\mathbf{w}^2 = \mathbf{u}^2 + \mathbf{u}\mathbf{v} + \mathbf{v}\mathbf{u} + \mathbf{v}^2
$$

We already know that $\mathbf{u}^2,\ \mathbf{v}^2$ and $\mathbf{w}^2$ are scalars. It follows that $\mathbf{u}\mathbf{v} + \mathbf{v}\mathbf{u}$ is a scalar.

This is possible if $\mathbf{u}\mathbf{v}$ anti commutes ($\mathbf{u}\mathbf{v}=-\mathbf{v}\mathbf{u})$, if both $\mathbf{u}\mathbf{v}$ and $\mathbf{v}\mathbf{u}$ are scalars, or if $\mathbf{u}\mathbf{v}$ is the sum of a scalar and an anti-commuting quantity.

We can apply $\mathbf{u}$ on the left side of $\mathbf{u}\mathbf{v}$ to obtain a vector parallel to $\mathbf{v}$.

$$
\mathbf{u}\mathbf{u}\mathbf{v}= \mathbf{u}^2 \mathbf{v}
$$

Let us suppose that $\mathbf{u}\mathbf{v}=s$ where $s$ is a scalar. 

$$
\mathbf{u}s = \mathbf{u}^2 \mathbf{v}
$$

Note that $\mathbf{u}^2$ contracts. However, $\mathbf{u}$ and $\mathbf{v}$ aren't parallel. It follows that $\mathbf{u}\mathbf{v}$ is not a scalar and consequently has an anti-commuting part.

## Product Symmetry

Parallel vectors have a commuting product. We have noted that not-parallel vectors have an anti-commuting part to their product. It is therefore useful to split the product into a symmetric (commuting) and an anti-symmetric (anti-commuting) part.

$$
\mathbf{u}\mathbf{v} = \mathbf{v}\mathbf{u} \quad \forall \mathbf{u}\parallel \mathbf{v}
$$

Let us define the symmetric product

$$
\mathbf{u}\cdot \mathbf{v} = 
\frac{
\mathbf{u}\mathbf{v}
+
\mathbf{v}\mathbf{u}
}
{2}
$$

Let us define the anti-symmetric product

$$
\mathbf{u}\wedge \mathbf{v} = 
\frac{
\mathbf{u}\mathbf{v}
\-
\mathbf{v}\mathbf{u}
}
{2}
$$

These two products combine to make the geometric product.

$$
\mathbf{u}\mathbf{v}=
\mathbf{u}\cdot \mathbf{v}+
\mathbf{u}\wedge \mathbf{v}
$$



## Vector Orthogonality

Vectors $\mathbf{x}$ and $\mathbf{y}$ are orthogonal and noted $\mathbf{x}\perp \mathbf{y}$ if their symmetric product is null.

An orthogonal vector $\mathbf{y}$ can be constructed from an initial vector $\mathbf{x}$ and a vector not parallel to it $\mathbf{u}$.

First, let's take the product between $\mathbf{x}$ and $\mathbf{u}$.

$$
\mathbf{x}\mathbf{u} = ...
$$

This product has a commutative and anti-commutative component. The commuting part corresponds to the component of $\mathbf{u}$ which is parallel to $\mathbf{x}$. An orthogonal vector can be understood as a vector with no parallel component. We can remove the commuting component and preserve only the anti-commuting part by moving to the anti-symmetric component.

$$
\mathbf{x}\wedge\mathbf{u} = \frac{\mathbf{x}\mathbf{u}-\mathbf{u}\mathbf{x}}{2}
$$

Since this new quantity anti-commutes and has a component $\mathbf{x}$, we can multiply by $\mathbf{x}$ to recover the original part of $\mathbf{u}$ which was perpendicular.

$$
\mathbf{y} = \mathbf{x} \left( \mathbf{x}\wedge\mathbf{u}\right)
$$

We can double check that this is indeed correct by verifying the scalar product.

<details><summary>Proof</summary>

$\mathbf{y} = \mathbf{x} \frac{\mathbf{x}\mathbf{u} - \mathbf{u}\mathbf{x}}{2}$

$\mathbf{y} = \frac{ \mathbf{x}^2\mathbf{u} - \mathbf{x}\mathbf{u}\mathbf{x}}{2}$

$\mathbf{x}\cdot\mathbf{y} = \frac{ \mathbf{x}\mathbf{x}^2\mathbf{u} - \mathbf{x}\mathbf{x}\mathbf{u}\mathbf{x} + \mathbf{x}^2\mathbf{u}\mathbf{x} - \mathbf{x}\mathbf{u}\mathbf{x}\mathbf{x} }{4}$

$\mathbf{x}\cdot\mathbf{y} = \mathbf{x}^2\frac{ \mathbf{x}\mathbf{u} - \mathbf{u}\mathbf{x} + \mathbf{u}\mathbf{x} - \mathbf{x}\mathbf{u}}{4}$


$\mathbf{x}\cdot\mathbf{y} = 0$

</details>

The product of a vector and an orthogonal vector is then definitionally anti-commutative.

$$
\mathbf{x}\mathbf{y} = - \mathbf{y}\mathbf{x} \quad \forall \mathbf{x} \perp \mathbf{y}
$$

# Unit Vectors

We can define a unit vector which will give $\pm 1$ when its product by itself is taken.

$$
\hat{\mathbf{x}}^2 \equiv \pm 1
$$

A unit vector can be obtained by scaling any vector.

$$
\hat{\mathbf{x}} = \mathbf{x}/x
$$

# Pythagorean Theorem

Let $\mathbf{u}=u_x \hat{\mathbf{x}} + u_y \hat{\mathbf{y}}$. Then,

$$
\mathbf{u}^2 = u_x^2 \hat{\mathbf{x}}^2 + u_y^2 \hat{\mathbf{y}}^2
$$