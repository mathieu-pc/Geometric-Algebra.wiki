Fluid dynamics or continuum mechanics studies mechanics applied to continuous mass and momentum. It is thus natural to start by writing the mass continuity equation.

$$
0= \nabla \cdot p
$$

We can also write the momentum source equation.

$$
f_\mu = \nabla \cdot (v \rho v_\mu)
$$


This latter equation can be understood as the continuity equation for the $p_\mu = \rho v_\mu$ momenta with $f_\mu$ sources. It corresponds to the mass continuity equation for $\mu=0$. However, writing this equation out forces to adopt the Einstein notation. Let us set ourselves two goals; a geometric formulation of the momentum source equation and the incorporation of the $\mu=0$ identity into this new general form.

First, we can expand the divergence using standard vector calculus identities.

$$
f_\mu = v_\mu\nabla \cdot (v \rho ) + (\nabla v_\mu) \cdot v \rho
$$

The first term now corresponds to the mass continuity equation.


$$
f_\mu = (\nabla v_\mu) \cdot v \rho
$$

We can expand the second term using the symmetric product identity.

$$
2f_\mu = (\nabla v_\mu) v \rho +  \rho v (\nabla v_\mu)
$$

We now multiply on the right by the unit vector $\gamma_\mu$.

$$
2f = (\nabla v_\mu) v \rho \gamma_\mu +  \rho v (\nabla v_\mu) \gamma_\mu
$$

Since the product is associative and $\gamma_\mu$ is constant, we can simplify.

$$
2f = (\nabla v_\mu) v \gamma_\mu \rho  +  \rho v (\nabla v)
$$

The final term is an identity covered in [[Operators and the Vector Derivative]].

$$
2f =  \nabla v^2 \rho -(\nabla v) v \rho  +  \rho v (\nabla v)
$$

$$
2f/\rho =  \nabla v^2 +  v \wedge (\nabla v)
$$