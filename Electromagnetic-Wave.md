### Recommended reading
- [[Electromagnetic Field]]
- [[Exponential of a Multivector]]
---

The electromagnetic field is defined as having a source $\mathbf{j}$.

$$
\nabla \mathbf{F} = \mathbf{j}
$$

Where the medium of the field is constant, $\mathbf{j}$ is constant. Taking the second order derivative gives the wave equation.

$$
\nabla\mathbf{j}=0 \rightarrow\quad\quad\quad\quad\quad\quad
$$
$$
\nabla^2 \mathbf{F} = 0
$$

This is a series of exponential differential equations. It can be solved by assuming a separable solution dependent on the spacetime position $\mathbf{r}$.

$$
\mathrm{ansatz} \quad\quad \mathbf{F}=\mathbf{F}_0 \exp\left( \mathbf{a}\left(\mathbf{k­}\cdot\mathbf{r}\right)\right)
$$

Since $\mathbf{a}\mathbf{F}_0$ and $\mathbf{F}_0$ both need to be bivectors, $\mathbf{a}$ must be of even rank; a scalar (rank 0), a bivector (rank 2) or a pseudo-scalar (rank 4). Inserting the exponential solution into the wave equation gives a constraint on the wave vector $\mathbf{k­}$.

$$
\mathbf{a}^2 \mathbf{k}^2 = 0
$$

$\mathbf{a}$ must be of an orientation $\hat{\mathbf{a}}^2=\pm1$ to satisfy the exponential properties. Consequently, $\mathbf{k}^2=0$ is forced.

In the absence of medium, $\mathbf{j}=0$ and the gradient of the field is null.

$$
\nabla \mathbf{F} = 0
$$

Inserting the wave solution int his yields another constraint.

$$
\mathbf{F}\mathbf{k}\mathbf{a} = 0
$$

Since we already have $\mathbf{k}^2=0$, we can expect $\mathbf{F}$ to have a $\mathbf{k}$ component. Since it is a bivector, it must be accompanied by a unit vector orthogonal to the temporal and spatial components of $\mathbf{k}$.


# Scalar Solutions

We can first consider the ensemble of solutions where $\mathbf{a}$ is a scalar ($a=\pm1$). This leads to an exponential growing either in space or time. This violates the other field equations and thus scalar solutions can be discarded.

# Pseudo-Scalar Solutions

We can consider solutions with $\mathbf{a}=\hat{\mathbf{t}}\hat{\mathbf{x}}\hat{\mathbf{y}}\hat{\mathbf{z}}$.
The pseudo scalar has $\mathbf{a}^2=-1$.

$$
\mathbf{F}=\mathbf{F}_0 \cos\left(\mathbf{k­}\cdot\mathbf{x}\right)+\mathbf{F}_0\mathbf{a}\sin\left(\mathbf{k­}\cdot\mathbf{r}\right)
$$

Using the vacuum field condition, we can constrain $\mathbf{F}_0$.

$$
\mathbf{F}_0 \mathbf{k}=0
$$

We can set our reference frame such that the spatial orientation of $\mathbf{k}$ is $\hat{\mathbf{z}}$.

$$
\mathbf{F}_0 k\left(\pm\hat{\mathbf{t}}+\hat{\mathbf{z}}\right)=0
$$

- $\mathbf{F}_0$ can't admit $\hat{\mathbf{t}}\hat{\mathbf{z}}$ solutions because no other bivector can generate $\hat{\mathbf{t}}$ vectors when multiplied by $\mathbf{k}$.
- $\mathbf{F}_0$ can't admit $\hat{\mathbf{x}}\hat{\mathbf{y}}$ solutions because no other bivector can generate $\hat{\mathbf{x}}\hat{\mathbf{y}}\hat{\mathbf{z}}$ tri-vectors when multiplied by $\mathbf{k}$.
- $\hat{\mathbf{t}}\hat{\mathbf{x}}$ multiplied to $\mathbf{k}$ generates $\hat{\mathbf{x}}$ and $\hat{\mathbf{t}}\hat{\mathbf{x}}\hat{\mathbf{z}}$ vectors, necessitating a $\hat{\mathbf{x}}\hat{\mathbf{z}}$ component to generate the same multi-vectors.
- Likewise for $\hat{\mathbf{t}}\hat{\mathbf{y}}$ and $\hat{\mathbf{y}}\hat{\mathbf{z}}$.

For example, if we take $\mathbf{k}=k\left(\hat{\mathbf{t}}+\hat{\mathbf{z}}\right)$ and an initial field with a $\hat{\mathbf{t}}\hat{\mathbf{x}}$, it must have an equal $-\hat{\mathbf{x}}\hat{\mathbf{z}}$ component.

We can input an initial $\mathbf{F}_0 = \left(\hat{\mathbf{t}}\hat{\mathbf{x}}-\hat{\mathbf{x}}\hat{\mathbf{z}}\right) F_0$.

$$
\mathbf{F}=\left(\hat{\mathbf{t}}\hat{\mathbf{x}}-\hat{\mathbf{x}}\hat{\mathbf{z}}\right) F_0 \cos\left(\mathbf{k­}\cdot\mathbf{r}\right)+\left(\hat{\mathbf{t}}\hat{\mathbf{x}}-\hat{\mathbf{x}}\hat{\mathbf{z}}\right) F_0\hat{\mathbf{t}}\hat{\mathbf{x}}\hat{\mathbf{y}}\hat{\mathbf{z}}\sin\left(\mathbf{k­}\cdot\mathbf{r}\right)
$$

$$
\mathbf{F}=\left(\hat{\mathbf{t}}\hat{\mathbf{x}}-\hat{\mathbf{x}}\hat{\mathbf{z}}\right) F_0 \cos\left(\mathbf{k­}\cdot\mathbf{r}\right)
+
F_0\left(\hat{\mathbf{y}}\hat{\mathbf{z}}-\hat{\mathbf{t}}\hat{\mathbf{y}}\right)\sin\left(\mathbf{k­}\cdot\mathbf{r}\right)
$$

This wave can be written as the combination of an electric and magnetic helical wave.

$$
\mathbf{F}=
F_0
\left(
\hat{\mathbf{t}}+
\hat{\mathbf{z}}
\right)
\left(
\hat{\mathbf{x}}
\cos\left(\mathbf{k}\cdot\mathbf{r}\right)-
\hat{\mathbf{y}}
\sin\left(\mathbf{k}\cdot\mathbf{r}\right)
\right)
$$

This finally simplifies.

$$
\mathbf{F}=
A
\mathbf{k}
\hat{\mathbf{x}}
\exp\left(-\hat{\mathbf{x}}\hat{\mathbf{y}} \mathbf{k} \cdot \mathbf{r}\right)
$$

Where $A$ is some scalar constant re-normalizing $F_0$.

To recap: here, $\hat{\mathbf{x}}\hat{\mathbf{y}}$ is the plane completely orthogonal to the propagation of the light. $\mathbf{F}$ is in the direction of its propagation $\mathbf{k}$ times the helix $\hat{\mathbf{x}}\exp\left(-\hat{\mathbf{x}}\hat{\mathbf{y}} \mathbf{k} \cdot \mathbf{x}\right)$.

# Bivector Solutions

In the pseudo-scalar solution section, we have derived how the pseudo-scalar gives a bivector solution. Inserting a bivector will simply lead to the same solution.

# Plane Wave Solutions

We have derived a helical solution to the electromagnetic wave equation.

$$
\mathbf{F}=
A
\mathbf{k}
\hat{\mathbf{x}}
\exp\left(-\hat{\mathbf{x}}\hat{\mathbf{y}} \mathbf{k} \cdot \mathbf{r}\right)
$$

The wave's secondary orientation oscillates from $\hat{\mathbf{x}}$ to $\hat{\mathbf{y}}$. This is the plane normal to its propagation direction. We can construct a wave whose secondary orientation does not change by superposition of two solutions with opposite helicity to construct a cosine.

$$
\mathbf{F}=
A
\mathbf{k}
\hat{\mathbf{x}}
\frac{\exp\left(-\hat{\mathbf{x}}\hat{\mathbf{y}} \mathbf{k} \cdot \mathbf{r}\right)
+
\exp\left(+\hat{\mathbf{x}}\hat{\mathbf{y}} \mathbf{k} \cdot \mathbf{r}\right)
}{2}
$$

Then, the sine components of each exponential, being anti-symmetric, cancel whereas the cosine components, being symmetric, interfere constructively. In fact, this is just a statement of the cosine definition when defined from the sum of exponentials.

$$
\mathbf{F}=
A
\mathbf{k}
\hat{\mathbf{x}}
\cos\left(\mathbf{k} \cdot \mathbf{r}\right)
$$


# Space-time Rotations

We can consider what happens a wave bivector is space-time rotated (boosted). This is the Doppler Shift.

For a propagation vector $\mathbf{k}$, its rotated vector $\mathbf{k}'$ satisfy the wave equation conditions.

<details>
<summary> Derivation </summary>

<p>$R(\mathbf{k}^2)=R(\mathbf{k})R(\mathbf{k})$</p>

<p>$R(\mathbf{k}^2)=\mathbf{k}'^2$</p>

<p>$0=\mathbf{k}'^2$</p>

</details>

## Co-aligned

We consider a wave with orientation $\mathbf{k}=\hat{\mathbf{t}}+\hat{\mathbf{z}}$ and a rotation $\hat{\mathbf{t}}\hat{\mathbf{z}}$ with $\mathbf{k'}=R(\mathbf{k})$.

$$
\mathbf{k}' = \mathbf{k} \left(\cosh \theta - \sinh \theta \right)
$$

Using the [[Angle Equivalence|Rotation#angle-quantity-equivalence]], this can be expressed in the standard form of the Doppler Shift.

$$
\mathbf{k}' = \mathbf{k} \sqrt{\frac{1-\beta}{1+\beta}}
$$
