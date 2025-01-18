## Interacting with Design Parameters

Several design parameters have been set up to allow user interaction. The design parameters for robotic linishing task and robotic metal polishing task are relatively similar.

### Canvas Parameters
- **Resolution Across the Working Surface**: You can adjust this parameter as needed to have a greater coverage. However, this means the robotic routine would take a longer time to complete. This parameter is similar across all the grasshopper definitions embedded within this repo.  
   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing_Documentation/blob/main/Assets/Videos/Vid_RoboticLinishing_ResolutionAcrossSurface.gif" alt="AcrossSurface" width="500"/>  

- **Offset Plane**: Once the robotic arm completed the path, it be temporary lifted then moved to the next path. 
   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing_Documentation/blob/main/Assets/Videos/Vid_RoboticLinishing_OffsetPlane.gif" alt="OffsetPlane" width="500"/>  

- **Offset From Starting or Ending of Routine**: Before the robotic arm reaches the first target point, it positions itself slightly offset or above the target point. This approach makes it easier for the robot to enter or exit the routine smoothly, without any unpredictable movements.  
   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing_Documentation/blob/main/Assets/Videos/Vid_RoboticLinishing_OffsetFromStartOrEndofRoutine.gif" alt="OffsetPlaneFromTargets" width="500"/>  

## Visualization Section
| Purpose | Description | Link / URL / Image / Gif |
|----------|----------|----------|
| Alert system   | Robots have physical and operational limitations. On the other hand, UR robots have a file size limitations, which can restrict the number of targets that can be sent to the robot in a single operation. To overcome the file size limitation, you can use FTP with FileZilla to transfer the robot's target files. For a step-by-step guide, refer to [this video](https://www.youtube.com/watch?v=reSI5YjHkCU) on installing and using FileZilla. We also embedded a visualization algorithm in the Grasshopper definition to inform you when these limitations are triggered  |    <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Videos/Vid_RoboticMoreThan2000Targets.gif" alt="toomuch" width="500"/>|
| Alert system   | Robots inherently have spatial limitations, one of which is kinematic singularities. To address this, our developed system visually highlights such issues by displaying a red mesh whenever the robotic system encounters a problem  |    <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Videos/Vid_RoboticErrorVisualisation.gif" alt="error" width="500"/>|
| Visualize Robot Motion    | The visualization tool in Grasshopper allows users to simulate the robot's trajectory. Click **"Visualize Robot Trajectories"** to enable this feature. It is strongly recommended to simulate the movement before sending commands to the physical robot. | <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing_Documentation/blob/main/Assets/Videos/Vid_RoboticLinishing_Simulation.gif" alt="Animation" width="500"/>|

## Computational Logic
The general computational logic for robotic sketching involves the following steps: 
 
<img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Videos/Vid_RoboticMotion.gif" alt="movement" width="500"/>  

1. The robotic arm moves to the starting point of a curve.
2. It sketches along the curve using the defined target points.
3. Once the final target point on the curve is reached, the robotic arm exits the curve.
4. This process is repeated for each subsequent curve until the final curve is completed.
5. After completing all curves, the robotic arm returns to its home position.

## Assigning Tool Center Point (TCP)
The tool center point (TCP) is referred to the exact point in space where the cobot's tool interacts with its environment. This point is typically defined relative to the end effector of the robotic arm. In most robotic fabrication routines, the TCP remains constant throughout the process, ensuring consistent tool paths and repeatability. However, working on complex geometries with nooks and crannies, or seams along metal pieces, require dynamic adjustment of the TCP. By modifying the TCP's location, the robot can adapt its tool's interaction point to reach these hard-to-access areas effectively, without compromising the overall trajectory or risking collisions.  

<img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing_Documentation/blob/main/Assets/Videos/Vid_RoboticPolishingComputationalLogic.gif" alt="TCP" width="500"/>  

In our Robotic Polishing - Grasshopper definition, we dynamically assign the TCP locations allows the robot to navigate the workcell safely and efficiently, avoiding unintended collisions with surrounding elements.


> [!NOTE]
> It’s worth noting that while the repository demonstrates TCP adjustments to enhance functionality, additional sensors, such as force-torque sensors, can be integrated to monitor and control the pressure applied on the working surface. However, such sensors are not included in this repository."
