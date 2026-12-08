# Second Orders Linear ODE with Constant Coefficients
Second order linear equations hold the general appearance
$$
y''+ay'+by=f(x) \\
a,b \in \mathbb{R}
$$
This is still linear as we don't have any ${}y^{n}{}$ beyond ${}y^{1}{}$.
## The Inhomogeneous Case
Our strategy is to first find the solution to the homogeneous equivalent of the inhomogeneous function, as covered in [[10 - Second Orders Linear ODE Homogeneous Case]].
1. Solve the homogeneous equivalent.
   ${}y''+ay'+by=0{}$ and find the general solution ${}y_{h}{}$.
2. Find **one** particular solution for ${}y_{p}{}$ to the inhomogeneous equation
3. The general solution for the inhomogeneous equation is then:
   ${}y=y_{h}+y_{p}{}$

### Finding a Particular Solution
How would we find ${}y_{p}{}$? Once again maths is weird, and we just make an ansatz.
Our ansatz is based on how ${}f(x){}$ is formed, and essentially we copy the type of function. Constants will be different, even constants previously just ${}1{}$.

|                     ${}f(x){}$                     |                          Ansatz                          |
| :------------------------------------------------: | :------------------------------------------------------: |
|                      ${}k{}$                       |                      ${}y_{p}=C{}$                       |
|                     ${}ax+b{}$                     |                     ${}y_{p}=Ax+B{}$                     |
|                      ${}x{}$                       |                     ${}y_{p}=Ax+B{}$                     |
| ${}a_{n+1}x^{n}+a_{n}x^{n-1}+\dots+a_{2}x+a_{1}{}$ | ${}y_{p}=C_{n+1}x^{n}+C_{n}x^{n-1}+\dots+C_{2}x+C_{1}{}$ |
|                   ${}e^{ kx }{}$                   |                  ${}y_{p}=A e^{ kx }{}$                  |
|          ${}\cos(kx){}$ or ${}\sin(kx){}$          |             ${}y_{p}=A\cos(kx)+B\sin(kx){}$              |
|                  ${}f(x)+g(x){}$                   |                ${}y_{p_{f}}+y_{p_{g}}{}$                 |
> [!NOTE] Arbitrary polynomial
> General first degree polynomial:
> ${}Ax+B{}$
> General second degree polynomial:
> ${}Ax^{2}+Bx+C{}$
> General third degree polynomial:
> ${}Ax^{3}+Bx^{2}+Cx+D{}$
> And so on

> [!BUG] If it doesn't work
> If our ansatz follows the rules, but still doesn't yield a working answer. We may multiply it with ${}x{}$. If that doesn't work either we can multiply it by ${}x{}$ again, up until the same amount of times as the order of our diff equation.
> Example:
> $$
> \begin{array}{l}
> \text{For:} \\
> y''-y'-2y=e^{-x} \\
> y_{p} = Ae^{-x} \\
> 0=e^{-x} \\
> \text{Instead use: }y_{p}=(Axe^{-x})
> \end{array}
> $$

We make our guess based on this ansatz, then decide the unknown constants ${}A,B,C,\dots{}$, which in theory gives us ${}y_{p}{}$
### Example
Solve ${}y''-3y'+2y=2x^{2}+1{}$
#### Solution
##### Step 1
$$
y''-3'+2y=0 \\
r^{2}-3r+2=0 \iff (r-2)(r-1)=0 \\
r_{1}=2, r_{2}=1 \\
y_{h}=C_{1}e^{ 2x } C_{2}e^{ x }
$$
##### Step 2
$$
\begin{align}
y''-3y'+2y=2x^{2}+1 \\
y_{p}=Ax^{2}+Bx+C
\end{align}
$$
${}A,B,C{}$ are solved by inserting ${}y_{p}{}$ into the original diff equation
$$
\begin{array}{l}
y_{p}=Ax^{2}+Bx+C \\
y_{p}'=2Ax+B \\
y_{p}''=2A
\end{array}
$$
$$
\begin{align}
2A-3(2Ax+B)+2(Ax^{2}+Bx+C)=2x^{2}+1 \iff \\
2Ax^{2}+(-6A+2B)x+2A-3B+2C=2x^{2}+1 \iff \\
\begin{cases}
2A=2 \\
2B-6A=0 \\
2A-3B+2C=1
\end{cases} \iff 2A=2 \iff A=1 \\
2B-6A=0 \iff 2B-6=0 \iff 2B=6 \iff B=3 \\
2A-3B+2C=1 \iff 2-9+2C=1 \iff 2C=8 \iff C=4 \\
y_{p}=x^{2}+3x+4
\end{align}
$$
##### Step 3
$$
\begin{align}
y=y_{h}+y_{p} \\
=C_{1}e^{ 2x }+C_{2}e^{ x }+x^{2}+3x+4
\end{align}
$$
### Example
Solve ${}y''+2y'+y=x^{2}+3x+8 e^{ 3x }{}$
#### Solution
##### Step 1
$$
\begin{align}
y''+2y'+y=0 \\
r^{2}+2r+1=0 \\
(r+1)^{2}=0 \\
r_{1}=r_{2}=-1 \\
y_{h}=(C_{1}x+C_{2})e^{ -x }
\end{align}
$$
##### Step 2
As we have a sum of two different ansatz, we can solve them separately, and sum them up after ward. (We can also divide up polynomials, although then we need to solve the higher degree function, then the lower degree function, as opposed to just the higher degree function)
###### 1
$$
\begin{align}
y''+2y'+y=x^{2}+3x \\
y_{p_{1}}=Ax^{2}+Bx+C
\end{align}
$$
$$
\begin{array}{l}
y_{p_{1}}=Ax^{2}+Bx+C \\
y_{p_{1}}'=2Ax+B \\
y_{p_{1}}''=2A
\end{array}
$$
$$
\begin{align}
2A+2(2Ax+B)+Ax^{2}+Bx+C = x^{2}+3x \\
Ax^{2}+(4A+B)x+2A=2B+C=x^{2}+3x \\
\begin{cases}
A=1 \\
4A+B=3 \\
2A+2B+C=0
\end{cases} \iff A=1 \\
4A+B=3 \iff 4+B=3 \iff B=-1 \\
2A+2B+C=0 \iff 2-2+C=0 \iff C=0 \\
y_{p_{1}}=x^{2}-x
\end{align}
$$


###### 2
$$
\begin{align}
y''+2y'+y=8 e^{ 3x } \\
y_{p_{1}}=A e^{ 3x }
\end{align}
$$
$$
\begin{array}{l}
y_{p_{2}}=A e^{ 3x } \\
y_{p_{2}}'=3A e^{ 3x } \\
y_{p_{2}}''=9A e^{ 3x }
\end{array}
$$
$$
\begin{align}
9Ae^{ 3x }+6A e^{ 3x }+A e^{ 3x }=8 e^{ 3x } \\
9A+6A+A=8 \\
16A=8 \\
A=\dfrac{1}{2} \\
y_{p_{2}}=\dfrac{1}{2} e^{ 3x }
\end{align}
$$
$$
y_{p}=x^{2}-x+\dfrac{1}{2}e^{ 3x }
$$
##### Step 3
$$
y=y_{h}+y_{p}=y_{h}+y_{p_{1}}+y_{p_{2}} \\
=(C_{1}x+C_{2})e^{ -x }+x^{2}-x+\dfrac{1}{2}e^{ 3x }
$$
