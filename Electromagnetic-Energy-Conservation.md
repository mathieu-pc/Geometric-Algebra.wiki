Also known as the Poynting Theorem.

We have the equations $\nabla F = J$ and $FJ-JF=\partial_\tau p$.

It is then natural to ask ourselves if we could write a quantity $T$, the stress-energy tensor, such that $\nabla\times T=\partial_\tau p$ where $\times$ denotes some multiplicative operation.



Let us consider 

$$
\mathbf{F} \hat{\mathbf{u}} \mathbf{F}
$$

where $\hat{\mathbf{u}}$ is some arbitrary unit vector.

We can split $\mathbf{F}=\mathbf{U}+\mathbf{V}$ with $\mathbf{U}$ regrouping the planes composed by $\hat{\mathbf{u}}$ and orthogonal unit vectors.

$$
\mathbf{F} \hat{\mathbf{u}} \mathbf{F} =(\mathbf{U}+\mathbf{V})\hat{\mathbf{u}}(\mathbf{U}+\mathbf{V})
$$

On $\hat{V}$, $\hat{\mathbf{u}}$ anti-commutes twice. On $\hat{U}$, $\hat{\mathbf{u}}$ anti-commutes once and commutes once.

$$
\mathbf{F} \hat{\mathbf{u}} \mathbf{F} =\hat{\mathbf{u}}(-\mathbf{U}+\mathbf{V})(\mathbf{U}+\mathbf{V})
$$

We now apply the product.

$$
\mathbf{F} \hat{\mathbf{u}} \mathbf{F} =\hat{\mathbf{u}}(-\mathbf{U}^2+\mathbf{V}^2-\mathbf{U}\mathbf{V}+\mathbf{V}\mathbf{U})
$$

The mixed products correspond to an anti-symmetric product.

$$
\mathbf{F} \hat{\mathbf{u}} \mathbf{F} =\hat{\mathbf{u}}(-\mathbf{U}^2+\mathbf{V}^2+2\mathbf{V}\wedge\mathbf{U})
$$

Note that 
- $\mathbf{U}^2$ is scalar.
  * Consider that there is a reference frame in which $\mathbf{U}$ can be expressed as purely in the $\mathbf{\hat{u}}\mathbf{\hat{v}}$ plane where $\mathbf{\hat{u}}\perp\mathbf{\hat{v}}$.
- $\mathbf{V}^2$ is scalar if the number of dimensions is $<4$ (including the dimension $\mathbf{\hat{u}}$ in which $\mathbf{V}$ has no terms).
  * Same plane products are scalar.
  * Products that share a single direction are anti-symmetric and cancel given the square.
  * Products sharing no direction would contribute, but are excluded by the number of dimensions.
- $\mathbf{V}\wedge\mathbf{U}$ is a bivector that has $\mathbf{\hat{u}}$ for one direction.

This construction is generally called a stress-energy tensor $T$.

$$
T(\mathbf{\hat{u}})=\mathbf{F} \hat{\mathbf{u}} \mathbf{F}
$$

Particularly interesting is the temporal orientation of the stress-energy tensor as it separates the electric and magnetic fields.

$$
T(\mathbf{\hat{t}}) = \hat{\mathbf{t}}(-\mathbf{E}^2+\mathbf{B}^2+2\mathbf{E}\wedge\mathbf{B})
$$


The temporal unit vector is commutes freely with spacial bivectors such as $\mathbf{B}$. Meanwhile, we can express $\mathbf{E}$ as $\hat{\mathbf{t}}\vec{\mathbf{E}}$ to make the sequence of product and commutation easier.

$$
\mathbf{F} \hat{\mathbf{t}} \mathbf{F} = \left(\hat{\mathbf{t}}\vec{\mathbf{E}}\hat{\mathbf{t}}+\hat{\mathbf{t}}\mathbf{B}\right) \mathbf{F}
$$
$$
\mathbf{F} \hat{\mathbf{t}} \mathbf{F} = \left(-\hat{\mathbf{t}}^2\vec{\mathbf{E}}+\hat{\mathbf{t}}\mathbf{B}\right) \mathbf{F}
$$

We then expand the remaining right-hand $\mathbf{F}$.

$$
\mathbf{F} \hat{\mathbf{t}} \mathbf{F} = \left(-\hat{\mathbf{t}}^2\vec{\mathbf{E}}+\hat{\mathbf{t}}\mathbf{B}\right) \left( \hat{\mathbf{t}}\vec{\mathbf{E}}+\mathbf{B}\right)
$$

The product can now be applied.

$$
\mathbf{F} \hat{\mathbf{t}} \mathbf{F} = -\hat{\mathbf{t}} \left( \vec{\mathbf{E}}^2+\vec{\mathbf{B}}^2 \right)
+\hat{\mathbf{t}}^2 \mathbf{B}\wedge\vec{\mathbf{E}}
$$

The first component is temporal, the second is a spatial vector.

We now apply the vector derivative.

$$
\nabla \left( \mathbf{F} \hat{\mathbf{t}} \mathbf{F} \right) = 
\nabla
\left(
-\hat{\mathbf{t}} \left( \vec{\mathbf{E}}^2+\vec{\mathbf{B}}^2 \right)
+2\hat{\mathbf{t}}^2 \mathbf{B}\wedge\vec{\mathbf{E}}
\right)
$$

Recall that $\nabla \mathbf{F}=\mathbf{j}$.

$$
2\mathbf{j} \hat{\mathbf{t}} \mathbf{F} = 
\nabla
\left(
-\hat{\mathbf{t}} \left( \vec{\mathbf{E}}^2+\vec{\mathbf{B}}^2 \right)
+2\hat{\mathbf{t}}^2 \mathbf{B}\wedge\vec{\mathbf{E}}
\right)
$$

Recall that the temporal component of $\mathbf{j}\mathbf{F}$ is the power. It follows that if we take the scalar component of $\mathbf{j}\hat{\mathbf{t}}\mathbf{F}$, we will get the same power.

To note that we take the scalar component, we use the brackets order 0 indicating we take the 0-th order component of the quantity circled by the brackets.

$$
2\left\langle \mathbf{j} \hat{\mathbf{t}} \mathbf{F} \right\rangle_0 =
\left\langle 
\nabla
\left(
-\hat{\mathbf{t}} \left( \vec{\mathbf{E}}^2+\vec{\mathbf{B}}^2 \right)
+2\hat{\mathbf{t}}^2 \mathbf{B}\wedge\vec{\mathbf{E}}
\right)
\right\rangle_0
$$

The temporal component of $\mathbf{j}$ can't contribute scalar values since it cancels with the unit vector giving dimension $\mathbf{F}$. We can thus treat $\mathbf{j}$ as a spacial vector and anti-commute it with $\hat{\mathbf{t}}$.

$$
2\left\langle -\hat{\mathbf{t}} \mathbf{j} \mathbf{F} \right\rangle_0 =
\left\langle 
\nabla
\left(
-\hat{\mathbf{t}} \left( \vec{\mathbf{E}}^2+\vec{\mathbf{B}}^2 \right)
+2\hat{\mathbf{t}}^2 \mathbf{B}\wedge\vec{\mathbf{E}}
\right)
\right\rangle_0
$$

On the right side, the temporal component only gives a scalar with the time derivative. The spacial component only with the symmetric product with the derivative.

$$
2\left\langle -\hat{\mathbf{t}} \mathbf{j} \mathbf{F} \right\rangle_0 =
-\hat{\mathbf{t}}^2 \partial_t \left( \left|\mathbf{E}^2\right|+\left|\mathbf{B}^2\right| \right)
-2\hat{\mathbf{t}}^2 \nabla \cdot \vec{\mathbf{E}} \wedge \mathbf{B}
$$


$$
2\rho\vec{\mathbf{\beta}} \vec{\mathbf{E}} =
\partial_t \left( \left|\mathbf{E}^2\right|+\left|\mathbf{B}^2\right| \right)
+2\nabla \cdot \left(\vec{\mathbf{E}} \wedge \mathbf{B}\right)
$$

Of course, the geometric algebra statement is also sufficient.

$$
2\mathbf{j}\hat{\mathbf{t}}\mathbf{F} =
\mathbf{\nabla}\left(\mathbf{F}\hat{\mathbf{t}}\mathbf{F}\right)
$$

