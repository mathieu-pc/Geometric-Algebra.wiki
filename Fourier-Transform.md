# Derivation of the Fourier Transform

We wish to express a function $f(x)$ by a sum of complex exponentials $\exp(ikx)$ weighted by $F(k)$.

$$
f(x)\approx \int_{\mathbb{R}} F(k) \exp(ikx)\mathrm{d}k
$$

The best set of amplitudes $F(k)$ can be found by defining an error $\chi^2$ corresponding to the integral of the square of the difference between the weighted exponentials and the function of interest.

$$
\chi^2 = \int_{\mathbb{R}} \left(f(x)-\int_{\mathbb{R}} F(k) \exp(ikx)\mathrm{d}k\right)^2 \mathrm{d} x
$$

We can find the optimal $F(k')$ by taking the derivative over this amplitude and setting it to zero.

$$
\frac{\partial}{\partial F(k')} \chi^2 = 0 \rightarrow 
\frac{\partial}{\partial F(k')}\int_{\mathbb{R}} \left(f(x)-\int_{\mathbb{R}} F(k) \exp(ikx)\mathrm{d}k\right)^2 \mathrm{d}x = 0
$$

We now develop and distribute.

$$
\int_{\mathbb{R}}\int_{\mathbb{R}}
\left(
\int_{\mathbb{R}}
F(k'') \exp(ik''x)\mathrm{d}k''\frac{\partial}{\partial F(k')}F(k) \exp(ikx)-
f(x)\frac{\partial}{\partial F(k')} F(k) \exp(ikx)
\right) 
\mathrm{d}x\mathrm{d}k = 0
$$

Apply the derivative.


$$
\int_{\mathbb{R}}\int_{\mathbb{R}}
\left(
\int_{\mathbb{R}}
F(k'') \exp(ik''x)\mathrm{d}k'' \delta(k-k') \exp(ikx)-
f(x) \delta(k-k') \exp(ikx)
\right) 
\mathrm{d}x\mathrm{d}k = 0
$$

The integral over $k$ is now trivial. Once its resolved, we use $k=k''$ for lighter writing.

$$
\int_{\mathbb{R}}
\left(
\int_{\mathbb{R}}
F(k) \exp(ikx)\mathrm{d}k \exp(ik'x)-
f(x) \exp(ik'x)
\right) 
\mathrm{d}x = 0
$$

We now part the equation.


$$
\int_{\mathbb{R}}
\int_{\mathbb{R}}
F(k) \exp(ikx) \exp(ik'x)
\mathrm{d}x \mathrm{d}k=
\int_{\mathbb{R}}
f(x) \exp(ik'x)
\mathrm{d}x 
$$

We now integrate the left side by $x$. This is an integral on the complex exponential which gives a delta function scaled by $2\pi$.

<details>
<summary>proof</summary>

<p> $\int_{\mathbb{R}}e^{ikx} \mathrm{d}x =\lim_{a\rightarrow 0} \int_{\mathbb{R}} e^{-a\left|x\right|+ikx} \mathrm{d}x$ </p>
<p> $\int_{\mathbb{R}}e^{ikx} \mathrm{d}x =\lim_{a\rightarrow 0} \int_{\mathbb{R}_+}e^{-ax+ikx} \mathrm{d}x+\int_{\mathbb{R}_-} e^{ax+ikx} \mathrm{d}x$ </p>
<p> $\int_{\mathbb{R}}e^{ikx} \mathrm{d}x =\lim_{a\rightarrow 0} \left. \frac{e^{-ax+ikx}}{-a+ik} \right|_0^\infty+\left. \frac{e^{ax+ikx}}{a+ik} \right|_{-\infty}^0$ </p>
<p> $\int_{\mathbb{R}}e^{ikx} \mathrm{d}x =\lim_{a\rightarrow 0} \frac{1}{a-ik} +\frac{1}{a+ik}$ </p>
<p> $\int_{\mathbb{R}}e^{ikx} \mathrm{d}x =\lim_{a\rightarrow 0}\frac{2a}{a^2+k^2}$ </p>
<p> At the limit, the right side is a delta on $k$. The norm of the right side expression is $2\pi$. </p>
<p> $\int_{\mathbb{R}}e^{ikx} \mathrm{d}x =2\pi \delta(k)$ </p>
</details>

$$
2\pi
\int_{\mathbb{R}}
F(k) \delta(k+k') \mathrm{d}k=
\int_{\mathbb{R}}
f(x) \exp(ik'x)
\mathrm{d}x 
$$

The final left side integral is now over a delta and consequently trivial.

$$
2\pi
F(-k')=
\int_{\mathbb{R}}
f(x) \exp(ik'x)
\mathrm{d}x 
$$

We tidy things up by setting $k=-k'$.


$$
F(k)=
\frac{1}{2\pi}
\int_{\mathbb{R}}
f(x) \exp(-ikx)
\mathrm{d}x 
$$

Because the integral of the exponentials is orthogonal, we are fitting with a continuous infinity of orthogonal parameters. It follows that our fit is exact. Additionally, our derivation directly gives the inverse transform in its setup.

# Properties

Here is a (non-exhaustive) list of some interesting Fourier Transform properties.

## Derivative

The Fourier Transform of a function $f$ gives that function's transform modulated by $ik$.

$$
\mathcal{F} \left\\{ \partial_x f \right\\} = ik F(k)
$$

This is very useful for differential equations.

<details>
<summary>
Proof
</summary>

<p> $\partial_x f = \partial_x \int_{\mathbb{R}} F(k) e^{ikx} \mathrm{d} k$ </p>

<p> Apply the derivative inside the integral. </p>

<p> $\partial_x f = \int_{\mathbb{R}} ik F(k) e^{ikx} \mathrm{d} k$ </p>

<p> $\partial_x f = \mathcal{F}^{-1}\!\left\{ ik F(k) \right\}$ </p>

Applying the Fourier Transform, it follows that

<p> $\mathcal{F}\!\left\{ \partial_x f \right\} = ik F(k)$ </p>

</details>