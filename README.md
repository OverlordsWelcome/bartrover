# BartRover
BartRover is a 6WD differential drive controlled bot built in ROS2

<img width="5712" height="4284" alt="IMG_5194" src="https://github.com/user-attachments/assets/5329814e-e580-4b08-80ed-16172c33dbbc" />

Build and code is based heavily on the tutorials of Articulated Robotics: https://articulatedrobotics.xyz/  (Shout-out, one of the best ROS2 tutorials out there)!

Build 003  
ROS2 version: Jazzy  
Ubuntu: 24.xx Noble  

NOTE - currently updating to ROS2 Jazzy to utilize New Gazebo (Harmonic) and Ubuntu Noble as well as Docker development.

(Reference Docker Devcontainer also on Github).


Capabilities: remote control via ros2_control, camera and lidar sensors.  Future builds (plans) to add self navigation.
Launch files for both simulation and real bot also concurrently launch foxglove_bridge.
Joystick/gamepad capability by default with optional keyboard launch command.

Concurrent requirements (place packages in src directory):

	[This Repository]
	git clone -b Jazzy https://github.com/yeagerninja/bartrover

	[Concurrent Requirements]
	camera_ros
	git clone https://github.com/YJ0528/diffdrive_arduino
	libcamera
	git clone https://github.com/joshnewans/serial
	git clone https://github.com/Slamtec/sllidar_ros2.git

	[Optional]
	git clone https://github.com/yeagerninja/ROS2_devcontainer


Simulation:

My launch codes (commands):
	
 	ros2 launch bartrover launch_sim.launch.py
 
 	[optional] ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/diff_cont/cmd_vel_keyboard
 
  
<img width="969" height="523" alt="image" src="https://github.com/user-attachments/assets/b0963c8a-0949-4d92-960f-0a322ba05157" />


Real Robot:

My launch codes (commands):

	ros2 launch bartrover launch_robot.launch.py

<img width="1986" height="918" alt="bartrover_circuit_B3" src="https://github.com/user-attachments/assets/fb7c69e9-810f-490d-a36a-027baae437a3" />

