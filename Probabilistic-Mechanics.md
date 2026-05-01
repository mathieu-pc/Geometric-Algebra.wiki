# Recommended Reading
- [[Rotation]]
- [[Fourier Transform]]

--------

Instead of only considering rigid bodies, we can consider the propagation of probability densities.

It may be tempting to directly write the probability as a scalar function $p(\mathbf{x})$. Consider the operation of taking the mean of a vector $\mathbf{u}$.

$$
\left\langle \mathbf{u} \right\rangle = \iiint \mathbf{u}(\mathbf{x}) p(\mathbf{x}) \mathrm{d} v
$$

Note that the integral is taken on the spatial dimensions only (thus $\mathbb{R}^3$) because the object must be somewhere at every time $t$ such that the spatial volume integral of $p(\mathbf{x})$ gives unity.

The way the mean is taken is eerily similar to how rotations are applied. For example, if we take a scalar, the application of $p(\mathbf{x})$ must give unity so that the scalar is retrieved. If the vector position $\mathbf{x}$ is taken, its mean is as though we take it in the referential of the probability. Thus, instead of writing the probability directly as a scalar function, we write it as $\psi$ and we compute the mean through the sandwich product as though $\psi$ were a rotation. This way, $\psi$ is an extension of rotation $R$ by a scalar function.

$$
\psi=p^{\frac{1}{2}}(\mathbf{x})R
$$

We can compute the mean of $\mathbf{u}$ through the sandwich product.

$$
\left\langle \mathbf{u}\right\rangle = \iiint \tilde{\psi}\mathbf{u}\psi \mathrm{d}v
$$

The sandwich product now uses the conjugate $\tilde{\psi}$. The conjugate inverses $R$.

$$
\tilde{\psi}=p^{\frac{1}{2}}(\mathbf{x})R^{-1}
$$

# Momentum Equation

Through the Fourier Transform, any $p^{\frac{1}{2}}(\mathbf{x})$ can be expressed as a sum of exponentials with argument orientation $i$ such that $i^2=-1$.

We can then consider a single exponential.

$$
\psi \sim \exp(i \mathbf{p} \cdot \mathbf{x} )
$$

Then, the gradient of $\psi$ is directly related to the momentum.

$$
\nabla\psi=i\mathbf{p}\psi
$$

# Velocity Equation

Let us take the referential frame of some probabilistic object. Its velocity is then computed by the rotation of $\hat{\mathbf{t}}$.

$$
-\hat{\mathbf{v}}=R\hat{\mathbf{t}}R^{-1}
$$

We multiply the probability function $\psi$ by $v$.

$$
-\hat{\mathbf{v}}\psi=R\hat{\mathbf{t}}R^{-1}p^{\frac{1}{2}}(\mathbf{x})R
$$


$$
-\hat{\mathbf{v}}\psi=p^{\frac{1}{2}}(\mathbf{x})R\hat{\mathbf{t}}
$$


$$
-\hat{\mathbf{v}}\psi=p^{\frac{1}{2}}(\mathbf{x})R\hat{\mathbf{t}}
$$


$$
-\hat{\mathbf{v}}\psi=\psi\hat{\mathbf{t}}
$$

# Dirac Equation

Now, we start from the momentum equation.

$$
-i\nabla \psi = \mathbf{p} \psi
$$

Now, recall that $\mathbf{p}=m\hat{\mathbf{v}}$.

$$
-i\nabla \psi = m\hat{\mathbf{v}} \psi
$$


$$
i\nabla \psi = m \psi \hat{\mathbf{t}}
$$

# Klein Gordon Equation

Starting from the Dirac Equation, we apply the operator $i\nabla$ a second time.

$$
i\nabla i\nabla \psi = i\nabla m \psi \hat{\mathbf{t}}
$$


$$
\nabla^2 \psi =  m (i\nabla\psi) \hat{\mathbf{t}}
$$

For the remaining $i\nabla$, we apply the Dirac equation identity a second time.

$$
\nabla^2 \psi =  m^2\psi \hat{\mathbf{t}}^2
$$
