## Recommended Reading
- [[Rotation]]
-----

We can integrate operators into our geometric algebra. A prominent operator in physics is the vector derivative $\nabla$ and $\vec{\nabla}$ for its spatial counterpart.

$$
\nabla \equiv \hat{\mathbf{t}}\partial_t + \vec{\nabla}
$$

$$
\vec{\nabla} \equiv \hat{\mathbf{x}} \partial_x + \hat{\mathbf{y}} \partial_t + \hat{\mathbf{z}} \partial_z
$$


# Operators applied to the Symmetric and Antisymmetric Products

In physics, many equations apply the vector derivative through the scalar product.

$$
\vec{\nabla}\cdot \vec{\mathbf{E}}=?
$$

This is a little troublesome with how we generalized the scalar product as the symmetric product.

$$
\vec{\nabla}\cdot \vec{\mathbf{E}} =\frac{\vec{\nabla}\vec{\mathbf{E}} + \vec{\mathbf{E}}\vec{\nabla}} { 2}?
$$

Instead, it is best understood here that the operator part of the vector derivative should be factored out of the product before it is applied. IE: the scalar and operator parts are multiplied normally, but the vector parts are multiplied through the vector product.

$$
\left(\hat{\mathbf{x}} \partial_x\right) \cdot \vec{\mathbf{E}} = 
\partial_x E_x \left(\hat{\mathbf{x}} \cdot \hat{\mathbf{x}}\right) + 
\partial_x E_y \left(\hat{\mathbf{x}} \cdot \hat{\mathbf{y}}\right) + 
\partial_x E_z \left(\hat{\mathbf{x}} \cdot \hat{\mathbf{z}}\right)
$$

Naturally, the anti-symmetric product can be computed the same way.

$$
\left(\hat{\mathbf{x}} \partial_x\right) \wedge \vec{\mathbf{E}} = 
\partial_x E_x \left(\hat{\mathbf{x}} \wedge \hat{\mathbf{x}}\right) + 
\partial_x E_y \left(\hat{\mathbf{x}} \wedge \hat{\mathbf{y}}\right) + 
\partial_x E_z \left(\hat{\mathbf{x}} \wedge \hat{\mathbf{z}}\right)
$$

# Rotation

Because the vector derivative transforms the same as the coordinate system $\mathbf{x}$, it does not change under rotation.

$$
R(\nabla)=\nabla
$$

# Identities

## Product Rule

We want to apply the vector derivative $\nabla$ to a product $AB$.

$$
\nabla (AB) = ?
$$

Since the chain rule applies, this should give some nice results. However, they are complicated by the commutativity laws.

### Product Rule (Vector Term)

We first consider the case of $\nabla (AB)$ for $A$ being a vector.
- The derivative orthogonal to $A$ will anti-commute its unit vectors.
- The derivative parallel to $A$ will commute its unit vectors.
Thus, we obtain

$$
\nabla (AB) = (\nabla A) B + 2(A\cdot\nabla - A\wedge\nabla) B
$$

<details>
<summary> Proof </summary>

$\nabla(AB) = e_\mu \delta_\mu (A_\nu e_\nu B)$

$\nabla(AB) = e_\mu e_\nu (\delta_\mu A_\nu) B + e_\mu e_\nu A_\nu \delta_\mu B$

$\nabla(AB) = (\nabla A) B + e_\mu e_\nu A_\nu \delta_\mu B$

Anti commutativity except when $\mu = \nu$.

$\nabla(AB) = (\nabla A) B + (2I_{\nu\mu} - 1)  e_\nu A_\nu e_\mu \delta_\mu B$

The identity corresponds to the symmetric product.

$\nabla(AB) = (\nabla A) B + (4 A\cdot\nabla - A\nabla) B$

$\nabla(AB) = (\nabla A) B + 2(A\cdot\nabla - A\wedge\nabla) B$

</details>

### Product Rule (Bivector Term)

Applying the same logic, we find that for a bivector $A$, we instead the reversed product commutator.

$\nabla(AB) = (\nabla A) B + 2(A\wedge\nabla-A\cdot\nabla) B$


## Dyadic Identity

$$
(\nabla v_\mu) v \gamma_\nu = \nabla v^2 - (\nabla v) v 
$$

<details>
<summary> Proof </summary>
<p> $(\nabla v_\mu) v \gamma_\nu = \nabla v_\mu \gamma_\nu v_\nu \gamma_\mu$ </p>

<p> When $\mu=\nu$, they are matched and commute freely. Otherwise, they anticommute. So we can anticommute and add twice the matching terms. </p>

<p> $(\nabla v_\mu) v \gamma_\nu = 2 (\nabla v_\mu \gamma_\mu) v_\mu \gamma_\mu - \nabla v_\mu \gamma_\mu \gamma_\nu v_\nu$ </p>

For the matching terms, this now corresponds to the gradient of the square. The anticommuted part is the general product.

<p> $(\nabla v_\mu) v \gamma_\nu = \nabla v^2 - (\nabla v) v$ </p>
</details>


