# Welcome to the Wiki!

This Wiki provides a comprehensive guide to setting up and using the Grasshopper definitions designed for metal polishing tasks with collaborative robot, specifically using Universal Robot (UR). This research project aims to offer a comprehensive documentation for architectural robotic applications. 

## Documentation Overview
This Wiki is organized into the following sections:

1. [**Setup and Installation**](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/wiki/01_Setup-and-Installation)  
   Step-by-step instructions for installing the required software, configuring your UR10, and connecting it to Grasshopper.

2. [**Usage**](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/wiki/02_Usage)  
   Tutorials and guides for using the system, from basic setup to advanced polishing tasks.

3. [**Plugins**](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/wiki/03_Plugins)  
   A list of required Grasshopper plugins with descriptions and installation instructions.

4. [**Common Issues and Solutions**](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/wiki/04_Common-Issues-and-Solutions)  
   Troubleshooting guide for common errors and FAQs.

5. [**References and Resources**](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedMetalPolishing/wiki/05_References-and-Resources)  
   Additional resources, including manuals, research papers, and related projects.

## Getting Started

The document (Wiki and Grasshopper definition) includes details comments, annotations to help you understand and customise the Grasshopper definition for your specific needs. These scripts were tested using a UR10 cobotic arm. 

### Software Requirements
1. Download a trial version of [Rhino 8](https://www.rhino3d.com/download/).
2. Install the [Robots for Grasshopper](https://github.com/visose/Robots) plug-in by following [these](https://github.com/visose/Robots#install) instructions:

     - Install in Rhino using the `_PackageManager` command, search for `Robots`.
     - Restart Rhino and open Grasshopper. There should be a new tab in Grasshopper named Robots.
     - Install a robot library by clicking on the `Libraries` button of a `Load robot system` component.
       - The robots from the library should appear in a value list connected to a `Load robot system` component.

3. For more detailed information on the Robots plug-in, I would recommend this great [YouTube playlist](https://www.youtube.com/watch?v=vAe47zN-d48&list=PLqtxhH1qb3Mw5A_YbvHDfrq4DNNfLtcW-) from  [@robin-gdwl](https://github.com/robin-gdwl).

### Hardware Requirements
1. Universal Robot, UR10 (as example).
2. [Robotiq Sanding Kit](https://robotiq.com/products/sanding-kit)
