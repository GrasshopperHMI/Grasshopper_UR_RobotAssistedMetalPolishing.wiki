## Plugins
### **Problem:**
Unable to install plugins on the workstation.

### **Solution:**
1. **Right-click the downloaded ZIP file to access its properties.**  
   ![Access File Properties](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_PluginIssue_HowTo.png "Access File Properties")  

2. **In the file properties window, check the "Unblock" box (if present).**  
   ![Unblock File](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_PluginIssue_HowTo_01.png "Unblock File")  

---

## Robot Mesh
### **Problem:**
The robot input appears as "missing."

### **Solution:**
1. **Open the 'Libraries' tab in the application.**  
   ![Libraries Tab](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_MissingIssue_HowTo_01.png "Libraries Tab")  

2. **Select 'Universal Robot' and click the 'Download' button.**  
   ![Download Universal Robot](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_MissingIssue_HowTo_02.png "Download Universal Robot")  

3. **Set "UR10" as the robot input.**  
   ![Select UR10](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_MissingIssue_HowTo_03.png "Select UR10")  

---

## Communication Channel
### **Problem:**
Unable to communicate or send commands to the physical robot.

### **Potential Cause:**
The cobot and your workstation are not connected to the same network.

### **Troubleshooting Procedure:**
1. **Use the `ping` command to test connectivity:**
   - Open Command Prompt by typing "command prompt" in the search bar.
   - Enter the `ping` command followed by the cobot's IP address.  
     ![Ping Command](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_PlugingIssue_Ping01.png "Ping Command")  

2. **Interpret the ping results:**
   - If the ping is successful, the cobot and workstation are on the same network.  
     ![Ping Successful](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_PlugingIssue_Ping02.png "Ping Successful")  

### **Alternative Solution:**
1. Connect the cobot and workstation directly using an Ethernet cable.
2. Use the robot's teach pendant to set a static IP address.
