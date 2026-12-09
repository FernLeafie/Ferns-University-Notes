### Applications of ODE
#### 1
##### Notations
$$
\begin{align}
T_{0}=\pu{ -10\degree C } \\
T(0)=\pu{ 20\degree C } \\
T(2)=\pu{ 15\degree C } \\
T(24)=?
\end{align}
$$
##### Model
$$
\begin{align}
\begin{cases}
T'(t)=K(T(t)+10) \\
T(0)=20 \\
T(2)=15
\end{cases}
\end{align}
$$
##### Solve the ODE
General solution
$$
\begin{align}
\dfrac{dT}{dt}=K(T+10) \\
\dfrac{\dfrac{dT}{dt}}{(T+10)}=K \\
\int \dfrac{\dfrac{dT}{dt}}{(T+10)} \, dt =\int K \, dt  \\
\int \dfrac{dT}{(T+10)} =\int K \, dt  \\
\ln(T+10)=Kt+C \\
T+10=Ce^{ Kt } \\
T=C e^{ Kt }-10
\end{align}
$$
Particular solution
$$
\begin{align}
T(0)=20 \implies C e^{ 0K }-10=20 \\
1C=30 \iff C=30 \\
 \\
T(2)=15 \implies 30 e^{ 2K }-10=15 \\
30 e^{ 2K }=25 \iff e^{ 2K }=\dfrac{5}{6} \\
2K=-\ln(6)\iff K=-\dfrac{\ln(6)}{2} \\
 \\
T(t)=30 e^{ (-t/2) (\ln(6/5)) }-10 \\
=30 (e^{ \ln(6/5) })^{-t/2}-10 \\
=30\times \dfrac{6}{5}^{-t/2}-10 \\
=\dfrac{30}{\left( \dfrac{6}{5} \right)^{t/2}}-10
\end{align}
$$
Sought case
$$
\begin{align}
T(24)=\dfrac{30}{\left( \dfrac{6}{5} \right)^{12}}-10 \approx -6.6
\end{align}
$$
#### 2
##### Notations
$$
\begin{align}
V=\pu{ 200l} \\
m(0)=\pu{ 2000g} \\
v=\pu{ 8l/h} \\
C_{in}=\pu{ 2g/l} \\
C_{out}=\dfrac{m(t)}{200}
\end{align}
$$
##### Model
$$
\begin{align}
\dfrac{dm}{dt}+\dfrac{m(t)}{V}v=C_{in}v \\
\begin{cases}
m'(t)+\dfrac{m(t)}{200}\times 8=2\times 8 \\
m(0)=2000
\end{cases}
\end{align}
$$
##### Solve the ODE
$$
\begin{align}
m'(t)+\dfrac{1}{25}m(t)=16 \\
I.F. \\
\int \dfrac{1}{25} \, dt =\dfrac{t}{25} \\
I.F.=e^{ t/25 } \\
m'(t)e^{ t/25 }+\dfrac{1}{25}e^{ t/25 }m(t)=16e^{ t/25 } \\
(e^{ t/25 }m(t))'=16e^{ t/25 } \\
e^{ t/25 }m(t)=\int 16e^{ t/25 } \, dt  \\
m(t)=e^{ t/25 }\int 16e^{ t/25 } \, dt 
\end{align}
$$