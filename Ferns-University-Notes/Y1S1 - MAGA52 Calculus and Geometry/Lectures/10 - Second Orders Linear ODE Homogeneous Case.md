# Second Orders Linear ODE with Constant Coefficients
Second order linear equations hold the general appearance
$$
y''+ay'+by=f(x) \\
a,b \in \mathbb{R}
$$
This is still linear as we don't have any ${}y^{n}{}$ beyond ${}y^{1}{}$.
## The Homogeneous Case
For the homogeneous case ${}f(x)=0{}$
$$
y''+ay'+by=0
$$
It is solved depending on the solution of the characteristic equation:
$$
\begin{align}
r^{2}+ar+b=0
\end{align}
$$
$$
\begin{align}
r_{1,2}=-\dfrac{a}{2}\pm \sqrt{ \left( \dfrac{a}{2} \right)^{2}-b }
\end{align}
$$
We get three different cases of ${}r{}$, as with a normal quadratic equation
$$
\begin{align}
\begin{cases}
r_{1}\neq r_{2}, & r_{1,2} \in \mathbb{R}, & \dfrac{a^{2}}{4}-b>0 \\
r_{1}=r_{2}, & r_{1,2} \in \mathbb{R}, & \dfrac{a^{2}}{4}-b=0 \\
r_{1}=\bar{r_{2}}, & r_{1,2} \in \mathbb{C}, & \dfrac{a^{2}}{4}-b<0
\end{cases}
\end{align}
$$
### Case 1, Two Different Real Roots
$$
\begin{align}
y_{h}=C_{1}e^{ r_{1}x }+C_{2}e^{ r_{2}x }
\end{align}
$$
Where ${}C_{1}{}$ and ${}C_{2}{}$ are arbitrary constants.

### Case 2, Real Double Roots
$$
\begin{align}
y_{h}=(C_{1}x+C_{2})e^{ rx }
\end{align}
$$
Where ${}C_{1}{}$ and ${}C_{2}{}$ are arbitrary constants.
The ${}x{}$ is added here so that ${}C_{1}{}$ and ${}C_{2}{}$ are still independent, so called a linearly independent solution.
### Case 3, Two Different Complex Roots
For when ${}r{}$ is of the complex form
$$
\begin{align}
r_{1}=\alpha+\beta i \\
r_{2}=\alpha-\beta i \\
r_{1}=\bar{r_{2}},\bar{r_{1}}=r_{2}
\end{align}
$$
$$
\begin{align}
y_{h}=e^{ \alpha x }(C_{1}\cos(\beta x)+C_{2}\sin(\beta x))
\end{align}
$$
Where ${}C_{1}{}$ and ${}C_{2}{}$ are arbitrary constants.
It doesn't matter if ${}+\beta{}$ or ${}-\beta{}$ is used, as the constants will absorb the difference of the output of the trigonometric functions.