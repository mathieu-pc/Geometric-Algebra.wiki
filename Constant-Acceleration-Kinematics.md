For a vector $\mathbf{v}$, given that $\mathbf{v}^2$ is invariant, it follows that there is some parameter $\tau$ for which $\mathbf{v}(\tau)$ is described by a continuous rotation $\theta=\omega\tau$.

$$
\mathbf{v}(\tau) = e^{-\frac{\omega}{2} \tau} \mathbf{v}_0 e^{\frac{\omega}{2} \tau}
$$

The rate of change according to this parameter is then expressed as a differential equation.

$$
\partial_\tau \mathbf{v} = \mathbf{v}\wedge\omega
$$

<details><summary> proof </summary>

$\partial_\tau \mathbf{v} = \mathbf{v}\frac{\omega}{2}-\frac{\omega}{2}\mathbf{v}$

$\partial_\tau \mathbf{v} = \mathbf{v}\wedge\omega$

</details>

<details> <summary> By happenstance, this corresponds to the Electromagnetic Force equation for $\omega=q\mathbf{F}/m$. </summary>

$\partial_\tau \mathbf{v} = \mathbf{v}\wedge q\mathbf{F}/m$

$\partial_\tau (m\mathbf{v}) = (q\mathbf{v})\wedge \mathbf{F}$

$\partial_\tau \mathbf{p} = \mathbf{j}\wedge \mathbf{F}$

</details>

