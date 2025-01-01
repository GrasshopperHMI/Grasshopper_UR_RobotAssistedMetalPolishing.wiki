
Welcome to the Grasshopper_UR_RobotAssistedMetalPolishing wiki!

## Components
- Universal Robot, UR10 (as example).
- Robotiq Sanding Kit.
- Rhinoceros 3D
- Grasshopper

## Environment
- The environment file should contain the following items
  - Robot Workcell
  - Example metal pieces
  - End effector - [Robotiq Sanding Kit](https://robotiq.com/products/sanding-kit)
 
- Given the limited storage capacity on GitHub, high-complexity geometries for the UR's teach pendant and control box have been omitted from the .3dm file. If you wish to include these geometries, the relevant download links are provided below.
- **Note:** Be aware that incorporating complex geometries may require significant computational power, which could reduce the efficiency of your workflow.
  
### Links
[Control Box - E-series](https://www.universal-robots.com/download/mechanical-e-series/control-box/control-box-step-file-cb51-e-series/)

[TeachPendant - E-series](https://www.universal-robots.com/download/mechanical-e-series/teach-pendant/standard-teach-pendant-e-series-step-file/)

[TeachPendant - CB-series](https://www.universal-robots.com/download/mechanical-cb-series/teach-pendant/standard-teach-pendant-cb-series-step-file/)


# Plugins
## **Robot**
- **Purpose:** Facilitates communication between Grasshopper and Universal Robots (UR), enabling control and simulation.  
- **Download:** [Robot Plugin](https://github.com/visose/Robots/releases)  

## **Generation**
- **Purpose:** Provides tools for animations and various robotic fabrication purposes.  
- **Download:** [Generation Plugin](https://www.food4rhino.com/en/app/generation)

---

**Plugin Configuration**

To ensure proper functionality:
1. Download the plugins and place them in Grasshopper's `Libraries` folder.
2. Restart Rhino to load the plugins successfully.  
3. Confirm the plugins are properly installed and accessible in Grasshopper's interface.