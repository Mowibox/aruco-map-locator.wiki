## Before building the project

Certain parameters must be checked in various files to ensure that ROS nodes are operational:

***

### `ROS_DOMAIN_ID` variable environment

Before you can communicate your Raspberry with your computing unit using ROS2, make sure that the value of the environment variable `ROS_DOMAIN_ID` is identical on both machines by displaying it as follows:

```bash
echo $ROS_DOMAIN_ID
```

If `ROS_DOMAIN_ID` is different on your machines or missing, you can assign it a value with the command:

```bash
export ROS_DOMAIN_ID=42 # replacing 42 with the value of your choice
```
The value must be identical on both machines.

> [!TIP]
> To avoid having to set `ROS_DOMAIN_ID` every time you open a new terminal, you should add it permanently to your shell configuration file on the Raspberry Pi. To do this, edit the `.bashrc` file:

```bash
nano ~/.bashrc
```
Add the following line at the end of the file:

```bash
export ROS_DOMAIN_ID=42 # as an example
```

Save and reload the configuration:

```bash
source ~/.bashrc
```

From now on, `ROS_DOMAIN_ID` will be set automatically for every new terminal session.

***

### In the **image_provider** package

Check the first lines of the [image_publisher.cpp file](https://github.com/Mowibox/aruco-map-locator/blob/main/ros2_ws/src/image_provider/src/image_publisher.cpp):

```cpp
// Frame dimensions
const int FRAME_WIDTH = 320;
const int FRAME_HEIGHT = 240;
```
You must be sure that the frame dimensions match the size specified during calibration (as explained [here](https://github.com/Mowibox/aruco-map-locator/wiki/3-%E2%80%90-Camera-calibration#adjusting-parameters)).

***

### In the **aruco_map_locator** package

Check the first lines of the [params.py file](https://github.com/Mowibox/aruco-map-locator/blob/main/ros2_ws/src/aruco_map_locator/aruco_map_locator/params.py):

```python
ROBOT_RADIUS = 0.01  # The robot radius for vizualization (m)
ROBOT_HEIGHT = 0.035  # The robot height (m)

MARKER_SIZE = 0.02  # Marker size (m)
WORLD_SIZE = [0.30, 0.20]  # World dimensions (w, h), (m)

# Aruco real-world coordinates ID:[x, y] (m)
MARKER_POSITIONS = {
    20: [0.06, 0.14],
    21: [0.24, 0.14],
    22: [0.06, 0.06],
    23: [0.24, 0.06],
}

WEIGHT_HMTX = 0.75  # Weight for the homography matrix position estimation
WEIGHT_PNP = 0.25  # Weight for the PnP posiiton estimation

# For visualization purposes (robot_pose_in_map)
IMAGE_WIDTH = 600  # Image width (px)
IMAGE_HEIGHT = 400  # Image height (px)
```
Adjust the above parameters to suit your needs.

***

## Building the project

Once the parameters have been set, you'll need to source the project: 
```bash
source /opt/ros/jazzy/setup.bash
```

Then, go to the root of the `ros2_ws folder` and build the project with `colcon`:

```bash
colcon build --symlink-install
```
> [!IMPORTANT]
> _If you've only installed the ROS 2 base packages (`ros-jazzy-ros-base`), you'll need to install the OpenCV library in addition with this command:_

```bash
sudo apt install libopencv-dev
```

### Running the nodes

Start by sourcing the project:

```bash
source install/setup.bash
```

The `image_publisher` node lets you start the camera feed:

```bash
ros2 run image_provider image_publisher
```

You can observe the camera feed with the `image_subscriber` node:
```bash
ros2 run image_provider image_subscriber
```

Start the ArUcos processing can be done with the following command:
```bash
ros2 run aruco_map_locator aruco_processing
```
This node will publish on three different topics:

*** 

#### aruco_frame
This topic allows you to view the marker poses on the ArUcos tags detected in the camera stream. 
You can use `image_susbcriber` with the topic name as parameter:

```bash
ros2 run image_provider image_subscriber --ros-args -r __node:=image_subscriber_1 -p topic:=aruco_frame
```

_Note: If you are running different `image_subsriber` nodes, they must have different names to avoid conflicts (done with the flag `-r __node:=NODE_NAME`)_

*** 

#### robot_pose_in_frame

For any ArUco tag detected in the scene that is not one of the 4 reference tags, this topic displays the pose ($x, y, \theta_z$) of these tags on an image. The color of the robots depends on the tag ID detected (1 to 5 = Blue; 6 to 10 = Yellow):

```bash
ros2 run image_provider image_subscriber --ros-args -r __node:=image_subscriber_2 -p topic:=robot_pose_in_frame
```

***

#### robot_pose

This topic retrieves tag information in the form of a custom ROS message:

`Pose2D.msg`
```
int32 marker_id
float32 x
float32 y
float32 theta
```
This information is used to simulate robots in a [Unity environment](https://github.com/Mowibox/aruco-map-locator/wiki/5-%E2%80%90-Simulation-with-Unity).

<p align="center">
  <img src="https://github.com/user-attachments/assets/fc9a008d-6322-4ecf-8de6-4f6863a3ef4b" alt="node_graph">
  <br>
</p>