## Plugins
- **Problem:** Unable to install plugins on the workstation.  
- **Solution:**
  1. **Right-click the downloaded zip file.**  
     <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_PluginIssue_HowTo.png" alt="Access File Properties" title="Access File Properties" width="300">  
  2. **Ensure the "Unblock" checkbox is ticked in the file properties.**  
     <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_PluginIssue_HowTo_01.png" alt="Unblock File" title="Unblock File" width="300">


## Robot Mesh
- **Problem:** The robot input appears "missing."  

- **Solution:**
  1. **Click the 'libraries' tab.**  
     <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_MissingIssue_HowTo_01.png" alt="Libraries Tab" title="Libraries Tab" width="300">  
  2. **Select 'Universal Robot' and click the 'download' button.**  
     <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_MissingIssue_HowTo_02.png" alt="Download Universal Robot" title="Download Universal Robot" width="300">  
  3. **Choose "UR10" as the robot input.**  
     <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_MissingIssue_HowTo_03.png" alt="Select UR10" title="Select UR10" width="300">


## Communication Channel
- **Problem:** Unable to communicate or send commands to the physical robot.  
- **Solution:**  
  - Verify that both the physical robot and workstation are on the same network. Use the `ping` command in Command Prompt to test the connection.
  <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_PlugingIssue_Ping01.png" alt="Select UR10" title="Select UR10" width="500">

  <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_PlugingIssue_Ping02.png" alt="Select UR10" title="Select UR10" width="500">



- **Alternative Solution:**  
  - Connect the physical robot and workstation directly via an Ethernet cable.  
  - Configure a static IP address through the robot's teach pendant.
