# Dot and Cross Product
## Motivation of Dot Product
![[13 - Vectors 2026-12-11 08.17.45.excalidraw]]
$$
\begin{align}
W =|\vec{F}|\cos \theta |\vec{r}| \\
=|\vec{F}||\vec{r}|\cos \theta  \\
\overset{\text{def}}{=} \vec{F}\cdot\vec{r}
\end{align}
$$
$$
\begin{align}
\vec{u}\cdot \vec{v}=x_{1}x_{2}+y_{1}y_{2}+z_{1}z_{2} \\
\text{if} \\
\vec{u}=x_{1}\vec{i}+y_{1}\vec{j}+z_{1}\vec{k}=\begin{bmatrix}
x_{1} \\
y_{1} \\
z_{1}
\end{bmatrix} \\
\vec{v}=x_{2}\vec{i}+y_{2}\vec{j}+z_{2}\vec{k}
\end{align}
$$
If two vectors are perpendicular, thus meaning the angle between them is ${}90\degree{}$, then:
$$
\vec{u}\perp \vec{v}\iff \vec{u} \cdot \vec{v}=0
$$
### Exercise
![[13 - Vectors 2026-12-11 08.29.40.excalidraw]]
${}\triangle A B C{}$ is right angled
#### Method 1
$$
\begin{align}
\overrightarrow{AB}=(2,5)-(-1,1)=(2-(-1),5-1) \\
=(3,4)=3\vec{i}+4\vec{j} \\
\overrightarrow{CB}=(2,5)-(10,-1)=(-8,6)=-8\vec{i}+6\vec{j} \\
\overrightarrow{AB}\cdot \overrightarrow{CB}=3\times(-8)+4\times 6=-24+24=0 \\
\iff \hat{B}=90\degree \iff \triangle A B C \text{ is right angled}
\end{align}
$$
#### Method 2
$$
\begin{align}
|\overrightarrow{A B}|=\sqrt{ 3^{2}+4^{2} }=5 \\
|\overrightarrow{B C}|=\sqrt{ 8^{2}+(-6)^{2} }=\sqrt{ 64+36 }=10 \\
|\overrightarrow{A C}|=\sqrt{ (10-(-1))^{2}+(-1-1)^{2} }=\sqrt{ 121+4 }=\sqrt{ 125 } \\
|\overrightarrow{A B}|^{2}+|\overrightarrow{B C}|^{2}=5^{2}+10^{2}=25+100=125=15^{2}= |\overrightarrow{ A C}|^{2}
\end{align}
$$
${}\triangle A B C{}$ is right angled according to the Pythagorean theorem
## Vector Product (Cross Product)
Cross product is an operation on vectors in a three dimensional space in which the resulting vector is perpendicular to both previous vectors. And the magnitude of the resulting vector is that of the addition of both vectors (or at least the diagonal of the parallelogram they form).
$$
\begin{align}
\vec{u},\vec{v}
\end{align}
$$
![[13 - Vectors 2026-12-11 08.44.02.excalidraw|200]]
$$
\vec{u}\times \vec{v}=\vec{w}
$$
Where:
1. ${}\vec{w}\perp \vec{u},\vec{w}\perp \vec{v}{}$
2. ${}|\vec{w}|=|\vec{u}||\vec{v}|\sin \theta{}$
3. ${}\vec{w}{}$ is oriented according to the "right hand rule"
   That meaning where ${}\vec{v}{}$ and ${}\vec{u}{}$ are the middle and index fingers, and ${}\vec{v}\times \vec{u}{}$ is the thumb.
$$
\begin{align}
\vec{u}\times \vec{v}=-\vec{v}\times \vec{u}
\end{align}
$$
In a coordinate system:
$$
\begin{align}
\vec{u}=x_{1}\vec{i}+y_{1}\vec{j}+z_{1}\vec{k} \\
\vec{v}=x_{2}\vec{i}+y_{2}\vec{j}+z_{2}\vec{k} \\
 \\
\vec{w}=\vec{u}\times \vec{v}=\begin{vmatrix}
\vec{i} & \vec{j} & \vec{k} \\
x_{1} & y_{1} & z_{1} \\
x_{2} & y_{2} & z_{2}
\end{vmatrix} \\
=(y_{1}z_{2}-y_{2}z_{1})\vec{i}-(x_{1}z_{2}-x_{2}z_{1})\vec{j}+(x_{1}y_{2}-x_{2}y_{1})\vec{k}
\end{align}
$$
We can see that the previous components of ${}\vec{i}{}$ disappear in the new ${}\vec{i}{}$ factor, and vise versa for all the other factors. This is since ${}\vec{i}\times \vec{i}=0{}$, as seen below:
$$
\begin{align}
(\vec{i}=(1,0,0); \vec{j}=(0,1,0); \vec{k}=(0,0,1)) \\
\vec{i}\times \vec{i}=\vec{0},\vec{j}\times \vec{j}=\vec{0}, \vec{k}\times \vec{k}=\vec{0} \\
\vec{i}\times \vec{j}=\vec{k}, \vec{i}\times \vec{k}=-\vec{j}, \vec{j}\times \vec{k}=\vec{i}
\end{align}
$$
![[13 - Vectors 2026-12-11 08.56.10.excalidraw|200]]
### Example
${}(-3\vec{i}+\vec{j}+\vec{k})\times(4\vec{i}+2\vec{j}-\vec{k})=?{}$
#### Solution
##### Method 1
$$
\begin{align}
(-3\vec{i}+\vec{j}+\vec{k})\times(4\vec{i}+2\vec{j}-\vec{k})= \\
=\begin{vmatrix}
\vec{i} & \vec{j} & \vec{k} \\
-3 & 1 & 1 \\
4 & 2 & -1
\end{vmatrix} \\
=(1\times(-1)-1\times 2)\vec{i}-((-3)(-1)-1\times 4)\vec{j}+((-3)2-1\times 4)\vec{k} \\
=-3\vec{i}+\vec{j}-10\vec{k}
\end{align}
$$
##### Method 2
$$
\begin{align}
(-3\vec{i}+\vec{j}+\vec{k})\times(4\vec{i}+2\vec{j}-\vec{k})= \\
=-5\vec{k}-3\vec{j}-4\vec{k}-\vec{i}+4\vec{j}-2\vec{i}= \\
-3\vec{i}+\vec{j}-10\vec{k}
\end{align}
$$
## Physics Demonstration
### Example
We hang a ${}\pu{ 0.5 kg}{}$ weight in two torsion dynamometers
$$
\begin{align}
m=\pu{ 0.5kg}\implies F=mg=\pu{ 5N} \\
\lvert \vec{F} \rvert =F=\pu{ 5N} \\
F=\sqrt{ F_{x}^{2}+F_{y}^{2} } \\
\vec{F}=(F_{x},F_{y}) \\
\vec{F}=m\vec{g} \\
\text{Equilibrium: } \vec{F}_{tot}=\vec{0} 
\end{align}
$$
![[14 - Dot and Cross Product 2026-12-11 09.31.52.excalidraw|250]]
$$
\begin{align}
 & m\vec{g}+\vec{F}_{1}+\vec{F}_{2}=0 \\
 & \vec{i}\cdot(\dots) & -mg + F_{1y}+F_{2y}=0 \\
 & \vec{j}\cdot(\dots) & 0+F_{1x}+F_{2x}
\end{align}
$$
The easiest case of this is ${}F_{1x}=-F_{2x}{}$, that being symmetrically.
so thanks to the composite vectors along the ${}x{}$ axis needing to cancel each other out, the two forces together will be greater than a single force accomplishing the same effect.
$$
\begin{align}
F_{1}+F_{2}=\sqrt{ F_{1x}^{2}+F_{1y}^{2} }+\sqrt{ F_{2x}^{2}+F_{2y}^{2} }>5N
\end{align}
$$
### Example
The simplification of torque is ${}M=F*d{}$, if we wanna do this with vectors instead ${}\vec{M}=\vec{r}\times \vec{F}{}$
Equilibrium ${}\vec{M}_{tot}=\vec{0}{}$
![[14 - Dot and Cross Product 2026-12-11 09.46.14.excalidraw]]
$$
\begin{align}
\lvert \vec{M} \rvert = \lvert \vec{r}\times \vec{F} \rvert =rF\sin \theta=F\underbrace{ r\sin \theta }_{ d }
\end{align}
$$
![[14 - Dot and Cross Product 2026-12-11 09.54.19.excalidraw]]
$$
\begin{align}
\vec{F}=mg(-\hat{j})
\end{align}
$$
In this situation we let ${}\hat{k}{}$ be rotation, clockwise being into the plane, counter clockwise being out of the plane.
$$
\begin{align}
\hat{k}\cdot(\dots) & m_{1}gx_{1}(-\hat{k})+m_{2}gx_{2}(-\hat{k})=-m_{1}gx_{1}-m_{2}gx_{2}=0 \\
m_{1}x_{1}=-m_{2}x_{2} \\
m_{1}=-\dfrac{x_{2}}{x_{1}}m_{2} \\
\approx +\dfrac{1}{2}m_{2}
\end{align}
$$