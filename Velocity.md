Velocity is the coordinate rate of change. It is typically expressed as a function of time.

If the velocity $\vec{\mathbf{v}}$ is known as a function of time ${\vec{\mathbf{v}}(t)}$, then it can be integrated to find the coordinate displacement.

$$
\Delta \vec{\mathbf{x}} = \int_0^{\Delta t} \vec{\mathbf{v}}(t) \mathrm{d}t
$$

What matters here is that we know the displacement ${\Delta \vec{\mathbf{x}}}$ AND a specified time displacement ${\Delta t}$. So long as these two displacements are known, then we know the precise space-time displacement of an object. For instance, a trajectory can be understood as a set of ${\Delta \vec{\mathbf{x}}, \Delta t}$ with unique ${\Delta t}$ or as ${\vec{\mathbf{x}}(t)}$.

We can consider a generic velocity $\mathbf{v}$ as the combination of a spatial $\vec{\mathbf{v}}$ and a temporal velocity $v_t \hat{\mathbf{t}}$.

$$
\mathbf{v}=\vec{\mathbf{v}}+v_t \hat{\mathbf{t}}
$$

Then, if this velocity is known as a function $\mathbf{v}(\tau)$ of a generic parameter $\tau$, space-time trajectories ${\mathbf{x}(\tau)=\vec{\mathbf{x}}(\tau)+t(\tau)\hat{\mathbf{t}}}$ can be obtained by integration.

$$
\mathbf{x}(\tau) = \int \mathbf{v}(\tau) \mathrm{d} \tau
$$

Classical trajectories can be obtained by expressing $\tau$ in function of $t$. Thus, this is a generic expression of velocity instead of a velocity taken as strictly over time.

An immobile object has ${\vec{\mathbf{v}}=0}$ such that $\mathbf{v}$ is entirely time $\hat{\mathbf{t}}$ oriented.

Velocities with ${v_t=0, \vec{\mathbf{v}}\neq0}$ are impossible unless we consider instantaneous motions where an object would simultaneously be at several positions. Such cases would likely break causality, so let us exclude them.

Euclidean rotations between the temporal axis $\hat{\mathbf{t}}$ and the spatial axes $\hat{\mathbf{x}},\hat{\mathbf{y}},\hat{\mathbf{z}}$ are forbidden as these would allow instantaneous motions. Thus, a hyperbolic-like geometry on space-time planes expressed as $\hat{\mathbf{x}}^2=\hat{\mathbf{y}}^2=\hat{\mathbf{z}}^2=-\hat{\mathbf{t}}^2$ is required to preserve causality between referential frames.

An additional consideration is that all trajectories can be generated through a unit vector velocity $\hat{\mathbf{v}}$ if $\tau$ is set appropriately.