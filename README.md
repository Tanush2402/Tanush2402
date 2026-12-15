# Hi, I'm Tanush

I'm a third-year B.Tech student in Electronics Engineering (VLSI Design and Technology) at SVNIT, Surat. I'm working toward mobile robotics and autonomous systems, especially the problem of a robot knowing where it is when GPS isn't available.

I'm currently a research intern at SVNIT under Dr. Shweta N. Shah on an ISRO-related anti-jamming drone project. My part is the GPS-denied navigation subsystem: visual-inertial odometry with a depth camera, alongside GPS and IMU odometry.

## Projects

- **GPS-denied drone navigation**: ROS 2 Humble with an Intel RealSense T265 for VIO and a D435 for depth, targeting a Jetson. The pipeline goes from EKF sensor fusion to RTAB-Map SLAM, Nav2 and then MAVROS. I'm currently on sensor driver bring-up.
- **Drone simulation stack**: ArduPilot SITL, Gazebo 11, MAVProxy and QGroundControl, flying a simulated Iris quadcopter with a PS4 controller.
- [2D SLAM bot](https://github.com/Tanush2402/ros2-slam-bot): a differential-drive robot mapping indoors with an LD19 LiDAR and SLAM Toolbox on ROS 2 Jazzy, using ESP32 encoder odometry over micro-ROS. Physical mapping tests are next.
- [Differential drive controller](https://github.com/Tanush2402/differential-drive-controller): per-wheel PI speed control on an ESP32, driven from a PS4 controller through ROS 2. Still being calibrated on hardware.
- **Lift-and-drive robot**: ESP32 with a VL53L5CX 8×8 ToF sensor and a BNO085 IMU, using proportional control on distance and pitch. The chassis has three telescopic extensions.
- [ESP32 line follower](https://github.com/Tanush2402/esp32-line-follower): five analog IR sensors with rule-based PWM steering.
- [GPS waypoint navigation](https://github.com/Tanush2402/gps-waypoint-navigation): GPS, IMU and LiDAR sensor experiments for waypoint following.
- [Go to goal](https://github.com/Tanush2402/ros2-go-to-goal) and [motion patterns](https://github.com/Tanush2402/ros2-motion-patterns): ROS 2 C++ control exercises in turtlesim.
- **VLSI floorplanning**: my final-year project with two teammates on automating physical VLSI design. Phase I reviews recent trends in the field.

Smaller ESP32 and Arduino exercises are in [button debounce](https://github.com/Tanush2402/esp32-button-debounce), [ultrasonic distance](https://github.com/Tanush2402/esp32-ultrasonic-distance) and [servo position](https://github.com/Tanush2402/arduino-servo-position). My early ROS 2 practice code is in [Project](https://github.com/Tanush2402/Project).

## What I work with

C, C++, basic Python, ROS 2, micro-ROS, Ubuntu Linux and Git.

ArduPilot SITL, Gazebo, MAVProxy and QGroundControl.

ESP32, Arduino, Raspberry Pi, Intel RealSense cameras, LiDAR, ToF sensors, IMUs, motor drivers and encoders.

## Currently learning

Sensor fusion, visual-inertial odometry and SLAM, tested on real robots and not only in simulation.

Looking for research internships in mobile robotics and autonomous navigation.

[LinkedIn](https://www.linkedin.com/in/sapavat-tanush-chouhan-svnit-a831b9456) · u24ev008@eced.svnit.ac.in
