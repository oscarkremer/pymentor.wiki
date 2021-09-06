### Kinematics 

In the physics domain, mechanics can be divided in two main areas: kinematics and dynamics. This package approaches only the modeling of the mentor kinematics. The dynamics is of great interest and very useful to build control laws however it depends on the knowing of variables as mass and inertia moment, which are particularly hard to measure or encounter. 

As defined in the book *Introduction to Robotics*, written by John Craig, kinematics is the science of motion that treads the subjects without regard to the force that cause it. One of the main things manipulator kinematics involves is the study of how the locations of the frames in each joint changes robotic mechanism articulates. This study is also related with find ways to related coordinates in the joint space with coordinates in the Cartesian space, which divides kinematics in:

* Direct kinematics

* Inverse kinematics

#### Direct Kinematics

![](http://latex2png.com/pngs/713c1780982a4a9328056b38d087aba5.png)

![](http://latex2png.com/pngs/dbd63a52c47206db09fcad397faf6728.png)

Para encontrar a relação de transformação T  deve-se inverter a matriz em questão, encontrando a formulação que segue em (\ref{eq:inversa}).

![](http://latex2png.com/pngs/3c78d12c19b59cc15d3b7c371bf8bbd7.png)

Ao considerar um sistema de coordenadas arbitrário $B$ que tenha a mesma orientação do $A$, ao movimentar $B$ com um ângulo $\gamma$ em $X_A$, com um ângulo $\beta$ em $Y_A$ e um $\alpha$ em $Z_A$, adquire-se então a seguinte matriz equivalente para transformação rotacional:

![](http://latex2png.com/pngs/f63877cc549120fe94fd21ed4e471434.png)

Que matricialmente pode ser encontrada sua definição por meio do seguinte desenvolvimento que segue:

![](http://latex2png.com/pngs/d46b84a854ab7e82a0e73c162be34fae.png)

![](http://latex2png.com/pngs/55cf186c19054b50ec11393ee5c41745.png)

![](http://latex2png.com/pngs/19529358ae0bc41aac65a6870c5825f8.png)

Ao retirar medidas do robô Mentor encontra-se os parâmetros de Denavit-Hartenberg que seguem, para os eixos que foram posicionados de acordo com a imagem que segue em anexo. (colocar imagem em anexo)

| *i* |  alpha(*i-1*)  |  a(*i-1*)  |  d(*i*)  | theta(*i*)  |
| ------------------- | ------------------- |  -----------------  |  -----------------  |  -----------------  |
|  1 |  0º |  0 |  0 |  theta<sub>1</sub> |
|  2 |  -90º | 0 |  0 |  theta<sub>1</sub> |
|  3 |  0º |  L_2 |  0 |  theta<sub>1</sub> |
|  4 |  0º |  L_3 |  0 |  theta<sub>1</sub> |
|  5 |  -90º |  0 |  0 |  theta<sub>1</sub> |

<sub>subscript</sub> text.Ao utilizar estes valores na relação \ref{eq:transf} encontra-se as matrizes de transformação do robô, abaixo seguem as mesmas devidamente representadas, uma observação, é que o sistema de coordenada zero fora posicionado junto ao sistema de coordenada 1, e os sistemas 4 e 5 foram posicionados de modo a se sobrepor, com intenção de facilitar o desenvolvimento matemático da cinemática inversa.

![](http://latex2png.com/pngs/556aec6c5f68c848f9690c54fcb06003.png)

![](http://latex2png.com/pngs/9160c6c833e995c61651f98577529936.png)

![](http://latex2png.com/pngs/7141c769375d7636fc84c097fedfeae6.png)

![](http://latex2png.com/pngs/7141c769375d7636fc84c097fedfeae6.png)

![](http://latex2png.com/pngs/3190d2909e2bfae4f1ecaf27badd05bb.png)


Algumas matrizes serão de grande interesse para desenvolver a álgebra da cinemática inversa, por isso encontra-se as relações entre os sistema de coordenadas final e os intermediários. Para isto, segue o desenvolvimento. 

![](http://latex2png.com/pngs/1a6b2c1b4c4b0662a7110a81b65020ed.png)


Onde o que fora desenvolvido, a matriz à direita, é definida como:


Por último então, é possível encontrar a relação entre o último sistema de coordenada e o primeira junta rotacional do Mentor, definida em \ref{eq:frame15} e também em relação ao sistema fixo posicionado na parte superior do cilindro da base. 

![](http://latex2png.com/pngs/62f7e4562bc71b5063d414cfe0328f8e.png)

![](http://latex2png.com/pngs/beb964ba52164a841f98183b4454155d.png)

