# First Orders Linear Ordinary Differential Equations
### Example
The equation ${}y'+\dfrac{1}{x}y=3x{}$
This equation doesn't seem separable, time to acquire a new method
## Linear Diff Equation
A linear differential equation has the rough form
$$
y'+g(x)y=h(x)
$$
If the function in the ${}\mathrm{R.H.S.}{}$ (${}h(x)=0{}$) then the equation is called homogeneous.
The opposite of a homogeneous equation is an inhomogeneous equation.
Back to the example!
### Example
The equation ${}y'+\dfrac{1}{x}y=3x{}$
This equation clearly follows the shape of the inhomogeneous first orders linear ordinary differential equation.
Now how do we solve the equation?
#### Solution
$$
\begin{align}
y'+\dfrac{1}{x}y=3x \iff \underbrace{ xy'+y=3x^{2} }_{ \text{Multiplication with }x } \\
xy'+(x)'y=3x^{2} \iff (xy)'=3x^{2} \\
\int xy \, dx =\int 3x^{2} \, dx \iff xy=\int 3x^{2} \, dx  \\
xy=x^{3}+C \iff y=x^{2}+\dfrac{C}{x}
\end{align}
$$
## Integrating Factor
The ${}x{}$ we multiplied with above is called an integrating factor. And is a magic function specific to the equation, to simplify it for us, but since it isn't always obvious to see, or ${}x{}$, we need a generalised method for it.
### Generalisation
$$
\begin{align}
y'+g(x)y=h(x) \\
G(x)=\int g(x) \, dx
\end{align}
$$
The integrating factor, (I.F.) ${}=e^{ G(x) }{}$
Multiply with ${}e^{ G(x) }{}$
$$
\begin{align}
y'+g(x)y=h(x)\iff e^{G(x)}y'+g(x)e^{G(x)}y=h(x)e^{G(x)} \\
\iff (e^{G(x)}y)'=h(x)e^{G(x)} \iff e^{G(x)}y=\int h(x)e^{G(x)} \, dx \\
y=e^{-G(x)}\int h(x)e^{G(x)} \, dx
\end{align}
$$

> [!FAQ] Why is this true?
> $$
\begin{align}
(e^{G(x)}y)'=(e^{G(x)})'y+e^{G(x)}y'=e^{G(x)}G'(x)y+e^{G(x)}y'=e^{G(x)}g(x)y+e^{G(x)}y'
\end{align}
$$

When finding our integrating factor, we can leave out ${}+C{}$ as it should show up later, and we can also be a little imprecise with absolute values to simplify the writing for ourselves.
### Example
Solve ${}\begin{cases}y'+\dfrac{2}{x}y=x^{3} \\  y(1)=1\end{cases}{}$
#### Solution
$$
\begin{align}
y'+\underbrace{ \dfrac{2}{x} }_{ g(x) }y=\underbrace{ x^{3} }_{ h(x) } \\
\int \dfrac{2}{x} \, dx =2\ln(x) \\
I.F = e^{ 2\ln(x) }=(e^{ \ln x })^{2}=x^{2} \\
\text{multiply the diff eq with I.F} \\
(x^{2}y')=x^{3}*x^{2} \iff x^{2}y=\int x^{5} \, dx  \\
x^{2}y=\dfrac{x^{6}}{6}+C \iff y=\dfrac{x^{4}}{6}+\dfrac{C}{x^{2}}
\end{align}
$$
General solution: ${}y=\dfrac{x^{4}}{6}+\dfrac{C}{x^{2}}{}$
$$
\begin{align}
y(1)=1 \iff \dfrac{1^{4}}{6}+\dfrac{C}{1^{2}}=1 \\
\dfrac{1}{6}+C=1 \iff C=\dfrac{5}{6} \\
 \\
y=\dfrac{x^{4}}{6}+\dfrac{\dfrac{5}{6}}{x^{2}} = \dfrac{x^{4}}{6} +\dfrac{5}{6x^{2}} =\dfrac{x^{6}+5}{6x^{2}}
\end{align}
$$
Particular solution: ${}y=\dfrac{x^{6}+5}{6x^{2}}{}$
### Two Methods
We have two methods to solve equations now, integration factor and variable separation, so which do we pick?
- Linear Diff Equations
  ${}\implies{}$ Integration factor
- Nonlinear Diff Equations
  ${}\implies{}$ Variable separation
  as integration factor only works on linear diff equations


> [!FAQ] How do we spot a linear equation?
> They feature at most one ${}y{}$ or ${}y'{}$ in every term.
>
> > [!EXAMPLE] Examples
> > - ${}y'+\dfrac{2}{x}y=x^{3}{}$
> > 	  Linear
> > - ${}xy'+y^{2}=0{}$
> > 	 Nonlinear thanks to ${}y^{2}{}$
> > - ${}xy'+\sin(y)=0{}$
> > 	 Nonlinear thanks to ${}\sin(y){}$, can be thought of as its Maclaurin development
> > - ${}y'y=1{}$
> > 	 Nonlinear as the first term contains both ${}y{}$ and ${}y'{}$
### Example
Solve ${}\begin{cases}xy'-2y=x^{2}\ln(x) \\  y(1)=5\end{cases}{}$
#### Solution

> [!IMPORTANT] Observe
> If there's a negative sign, do include that in the integrating factor

$$
\begin{align}
xy'-2y=x^{2}\ln(x) \iff y'\underbrace{ -\dfrac{2}{x} }_{ g(x) }y=\underbrace{ x\ln(x) }_{ h(x) } \\
 \\
\int -\dfrac{2}{x} \, dx =\int \dfrac{-2}{x} \, dx =-2\ln(x) \\
I.F=e^{ -2\ln(x) }=(e^{ \ln x })^{-2}=x^{-2}=\dfrac{1}{x^{2}} \\
 \\
\left( y\dfrac{1}{x^{2}} \right)'=x\ln(x) \dfrac{1}{x^{2}} \\
y \dfrac{1}{x^{2}}=\int x\ln(x)\dfrac{1}{x^{2}} \, dx =\int \dfrac{\ln(x)}{x} \, dx  \\
y \dfrac{1}{x^{2}}=\int \dfrac{\ln(x)}{x} \, dx =\left[ \begin{array}{cc}
t=\ln(x) \\
dt=\dfrac{1}{x}dx
\end{array} \right] =\int t \, dt =\dfrac{t^{2}}{2}+C =\dfrac{(\ln x)^{2}}{2}+C \\
\because \\
y \dfrac{1}{x^{2}}=\dfrac{(\ln x)^{2}}{2}+C \iff y=\dfrac{x^{2}(\ln x)^{2}}{2}+Cx^{2}
\end{align}
$$
General solution: ${}y=\dfrac{x^{2}(\ln x)^{2}}{2}+Cx^{2}{}$
$$
\begin{align}
y(1)=5 \iff \dfrac{1^{2}(\ln(1))^{2}}{2}+C*1^{2}=5 \\
0+C =5 \iff C=5
\end{align}
$$
Particular solution: ${}y=\dfrac{x^{2}(\ln x)^{2}}{2}+5x^{2}{}$
