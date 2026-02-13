The charge has a continuity equation.

$$
\partial_t \rho + \vec{\nabla} \cdot \vec{\bf{j}}=0
$$

$$
\vec{\bf{j}}\={\rho\vec{\beta}},\quad \vec{\beta} = \vec{\mathbf{v}} / c
$$




This continuity equation describes how for a given position the increase of charge density $\rho$ is given by the difference of flow $\vec{\bf{j}}$ into this position.


The charge $\rho$ and current $\vec{\bf{j}}$ are therefore regrouped into a single four-vector by assigning $\rho$ to the temporal component.

$$
\mathbf{j}\= - \rho \hat{\mathbf{t}} + \vec{\mathbf{j}}
$$

The negative sign arises from $\hat{\mathbf{t}}^2=-\hat{\mathbf{x}}$. We can then write the charge continuity equation in its complete form.

$$
\nabla \cdot \mathbf{j} =0
$$


# Electric Field
The classical electric field gives the electric force when applied to the static charge.

$$
\vec{\mathbf{f}}
\=
\rho
\vec{\mathbf{E}}
$$

However, as we have noted, the charge corresponds to the temporal component of a four-vector. The electric force equation can be written in terms of the four-charge by introducing a time component to the electric field, converting the electric field into a bivector.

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
<p>Note $\hat{\mathbf{t}}\perp\vec{\mathbf{E}}$.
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

The temporal component of the force is the power. This result should be intuitive. Momentum is the conserved quantity that arises from spacial symmetry. Energy that from temporal symmetry. See Noether's Theorem. The momentum and energy naturally are the same quantity in four-vector notation. Since the spacial component of force describes the rate of change of momentum, its time component describes the rate of change of energy.

The electric field bi-vector can then be understood as the space-time bi-vector which projects
* the temporal component of the four-charge into force,
* the spatial component of the four-charge into work.

Choosing either left or right multiplication of the field introduces another sign convention.

Note that the bivector $\mathbf{E}$ is a space-time bivector. It regroups all the space-time orientations a bivector can have.

# Magnetic Field

In classical electromagnetism, the force $\vec{\mathbf{f}}$ of a magnetic field $\vec{\mathbf{j}}$ acting on a charge $\vec{\mathbf{j}}$ is given by the cross product of the charge by the field.

$$
\vec{\mathbf{f}} = \vec{\mathbf{j}} \times \vec{\mathbf{B}}
$$

However, this equation is incomplete. The cross product operation is ill defined and cannot be applied to a four-vector like the four charge.

We can note that the cross product is anti-symmetric and projects $\vec{\mathbf{j}}$ to its orthogonal direction on the plane normal to $\vec{\mathbf{B}}$. This corresponds to a bivector multiplication. For example:

$$
\hat{\mathbf{x}} \times \hat{\mathbf{z}} = \hat{\mathbf{x}} \left(-\hat{\mathbf{x}}\hat{\mathbf{y}} \right)
$$

From this, we can construct the equivalence between the pseudo-vector $\vec{\mathbf{B}}$ and its Bivector $\mathbf{B}$.

$$
\mathbf{B}=- \hat{\mathbf{x}}\hat{\mathbf{y}}\hat{\mathbf{z}} \vec{\mathbf{B}}
$$

The anti-symmetric property of the cross product is maintained by use of the anti-symmetric product operator.

$$
\mathbf{f} = \mathbf{j} \wedge \mathbf{B}
$$

Note that the bivector $\mathbf{B}$ is a spacial bivector. It regroups all the space-space orientations a bivector can have.

# Electromagnetic Field

In classical electromagnetism, the electromagnetic force, sometimes referred to as the Lorentz force, is written by regrouping the electric and magnetic forces together.

$$
\vec{\mathbf{f}} = \rho\left(­\vec{\mathbf{E}}+ \vec{\beta}\times \vec{\mathbf{B}}\right)
$$

This is sometimes used to argue that the electric field and magnetic field are one. However, to a skeptical mind, this writing may appear unconvincing. Geometric algebra makes the argument much clearer. We can note the total electromagnetic force as the anti-symmetric product between the charge and the sum of the electric and magnetic field.

$$
\mathbf{f} = \mathbf{j} \wedge \left(\mathbf{E}+\mathbf{B}\right)
$$

Because $\mathbf{E}$ is a spacetime bivector and $\mathbf{B}$ a spacial bivector, they together regroup all possible orientations a bivector can have. It is then evident that $\mathbf{E}$ is the temporal orientations of some total electromagnetic field bivector $\mathbf{F}$ while $\mathbf{B}$ is its purely spacial components.

$$
\mathbf{F}\equiv\mathbf{E}+\mathbf{B}
$$

$$
\mathbf{f} = \mathbf{j} \wedge \mathbf{F}
$$

# The Electromagnetic Field Bivector as a Standalone Theory

In the previous sections, we have derived the electromagnetic bivector from classical electromagnetism. However, it can be defined without the intervention of classical electromagnetism.

Let $\mathbf{F}$ be a conserved quantity with source $\mathbf{j}$.

$$
\nabla\wedge\mathbf{F}=\mathbf{j}
$$

We also define $\mathbf{F}$ as acting anti-symmetrically on $\mathbf{j}$ to give the force.

$$
\mathbf{f}=\mathbf{j} \wedge \mathbf{F}
$$

The anti-symmetry can be interpreted as arising from the action-reaction principal, with all forces being accompanied by their opposite. This is also a statement of the conservation of momentum. We can apply this to the source equation.

$$
\left(\nabla\mathbf{F}\right) \wedge \mathbf{F}=\mathbf{j}\wedge\mathbf{F}
$$

Because $\nabla\mathbf{F}$ gives a vector quantity, this product anti-commutes.

$$
\left(\nabla \wedge \mathbf{F}\right) \wedge \mathbf{F}=\mathbf{j}\wedge\mathbf{F}
$$

We have established that the time component of the force gives the energy. Let us study this component.

$$
\left(\left(\nabla \wedge \mathbf{F}\right) \wedge \mathbf{F}\right) \cdot \hat{\mathbf{t}}=\left(\mathbf{j}\wedge\mathbf{F}\right)\cdot \hat{\mathbf{t}}
$$

The right-hand-side can be written only in terms of the temporal component $\mathbf{E}$ of $\mathbf{F}$.


$$
\left(\left(\nabla \wedge \mathbf{F}\right) \wedge \mathbf{F}\right) \cdot \hat{\mathbf{t}}= \mathbf{j} \wedge \mathbf{E} \cdot \hat{\mathbf{t}}
$$