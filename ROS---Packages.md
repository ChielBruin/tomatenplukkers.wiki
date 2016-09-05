# ROS - Packages #
The ros nodes for this project are all part of a package containing other nodes with similar uses. The packages in the project and the nodes that they contain are listed below.  

## debug ##
A package containing nodes that are usefull while debugging the behaviour of the robot, but will not be used in the final product. This package contains nodes for monitoring the state of sensors and the modules, simulating sensor input and visualization tools.
- *TBA*

## hardware ##
A package containing all the nodes that directly communicate with the hardware. Any node outside this package should never use the IO of the hardware.
- *TBA*

## core ##
A package containing all the nodes that create the behaviour of the robot and processes all the data.
- *TBA*