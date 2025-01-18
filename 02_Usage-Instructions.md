This section elaborates on the function of the Grasshopper definitions.

> [!IMPORTANT]  
> Many components in the Grasshopper definitions reference Rhino geometry. It is strongly recommended to use both assets in tandem to ensure proper functionality.

## Structure of Grasshopper Definitions
The Grasshopper definitions are divided into five main sections:

<img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing_Documentation/blob/main/Assets/Videos/Vid_ExplainingScript.gif" alt="drawing" width="700"/>


### **Section 1**: Design Parameters
This section sets up design parameters related to the robotic system, specifically for the Universal Robot. It includes configuration of the **end-effector**, which is the tool or device attached to the robot's arm used for performing tasks (e.g., Robotiq sanding kits).

### **Section 2**: Task Planning
Here, you define the tasks you want the robot to perform. This involves converting task sequences into a series of target planes.

### **Section 3**: Target Compilation with Home Position
This section compiles the target planes and sets up the robot's home position. The home position is typically a safe configuration where the robot can easily change its end-effector or retrieve the built artifact safely.

### **Section 4**: Communication with the Physical Robot
This section deals with methods for sending commands to the robot. Options include transmitting commands via internet protocol (IP) or exporting robot-specific code (e.g., manufacturer-specific file formats) that can be uploaded to the robot later.

### **Section 5**: Visualization
The final section provides real-time feedback to users, indicating potential issues like operational range violations or limitations in file size for Universal Robots. It also offers tools to simulate robot movements before executing commands on the physical robot.

> [!WARNING]  
> As a rule of thumb, leave **Sections 3** and **5** unchanged unless you have domain expertise.

## Best Practice

Always lock the Grasshopper solver before opening any Grasshopper file to prevent unintended operations or heavy computations that might occur during file loading. To lock the solver:

**Solution A**
1. Open Grasshopper.
2. Go to the `File` menu and select `Preferences`.
3. Under the `Solver` tab, check the option for Disable Solver on Open.

**Solution B**
1. Open Grasshopper.
2. Right click on the canvas.
3. Select `Lock Solver` option before open the Grasshopper definition.

   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_BestPractice.png" alt="Solver" width="500"/>

This ensures a safer and smoother workflow, especially when working with robotic control or computationally intensive tasks.

## Interacting with Design Parameters

Several design parameters have been set up to allow user interaction:

### Canvas Parameters
- **Resolution Across the Working Surface**: You can adjust this parameter as needed to have a greater coverage. However, this means the robotic routine would take a longer time to complete. This parameter is similar across all the grasshopper definitions embedded within this repo.  
   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing_Documentation/blob/main/Assets/Videos/Assets/Videos/Vid_RoboticLinishing_ResolutionAcrossSurface.gif" alt="AcrossSurface" width="500"/>  

- **Offset Plane**: Once the robotic arm completed the path, it be temporary lifted then moved to the next path. 
   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing_Documentation/blob/main/Assets/Videos/Vid_RoboticLinishing_OffsetPlane.gif" alt="OffsetPlane" width="500"/>  

- **Offset From Starting or Ending of Routine**: Before the robotic arm reaches the first target point, it positions itself slightly offset or above the target point. This approach makes it easier for the robot to enter or exit the routine smoothly, without any unpredictable movements.  
   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing_Documentation/blob/main/Assets/Videos/Vid_RoboticLinishing_OffsetFromStartOrEndofRoutine.gif" alt="OffsetPlaneFromTargets" width="500"/>  

## Visualization Section
| Purpose | Description | Link / URL / Image / Gif |
|----------|----------|----------|
| Alert system   | Robots have physical and operational limitations. On the other hand, UR robots have a file size limitations, which can restrict the number of targets that can be sent to the robot in a single operation. To overcome the file size limitation, you can use FTP with FileZilla to transfer the robot's target files. For a step-by-step guide, refer to [this video](https://www.youtube.com/watch?v=reSI5YjHkCU) on installing and using FileZilla. We also embedded a visualization algorithm in the Grasshopper definition to inform you when these limitations are triggered  |    <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Videos/Vid_RoboticMoreThan2000Targets.gif" alt="drawing" width="500"/>|
| Alert system   | Robots inherently have spatial limitations, one of which is kinematic singularities. To address this, our developed system visually highlights such issues by displaying a red mesh whenever the robotic system encounters a problem  |    <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Videos/Vid_RoboticErrorVisualisation.gif" alt="drawing" width="500"/>|
| Visualize Robot Motion    | The visualization tool in Grasshopper allows users to simulate the robot's trajectory. Click **"Visualize Robot Trajectories"** to enable this feature. It is strongly recommended to simulate the movement before sending commands to the physical robot. | <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Videos/Vid_RoboticMotion_Linishing.gif" alt="Animation" width="500"/>|



   