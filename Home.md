Welcome to the car-simulator wiki!

# Introduction 
In developing autonomous algorithms, sometimes we need to model something we need. Many robot models are available on open source, but sometimes we need our own models. In this wiki, I will explain my steps in modeling and simulating robots with Robot Operating System (RVIZ) and Gazebo.

In this project, I will create an easy ROS work environment so that many people can learn and build this project together. As for the model that I have developed, it is a mobile robot with ackermann steering configuration. to simulate my model in the gazebo, I tried to match the data type to drive this same car as Carla Simulator. My main goal in this first model is for everyone to try to develop their own node even if they don't have a computer compatible with Carla Simulator. Expectation. after trying my model, we can deploy the same node in Carla Simulator (with some additional minor configurations).

This project based on Ros and Gazebo and I also create an RVIZ model, here they are : 
- RVIZ

![](https://github.com/hifzhil/car-simulator/blob/main/Documentation/Image/rviz.png)

- Gazebo

![](https://github.com/hifzhil/car-simulator/blob/main/Documentation/Image/Gazebo.png)

# Highlighted Features
- Example Node

An example node to control a Car at Gazebo Simulator, with some preconfigured waypoints
- Sensor Plugins

A plugins for wrapping all the sensor that available on the first model. 
- ROS controller plugins

A plugins that needed for interfacing a controller that available on the first model with steering and throttle aspects. User can use any of ackermann formula to configuring this.

- Carla Interface Plugins

You can run the same node with the Carla Simulator in this project.


So, this is my reference for these project :
- SD Twizy Car
- Carla Simulator
- Autonomous Modeling
- Velodyne Simulator