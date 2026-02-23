Also known as the Poynting Theorem

We want to study the classical energy of the electromagnetic field $\mathbf{F}$.
However, classical field energy is not space-time rotation invariant.
We must therefore project onto a reference frame.
Because energy is concerned, it is natural to project onto the temporal component. We can use a sandwich product.

$$
\mathbf{F} \hat{\mathbf{t}} \mathbf{F} = \left(\mathbf{E}+\mathbf{B}\right) \hat{\mathbf{t}} \mathbf{F}
$$

Our strategy is then to use this quantity before applying the vector derivative using $\mathbf{\nabla}\mathbf{E}=\mathbf{j}$ from which an expression of form similar to $\mathbf{j}\mathbf{F}$ will be obtained. Then, knowing that the temporal component of $\mathbf{j}\mathbf{F}$ corresponds to the power, we will obtain a conservation law for the electromagnetic energy.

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

