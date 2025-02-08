The [French Robotics Cup](https://www.coupederobotique.fr/) is a national competition organized by the Planète Sciences association, where teams of students and robotics enthusiasts design robots and pit them against each other in 100-second matches, where the aim is to perform a variety of actions on a defined game board.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0a4decc0-0435-4747-9afb-1c5d388eae46" alt="French Robotics Cup 2024" width="500">
  <br>
  <em>French Robotics Cup 2024</em>
</p>

The rules change every year, requiring modifications to the robots' actuators and strategies. But certain constraints remain over the years: each robot must evolve completely autonomously on the playmat (it must have its own energy sources, actuators, sensors and intelligence). 

<p align="center">
  <img src="https://github.com/user-attachments/assets/89068c70-ab4f-40ba-b047-b7b7b9790fb3" alt="The 2025 playmat" width="900">
  <br>
  <em>The 2025 playmat</em>
</p>

That's why it's vital for the robot to be able to localize itself in space precisely, in order to locate play elements as well as opposing robots. Different methods are used by the teams: lidar detection, ultrasonic sensors, odometry... the method explored in this project is vision.

<p align="center">
  <img src="https://github.com/user-attachments/assets/795da38f-da2c-493f-b448-4b62055f0cec" alt="ArUco tags" width="300">
  <br>
  <em>ArUco tags</em>
</p>

Since 2023, the playmat has featured 4 [ArUco tags](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html) in predetermined positions on the table. In addition, it is mandatory for teams to equip their robot with a beacon mast which also has an ArUco tag at its top. The idea is to exploit these different tags with a camera to extract the robot's poses throughout the match.





