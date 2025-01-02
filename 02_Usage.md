The document (Wiki and Grasshopper definition) includes details comments, annotations to help you understand and customise the Grasshopper definition for your specific needs. These scripts were tested using a UR10 cobotic arm.

## Visualisation
Several visualisation techniques have been embedded within the script to help users to easily understand when the robotic arm is encountering any issue.

1. Universal robot had a limitation with how much information can be transmitted at once. The maximum limit is 2000 targets, however there are alternative solution to bypass this issue. The system purposefully designed to alert users when their adjustment has resulted in this. 

<img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Videos/Vid_RoboticMoreThan2000Targets.gif" alt="Alt Text" width="650">

2. 
## Best Practices
The following section illustrates several best practices that I would strongly recommend while using the workflow.

1. Open the grasshopper file in "locked" mode, as this would temporarily disable the computational function. Some computational demanding script can crash Rhino and Grasshopper.

<img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/blob/main/Assets/Images/IMG_BestPractice.png" alt="Alt Text" height="450">



