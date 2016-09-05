#ROS - Channels#

This page contains an overview of all the used channels, their properties and uses.  
The channels are split in three categories: send, receive and proces:
- Sending channels will send data to the hardware (for example to the engines)
- Receiving channels will receive data from the hardware (for example sensor data)
- Processing channels will transfer processed data (for example positions of recognized objects). 

The following list contains all the used channels divided in these three categories:

**Send**
- *TBA*

**Receive**
- *TBA*

**Proces**
- [example] (#example)

###<a name="example">example</a>###
This channel is an example and should be removed once a real channel is added.   
Message type: [geometry_msgs/Twist]
- `linear.x` = The linear (forward) speed of the robot.
- `angular.z` = The angular (turning) speed of the robot, where negative values are to the right and positive values are to the left.



[geometry_msgs/Twist]: http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html