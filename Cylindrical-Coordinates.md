# Recommended Reading

- [[Foundations]]

------

# Derivation

Cylindrical coordinates can be derived from the Cartesian coordinates by first constructing a unit vector $\hat{\mathbf{s}}$ as the radial distance in the $\hat{\mathbf{x}}\hat{\mathbf{y}}$ plane.

$$
\hat{\mathbf{s}} \equiv \frac{\vec{\mathbf{x}}+\vec{\mathbf{y}}}{\sqrt{\left(\vec{\mathbf{x}}+\vec{\mathbf{y}}\right)^2}}
$$

Note that definitionally $\hat{\mathbf{s}}\perp \hat{\mathbf{z}}$. To complete the set of 3D coordinates, we need third unit vector $\hat{\phi}$. This vector will orthogonal to $\hat{\mathbf{s}}$ in the $\hat{\mathbf{x}}\hat{\mathbf{y}}$ plane. Thus, it is sufficient to rotate $\hat{\mathbf{s}}$ by $\hat{\mathbf{x}}\hat{\mathbf{y}}$.

$$
\hat{\phi} = \hat{\mathbf{s}} \mathbf{x}\mathbf{y}
$$


$$
\hat{\phi} = \frac{x\hat{\mathbf{y}}-y\hat{\mathbf{x}}}{\sqrt{\left(\vec{\mathbf{x}}+\vec{\mathbf{y}}\right)^2}}
$$

With this, $\hat{\mathbf{s}},\hat{\phi},\hat{\mathbf{z}}$ form an orthogonal coordinate system. Additionally, $\hat{\mathbf{s}}\hat{\phi}\hat{\mathbf{z}}=\hat{\mathbf{x}}\hat{\mathbf{y}}\hat{\mathbf{z}}$.