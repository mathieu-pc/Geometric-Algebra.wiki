In [[Exponential of a Multivector]], the exponentiation of a multivector was introduced. This allows the expression of rotations through GA objects.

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
\mp
\hat{\mathbf{x}} \sinh \theta
$$

$$
\exp\left(-\hat{\mathbf{t}}\hat{\mathbf{x}} \frac{\theta}{2} \right)
\hat{\mathbf{x}}
\exp\left(+\hat{\mathbf{t}}\hat{\mathbf{x}} \frac{\theta}{2} \right)=
\hat{\mathbf{x}}
\cosh \theta
\mp
\hat{\mathbf{t}} \sinh \theta
$$

