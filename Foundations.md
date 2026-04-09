Here, I try to lay the fundamental arguments for the geometric product as an extension of a vector space $\mathbb{V}$ over the scalar body $\mathbb{S}$ given contraction of the square of a vector.

We define $\mathbb{B}\equiv\mathbb{V}\cap\mathbb{S}$.

# Parallel Vectors

Vectors $\mathbf{x},\mathbf{y}$ are parallel if there exists a scalar $s$ such that $s\mathbf{x}=\mathbf{y}$.
Parallel vectors are noted $\mathbf{x} \parallel \mathbf{y}$. Vectors that aren't parallel are noted $\mathbf{x} \nparallel \mathbf{y}$.

# Isotropy

Let $\mathbb{V}_p$ be a subset of parallel vectors. Then let us consider the subset $\mathbb{B}_p=\mathbb{V}_p \cap \mathbb{S}$.
A binary operation $f:\mathbb{B}\times\mathbb{B} \rightarrow \mathbb{B}$ is called isotropic if $f:\mathbb{B}_p\times\mathbb{B}_p\rightarrow \mathbb{B}_p$ for all $\mathbb{V}_p$.

This can be understood as "an isotropic operation is one which can't involve any vector other than its input." For example, multiplication between reals is isotropic as all real numbers are parallel. Multiplication between functions $f(x)$ is not isotropic because $x\times x =x^2$ and $x\nparallel x^2$.

Addition between vectors in a vector space in definitionally isotropic.

# The Isotropic Vector Product

We will try to define an isotropic product between vectors.

## Contraction

We can first try to understand the product of two vectors. This is the simplest case. First, let us start by the product of a vector by itself.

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

Then, we can associate the vector product by itself to a scalar quantity.

$$
\mathbf{x}^2 = \pm x^2
$$

We will refer to this property as contraction.

Contraction: an operation which for $\mathbb{V}$ over $\mathbb{S}$ projects arguments in $\mathbb{V}$ to $\mathbb{S}$.

The square of a vector contracts.

$$
\mathbf{x}^2 \in \mathbb{S} \quad\forall \mathbf{x} \in \mathbb{V}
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

# Isotropic Product of Parallel Vectors

Under the product, one parallel vector can be scaled to another. Their product can then be computed as the square of a single vector.

$$
\mathbf{x}\mathbf{y} = \mathbf{x}s\mathbf{x} \quad \mathrm{if\ } \mathbf{y}=s\mathbf{x} \rightarrow \mathbf{x} \parallel \mathbf{y}
$$


$$
\mathbf{x}\mathbf{y} = s\mathbf{x}\mathbf{x}
$$

$$
\mathbf{x}\mathbf{y} = s\mathbf{x}^2
$$

It follows that parallel vectors contract.

$$
\mathbf{x}\mathbf{y}\in \mathbb{S} \quad\forall \mathbf{x} \parallel \mathbf{y} \in \mathbb{V}
$$


# Anti-Commutativity
We have so far only found the rules for the product between parallel vectors. Let us consider $\mathbf{x}\nparallel \mathbf{y}$. Then, let us construct $\mathbf{u}=\mathbf{x}+\mathbf{y}$. The square of this new vector must obey the contraction property. If we expand its product, we get

$$
\mathbf{u}^2 = \left(\mathbf{x} + \mathbf{y}\right)^2
$$

$$
\mathbf{u}^2 = \mathbf{x}^2 + \mathbf{x}\mathbf{y} + \mathbf{y}\mathbf{x} + \mathbf{y}^2
$$

We already know that $\mathbf{x}^2$ and $\mathbf{y}^2$ are scalars. It follows that $\mathbf{x}\mathbf{y} + \mathbf{y}\mathbf{x}$ is a scalar.

This is possible if $\mathbf{x}\mathbf{y}$ anti commutes ($\mathbf{x}\mathbf{y}=-\mathbf{y}\mathbf{x})$, if both $\mathbf{x}\mathbf{y}$ and $\mathbf{y}\mathbf{x}$ are scalars, or if $\mathbf{x}\mathbf{y}$ is the sum of a scalar and an anti-commuting quantity.

We can apply $\mathbf{x}$ on the left side of $\mathbf{x}\mathbf{y}$ to obtain $\mathbf{y}$.

$$
\mathbf{x}\mathbf{x}\mathbf{y}= \mathbf{x}^2 \mathbf{y}
$$

Let us suppose that $\mathbf{x}\mathbf{y}=s$ where $s$ is a scalar. 

$$
\mathbf{x}s = \mathbf{x}^2 \mathbf{y}
$$

Note that $\mathbf{x}^2$ contracts. However, $\mathbf{x}$ and $\mathbf{y}$ aren't parallel. It follows that $\mathbf{x}\mathbf{y}$ is not a scalar.

# Product Symmetry

Parallel vectors have a commuting product.

$$
\mathbf{x}\mathbf{y} = \mathbf{y}\mathbf{x} \quad \forall \mathbf{x}\parallel \mathbf{y}
$$

Let us define the symmetric product

$$
\mathbf{x}\cdot \mathbf{y} = 
\frac{
\mathbf{x}\mathbf{y}
+
\mathbf{y}\mathbf{x}
}
{2}
$$

Let us define the anti-symmetric product

$$
\mathbf{x}\wedge \mathbf{y} = 
\frac{
\mathbf{x}\mathbf{y}
\-
\mathbf{y}\mathbf{x}
}
{2}
$$

# Vector Orthogonality

Vectors $\mathbf{x}$ and $\mathbf{y}$ are orthogonal and noted $\mathbf{x}\perp \mathbf{y}$ if their symmetric is null.

An orthogonal vector $\mathbf{y}$ can be constructed from an initial vector $\mathbf{x}$ and a vector not parallel to it $\mathbf{a}$.

First, let's take the product between $\mathbf{x}$ and $\mathbf{a}$.

$$
\mathbf{x}\mathbf{a} = ...
$$

This product has a commutative and anti-commutative component. The commuting part corresponds to the component of $\mathbf{a}$ which is parallel to $\mathbf{x}$. An orthogonal vector can be understood as a vector with no parallel component. We can remove the commuting component and preserve only the anti-commuting part by moving to the anti-symmetric component.

$$
\mathbf{x}\wedge\mathbf{a} = \frac{\mathbf{x}\mathbf{a}-\mathbf{a}\mathbf{x}}{2}
$$

Since this new quantity anti-commutes and has a component $\mathbf{x}$, we can multiply by $\mathbf{x}$ to recover the original part of $\mathbf{a}$ which was perpendicular.

$$
\mathbf{y} = \mathbf{x} \left( \mathbf{x}\wedge\mathbf{a}\right)
$$

We can double check that this is indeed correct by verifying the scalar product.

$$
\mathbf{y} = \mathbf{x} \frac{\mathbf{x}\mathbf{a} - \mathbf{a}\mathbf{x}}{2} 
$$


$$
\mathbf{y} = \frac{ \mathbf{x}^2\mathbf{a} - \mathbf{x}\mathbf{a}\mathbf{x}}{2} 
$$

$$
\mathbf{x}\cdot\mathbf{y} = \frac{ \mathbf{x}\mathbf{x}^2\mathbf{a} - \mathbf{x}\mathbf{x}\mathbf{a}\mathbf{x} + \mathbf{x}^2\mathbf{a}\mathbf{x} - \mathbf{x}\mathbf{a}\mathbf{x}\mathbf{x} }{4} 
$$

$$
\mathbf{x}\cdot\mathbf{y} = \mathbf{x}^2\frac{ \mathbf{x}\mathbf{a} - \mathbf{a}\mathbf{x} + \mathbf{a}\mathbf{x} - \mathbf{x}\mathbf{a}}{4} 
$$


$$
\mathbf{x}\cdot\mathbf{y} = 0 
$$

The product of a vector and an orthogonal vector is then definitionally anti-commutative.

$$
\mathbf{x}\mathbf{y} = - \mathbf{y}\mathbf{x} \quad \forall \mathbf{x} \perp \mathbf{y}
$$

# Euclidean Metric

Let $\mathbf{u}=u_x \hat{\mathbf{x}} + u_y \hat{\mathbf{y}}$. Then,

$$
\mathbf{u}^2 = u_x^2 \hat{\mathbf{x}}^2 + u_y^2 \hat{\mathbf{y}}^2
$$