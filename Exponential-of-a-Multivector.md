The exponential of some vector $\mathbf{v}$ is evaluated using its tailor series.

$$
\exp(\mathbf{v}) = \sum_{n = 0} ^{+\infty} \frac{\mathbf{v} ^n}{n!}  
$$

This can be expressed in terms of the vector's amplitude $v$ and its orientation $\hat{\mathbf{v}}$ (note that the orientation can be a multivector of unit vectors) such that $\mathbf{v}=v\hat{\mathbf{v}}$.

$$
\exp(\mathbf{v}) = \sum_{n = 0} ^{+\infty} \frac{v^n \hat{\mathbf{v}}^n}{n!}
$$

The series can then be simplified by noting that even $n$ terms are scalar while odd terms are in the $\hat{\mathbf{v}}$ direction.

$$
\exp(\mathbf{v}) = \sum_{n = 0} ^{+\infty} \frac{v^{2n} \left(\hat{\mathbf{v}}^2\right)^{n}}{2n!} + \sum_{n = 0} ^{+\infty} \frac{v^{2n+1} \left(\hat{\mathbf{v}}^2\right)^{n}}{\left(2n+1\right)!}\hat{\mathbf{v}}
$$

There are two cases.
- $\hat{\mathbf{v}}^2=-1$ gives Euclidean geometry rotations on the $\hat{\mathbf{v}}$ plane.

$$
\exp(\theta\hat{\mathbf{v}}) = \cos (\theta) + \hat{\mathbf{v}} \sin (\theta)
$$

- $\hat{\mathbf{v}}^2=1$ gives hyperbolic geometry rotations on the $\hat{\mathbf{v}}$ plane.

$$
\exp(\theta\hat{\mathbf{v}}) = \cosh (\theta) + \hat{\mathbf{v}} \sinh (\theta)
$$

This is easily derived by looking at the series representations of the sine, cosine and their hyperbolic counterparts.

# Differential Equations
Differential equations with the form

$$
\dot{\mathbf{x}}=\mathbf{x} \mathbf{k}
$$

can easily be solved using the exponential solution ansatz.

$$
\mathbf{x}=\mathbf{x}_0 \exp\left(\mathbf{k} t\right)
$$

Note that the exponential's product with its argument coefficient is symmetric.

$$
\mathbf{k} \exp\left(\mathbf{k}t\right) = \exp\left(\mathbf{k}t\right)\mathbf{k}
$$

