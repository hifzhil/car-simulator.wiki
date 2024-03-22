## What is URDF?

URDF or Universal Robot Description is a standard file for describe your robot. A URDF file is an XML file that the robot is described. Robot contains an link and a joint. An joint has some type :
- Revolute
- Fixed
- Continuous

Joint is commonly used for connecting beetween 2 link. But, some robot tipically look like this structure : 
- a base_link
- a base_to_robot joints
- and a robot link

As the part that connected by a joint, link has 2 type : 
- parent  
- child link

Next, I will explain my structure of an mobile robot. Common car is an Rear Drive Car with a 2 front steering. Like we discuss before, a Rear Wheel is an revolute joint and a steering itself is a revolute. This revolute joint on a steer is connected with an axle. We need connecting the wheel itself with an axle by the revolute joint. Different with the front wheel, the rear wheel it self dont has an axle and using a direct revolute joint. To simple it, look at the image : 

This is an URDF file of it :  





## Xacro
A xacro is the format that make your URDF more clean and easy to maintain. A xacro is an writen like an URDF but with the format file .xacro, with some additional syntax. 


I will explain my model structure at this time. With an xacro format, creating a new mobile robot is a simple. The vehicle_properties.urdf.xacro file describing all your robot dimentions. 