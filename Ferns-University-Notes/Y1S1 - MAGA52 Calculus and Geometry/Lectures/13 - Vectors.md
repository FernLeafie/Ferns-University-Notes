# Vectors
We can use Cartesian coordinates to express points
$$
\begin{align}
A\times B=\{ (a,b), a \in A,b \in B \} \\
\mathbb{R}^{2}=\mathbb{R}\times \mathbb{R}=\{ (x,y): x,y \in \mathbb{R} \}
\end{align}
$$
These can be represented as points in a two dimensional plane, where ${}x{}$ and ${}y{}$ are two perpendicular number axis that help describe all points when points are broken up into them.
Three dimensional space can be represented this way, viewed as a volume, here we add a third axis called ${}z{}$, perpendicular to the first plane.
$$
\begin{align}
\mathbb{R}^{3}=\mathbb{R}\times \mathbb{R}\times \mathbb{R}=\{ (x,y,z): x,y,z \in \mathbb{R} \}
\end{align}
$$
We can also use Cartesian coordinates to represent spaces of higher dimensions, although those can't be represented visually.
### Example Force
Physics see a high use of vectors, in all cases where something has a quantity and a direction, for example force, acceleration, and speed.
A value without a direction, but just a quantity is called a scalar.
**Definition:** A vector is an angled distance (norm)
So they have a direction and a size
![[13 - Vectors 2026-12-10 08.44.56.excalidraw]]
We can describe the vector by components
$$
\begin{align}
\vec{v} =(x,y)= x\vec{i}+y\vec{j}
\end{align}
$$
The components here are ${}\vec{i}=(1,0){}$ and ${}\vec{j}=(0,1){}$, which are vectors of a length of one, perpendicular to each other. So called base vectors, used for constructing vectors. 
We can get the length of a vector through the Pythagorean theorem.
$$
\begin{align}
|\vec{v}|=\sqrt{ x^{2}+y^{2} }
\end{align}
$$
This turns our vector into a single value representing the length.
A vector of length one is called a *unit vector*. And is annotated with a hat instead of an arrow above, base vectors can also be represented using a hat, but doesn't have to be.
$$
\begin{align}
\hat{v}=\dfrac{1}{|\vec{v}|}\hat{v}=\left( \dfrac{x}{|\vec{v}|}, \dfrac{y}{|\vec{v}|} \right)
\end{align}
$$
$$
\begin{align}
|\hat{v}|=1
\end{align}
$$
${}\vec{v}{}$ is called a positional vector if the start point is ${}(0,0){}$

If ${}\vec{u}||\vec{v}{}$ and ${}|\vec{u}|=|\vec{v}|{}$, then ${}\vec{u}=\vec{v}{}$.
${}||{}$ means they're parallel. So if two vectors are parallel and have the same length, they are the same.
## Addition and Subtraction
![[13 - Vectors 2026-12-10 08.46.34.excalidraw]]
$$
\begin{align}
\vec{F}=\vec{F}_{1}+\vec{F}_{2} \\
\vec{G}=\vec{F}_{2}-\vec{F}_{1}
\end{align}
$$
We can also use the same logic for 3D vectors, we just do it one axis at a time. The third base  vector here is ${}\vec{k}{}$ for the ${}z{}$ axis.
$$
\begin{align}
\vec{F}_{1}=x_{1}\vec{i}+y_{1}\vec{j}+z_{1}\vec{k} \\
\vec{F}_{2}=x_{2}\vec{i}+y_{2}\vec{j}+z_{2}\vec{k} \\
\vec{G}=(x_{2}-x_{1})\vec{i}+(y_{2}-y_{1})\vec{j}+(z_{2}-z_{1})\vec{k}
\end{align}
$$
## Constructing a Vector from Points
We can construct a vector through subtraction if we have two positional vectors, ending in the vectors starting point, and ending point.
![[13 - Vectors 2026-12-10 08.59.11.excalidraw]]
$$
\vec{u}=\text{ending point}-\text{beginning point}
$$
### Example
#### A
${}A=(-2,3), B=(1,1){}$
Give the vector ${}\vec{AB}{}$ and ${}\vec{BA}{}$
$$
\begin{align}
\vec{u}=\overrightarrow{AB}=(1,1)-(-2,3) \\
=(-1(-2),1-3) \\
=(3,-2)=3\vec{i}-2\vec{j} \\
\overrightarrow{BA}=(-3,2)=-3\vec{i}+2\vec{j}
\end{align}
$$
#### B
Draw the vector ${}\vec{u}=3\vec{i}-2\vec{j}{}$
![[13 - Vectors 2026-12-10 09.04.27.excalidraw]]
#### C
$$
\begin{align}
|\vec{u}|=\sqrt{ 3^{2}+(-2)^{2} }=\sqrt{ 9+4 }=\sqrt{ 13 } \\
\hat{u}=\dfrac{1}{\sqrt{ 13 }}(3\vec{i}-2\vec{j})=\dfrac{3}{\sqrt{ 13 }}\vec{i}-\dfrac{2}{\sqrt{ 13 }}\vec{j}
\end{align}
$$

We can express the distance between A and B as ${}d(A,B){}$, this is the same as the length of the vector between those two points.
$$
\begin{align}
d(A,B)=|\overrightarrow{AB}|=|\overrightarrow{BA}|
\end{align}
$$
$$
\begin{align}
|\overrightarrow{AB}|=\sqrt{ (-2-1)^{2}+(3-1)^{2} }=\sqrt{ (-3)^{2}+2^{2} }=\sqrt{ 9+4 }=\sqrt{ 13 }
\end{align}
$$
## Vector Algebra
There are several rules when it comes to vector algebra
$$
\begin{align}
\vec{v}_{1}=x_{1}\vec{i}+y_{1}\vec{j}+z_{1}\vec{k} \\
\vec{v}_{2}=x_{2}\vec{i}+y_{2}\vec{j}+z_{2}\vec{k}
\end{align}
$$
### 1
Addition of vectors, which is still commutative
$$
\begin{align}
\vec{v}_{1}+\vec{v}_{2}=(x_{1}+x_{2})\vec{i}+(y_{1}+y_{2})\vec{j}+(z_{1}+z_{2})\vec{k} \\
\vec{v}_{1}+\vec{v}_{2}=\vec{v}_{2}+\vec{v}_{1}
\end{align}
$$
### 2
Subtraction of vectors
$$
\begin{align}
\vec{v}_{1}+\vec{v}_{2}=(x_{1}-x_{2})\vec{i}+(y_{1}-y_{2})\vec{j}+(z_{1}-z_{2})\vec{k}
\end{align}
$$
### 3
Scalar multiplication
$$
\begin{align}
c\vec{v}=cx_{1}\vec{i}+cy_{1}\vec{j}+cz_{1}\vec{k}
\end{align}
$$
### 4
The zero vector, a vector with the length of ${}0{}$ has no direction, all vectors of the length of ${}0{}$ are the same.
$$
\begin{align}
\vec{0}=0\vec{i}+0\vec{j}+0\vec{k} \\
\vec{v}+\vec{0}=\vec{0}+\vec{v}=\vec{v} \\
|\vec{v}|=0\iff \vec{v}=0\vec{i}+0\vec{j}+0\vec{k}=\vec{0}
\end{align}
$$
### 5
The triangle inequality
$$
\begin{align}
|\vec{v_{1}}+\vec{v}_{2}| \leqslant |\vec{v}_{1}|+|\vec{v}_{2}|
\end{align}
$$
### Example
The scalar product can be used for projecting vectors onto other vectors.
![[13 - Vectors 2026-12-10 09.33.27.excalidraw|200]]
$$
\begin{align}
\cos\theta=\dfrac{|\vec{F}_{1}|}{|\vec{F}|} \\
|\vec{F}_{1}|=|\vec{F}|\cos \theta
\end{align}
$$
## Dot Product
Otherwise, known as scalar product
![[13 - Vectors 2026-12-10 09.40.07.excalidraw]]
$$
\begin{align}
\vec{u}\cdot \vec{v}=|\vec{u}||\vec{v}|\cos \theta
\end{align}
$$
$$
\begin{align}
\vec{u}=x_{1}\vec{i}+y_{1}\vec{j}+z_{1}\vec{k} \\
\vec{v}=x_{2}\vec{i}+y_{2}\vec{j}+z_{2}\vec{k} \\
\vec{u}\cdot \vec{v}=x_{1}x_{2}+y_{1}y_{2}+z_{1}z_{2}
\end{align}
$$
When writing it out like this we can quite easily see that it's both commutative, and distributive, much like multiplication.
$$
\begin{align}
\vec{v}\cdot \vec{u}=\vec{u}\cdot \vec{v} \\
\vec{v}\cdot(\vec{u}+\vec{w})=\vec{v}\cdot \vec{u}+\vec{v}\cdot \vec{w}
\end{align}
$$

$$
\begin{align}
\vec{u}\cdot \vec{u}=|\vec{u}||\vec{u}|\cos(0)=|\vec{u}|^{2}
\end{align}
$$
$$
\begin{align}
|\vec{u}|=\sqrt{ \vec{u}\cdot \vec{u} }
\end{align}
$$
### Example
$$
\begin{align}
\vec{u}=5\vec{i}+4\vec{j}+3\vec{k} \\
\vec{v}=-4\vec{i}+3\vec{j}-6\vec{k}
\end{align}
$$
Calculate the angle between ${}\vec{u}{}$ and ${}\vec{v}{}$
#### Solution
$$
\begin{align}
\begin{cases}
\vec{u}\cdot \vec{v}=|\vec{u}||\vec{v}|\cos \theta \\ 
\vec{u}\cdot \vec{v}=x_{1}x_{2}+y_{1}y_{2}+z_{1}z_{2}
\end{cases} \\
=5(-4)+4\times 3+3(-5) \\
=-20+12-15=-35+12=-23 \\
 \\
\vec{u}=\sqrt{ 5^{2}+5^{2}+3^{2} }=\sqrt{ 25+16+9 }=\sqrt{ 50 }=5\sqrt{ 2 } \\
|\vec{v}|=\sqrt{ (-4)^{2}+3^{2}+(-5)^{2} }=5\sqrt{ 2 } \\
 \\
5\sqrt{ 2 }\times 5\sqrt{ 2 }\cos \theta=-23 \\
\cos \theta=-\dfrac{23}{50} \\
\theta=\arccos\left( -\dfrac{23}{50} \right) \in \left( \dfrac{\pi}{2},\pi \right)
\end{align}
$$
![[13 - Vectors 2026-12-10 09.51.59.excalidraw]]
