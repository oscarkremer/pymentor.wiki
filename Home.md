Welcome to the mentor wiki!

<img src="http://www.sciweavers.org/tex2img.php?eq=%7B%7D_%7Bi%7D%5E%7Bi-1%7DT%20%3D%20%0A%5Cbegin%7Bbmatrix%7D%0A%20%20%20%20%5Ccos%28%5Ctheta_i%29%20%20%26%20-%5Csin%28%5Ctheta_i%29%20%26%200%20%26%20a_%7Bi-1%7D%20%5C%5C%0A%20%20%20%20%5Csin%28%5Ctheta_i%29%20%5Ccos%28%5Calpha_%7Bi-1%7D%29%20%20%26%20%5Ccos%28%5Ctheta_i%29%20%5Ccos%28%5Calpha_%7Bi-1%7D%29%20%26%20-%5Csin%20%28%5Calpha_%7Bi-1%7D%29%20%26%20-%5Csin%20%28%5Calpha_%7Bi-1%7D%29%20d_i%5C%5C%0A%20%20%20%20%5Csin%28%5Ctheta_i%29%20%5Csin%28%5Calpha_%7Bi-1%7D%29%20%20%26%20%5Ccos%28%5Ctheta_i%29%20%5Csin%20%28%5Calpha_%7Bi-1%7D%29%20%26%20%5Ccos%20%28%5Calpha_%7Bi-1%7D%29%20%26%20%5Ccos%20%28%5Calpha_%7Bi-1%7D%29%20d_i%5C%5C%0A%20%20%20%200%20%26%200%20%26%200%20%26%201%20%0A%5Cend%7Bbmatrix%7D%0A&bc=Transparent&fc=White&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="{}_{i}^{i-1}T = \begin{bmatrix}    \cos(\theta_i)  & -\sin(\theta_i) & 0 & a_{i-1} \\    \sin(\theta_i) \cos(\alpha_{i-1})  & \cos(\theta_i) \cos(\alpha_{i-1}) & -\sin (\alpha_{i-1}) & -\sin (\alpha_{i-1}) d_i\\    \sin(\theta_i) \sin(\alpha_{i-1})  & \cos(\theta_i) \sin (\alpha_{i-1}) & \cos (\alpha_{i-1}) & \cos (\alpha_{i-1}) d_i\\    0 & 0 & 0 & 1 \end{bmatrix}" width="594" height="79" />

\begin{equation} \label{eq:rot}
{}_{i}^{i-1}R = 
\begin{bmatrix}
    \cos(\theta_i)  & -\sin(\theta_i) & 0  \\
    \sin(\theta_i) \cos(\alpha_{i-1})  & \cos(\theta_i) \cos(\alpha_{i-1}) & -\sin (\alpha_{i-1}) \\
    \sin(\theta_i) \sin(\alpha_{i-1})  & \cos(\theta_i) \sin (\alpha_{i-1}) & \cos (\alpha_{i-1}) 
\end{bmatrix}
\end{equation}

\begin{equation} \label{eq:pos}
{}_{ }^{i-1}P_{iORG} = 
\begin{bmatrix}
    a_{i-1} \\
   -\sin (\alpha_{i-1}) d_i\\
  \cos (\alpha_{i-1}) d_i\\
     1 
\end{bmatrix}
\end{equation}

\section{Definição da Matriz Inversa}
\label{sec:2}

Para encontrar a relação de ${}_{i-1}^{i}T $ deve-se inverter a matriz em questão, encontrando a formulação que segue em (\ref{eq:inversa}).

\begin{equation}\label{eq:inversa}
[{}_{i}^{i-1}T]^{-1} ={}_{i-1}^{i}T
\left[
\begin{array}{c|c}
    {}_{i}^{i-1}R^{T} & -{}_{i}^{i-1}R^{T}\textrm{   }{}_{}^{i-1}P_{iORG} \\ \hline
    [0 \textrm{   } 0 \textrm{   } 0] & 1 \\
\end{array}
\right]
\end{equation}

\section{X-Y-Z Fixed Angles}
\label{sec:3}

Ao considerar um sistema de coordenadas arbitrário $B$ que tenha a mesma orientação do $A$, ao movimentar $B$ com um ângulo $\gamma$ em $X_A$, com um ângulo $\beta$ em $Y_A$ e um $\alpha$ em $Z_A$, adquire-se então a seguinte matriz equivalente para transformação rotacional:

\begin{equation}\label{eq:xyz_fixed}
   {}_{B}^{A}R_{XYZ}(\gamma, \beta, \alpha) = R_{Z}( \alpha)R_{Y}(\beta)R_{X}(\gamma)
\end{equation}

Que matricialmente pode ser encontrada sua definição por meio do seguinte desenvolvimento que segue:

$$
    {}_{B}^{A}R_{XYZ}(\gamma, \beta, \alpha) = 
       \begin{bmatrix}
    c\alpha  & -s\alpha & 0  \\
    s\alpha  & c\alpha  & 0   \\
       0     &    0     & 1\\
\end{bmatrix}
       \begin{bmatrix}
    c\beta &  0   & s\beta  \\
       0   &  1   & 0   \\
    -s\beta &  0   & c\beta\\
\end{bmatrix}
       \begin{bmatrix}
       1   &     0    &  0  \\
       0   & c\gamma  &  -s\gamma   \\
       0   &    s\gamma     &  c\gamma\\
\end{bmatrix}
$$

$$
    {}_{B}^{A}R_{XYZ}(\gamma, \beta, \alpha) = 
\begin{bmatrix}
    c\alpha c\beta  & -s\alpha  & c\alpha s\beta \\
    s\alpha c\beta  &  c\alpha  & s\alpha s\beta \\
       -s\beta      &    0      & c\beta         \\
\end{bmatrix}
\begin{bmatrix}
       1   &     0    &  0  \\
       0   & c\gamma  &  -s\gamma   \\
       0   &    s\gamma     &  c\gamma\\
\end{bmatrix}
$$

\begin{equation}
{}_{B}^{A}R_{XYZ}(\gamma, \beta, \alpha) = 
\begin{bmatrix}
    c\alpha c\beta  &  c\alpha s\beta s\gamma - s\alpha c\gamma  & c\alpha s\beta c\gamma + s\alpha s\gamma \\
    s\alpha c\beta  &  s\alpha s\beta s\gamma + c\alpha c\gamma  & s\alpha s\beta c\gamma - c\alpha s\gamma \\
       -s\beta      &                   c\beta s\gamma           &                 c\beta  c\gamma          \\
\end{bmatrix}
\end{equation}

\chapter{Cinemática Direta}

Ao retirar medidas do robô Mentor encontra-se os parâmetros de Denavit-Hartenberg que seguem, para os eixos que foram posicionados de acordo com a imagem que segue em anexo. (colocar imagem em anexo)

\begin{table}[!htb]
    \centering
    \begin{tabular}{c|c|c|c|c}
        $i$ & $\alpha_{i-1}$ & $a_{i-1}$ & $d_{i}$  & $\theta_{i}$ \\ \hline
         1  & $0$º           &  $0$      &  $0$     & $\theta_{1}$ \\ \hline
         2  & $-90$º         & $0$       &  $0$     & $\theta_{2}$ \\ \hline
         3  & $0$º           & $L_2$     &  $0$     & $\theta_{3}$ \\ \hline
         4  & $0$º           & $L_3$     &  $0$     & $\theta_{4}$ \\ \hline
         5  & $-90$º         & $0$       &  $0$     & $\theta_{5}$ \\ \hline
    \end{tabular}
    \caption{Parâmetros de Denavit-Hartenberg para robô Mentor}
    \label{tab:my_label}
\end{table}

Ao utilizar estes valores na relação \ref{eq:transf} encontra-se as matrizes de transformação do robô, abaixo seguem as mesmas devidamente representadas, uma observação, é que o sistema de coordenada zero fora posicionado junto ao sistema de coordenada 1, e os sistemas 4 e 5 foram posicionados de modo a se sobrepor, com intenção de facilitar o desenvolvimento matemático da cinemática inversa.

$$
{}_{5}^{4}T = 
\begin{bmatrix}
c_5             &     -s_5        &         0    &      a_4       \\ 
s_5 c\alpha_4   &  c_5 c\alpha_4  & -s\alpha_4  & -s\alpha_4 d_5 \\   
s_5 s\alpha_4   &  c_5 s\alpha_4  &  c\alpha_4  &  c\alpha_4 d_5  \\
  0             &       0         &        0     &    1            \\
\end{bmatrix} 
= 
\begin{bmatrix}
c_5    &  -s_5  &  0  &    0   \\ 
 0     &   0    &  1  &    0   \\   
- s_5  &  -c_5  &  0  &    0     \\
  0    &    0   &  0  &    1     \\
\end{bmatrix} 
$$

$$
{}_{4}^{3}T = 
\begin{bmatrix}
c_4           &        -s_4        &      0        &    a_3           \\
s_4 c\alpha_3 &    c_4 c\alpha_3   &  -s\alpha_3   & -s\alpha_3 d_4   \\
s_4 s\alpha_3 &    c_4 s\alpha_3   &  c\alpha_3    &   c\alpha_3 d_4  \\
  0           &         0          &      0        &     1            \\
\end{bmatrix}
= 
\begin{bmatrix}
c_4  &  -s_4    &   0    &   L_3           \\
s_4  &   c_4    &   0    &   0   \\
 0   &    0     &   1    &   0  \\
 0   &    0     &   0    &   1            \\
\end{bmatrix}
$$        

$$
{}_{3}^{2}T = 
\begin{bmatrix}
c_3            &        -s_3       &     0         &  a_2           \\
s_3 c\alpha_2  &  c_3  c \alpha_2  & - s \alpha_2  & -s\alpha_2 d_3 \\
s_3 s\alpha_2  &  c_3  s \alpha_2  &  c \alpha_2   & c \alpha_2 d_3 \\
  0            &          0        &     0         &       1        \\
\end{bmatrix}
=
\begin{bmatrix}
c_3 & -s_3  &   0  &  L_2 \\
s_3 &  c_3  &   0  &   0  \\
 0  &   0   &   1  &   0  \\
 0  &   0   &   0  &   1  \\
\end{bmatrix}
$$ 

$$
{}_{2}^{1}T =
\begin{bmatrix}
c_2             &   -s_2         &     0       &     a_1       \\
s_2 c\alpha_1   &  c_2 c\alpha_1 &  -s\alpha_1 & -s\alpha_1 d_2 \\
s_2 s\alpha_1   &  c_2 s\alpha_1 &  c\alpha_1  &  c\alpha_1 d_2 \\
0               &       0        &      0      &      1         \\
\end{bmatrix}   
=
\begin{bmatrix}
c_2  &   -s_2  &  0  &     0  \\
  0  &    0    &  1  &     0  \\
-s_2 &  -c_2   &  0  &     0  \\
0    &    0    &  0  &     1  \\
\end{bmatrix}   
$$


$$
{}_{1}^{0}T = 
\begin{bmatrix}
c_1            &      -s_1       &     0          &         a_0      \\
s_1 c\alpha_0  &  c_1 c\alpha_0  & -s\alpha_0     &  -s\alpha_0 d_1  \\
s_1 s\alpha_0  &  c_1 s\alpha_0  &  c\alpha_0     &  c\alpha_0 d_1   \\
      0        &        0        &       0        &      1           \\
\end{bmatrix}
=
\begin{bmatrix}
c_1  &  -s_1  &   0   &  0   \\
s_1  &   c_1  &   0   &  0   \\
0    &    0   &   1   &  0   \\
0    &    0   &   0   &  1   \\
\end{bmatrix}
$$

\section{Matrizes Intermediárias - Notação Simplificada}

Algumas matrizes serão de grande interesse para desenvolver a álgebra da cinemática inversa, por isso encontra-se as relações entre os sistema de coordenadas final e os intermediários. Para isto, segue o desenvolvimento. 

\begin{equation}
{}_{5}^{1}T = {}_{2}^{1}T {}_{3}^{2}T {}_{4}^{3}T {}_{5}^{4}T
\end{equation}


$$
{}_{5}^{1}T = 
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
\begin{bmatrix}
c_4  &  -s_4    &   0    &   L_3           \\
s_4  &   c_4    &   0    &   0   \\
 0   &    0     &   1    &   0  \\
 0   &    0     &   0    &   1            \\
\end{bmatrix}
\begin{bmatrix}
c_5    &  -s_5  &  0  &    0   \\ 
 0     &   0    &  1  &    0   \\   
- s_5  &  -c_5  &  0  &    0     \\
  0    &    0   &  0  &    1     \\
\end{bmatrix}
$$

$$
{}_{5}^{1}T =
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
\begin{bmatrix}
c_4 c_5  &  -c_4 s_5  &  -s_4   &     L_3  \\
s_4  c_5 &  -s_4 s_5  &   c_4   &      0   \\
  -s_5   &      -c_5  &    0    &      0   \\
    0    &      0     &    0    &      1   \\
\end{bmatrix}
$$

Onde o que fora desenvolvido, a matriz à direita, é definida como:

\begin{equation}
{}_{5}^{3}T = 
\begin{bmatrix}
c_4 c_5  &  -c_4 s_5  &  -s_4   &  L_3 \\
s_4  c_5 &  -s_4 s_5  &   c_4   &   0  \\
  -s_5   &      -c_5  &    0    &   0  \\
    0    &      0     &    0    &   1  \\
\end{bmatrix}
\end{equation}

$$
{}_{5}^{2}T = 
\begin{bmatrix}
c_2  &   -s_2  &  0  &     0  \\
  0  &    0    &  1  &     0  \\
-s_2 &  -c_2   &  0  &     0  \\
0    &    0    &  0  &     1  \\
\end{bmatrix} 
\begin{bmatrix}
c_3 c_4 c_5 - s_3 s_4  c_5  & - c_3 c_4 s_5 + s_3 s_4 s_5   & -c_3 s_4 - s_3 c_4    &  L_2  + c_3L_3   \\
 s_3 c_4 c_5 + c_3 s_4 c_5  &  - s_3 c_4 s_5 - c_3 s_4 s_5  &   c_3 c_4 - s_3 s_4   &  s_3 L_3  \\
  -s_5                      &      -c_5                     &          0            &       0     \\
    0                       &               0               &          0            &       1     \\
\end{bmatrix}
$$

Por meio de simplificações trigonométricas antes de prosseguir com o desenvolvimento, tem-se então:

\begin{equation}
{}_{5}^{2}T = 
\begin{bmatrix}
c_{34} c_5   &  - c_{34} s_5 & -s_{34} &  L_2 + c_3L_3   \\
s_{34}c_5   &  - s_{34} s_5  &   c_{34}   &  s_3 L_3  \\
  -s_5   &      -c_5  &    0    &      0     \\
    0    &      0     &    0    &      1     \\
\end{bmatrix}
\end{equation}

Por último então, é possível encontrar a relação entre o último sistema de coordenada e o primeira junta rotacional do Mentor, definida em \ref{eq:frame15} e também em relação ao sistema fixo posicionado na parte superior do cilindro da base. 

$$
{}_{5}^{1}T = 
\begin{bmatrix}
c_2  &   -s_2  &  0  &     0  \\
  0  &    0    &  1  &     0  \\
-s_2 &  -c_2   &  0  &     0  \\
0    &    0    &  0  &     1  \\
\end{bmatrix} 
\begin{bmatrix}
c_{34} c_5   &  - c_{34} s_5 & -s_{34} &  L_2 + c_3L_3   \\
s_{34}c_5   &  - s_{34} s_5  &   c_{34}   &  s_3 L_3 \\
  -s_5   &      -c_5  &    0    &      0     \\
    0    &      0     &    0    &      1     \\
\end{bmatrix}
$$

\begin{equation}\label{eq:frame15}
{}_{5}^{1}T = 
\begin{bmatrix}
c_{234} c_5     &  - c_{234} s_5   & - s_{234}   &  c_2 L_2 + c_{23} L_3   \\
-s_5            &      -c_5        &     0       &      0                                \\
  - s_{234}c_5  &   s_{234}s_5     &     0       &  -s_2 L_2 - s_{23} L_3  \\
    0           &      0           &     0       &      1     \\
\end{bmatrix}
\end{equation}

\begin{equation}\label{eq:frame05-des}
{}_{5}^{0}T = {}_{1}^{0}T {}_{5}^{1}T = 
\begin{bmatrix}
c_1  &  -s_1  &   0   &  0   \\
s_1  &   c_1  &   0   &  0   \\
0    &    0   &   1   &  0   \\
0    &    0   &   0   &  1   \\
\end{bmatrix}
\begin{bmatrix}
c_{234} c_5     &  - c_{234} s_5   & - s_{234}   &  c_2 L_2 + c_{23} L_3   \\
-s_5            &      -c_5        &     0       &      0                                \\
  - s_{234}c_5  &   s_{234}s_5     &     0       &  -s_2 L_2 - s_{23} L_3  \\
    0           &      0           &     0       &      1     \\
\end{bmatrix}
\end{equation}

\begin{equation}\label{eq:frame05}
{}_{5}^{0}T = 
\begin{bmatrix}
c_1 c_{234} c_5 + s_1 s_5 & -c_1 c_{234}s_5+s_1c_5 &-c_1s_{234} &c_1c_2 L_2+c_1c_{23}L_3   \\
s_1 c_{234}c_5 -c_1 s_5 & -s_1 c_{234} s_5 -c_1 c_5 &  -s_1 s_{234} & s_1 c_2 L_2 + s_1c_{23}L_3 \\
  - s_{234}c_5  &   s_{234}s_5     &     0       &  -s_2 L_2 - s_{23} L_3  \\
    0           &      0           &     0       &      1     \\
\end{bmatrix}
\end{equation}



\chapter{Cinemática Inversa}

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

\begin{equation}
-s_1 r_{11} + c_1 r_{21} = - s_5
\end{equation}

\begin{equation}
\theta_5 = \arcsin(s_1 r_{11} - c_1 r_{21})
\end{equation}

\chapter{Geração de Trajetória}
A geração de trajetória é um passo importante na hora de criar o caminho que ligará dois pontos no espaço, podendo ser a posição inicial e a final - alvo, por exemplo. Uma das formas de criar uma função para ligar dois pontos é um polinômio interpolador. Esse tem a seguinte forma:
\begin{equation}
    p(x) = a_0 + a_1 x + a_2 x^2 + a_3 x^3 + ... + a_n x^n
\end{equation}

Genericamente o polinômio pode ter qualquer grau, mas, por questões computacionais, geralmente os termos são reduzidos.

\section{Pontos e Condições Iniciais}

Os polinômios que interpolam os valore das juntas são trajetórias de fácil geração para um robô, logo para encontrar estes se torna necessário que seja encontrado cada coeficiente do polinômio para, então, entender o comportamento da função. Então, como primeira observação, o número de pontos usados para gerar um polinômio não garante o seu grau, mas, necessariamente, há um mínimo de $n$ pontos para ter um polinômio de grau $n-1$.

\begin{equation}
    {O}_{p(x)} - 1 \le n_{pontos}
\end{equation}

Além de pontos como entradas, podemos ter, também, derivadas de ordem que não ultrapasse, nem seja igual ao grau do polinômio - até porque derivar a função até o seu grau resultaria em zero. 

Utilizando o seguinte exemplo: 
\begin{equation}
    \theta(t_0) = \theta_0  \quad \theta(t_1) = \theta_1 \quad \theta(t_2) = \theta_2
\end{equation}

\begin{equation}
    \theta(t) = a_0 + a_1 t + a_2 t^2
\end{equation}

A resolução será um sistema linear com a mesma ordem do polinômio:

\begin{equation}
    \theta_0(t_0) = a_0 + a_1 t_0 + a_2 t_0^2 + a_3 t_0^3
\end{equation}

\begin{equation}
    \theta_1(t_1) = a_0 + a_1 t_1 + a_2 t_1^2 + a_3 t_1^3
\end{equation}


\begin{equation}
    \dot{\theta_0(t_0)} = a_1 + 2 a_2 t_0 + 3 a_3 t_0^2
\end{equation}

\begin{equation}
    \theta_1(t_1) = a_1 + 2a_2 t_1 + 3a_3 t_1^2
\end{equation}


O que resulta na seguinte matriz.

\begin{equation}
    \begin{bmatrix}
1 & t_0 & t_0^2 & t_0^3\\
1 & t_1 & t_1^2 & t_1^3\\
0 & 1 & 2 t_0 & 3t_0^2\\
0 & 1 & 2 t_1 & 3t_1^2\\
\end{bmatrix}
\begin{bmatrix}
a_0 \\ a_1 \\ a_2 \\ a_3
\end{bmatrix}
=
\begin{bmatrix}
\theta_0\\\theta_1\\\dot{\theta_0}\\\dot{\theta_1}
\end{bmatrix}
\end{equation}

Logo um polinômio pode ser definido completamente por 6 valores, sendo:

$$
(\theta_0,\theta_1, \dot{\theta_0}, \dot{\theta_1}, t_0, t_1)
$$


\section{Distância Percorrida}