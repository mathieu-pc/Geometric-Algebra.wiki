### Recommended reading
- [[Exponential of a Multivector]]
- [[Rotation]]
- [[Operators and the Vector Derivative]]
---

The electric charge is conserved and thus has a continuity equation for its density $\rho$ and its flow $\vec{\mathbf{j}}$.

$$
\partial_t \rho + \vec{\nabla} \cdot \vec{\bf{j}}=0
$$

The flow can itself be expressed in terms of a velocity $\vec{\beta}$ and the charge density $\rho$.

$$
\vec{\bf{j}}\={\rho\vec{\beta}},\quad \vec{\beta} = \vec{\mathbf{v}} / c
$$

The continuity equation describes how for a given position the increase of charge density $\rho$ is given by the difference of flow $\vec{\bf{j}}$ into this position.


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
\nabla \mathbf{F}=\mathbf{j}
$$

Note that $\mathbf{F}$ is allowed to twist. For example, taking the trivector part, we can get something like the $yz$ plane component folding into the $xz$ plane.

$$
\partial_x \mathbf{B}_{yz} = \partial_y \mathbf{B}_{xz}
$$

This allows field lines (lines where the field magnitude is equal) to curve.

We also define $\mathbf{F}$ as acting anti-symmetrically on $\mathbf{j}$ to give the force.

$$
\mathbf{f}=\mathbf{j} \wedge \mathbf{F}
$$

The anti-symmetry can be interpreted as a consequence of the invariance of $\mathbf{v}^2$ which implies that any force acting on the velocity acts as a rotation.

## Spacetime Rotation of the Electromagnetic Field

For a $\hat{\mathbf{t}}\hat{\mathbf{x}}\theta$ rotation, we have

$$
R(F_{tx}\hat{\mathbf{t}} \hat{\mathbf{x}}) = F_tx
$$

This is because bivectors do not rotate themselves.

$$
R(F_{ty}\hat{\mathbf{t}} \hat{\mathbf{y}}) = F_{ty} R( \hat{\mathbf{t}}) \hat{\mathbf{y}}
$$

$$
R(F_{ty}\hat{\mathbf{t}} \hat{\mathbf{y}}) = F_{ty} \left(\hat{\mathbf{t}}\cosh\theta - \hat{\mathbf{x}}\sinh\theta\right) \hat{\mathbf{y}}
$$

$$
R(F_{tz}\hat{\mathbf{t}} \hat{\mathbf{z}}) = F_{ty} \left(\hat{\mathbf{t}}\cosh\theta - \hat{\mathbf{x}}\sinh\theta\right) \hat{\mathbf{z}}
$$


$$
R(F_{xy}\hat{\mathbf{x}} \hat{\mathbf{y}}) = F_{xy} \left(\hat{\mathbf{x}}\cosh\theta - \hat{\mathbf{t}}\sinh\theta\right) \hat{\mathbf{y}}
$$

$$
R(F_{xz}\hat{\mathbf{x}} \hat{\mathbf{z}}) = F_{xz} \left(\hat{\mathbf{x}}\cosh\theta - \hat{\mathbf{t}}\sinh\theta\right) \hat{\mathbf{z}}
$$

$$
R(F_{yz}\hat{\mathbf{y}} \hat{\mathbf{z}}) = F_{xy} \hat{\mathbf{y}}\hat{\mathbf{z}}
$$


|_| $F_{tx}'$ | $F_{ty}'$    | $F_{tz}'$    | $F_{xy}'$    |  $F_{xz}'$   |  $F_{yz}'$ | 
|----------|-----------|--------------|--------------|--------------|--------------|------------|
| $F_{tx}$ |          1|             0|             0|             0|             0|           0|
| $F_{ty}$ |          0|$+\cosh\theta$|             0|$-\sinh\theta$|             0|           0|
| $F_{tz}$ |          0|             0|$+\cosh\theta$|             0|$-\sinh\theta$|           0|
| $F_{xy}$ |          0|$-\sinh\theta$|             0|$+\cosh\theta$|             0|           0|
| $F_{xy}$ |          0|             0|$-\sinh\theta$|             0|$+\cosh\theta$|           0|
| $F_{yz}$ |          0|             0|             0|             0|             0|           1|
| Total    | $F_{tx}$  | $F_{ty}\cosh\theta-F_{xy}\sinh\theta$ | $F_{tz}\cosh\theta-F_{xz}\sinh\theta$ |  $F_{xy}\cosh\theta-F_{ty}\sinh\theta$ |  $F_{xz}\cosh\theta-F_{tz}\sinh\theta$ |  $F_{yz}$ |

## The Charge as the Source of the Electromagnetic Field

We want to compute a field $\mathbf{F}$ with a conserved vector source $\mathbf{j}$. We want this field to be analogous to a conserved vector field, but since its source is a vector, $\mathbf{F}$ will be a bivector. What is the form of a conservation law when adapted for a bivector?

$$
[?]\mathbf{F}=\mathbf{j}
$$

The vector $\mathbf{j}$ can be expressed as the rotation $R$ of a static charge ${\rho_0 \hat{\mathbf{t}}}$ if itself obeys a conservation law.

$$
\mathbf{j}=\rho_0 R( \hat{\mathbf{t}})
$$

Let us consider the referential frame where the charge is at rest. Then, we can say that this rest charge corresponds to the source of a conserved spatial vector quantity.

$$
\mathbf{F}=\hat{\mathbf{t}}\vec{\mathbf{E}}\quad \vec{\mathbf{E}}\ \mathrm{is}\ \mathrm{conserved.}
$$

$$
-\vec{\nabla}\cdot \vec{\mathbf{E}} \hat{\mathbf{t}} = \rho_0 \hat{\mathbf{t}}
$$

This can then be written as:

$$
-\vec{\nabla}\wedge\vec{\mathbf{E}} \hat{\mathbf{t}} = \rho_0 \hat{\mathbf{t}}
$$

We can regroup and rotate.

$$
\nabla \wedge \mathbf{F} = \mathbf{j}
$$

In addition to the electric charge, we can consider the magnetic charge monopole $\mathbf{m}$ as a trivector. Notice how $\mathbf{m}\cdot\mathbf{F}$ is a vector which can be interpreted as the field acting a force on the tri-vector. Then, similarly, we can expect this magnetic charge monopole to exert a field. Through the same argument, we arrive at the symmetric portion of the electromagnetic field source equation.

$$
\nabla \cdot \mathbf{F} = \mathbf{m}
$$

Combining these two equations, we get the complete electromagnetic field source equation.

$$
\nabla \mathbf{F} = \mathbf{j} + \mathbf{m}
$$

This can be interpreted as a way to extend the typical conservation law to a bivector field. We take a vector $\mathbf{j}$ we know to be the source of some field. However, we are unsure how to express this mathematically. The trick is then to simplify the task. Thus, we find a referential frame where $\mathbf{j}$ is oriented purely in $\hat{\mathbf{t}}$ direction. This is possible because $\mathbf{j}$ itself is conserved. With $\mathbf{j}$ in only the $\hat{\mathbf{t}}$ direction, we can factor $\hat{\mathbf{t}}$ and write the bivector field equation as the conservation law of a vector field. Rotating back into the original referential frame rewards us with the generalized bivector field equation!

The need to refer to the magnetic monopole, a trivector quantity which does not appear in nature, is mysterious! I've found that other approaches also tend to rely on this trivector to complete the equation. The absence of magnetic monopoles is an occasional theoretical deliberation.