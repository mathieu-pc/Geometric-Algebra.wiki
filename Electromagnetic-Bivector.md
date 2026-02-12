The charge has a continuity equation.

$$
\partial_t \rho + \vec{\nabla} \cdot \vec{\bf{j}}
$$

The charge $\rho$ and current $\vec{\bf{j}}$ are therefore integrated into a single four-vector.

$$
\mathbf{j}\= - \rho \hat{\mathbf{t}} + \vec{\mathbf{j}}
$$

# Electric Field
The classical electric field gives the electric force when applied to the static charge.

$$
\vec{\mathbf{f}}
\=
\rho
\vec{\mathbf{E}}
$$

However, as we have noted, the charge corresponds to the temporal component of a four-vector. Then, the complete writing of this equation is in fact:

$$
\mathbf{f}=
\mathbf{j}
\wedge
\left( \hat{\mathbf{t}}\vec{\mathbf{E}} \right)
$$

<details>
<summary> Derivation </summary>

<p>For $\mathbf{j}=-\rho \hat{\mathbf{t}}$ and $\vec{\mathbf{E}}=E\hat{\mathbf{x}}$:<p>
<p>$\mathbf{f}=\mathbf{j}\wedge\left( \hat{\mathbf{t}} \vec{\mathbf{E}} \right)$<p>
<p>$\mathbf{f}=\frac{\mathbf{j}\hat{\mathbf{t}}\vec{\mathbf{E}} - \hat{\mathbf{t}}\vec{\mathbf{E}}\mathbf{j}}{2}$<p>
<p>$\mathbf{f}=\frac{\mathbf{j}\hat{\mathbf{t}}\vec{\mathbf{E}} + \vec{\mathbf{E}}\hat{\mathbf{t}}\mathbf{j}}{2}$<p>
<p>${\mathbf{f}=\rho\ \vec{\mathbf{E}}}$<p>

</details>

We can thus write the Electric field as a bivector. 

$$
\mathbf{E}\equiv \hat{\mathbf{t}} \vec{\mathbf{E}}
$$

This is the "correct" writing of the electric field. It can be space-time rotated to obtain the correct boosted EMF. The other writing is a simplification and cannot be space-time rotated to obtain the boosted EMF.

In the force equation, we gain a temporal force term $p$ corresponding to the power density.

$$
\mathbf{f} \cdot \hat{\mathbf{t}} = p
$$

<details>
<summary> Derivation </summary>

<p>We can ignore the time component of $\mathbf{j}$ since it corresponds to the spatial force terms.
<p>For ${\mathbf{j}=\rho \vec{\mathbf{\beta}}}$ and $\vec{\mathbf{E}}$:<p>
<p>$\mathbf{f}=\mathbf{j}\wedge\left( \hat{\mathbf{t}} \vec{\mathbf{E}} \right)$<p>
<p>$\mathbf{f}= \rho\frac{\vec{\mathbf{\beta}}\hat{\mathbf{t}}\vec{\mathbf{E}} - \hat{\mathbf{t}}\vec{\mathbf{E}}\vec{\mathbf{\beta}}}{2}$<p>
<p>$\mathbf{f}=-\hat{\mathbf{t}} \frac{\vec{\mathbf{\beta}}\vec{\mathbf{E}}\rho + \rho\vec{\mathbf{E}}\vec{\mathbf{\beta}}}{2}$<p>
<p>${\mathbf{f}=-\hat{\mathbf{t}} \vec{\mathbf{f}}\cdot\vec{\mathbf{\beta}}}$<p>
The product of the force by the velocity is the power.
</details>

The temporal component of the force is the power. This result should be intuitive. Momentum is the conserved quantity that arises from spacial symmetry. Energy that from temporal symmetry. They naturally are the same quantity in four-vector notation.

The electric field bi-vector can then be understood as the space-time bi-vector which projects
* the temporal component of the four-charge into force,
* the spatial component of the four-charge into work.

Choosing either left or right multiplication of the field introduces another sign convention.

# Magnetic Field

In classical electromagnetism, the force $\vec{\mathbf{f}}$ of a magnetic field $\vec{\mathbf{j}}$ acting on a charge $\vec{\mathbf{j}}$ is given by the cross product of the charge by the field.

$$
\vec{\mathbf{f}} = \vec{\mathbf{j}} \times \vec{\mathbf{B}}
$$

However, this equation is incomplete. The cross product operation is ill defined and cannot be applied to a four-vector like the four charge. To generalize it, we can turn to the bivector expression of a cross product by a pseudo-vector using the bivector $\mathbf{B}$.

$$
\mathbf{f} = \mathbf{j} \wedge \mathbf{B}
$$