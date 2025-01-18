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



   