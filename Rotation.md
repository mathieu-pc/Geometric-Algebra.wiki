In [[Exponential of a Multivector]], the exponentiation of a multivector was introduced. This allows the expression of rotations through GA objects.

Let $\mathbf{u}$ be a vector in the $\hat{\mathbf{x}}\hat{\mathbf{y}}$ plane.

$$
\mathbf{\hat{u}} =
u_x \mathbf{\hat{x}} + u_y \mathbf{\hat{y}},
\quad \mathrm{For\ any\ combination\ of\ }u_x\mathrm{\ and\ }u_y.
$$

Then, $\mathbf{\hat{u}} \hat{\mathbf{x}}\hat{\mathbf{y}}$ is orthogonal to $\mathbf{u}$.

<details>
<summary> Proof </summary>

<p> $\mathbf{u}\hat{\mathbf{x}}\hat{\mathbf{y}}\mathbf{u}=\left(u_x \mathbf{\hat{x}} + u_y \mathbf{\hat{y}}\right)\hat{\mathbf{x}}\hat{\mathbf{y}}\left(u_x \mathbf{\hat{x}} + u_y \mathbf{\hat{y}}\right)$ </p>


<p> $\mathbf{u}\hat{\mathbf{x}}\hat{\mathbf{y}}\mathbf{u}=\left(u_x \mathbf{\hat{y}} - u_y \mathbf{\hat{x}}\right)\left(u_x \mathbf{\hat{x}} + u_y \mathbf{\hat{y}}\right)$ </p>

<p> $\mathbf{u}\hat{\mathbf{x}}\hat{\mathbf{y}}\mathbf{u}=-u_x^2 \mathbf{\hat{x}}\mathbf{\hat{y}} - u_y^2 \mathbf{\hat{x}}\mathbf{\hat{y}}+ u_x u_y - u_y u_x$ </p>

<p> $\mathbf{u}\hat{\mathbf{x}}\hat{\mathbf{y}}\mathbf{u}=-u_x^2 \mathbf{\hat{x}}\mathbf{\hat{y}} - u_y^2 \mathbf{\hat{x}}\mathbf{\hat{y}}$ </p>

Since the product is entirely a bivector, it is orthogonal.

</details>

Rotation is the transformation which preserves the magnitude of $\mathbf{u}$ while gradually changing its orientation. An infinitesimal rotation can then be expressed linearly as the rate of change of $\mathbf{u}$ over $\theta$ being the orthogonal vector $\mathbf{u}\hat{\mathbf{x}}\hat{\mathbf{y}}$.

$$
\mathbf{u}' = \mathbf{u}\hat{\mathbf{x}}\hat{\mathbf{y}}
$$

This is a linear first order differential equation. Its solution is the exponential.

$$
\mathbf{u}(\theta) = 
\mathbf{u}_0 \exp \left( \hat{\mathbf{x}}\hat{\mathbf{y}} \theta \right)
$$


In Euclidean geometry, using the metric $M=I$, the ensemble of unit vectors $\hat{\mathbf{u}}$ in the $\hat{\mathbf{x}}\hat{\mathbf{y}}$ plane can be described through a cosine component and an orthogonal sine component by introducing a $\theta$ parameter and maintaining $\hat{\mathbf{u}}^2=1$.

$$
\hat{\mathbf{u}} = \hat{\mathbf{x}} \cos \theta + \hat{\mathbf{y}} \sin \theta
$$

This expression can be written under a more compact form using the exponential of a multivector.

$$
\hat{\mathbf{u}} = \hat{\mathbf{x}} \exp\left(\hat{\mathbf{x}}\hat{\mathbf{y}} \theta \right)
$$

While multiplication by $\exp\left(\hat{\mathbf{x}}\hat{\mathbf{y}} \theta \right)$ suffices to rotate an object occupying the $\hat{\mathbf{x}}\hat{\mathbf{y}}$ plane, applying this directly to a component in an orthogonal $\hat{\mathbf{z}}$ direction will scale that component by $\cos \theta$ and introduce an equally unwanted $\hat{\mathbf{x}}\hat{\mathbf{y}}\hat{\mathbf{z}} \sin \theta$ component.

Instead, a rotation $R$ of an arbitrary GA object $\mathbf{v}$ can be written in terms of both a clockwise $-\hat{\mathbf{x}}\hat{\mathbf{y}} \theta/2$ and counter-clockwise $\hat{\mathbf{x}}\hat{\mathbf{y}} \theta/2$ rotation.

$$
R\left(\mathbf{v}\right\) =
\exp\left(-\hat{\mathbf{x}}\hat{\mathbf{y}} \frac{\theta}{2} \right)\mathbf{v} \exp\left(\hat{\mathbf{x}}\hat{\mathbf{y}} \frac{\theta}{2} \right)
$$

Multivectors of even order (scalars and bivectors in this instance) are free to shift on orthogonal components through an even number of anti-commutations. This cancels the $-\theta/2$ rotation against the $\theta/2$ rotation for these components. Meanwhile, odd order co-planar components (vectors)  will cause the $-\theta/2$ to be flipped positive, promoting the rotation to a complete $\theta$. The bivector $\hat{\mathbf{x}}\hat{\mathbf{y}}$ is not rotated on its own plane.

# Spacetime Rotations #

We can extent rotations to spacetime bivectors (ex: $\hat{\mathbf{t}}\hat{\mathbf{x}}$). While the rotation on a purely spatial bivector can be easily interpreted as a reference frame rotation, the spacetime rotation of the reference frame is less evident in its interpretation.

We have the following rotations:

$$
\exp\left(-\hat{\mathbf{t}}\hat{\mathbf{x}} \frac{\theta}{2} \right)
\hat{\mathbf{t}}
\exp\left(+\hat{\mathbf{t}}\hat{\mathbf{x}} \frac{\theta}{2} \right)=
\hat{\mathbf{t}}
\cosh \theta
\-
\hat{\mathbf{x}} \sinh \theta
$$

$$
\exp\left(-\hat{\mathbf{t}}\hat{\mathbf{x}} \frac{\theta}{2} \right)
\hat{\mathbf{x}}
\exp\left(+\hat{\mathbf{t}}\hat{\mathbf{x}} \frac{\theta}{2} \right)=
\hat{\mathbf{x}}
\cosh \theta
\-
\hat{\mathbf{t}} \sinh \theta
$$


# Rotation Properties

## Invariance

Let $X$, $Y$ be two geometric objects. Then, $R\left(X\right)R\left(Y\right)=R\left(XY\right)$.

<details> <summary> Proof </summary>
Let $\hat{p}$ be the plane of the rotation.
<p>$R\left(XY\right) = \exp(-\hat{p} \frac{\theta}{2}) XY \exp(\hat{p} \frac{\theta}{2})$</p>
Using $\exp(\hat{p} \frac{\theta}{2})\exp(-\hat{p} \frac{\theta}{2}) = 1$, we can insert the missing exponentials to complete the rotations of $X$ and $Y$ individually.
<p>$R\left(XY\right) = \exp(-\hat{p} \frac{\theta}{2}) X \exp(\hat{p} \frac{\theta}{2})\exp(-\hat{p} \frac{\theta}{2}) Y \exp(\hat{p} \frac{\theta}{2})$</p>
<p>$R\left(XY\right) = R\left(X\right)R\left(Y\right)$</p>
</details>

The same follows for symmetric and anti-symmetric products as they can be expressed as geometric products.

Consequently, geometric algebra equations are all rotation invariant (Lorentz invariant). So long as the involved quantities are actual physical quantities and not projections or other distortions, a geometric algebra equation will be true in all reference frames obtained from rotations or translations. For example, $\vec{\mathbf{E}}$ is actually $\mathbf{E}\hat{\mathbf{t}}$. Therefore, when rotating $\vec{\mathbf{E}}$, you aren't obtaining the rotation of the electric field but of the $\mathbf{E}\hat{\mathbf{t}}$ quantity.

This makes the geometric algebra writing of equations that aren't Lorentz invariant tricky.

## Angle Quantity Equivalence

If $\mathbf{q}$ is some conserved quantity, then there is an equivalence between the spatial component of $\mathbf{q}$ in the direction of its space-time rotation and the angle of the space-time rotation $\theta$. Let us define the spatial part of $\mathbf{q}$, $\vec{\mathbf{q}}$, as the product of some spatial vector $\vec{\mathbf{u}}$ with its temporal component $q_t$.

$$
\vec{\mathbf{q}} = q_t \vec{\mathbf{u}}
$$

Then, if $\mathbf{q}$ is purely in the time $\hat{\mathbf{t}}$ direction such that $\mathbf{q}=q_t\hat{\mathbf{t}}$ then its space-time rotation will give a spatial component.

$$
R\left( \mathbf{q}  \right) = q_t\hat{\mathbf{t}}
\cosh \theta
\-
q_t\hat{\mathbf{x}} \sinh \theta
$$

Of course, $q_t$ is also modified. We can account for this by assigning $q_t'$ as the temporal component of $\mathbf{q}$ after rotation.

$$
R\left( \mathbf{q}  \right) = q_t'\hat{\mathbf{t}}
\-
q_t' \hat{\mathbf{x}} \tanh \theta
$$

Then, for $u_x'$ the $\hat{\mathbf{x}}$ component of $\vec{\mathbf{u}}$ after rotation, we have $u_x' = \tanh \theta$. This quantity can thus be made to be equivalent to the angle of the rotation. The quantity most commonly associated to the space-time rotation angle is the velocity.

$$
\theta = \mathrm{arctanh} \beta
$$

This may now seem not so unique to velocity. However, if we assert that $\mathbf{q}$ is a conserved quantity, then $\vec{\mathbf{u}}$ is forcefully the velocity of its flow and then $\theta$ is always related to a velocity. For $\theta$ to avoid being related to a velocity, one would thus need to refer to a four-vector that is not conserved.

Note that if we insert this velocity equivalence into the hyperbolic cosine, we recover the Lorentz factor.

$$
\cosh \mathrm{arctanh} \beta = \frac{1}{\sqrt{1-\beta^2}}
$$