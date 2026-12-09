# Applications of ODE
## Newton's Law of Cooling
Cooling, or heating, happens at a speed proportional to the difference between the object and environment.
${}T_{1}=T(0)>T_{0}(=20\degree)\to\text{heat flows out}{}$
${}T_{1}<T_{0}(=20\degree)\to\text{heat flows in}{}$
Here, ${}T_{1}{}$ is the heat of the object from the start, also expressed as ${}T(0){}$, ${}T_{0}{}$ is the temperature of the room, and ${}T(t){}$ is the temperature at the time ${}t{}$.
So if the room is colder than the object, the object cools down, if the room is hotter than the object, the objects heats up (assuming a room of constant temperature not affected by the object).

This speed proportional to the heat difference is expressed as:
$$
\begin{align}
T'(t)=K (T(t)-T_{0})
\end{align}
$$
Where ${}K{}$ is a constant for other properties that might affect the speed of heating or cooling.
This is a simplification of a real scenario, as it assumes the whole object is homogeneous, and of the same temperature, which wouldn't happen in reality during temperature changes, but it's close enough for these purposes
### Example
A cup of newly brewed coffee has the temperature ${}\pu{ 90\degree C }{}$ and is placed in a room with the constant temperature ${}\pu{ 20\degree C }{}$. After 10 minutes the coffees temperature is ${}\pu{ 60\degree C }{}$, Decide ${}T(t){}$, the coffees temperature at the time ${}t{}$
#### Solution
##### Notations
$$
\begin{align}
T(0)=\pu{ 90\degree C } \\
T_{0}=\pu{ 20\degree C } \\
T(10)=\pu{ 60\degree C } \\
T(t)=\text{temp at time T}
\end{align}
$$
##### Model
$$
\begin{align}
\begin{cases}
T'(t)=K(T(t)-20) \\
T(0)=\pu{ 90\degree } \\
T(10)=\pu{ 60\degree }
\end{cases}
\end{align}
$$
We can see that this is an ODE of the first order, it's also both separable and linear.
##### Solve the ODE
General case
$$
\begin{align}
T'(t)=K(T(t)-20) \\
\dfrac{T'(t)}{T(t)-20}=K \\
\int \dfrac{T'(t)}{T(t)-20} \, dt =\int K \, dt \\
\left[ \begin{array}{c}
T(t)=y \\
T'(t)dt=dy
\end{array} \right]=\int \dfrac{dy}{y-20}=Kt+C,\quad K,C \in \mathbb{R}  \\
\ln(T(t)-20)=Kt+C \\
T(t)-20 =e^{ Kt+C } \\
T(t)=D e^{ Kt }+20 \quad e^{ C }=D, D>0
\end{align}
$$
Particular case
$$
\begin{align}
T(0)=90 \implies 20+D e^{ K\times 0 }=90 \\
20+D=90 \\
D=70
\end{align}
$$
$$
\begin{align}
T(10)=60\implies 20+70 e^{ 10K }=60 \\
70 e^{ 10K }=40 \\
e^{ 10K }=\dfrac{4}{7} \\
10K=\ln\left( \dfrac{4}{7} \right) \\
K=\dfrac{1}{10}\ln\left( \dfrac{4}{7} \right) \\
K=-\dfrac{1}{10}\ln\left( \dfrac{7}{4} \right)
\end{align}
$$
${}K{}$ is negative, which is expected of cooling, as with a negative exponent, the exponential function decreases with time, like cooling coffee.
$$
\begin{align}
T(t)=20+70 e^{ -(1/10(\ln 7/4))t } \\
T(t)=20+70 e^{ (-t/10)(\ln 7/4) } \\
T(t)=20+70 (e^{ \ln 7/4 })^{-t/10} \\
T(t)=20+70 \left( \dfrac{7}{4} \right)^{ -t/10 }
\end{align}
$$
## Mixing Problems
Problems where fluid enter and exit a tank, of different concentration.
We have to assume the tank perfectly mixes the input with the content before flowing out, just as the cooling and heating problems had to be assumed to be of objects of homogeneous temperatures
![[12 - Applications of ODE 2026-12-09 09.23.45.excalidraw]]
Where ${}C{}$ is the concentration of the relevant quantity in the liquids, and ${}V{}$ is the volume (in the tank, and flowing in and out), flow of liquid can be annotated as ${}V(t){}$.
 
 $$
\begin{align}
m(t)= \text{amount of salt in the tank at }t \\
C_{out}=\dfrac{m(t)}{V}\pu{ [g/cm^{3}] } \\
[t, t+\Delta t] \\
m(t+\Delta t)-m(t)=m_{in}-m_{out} \\
=c_{in}\times v \times\Delta t-c_{out}*v \Delta t \\
=\left( c_{in}-\dfrac{m(t)}{V} \right)v \Delta t \\
\dfrac{m(t+\Delta t)-m(t)}{\Delta T}=\left( c_{in}-\dfrac{m(t)}{V} \right)v \\
\text{let } \Delta t\to 0, \text{then} \dfrac{m(t+\Delta t)-m(t)}{\Delta t}=m'(t) \\
\implies m'(t)=\left( c_{in}-\dfrac{m(t)}{V} \right)v \\
\dfrac{dm}{dt}+\dfrac{m(t)}{V}v=C_{in}v \\
m(0)=C_{0}V
\end{align}
$$
This is a linear ODE of the first order
### Example
A tank contains ${}\pu{ 30kg}{}$ salt solved in ${}\pu{ 2000l}{}$ water. Salt water with a concentration of ${}\pu{ 2g/l}{}$ is added to the tank with a speed of ${}\pu{ 20l/min}{}$. At the same time, a well mixed solution is emptied from the tank. Decide an expression for the salt amount in the tank after ${}t{}$ minutes.
#### Solution
##### Notations
$$
\begin{align}
V=2000\pu{ [l] } \\
m(t) \text{ amount of salt in the tank at time }t \\
m(0) = 30\pu{ [kg] } \\
v_{in}=v_{out}=20\pu{ [l/min] } \\
C_{in}=2\pu{ g/l } \\
C_{out}=\dfrac{m(t)}{V}=\dfrac{m(t)}{2000}
\end{align}
$$
##### Model
$$
\begin{align}
\begin{cases}
m'(t)+\dfrac{m(t)}{2000}\times20=2\times20 \\
m(0)=30000\pu{ [g] }
\end{cases}
\end{align}
$$
##### Solve the ODE
${}General case{}$
$$
\begin{align}
\int \dfrac{20}{2000} \,dt=\dfrac{1}{100}t=\dfrac{t}{100} \\
I.F.=e^{ t/100 } \\
e^{ t/100 }m'+\dfrac{1}{100}e^{ t/100 }m=40 e^{ t/100 } \\
(e^{ t/100 }m)'=40 e^{ t/100 } \\
\dfrac{d}{dt}(e^{ t/100 }m)=40 e^{ t/100 } \\
e^{ t/100 }m=\dfrac{40 \times e^{ t/100 }}{\dfrac{1}{100}}+C \\
m(t)=4000+C e^{ -t/100 }
\end{align}
$$
Particular case
$$
\begin{align}
m(0)=30000\implies C e^{ -0/100 }=30000-4000 \\
C\times 1=26000 \\
 \\
m(t)=4000+26000 e^{ -t/100 }
\end{align}
$$