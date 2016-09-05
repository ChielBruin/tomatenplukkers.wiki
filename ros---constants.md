#ROS - Constants#
In the ROS nodes many constants are used to encode and decode the messages sent on various channels. This way they form a simple implementation of an enum. This allows for small messages and maintains readable code. 

Each package/node should have a 'consts.hpp' file containing all the relevant constants and their values.