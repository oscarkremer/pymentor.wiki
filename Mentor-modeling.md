In the physics domain, mechanics can be divided in two main areas: kinematics and dynamics. This package approaches only the modeling of the mentor kinematics. The dynamics is of great interest and very useful to build control laws however it depends on the knowing of variables as mass and inertia moment, which are particularly hard to measure or encounter. 

As defined in the book *Introduction to Robotics*, written by John Craig, kinematics is the science of motion that treads the subjects without regard to the force that cause it. One of the main things manipulator kinematics involves is the study of how the locations of the frames in each joint changes robotic mechanism articulates. This study is also related with find ways to related coordinates in the joint space with coordinates in the Cartesian space, which divides kinematics in:

* Direct kinematics

* Inverse kinematics

#### Direct Kinematics

The direct kinematics is the sub-area of manipulator kinematics responsible to find position and orientation of each frame of a robotic manipulator in Cartesian space knowing the position in the joint space. The position and orientation of a frame i can be encountered considering the Denavit-Hartenberg parameters using the following equations:

* <img src="http://latex2png.com/pngs/dbd63a52c47206db09fcad397faf6728.png" alt="drawing" width="270"/>


* <img src="http://latex2png.com/pngs/713c1780982a4a9328056b38d087aba5.png" alt="drawing" width="500"/>

To encounter the complete transformation matrix T, one can use the vector P and matrix R to create a upper triangular matrix, which its inverse matrix returns:

<img src="http://latex2png.com/pngs/3c78d12c19b59cc15d3b7c371bf8bbd7.png" alt="drawing" width="400"/>

During the modeling of a robot is of great importance to be familiar with the rotation matrix that can be created considering the angles a frame forms with X, Y and Z axis.  considerar um sistema de coordenadas arbitrário $B$ que tenha a mesma orientação do $A$, ao movimentar $B$ com um ângulo $\gamma$ em $X_A$, com um ângulo $\beta$ em $Y_A$ e um $\alpha$ em $Z_A$, adquire-se então a seguinte matriz equivalente para transformação rotacional:


<img src="http://latex2png.com/pngs/f63877cc549120fe94fd21ed4e471434.png" alt="drawing" width="400"/>

Para encontrar a relação de transformação T  deve-se inverter a matriz em questão, encontrando a formulação que segue em (\ref{eq:inversa}).


Ao considerar um sistema de coordenadas arbitrário $B$ que tenha a mesma orientação do $A$, ao movimentar $B$ com um ângulo $\gamma$ em $X_A$, com um ângulo $\beta$ em $Y_A$ e um $\alpha$ em $Z_A$, adquire-se então a seguinte matriz equivalente para transformação rotacional:


Que matricialmente pode ser encontrada sua definição por meio do seguinte desenvolvimento que segue:

Ao retirar medidas do robô Mentor encontra-se os parâmetros de Denavit-Hartenberg que seguem, para os eixos que foram posicionados de acordo com a imagem que segue em anexo. (colocar imagem em anexo)

| *i* |  alpha(*i-1*)  |  a(*i-1*)  |  d(*i*)  | theta(*i*)  |
| ------------------- | ------------------- |  -----------------  |  -----------------  |  -----------------  |
|  1 |  0º |  0 |  0 |  theta<sub>1</sub> |
|  2 |  -90º | 0 |  0 |  theta<sub>1</sub> |
|  3 |  0º |  L<sub>2</sub> |  0 |  theta<sub>1</sub> |
|  4 |  0º |  L<sub>3</sub> |  0 |  theta<sub>1</sub> |
|  5 |  -90º |  0 |  0 |  theta<sub>1</sub> |

<sub>subscript</sub> text.Ao utilizar estes valores na relação \ref{eq:transf} encontra-se as matrizes de transformação do robô, abaixo seguem as mesmas devidamente representadas, uma observação, é que o sistema de coordenada zero fora posicionado junto ao sistema de coordenada 1, e os sistemas 4 e 5 foram posicionados de modo a se sobrepor, com intenção de facilitar o desenvolvimento matemático da cinemática inversa.

Algumas matrizes serão de grande interesse para desenvolver a álgebra da cinemática inversa, por isso encontra-se as relações entre os sistema de coordenadas final e os intermediários. Para isto, segue o desenvolvimento. 

Onde o que fora desenvolvido, a matriz à direita, é definida como:

#### Inverse Kinematics

O conhecimento das matrizes de transformação de coordenadas permite realizar o desenvolvimento do processo de cinemática inversa do Mentor, permitindo assim que seja feito o desenvolvimento de (\ref{eq:inversa_cinematica1}). 


$$
{}_{5}^{0}T = {}_{1}^{0}T {}_{2}^{1}T  {}_{3}^{2}T  {}_{4}^{3}T  {}_{5}^{4}T 
$$

$$
T^{0}_{5} = 
\begin{bmatrix}
r_{11} &  r_{12} &  r_{13}  &  p_x \\
r_{21} &  r_{22} &  r_{23}  &  p_y \\
r_{31} &  r_{32} &  r_{33}  &  p_z \\
  0    &     0   &    0     &   1  \\
\end{bmatrix}
$$

\begin{equation}\label{eq:inversa_cinematica1}
[{}_{1}^{0}T]^{-1}  \textrm{   } {}_{5}^{0}T =  {}_{2}^{1}T  {}_{3}^{2}T  {}_{4}^{3}T  {}_{5}^{4}T = {}_{5}^{1}T 
\end{equation}

A inversa $[{}_{1}^{0}T]^{-1}$ pode ser encontrada por meio das matriz da seção anterior junto com a aplicação da relação \ref{eq:inversa}, que permite o desenvolvimento da relação como segue abaixo:

$$
\begin{bmatrix}
 c_{1}  &  s_1  &  0  &  0 \\
 -s_1   &  c_1  &  0  &  0 \\
  0     &   0   &  1  &  0 \\
  0     &   0   &  0  &  1 \\
\end{bmatrix}
\begin{bmatrix}
r_{11}  &  r_{12}  &  r_{13}  &  p_x  \\
r_{21}  &  r_{22}  &  r_{23}  &  p_y  \\
r_{31}  &  r_{32}  &  r_{33}  &  p_z  \\
  0     &    0     &    0     &   1   \\
\end{bmatrix}
=
\begin{bmatrix}
c_{234} c_5     &  - c_{234} s_5   & - s_{234}   &  c_2 L_2 + c_{23} L_3  \\
-s_5            &      -c_5        &     0       &     0                  \\
  - s_{234}c_5  &   s_{234}s_5     &     0       & -s_2 L_2 - s_{23} L_3  \\
    0           &      0           &     0       &     1                  \\
\end{bmatrix}
$$

Por meio da formulação obtém-se a seguinte igualdade para desenvolver:

\begin{equation} \label{eq:inversa1}
-s_1 p_x + c_1 p_y = 0 
\end{equation}

Com transformações trigonométricas de modo a obter $p_x = \rho \cos \phi$ e $p_y = \rho \sin \phi $ e as definições (\ref{eq:relacaotrig1}) e \ref{eq:relacaotrig2}) adquire-se (\ref{eq:inversa1})

\begin{equation} \label{eq:relacaotrig1}
    \rho = \sqrt{p_{x}^2 + p_{y}^2}
\end{equation}

\begin{equation} \label{eq:relacaotrig2}
    \phi = \arctan{\frac{p_{y}}{p_{x}}}
\end{equation}

\begin{equation}
c_1 s \phi - s_1 c \phi = 0 
\end{equation}

Com a propriedade do seno da diferença dos ângulos obtém-se então:

\begin{equation} 
\sin(\phi - \theta_1) = 0 
\end{equation}

E também,

\begin{equation} 
\cos(\phi - \theta_1) = 1 
\end{equation}

\begin{equation}
\phi - \theta_1 = n\pi 
\end{equation}

Com o uso de (\ref{eq:relacaotrig2}) tem-se a formulação para a primeira junta. 

\begin{equation}\label{eq:inversa1}
\theta_1 = \arctan\Big(\frac{p_y}{p_x}\Big) - n\pi
\end{equation}

Ao utilizar-se agora a relação que define o posicionamento no eixo X e visto que o valor do ângulo $\theta_1$ fora encontrado:

\begin{equation} \label{eq:inversa2}
c_1 p_x  + s_1 p_y = c_2 L_2 + c_{23} L_3
\end{equation}

Junto com a relação para a coordenada $p_z$:

\begin{equation} \label{eq:inversa3}
- p_z = s_2 L_2 + s_{23}L_3 
\end{equation}

Eleva-se ambas relações ao quadrado e desenvolve-se:

\begin{equation} \label{eq:inversa4}
c_{1}^{2}p_{x}^{2} + 2 c_{1}s_{1}p_{x}p_{z} + s_{1}^{2}p_{y}^{2} = c_{2}^{2}L_{2}^{2}  + 2 c_{2} c_{23} L_{2} L_{3} + c_{23}^{2}L_{3}^{2} 
\end{equation}

\begin{equation} \label{eq:inversa5}
p_{z}^{2} = s_{2}^{2}L_{2}^{2} + 2 s_{2} s_{23} L_{2} L_{3} +  s_{23}^{2}L_{3}^{2}   
\end{equation}

Com a definição (\ref{eq:inversa1}) o desenvolvimento segue com:

$$
s_{1}^{2} p_{x}^{2} - 2 c_1 s_1 p_x p_y + c_{1}^{2} p_{y}^{2} = 0 
$$

Com a soma das últimas relações definidas torna-se fácil a conclusão para que seja encontrado $\theta_3$ 

\begin{equation}
p_{x}^{2} + p_{y}^{2} + p_{z}^{2} = L_{2}^{2} + L_{3}^{2} + 2 c_3 L_2 L _3 
\end{equation}

\begin{equation}
\theta_3  = \arccos\Big(\frac{p_{x}^{2} + p_{y}^{2} + p_{z}^{2} - L_{2}^{2} - L_{3}^{2}}{2 L_2 L _3 }\Big) 
\end{equation}

\begin{equation}\label{eq:inversa6}
[{}_{3}^{0}T]^{-1} \textrm{  } {}_{5}^{0}T  =
\begin{bmatrix}
c_4 c_5  &  -c_4 s_5  &  -s_4   &  L_3 \\
s_4  c_5 &  -s_4 s_5  &   c_4   &   0  \\
  -s_5   &      -c_5  &    0    &   0  \\
    0    &      0     &    0    &   1  \\
\end{bmatrix}
\end{equation}

A matriz ${}_{3}^{0}T$ pode ser encontrada por meio da multiplicação ${}_{1}^{0}T {}_{2}^{1}T {}_{3}^{2}T$, como segue abaixo:

$$
{}_{3}^{0}T = 
\begin{bmatrix}
c_1  &  -s_1  &   0   &  0   \\
s_1  &   c_1  &   0   &  0   \\
0    &    0   &   1   &  0   \\
0    &    0   &   0   &  1   \\
\end{bmatrix}
\begin{bmatrix}
c_2  &   -s_2  &  0  &     0  \\
  0  &    0    &  1  &     0  \\
-s_2 &  -c_2   &  0  &     0  \\
0    &    0    &  0  &     1  \\
\end{bmatrix}   
\begin{bmatrix}
c_3 & -s_3  &   0  &  L_2 \\
s_3 &  c_3  &   0  &   0  \\
 0  &   0   &   1  &   0  \\
 0  &   0   &   0  &   1  \\
\end{bmatrix}
$$

$$
{}_{3}^{0}T = 
\begin{bmatrix}
c_1  &  -s_1  &   0   &  0   \\
s_1  &   c_1  &   0   &  0   \\
0    &    0   &   1   &  0   \\
0    &    0   &   0   &  1   \\
\end{bmatrix}
\begin{bmatrix}
c_{23}  &   -s_{23} &  0  &  c_2 L_2  \\
  0     &     0     &  1  &     0  \\
-s_{23} &  -c_{23}  &  0  &  -s_2 L_2  \\
0    &    0    &  0  &     1  \\
\end{bmatrix}   
$$

$$
{}_{3}^{0}T = 
\begin{bmatrix}
c_1 c_{23}  &  -c_1 s_{23}  &   -s_1   & c_1 c_2 L_2  \\
s_1 c_{23}  &   -s_1 s_{23}  &   c_1   &  s_1 c_2 L_2   \\
-s_{23}    &    -c_{23}   &    0    &  -s_2 L_2   \\
0    &    0   &   0   &  1   \\
\end{bmatrix}
$$

$$
[{}_{3}^{0}T]^{-1} = 
\begin{bmatrix}
c_1 c_{23}  &   s_1 c_{23}  &   -s_{23}   & -c_3 L_2   \\
-c_1 s_{23} &   -s_1 s_{23} &   -c_{23}   & s_{3}L_{2}  \\
-s_1        &    c_1        &     0       &    0       \\
0           &    0          &     0       &    1       \\
\end{bmatrix}
$$

Ao retornar para a relação (\ref{eq:inversa6}) desenvolve-se então do seguinte modo:

\begin{equation}\label{eq:cinematica_multi}
\begin{bmatrix}
c_1 c_{23}  &   s_1 c_{23}  &   -s_{23}   & -c_3 L_2   \\
-c_1 s_{23} &   -s_1 s_{23} &   -c_{23}   & s_{3}L_{2}  \\
-s_1        &    c_1        &     0       &    0       \\
0           &    0          &     0       &    1       \\
\end{bmatrix}
\begin{bmatrix}
r_{11}  &  r_{12}  &  r_{13}  &  p_x  \\
r_{21}  &  r_{22}  &  r_{23}  &  p_y  \\
r_{31}  &  r_{32}  &  r_{33}  &  p_z  \\
  0     &    0     &    0     &   1   \\
\end{bmatrix}
=
\begin{bmatrix}
c_4 c_5  &  -c_4 s_5  &  -s_4   &  L_3 \\
s_4  c_5 &  -s_4 s_5  &   c_4   &   0  \\
  -s_5   &      -c_5  &    0    &   0  \\
    0    &      0     &    0    &   1  \\
\end{bmatrix}
\end{equation}

Efetua-se as multiplicações referentes as posições $p_x$ e $p_y$ da matriz e assim são obtidas o par de equações a seguir.

\begin{equation}\label{eq:angulo23cos}
    c_{23}(c_1 p_x + s_1  p_y)   -s_{23} p_z -c_3 L_2 = L_3
\end{equation}

\begin{equation}
    -c_1 s_{23} p_x - s_1 s_{23} p_y - c_{23} p_z+ s_3 L_2 = 0
\end{equation}

Resolve-se o sistema o como variáveis de interesse $c_{23}$ e $s_{23}$, obtendo-se assim $\theta_2 + \theta_3$.

\begin{equation}
   c_{23} =  \frac{-c_1 s_{23} p_x - s_1 s_{23} p_y  + s_3 L_2}{p_z}
\end{equation}

Substituindo em (\ref{eq:angulo23cos}):

\begin{equation}
c_{23}(c_1 p_x + s_1  p_y)   -s_{23} p_z -c_3 L_2 = L_3 
\end{equation}

\begin{equation}
 \Big(  \frac{-c_1 s_{23} p_x - s_1 s_{23} p_y  + s_3 L_2}{p_z}  \Big)(c_1 p_x + s_1  p_y)   -s_{23} p_z -c_3 L_2 = L_3 
\end{equation}

$$
    (-c_1 s_{23} p_x - s_1 s_{23} p_y  + s_3 L_2)(c_1 p_x + s_1  p_y)   -s_{23} p_{z}^{2} - c_3 L_2 p_z = p_z L_3
$$

$$
(-s_{23} (c_1 p_x + s_1 p_y)  + s_3 L_2)(c_1 p_x + s_1  p_y)   -s_{23} p_{z}^{2} - c_3 L_2 p_z = p_z L_3
$$

$$
-s_{23} (c_1 p_x + s_1 p_y)^{2}  + s_3 L_2(c_1 p_x + s_1  p_y)   -s_{23} p_{z}^{2} - c_3 L_2 p_z = p_z L_3
$$

$$
s_{23} (c_1 p_x + s_1 p_y)^{2}   + s_{23} p_{z}^{2} = - c_3 L_2 p_z - p_z L_3  + s_3 L_2(c_1 p_x + s_1  p_y) 
$$

$$
s_{23} = \frac{(-c_3 L_2 - L_3)p_z + s_3 L_2(c_1 p_x + s_1  p_y)}{ (c_1 p_x + s_1 p_y)^{2}   +  p_{z}^{2}} 
$$

\begin{equation}
  \theta_2 + \theta_3 =  \arcsin\Big( \frac{(-c_3 L_2 - L_3)p_z + s_3 L_2(c_1 p_x + s_1  p_y)}{ (c_1 p_x + s_1 p_y)^{2}   +  p_{z}^{2}}\Big)
\end{equation}

Para encontrar os dois últimos ângulo se tornam essenciais as informações de orientação do robô, pressupõem-se então que estas são conhecidas e prossegue-se para a etapa final da resolução da cinemática inversa. 

$$
c_1 c_{23} r_{13} + s_1 c_{23} r_{23} - s_{23} r_{33}  = -s_4
$$

Logo, o ângulo é encontrado de modo claro. 

\begin{equation}
\theta_4 = \arcsin(s_{23} r_{33} -c_1 c_{23} r_{13} - s_1 c_{23} r_{23} )
\end{equation}

Por último, o ângulo encontrado para a última junta será especificado por meio da multiplicação mostrada em (\ref{eq:cinematica_multi}):

![](http://latex2png.com/pngs/ffc6aa73eb52074a05ffad1382d5068b.png)

\theta_5 = \arcsin(s_1 r_{11} - c_1 r_{21})

