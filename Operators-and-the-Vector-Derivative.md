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