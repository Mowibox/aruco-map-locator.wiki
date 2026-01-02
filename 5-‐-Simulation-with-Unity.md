## Connecting ROS2 with Unity 

To make the connection between ROS2 and Unity, I used the  [`ros_tcp_endpoint`](https://github.com/Unity-Technologies/ROS-TCP-Endpoint) package provided by the Unity Robotics Hub. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/83f8e92a-182c-4f64-95be-b5dd1d6bf5e1" alt="ros_unity_communication">
  <br>
</p>

> A TCP endpoint running as a ROS node, which facilitates message passing to and from Unity and ROS.
> 
> The messages being passed between Unity and ROS are expected to be serialized as ROS would internally serialize them. To achieve this, the MessageGeneration plugin (from the [ROS TCP Connector](https://github.com/Unity-Technologies/ROS-TCP-Connector) repo) can generate C# classes, including serialization and deserialization functions, from ROS .msg files.
> 
> The ROSConnection plugin (also from [ROS TCP Connector](https://github.com/Unity-Technologies/ROS-TCP-Connector)) provides the Unity scripts necessary to publish, subscribe, or call a service.
> 
> — Source: [Unity-Robotics-Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub)

## Unity setup 

Open the [RobotSimulation](https://github.com/Mowibox/aruco-map-locator/tree/main/unity_ws/RobotSimulation) project inside the `unity_ws` in Unity.

First of all, you need to import the `ros_tcp_endpoint` submodule by using the following command inside the repository:

```bash
git submodule update --init --recursive 
```

After rebuilding and resourcing your colcon workspace: 

```bash
source install/setup.bash
colcon build 
source install/setup.bash
```

you'll need at least the following nodes to be active:

`image_publisher`:
```bash
ros2 run image_provider image_publisher
```

`aruco_processing`:
```bash
ros2 run aruco_map_locator aruco_processing
```

`default_server_endpoint`, replacing `<your IP address>` with your ROS machine's IP or hostname:
```bash
ros2 run ros_tcp_endpoint default_server_endpoint --ros-args -p ROS_IP:=<your IP address>
```
You'll also need to replace `0.0.0.0` by your IP Adress in Robotics > ROS Settings:

<p align="center">
    <img width="594" height="367" alt="image" src="https://github.com/user-attachments/assets/45d0947d-02a9-4e29-9c83-b57ef644ace2" alt="ROS Settings in Unity"/>
</p>

Then run the Unity simulation, if everything goes smoothly, you should be able to manipulate your ArUcos tags to control the simulation:

<p align="center">
  <img src="https://github.com/user-attachments/assets/4d031b03-0ae8-4bd2-b61f-fbeac8e6514f" alt="unity_simulation">
  <br>
</p>

> [!TIP]
> By default, the blue robot is linked to the ArUco 1 tag, while the yellow robot is linked to the ArUco 6 tag.  It is possible to modify the identifier of the detected tag in files [unity_ws/RobotSimulationAssets/Scripts/BlueRobot.cs](https://github.com/Mowibox/aruco-map-locator/blob/main/unity_ws/RobotSimulation/Assets/Scripts/BlueRobot.cs) and , [unity_ws/RobotSimulation/Assets/Scripts/YellowRobot.cs](https://github.com/Mowibox/aruco-map-locator/blob/main/unity_ws/RobotSimulation/Assets/Scripts/YellowRobot.cs) respectively.

Example with[`BlueRobot.cs`](https://github.com/Mowibox/aruco-map-locator/blob/main/unity_ws/RobotSimulation/Assets/Scripts/BlueRobot.cs):
```cs
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosPose2D = RosMessageTypes.Pose2d.Pose2DMsg;

public class BlueRobot : MonoBehaviour
{
    public int robotID = 1; // <- Change here!
```

## Troubleshooting

If some components are missing/not working, please refer first to the well written [official setup tutorial](https://github.com/Unity-Technologies/Unity-Robotics-Hub/blob/main/tutorials/ros_unity_integration/setup.md#-ros2-environment) (could be useful to take a look if you want to run the project with docker).

## Launch file

I've created a launch file that lets you launch all the nodes in the project at once, instead of having to open different terminals. 
<p align="center">
  <img src="https://github.com/user-attachments/assets/fc9a008d-6322-4ecf-8de6-4f6863a3ef4b" alt="node_graph">
  <br>
</p>

The following command:
```bash
ros2 launch aruco_map_locator aruco_map_locator_launch.py
```
will launch every node you see on the graph, except for the `image_publisher`, which doesn't have to be launched on the same machine. All you have to do then is launch your node, for example on your Raspberry:
```bash
ros2 run image_provider image_publisher
```

> [!NOTE] 
> For the endpoint server, the launch file automatically retrieves your ROS machine's IP or hostname, so for the time being, note that it may not yet be suitable for use with docker.
