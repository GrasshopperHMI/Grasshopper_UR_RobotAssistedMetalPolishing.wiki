
Welcome to the Grasshopper_UR_RobotAssistedMetalPolishing wiki!

## Components
- Universal Robot, UR10 (as example).
- Robotiq Sanding Kit.
- Rhinoceros 3D
- Grasshopper

## Connecting to the Robot

> Begin by powering on and starting the robott.

1. Once the robot is fully powered on, connect an ethernet cable from your computer to the ethernet port in the robot's control box.

2. Set up a LAN with a [static IP address](https://pureinfotech.com/set-static-ip-address-windows-10/) on the same network as the UR robot.

    -  Here is [how to find](https://robodk.com/doc/en/Robots-Universal-Robots.html#UR-IP) the robot's IP address.

3. Do a [`ping` test](https://www.hellotech.com/guide/for/how-to-do-a-ping-test-windows-10) to check your connectivity.

> `Windows Users`: if the ping test fails, your firewall is likely blocking incoming and/or outgoing connections. See troubleshouting tips [here](https://windowsreport.com/windows-10-unable-to-ping-other-computers/#:~:text=What%20can%20I%20do%20if%20I%20can%E2%80%99t%20ping%20other%20computers%20in%20Windows%2010%3F).

4. Once you get a response from the `ping`, you are ready to send a program to the robot.

5. When you are ready to receive a program from Grasshopper, put the robot into [`Remote` mode](https://robodk.com/doc/en/Robots-Universal-Robots-How-enable-Remote-Control-URe.html).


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


## References

### Universal Robot How-Tos

- [Programming Robots in Grasshopper | Robots Plugin for Universal Robots](https://www.youtube.com/watch?v=vAe47zN-d48&list=PLqtxhH1qb3Mw5A_YbvHDfrq4DNNfLtcW-) video tutorials by [@robin-gdwl](https://github.com/robin-gdwl).
- [How To Transfer a Program via FTP](https://robodk.com/doc/en/Robots-Universal-Robots.html#UR-FTP) with [Filezilla](https://filezilla-project.org/download.php) 
- [How To Run a Program or Script from the UR Controller](https://robodk.com/doc/en/Robots-Universal-Robots.html#UR-StartProg)
- [How to enable Remote Control on UR e-Series](https://robodk.com/doc/en/Robots-Universal-Robots.html#DriverURRemoteEnable)
- [How to program a Relative Move from the UR Controller](https://www.universal-robots.com/articles/ur/programming/ur-polyscope-move-with-respect-to-a-custom-featureframe/)

### Universal Robot Manuals
- [Programming Manual](https://s3-eu-west-1.amazonaws.com/ur-support-site/105198/scriptManual_SW5.10.pdf)
- [UR5e](https://www.universal-robots.com/products/ur5-robot/) | [Datasheet](https://www.universal-robots.com/media/1807465/ur5e-rgb-fact-sheet-landscape-a4.pdf)
- [UR3e](https://www.universal-robots.com/products/ur3-robot/) | [Datasheet](https://www.universal-robots.com/media/1807464/ur3e-rgb-fact-sheet-landscape-a4.pdf)
  