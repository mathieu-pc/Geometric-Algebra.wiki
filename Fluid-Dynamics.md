Fluid dynamics or continuum mechanics studies mechanics applied to continuous mass and momentum. It is thus natural to start by writing the mass continuity equation.

$$
0= \nabla \cdot p
$$

We can also write the momentum source equation.

$$
f_\mu = \partial_\nu (v^\nu \rho v_\mu)
$$


This latter equation can be understood as the continuity equation for the $p_\mu = \rho v_\mu$ momenta with $f_\mu$ sources. It corresponds to the mass continuity equation for $\mu=0$. However, this equation adopts the Einstein notation. Let us set ourselves two goals; a geometric formulation of the momentum source equation and the incorporation of the $\mu=0$ identity into this new general form.

First, we can expand the derivative using standard vector calculus identities.

$$
f_\mu = v_\mu\partial_\nu (v^\nu \rho ) + \rho v^\nu (\nabla_\nu v_\mu)
$$

We now adopt the vector form of the equaton.


$$
\mathbf{f} = \mathbf{v} (\nabla \cdot \mathbf{p}) + \mathbf{p} \cdot \nabla \mathbf{v}
$$

We now apply mass continuity.

$$
\mathbf{f} = \mathbf{p} \cdot \nabla \mathbf{v}
$$
