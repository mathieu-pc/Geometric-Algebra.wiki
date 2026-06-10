Also known as the Poynting Theorem.

We have the electromagnetic field and force equations.

$$
\nabla F = \mathbf{j}
$$ 

$$
\mathbf{j}\wedge\mathbf{F}=\partial_\tau \mathbf{p}
$$

It is then natural to ask if we could combine the two equations by devising some quantity $\mathbf{T}$, the stress-energy tensor, such that $\nabla\mathbf{T}=\partial_\tau \mathbf{p}$.

Unfortunately, this tensor is difficult to express in terms of GA. It can be taken according to the property $\hat{\mathbf{u}}T=-\mathbf{F} \hat{\mathbf{u}} \mathbf{F}/2$ where $\hat{\mathbf{u}}$ is some arbitrary unit vector. Then, while not knowing exactly what $T$ is, it can be used in computation. In fact, we have

$$
\nabla \mathbf{T} = \partial_\tau \mathbf{p}.
$$

<details><summary> Proof </summary>
$\nabla \mathbf{T} = - \frac{\mathbf{F}\nabla_R \mathbf{F} + \mathbf{F}\nabla_L \mathbf{F}}{2}$

Where $L$ and $R$ subscript indicate that $\nabla$ is applied either left or right.

$\mathbf{F} \nabla_L$ is the inversion of $\mathbf{j}$ ($\nabla \wedge \mathbf{F} = \mathbf{j}$, ergo an anti-symmetric product).

$\nabla \mathbf{T} = -\frac{\mathbf{F}\mathbf{j}-\mathbf{j}\mathbf{F}}{2}$

$\nabla \mathbf{T} = \mathbf{j}\wedge\mathbf{F}$

$\nabla \mathbf{T} = \partial_\tau \mathbf{p}$

</details>

It is clear that $T$ doesn't quite fit into GA. This is in stark contrast with Einstein notation where it can be properly computed.

$$
T^{\mu\nu}=F^{\mu\alpha}F^{\mu}_\alpha-\frac{1}{4} \eta^{\nu\mu} F_{\alpha\beta}F^{\alpha\beta}
$$

We can instead express it as the result of a new kind of product, the tensor product $\scriptscriptstyle\otimes$.

$$
\mathbf{T}=\mathbf{F}{\scriptscriptstyle\otimes} \mathbf{F}
$$

Along with the $\hat{\mathbf{x}}^2=\pm 1$ and order conventions, the struggle to express $\mathbf{T}$ is one of the most frustrating parts of GA I have encountered so far.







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

Notably, for $\hat{\mathbf{t}}$, this is expressed in terms of the $\mathbf{E}$ and $\mathbf{B}$ fields.

$$
-2\hat{\mathbf{t}}\mathbf{T} = \hat{\mathbf{t}}(-\mathbf{E}^2+\mathbf{B}^2+2\mathbf{B}\wedge\mathbf{E})
$$

We can then represent the gradient of the tensor in terms of the fields. Of particular interest is the temporal component of the gradient since it relates to the change of energy. Note that this equation is then not Lorentz invariant.

$$
-2\left\langle \nabla\mathbf{T} \right\rangle_t = \left\langle \hat{\mathbf{t}}\partial_t (-\mathbf{E}^2+\mathbf{B}^2+2\mathbf{B}\wedge\mathbf{E}) \right\rangle_t +\left\langle \mathbf{F}\vec{\nabla}\mathbf{F}\right\rangle_t
$$

Where we have separated the temporal derivative from the spatial derivatives $\vec{\nabla}$. We can discard $\mathbf{B}\wedge\mathbf{E}$ since its product with $\hat{\mathbf{t}}$ results in a spatial vector.

$$
-2\left\langle \nabla\mathbf{T} \right\rangle_t = \partial_t (-\mathbf{E}^2+\mathbf{B}^2)+
\left\langle \mathbf{F}\vec{\nabla}\mathbf{F}\right\rangle_t
$$

We can separate the spatial derivatives term into $\mathbf{E}$ and $\mathbf{B}$ terms.

$$
-2\left\langle \nabla\mathbf{T} \right\rangle_t = \partial_t (-\mathbf{E}^2+\mathbf{B}^2)+
\left\langle (\mathbf{E}+\mathbf{B})\vec{\nabla}(\mathbf{E}+\mathbf{B})\right\rangle_t
$$

We note that
- ${\mathbf{E}\vec{\nabla}\mathbf{E}}$ removes the temporal component and can be ignored.
- ${\mathbf{B}\vec{\nabla}\mathbf{B}}$ has no temporal terms and can be ignored.
Hence, only mixed terms survive.

$$
-2\left\langle \nabla\mathbf{T} \right\rangle_t = \partial_t (-\mathbf{E}^2+\mathbf{B}^2)+
\left\langle \mathbf{E}\vec{\nabla}\mathbf{B}+\mathbf{B}\vec{\nabla}\mathbf{E} \right\rangle_t
$$

Recall that in this case the derivative applied both left and right.

For the temporal orientation, ${\vec{\mathbf{E}}\vec{\nabla}\mathbf{B}}$ must be scalar. It follows that $\mathbf{E}$ and $\vec{\nabla}$ are not in the same spatial dimension. We can thus anti-commute $\vec{\nabla}$ twice about $\mathbf{E}$.

$$
-2\left\langle \nabla\mathbf{T} \right\rangle_t = \partial_t (-\mathbf{E}^2+\mathbf{B}^2)+
\left\langle \vec{\nabla}(\mathbf{E}\mathbf{B})+\mathbf{B}\vec{\nabla}\mathbf{E} \right\rangle_t
$$

Equally, for ${\mathbf{B}\vec{\nabla}\vec{\mathbf{E}}}$ to cancel, $\mathbf{B}$ and $\vec{\nabla}$ must share one spatial coordinate. Thus, we can anti-commute $\nabla$ once about $\mathbf{B}$.

$$
-2\left\langle \nabla\mathbf{T} \right\rangle_t = \partial_t (-\mathbf{E}^2+\mathbf{B}^2)+
\left\langle \vec{\nabla}(\mathbf{E}\mathbf{B})-\vec{\nabla}(\mathbf{B}\mathbf{E}) \right\rangle_t
$$

We now factorize.

$$
-2\left\langle \nabla\mathbf{T} \right\rangle_t = \partial_t (-\mathbf{E}^2+\mathbf{B}^2)+
\left\langle \vec{\nabla}(\mathbf{E}\mathbf{B}-\mathbf{B}\mathbf{E}) \right\rangle_t
$$

$$
-2\left\langle \nabla\mathbf{T} \right\rangle_t = \partial_t (-\mathbf{E}^2+\mathbf{B}^2)+
2\left\langle \vec{\nabla}(\mathbf{E}\wedge\mathbf{B}) \right\rangle_t
$$

Since the derivative applied to $\mathbf{E}\wedge\mathbf{B}$ (a bivector) must result in a scalar, it can be applied as an anti-symmetric product.

$$
-2\left\langle \nabla\mathbf{T} \right\rangle_t = \partial_t (-\mathbf{E}^2+\mathbf{B}^2)+
2 \vec{\nabla}\wedge(\vec{\mathbf{E}}\wedge\mathbf{B})
$$

Finally, using that the gradient of the tensor is the force, we have the Poynting theorem.

$$
\left\langle\mathbf{j}\wedge\mathbf{F}\right\rangle_t = \partial_t\frac{\mathbf{E}^2-\mathbf{B}^2}{2}-\vec{\nabla}\wedge(\vec{\mathbf{E}}\wedge\mathbf{B})
$$


