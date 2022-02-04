In the physics domain, mechanics can be divided in two main areas: kinematics and dynamics. This package approaches only the modeling of the mentor kinematics. The dynamics is of great interest and very useful to build control laws however it depends on the knowing of variables as mass and inertia moment, which are particularly hard to measure or encounter. 

As defined in the book *Introduction to Robotics*, written by John Craig, kinematics is the science of motion that treads the subjects without regard to the force that cause it. One of the main things manipulator kinematics involves is the study of how the locations of the frames in each joint changes robotic mechanism articulates. This study is also related with find ways to related coordinates in the joint space with coordinates in the Cartesian space, which divides kinematics in:

* Direct kinematics

* Inverse kinematics

$$ x = 2^a $$

#### Direct Kinematics

The direct kinematics is the sub-area of manipulator kinematics responsible to find position and orientation of each frame of a robotic manipulator in Cartesian space knowing the position in the joint space. The position and orientation of a frame i can be encountered considering the Denavit-Hartenberg parameters using the following equations:

* <img src="http://latex2png.com/pngs/dbd63a52c47206db09fcad397faf6728.png" alt="drawing" width="270"/>


* <img src="http://latex2png.com/pngs/713c1780982a4a9328056b38d087aba5.png" alt="drawing" width="500"/>

To encounter the complete transformation matrix T, one can use the vector P and matrix R to create a upper triangular matrix, which its inverse matrix returns:

<img src="http://latex2png.com/pngs/3c78d12c19b59cc15d3b7c371bf8bbd7.png" alt="drawing" width="400"/>

During the modeling of a robot is of great importance to be familiar with the rotation matrix that can be created considering the angles a frame forms with X, Y and Z axis.

<img src="http://latex2png.com/pngs/f63877cc549120fe94fd21ed4e471434.png" alt="drawing" width="400"/>

For the Mentor robotic arm, the Denavit-Hartenberg paremeters are:

| *i* |  alpha(*i-1*)  |  a(*i-1*)  |  d(*i*)  | theta(*i*)  |
| ------------------- | ------------------- |  -----------------  |  -----------------  |  -----------------  |
|  1 |  0º |  0 |  0 |  theta<sub>1</sub> |
|  2 |  -90º | 0 |  0 |  theta<sub>1</sub> |
|  3 |  0º |  L<sub>2</sub> |  0 |  theta<sub>1</sub> |
|  4 |  0º |  L<sub>3</sub> |  0 |  theta<sub>1</sub> |
|  5 |  -90º |  0 |  0 |  theta<sub>1</sub> |

#### Inverse Kinematics

The knowledge of all transformation matrix allows one to encounter something entitled as inverse kinematics, the capability of encountering the joint angles from a robot from its orientation and position. Inverse kinematics is a much more difficult study when compared with direct kinematics. 

First, for direct kinematics knowing the Denavit-Hartenberg conducts one to the transformation matrix without difficulties, and the explicit formulation are known applicable for all types of robots. Inverse kinematics varies according to the robot, and doesn't exist a generic guideline to solve it.
