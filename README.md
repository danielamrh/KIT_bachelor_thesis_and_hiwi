# KIT_bachelor_thesis_and_hiwi

Project Overview and Objective:

Role: Student Assistant (Working Student)
Institute: Karlsruhe Institute of Technology (KIT), Institute for Conveyor Technology and Logistics (IFL)

This project focused on enhancing the autonomous capabilities of a fleet of Turtlebot mobile robots for a simulated industrial automation and logistics environment. The primary objective was to develop and
implement a robust navigation and interaction stack within the ROS (Robot Operating System) framework.
The goal was to move beyond simple point-to-point navigation and enable the robots to intelligently and safely interact with their surroundings. This included real-time obstacle avoidance (for dynamic 
objects like people or other robots) and the detection and navigation to specific "interfaces" (e.g., charging stations, conveyor belt-loading zones, or human-operator workstations).

My Role and Key Responsibilities:

My core responsibility was the development, implementation, and testing of the software stack responsible for the robot's autonomous behavior. This placed me at the direct intersection of perception, 
motion planning, and hardware-software integration.

Key responsibilities included:

ROS Framework Development: Programming in Python and C++ within the ROS ecosystem to create custom nodes and integrate standard packages.

Perception & World Modeling: Integrating sensor data (primarily 2D LiDAR) to build a real-time representation of the environment. This involved detecting "interfaces" (pre-defined locations) as well 
as "obstacles" (dynamic, unmapped objects).

Motion Planning & Control:

Implementing and fine-tuning the ROS navigation stack (move_base) for the Turtlebot platform.
Dynamically updating the robot's trajectory planner based on real-time sensor data.
Modifying the costmap (costmap_2d) to "implement interfaces and obstacles," meaning I programmed logic to designate certain areas as keep-out zones or as specific goal-oriented zones that triggered 
different robot behaviors.

Hardware-Software Integration: Deploying and debugging the navigation stack on the physical Turtlebot hardware, bridging the gap between simulation and real-world performance.

Technical Stack

Core Framework: ROS (Robot Operating System)

Programming: Python

Key ROS Packages: move_base, costmap_2d, amcl, gmapping, tf

Hardware: Turtlebot 3, 2D LiDAR Sensors

Simulation: Gazebo (for initial testing and algorithm validation)

Core Challenges & Solutions

1. Challenge: Dynamic Obstacle Avoidance
The robot needed to operate safely in an environment with both static (walls) and dynamic (people, other robots) obstacles. Using the default navigation stack was insufficient, as it was often too slow
to react or overly cautious.

Solution: I fine-tuned the costmap_2d parameters, specifically the inflation layer and observation sources, to create a more responsive and reliable behavior. I implemented logic to differentiate between 
transient obstacles (which the robot should wait for or navigate around) and permanent changes to the map, ensuring a safer and more efficient trajectory.

2. Challenge: "Interface" Detection & Interaction
A key project goal was to move beyond simple (x, y) navigation goals. The robot needed to understand "interfaces" — such as "approach the charging station" or "align with the conveyor belt."

Solution: This was solved at the motion planning level. I treated these interfaces as semantic goals rather than just coordinates. By adding custom layers or logic to the costmap, I could designate these 
areas as special zones. When the robot's trajectory intersected with one of these zones, it would trigger a specific set-of-actions (e.g., slow down, enter a specific final-approach macro, send a "ready" signal) 
rather than just stopping. This "implementation of interfaces in the robot trajectory" was the key to enabling complex, task-oriented behavior.

Outcome and Key Learnings

The project successfully resulted in a more intelligent and robust autonomous navigation system for the Turtlebot fleet. The robots were able to reliably navigate a semi-structured environment, safely avoid 
dynamic obstacles, and correctly identify and approach task-specific "interfaces."

For me, this project was a comprehensive, hands-on deep-dive into the ROS ecosystem. I learned the complete workflow of robotic software development: from the theoretical (kinematics, motion planning) to the 
practical (hardware integration, debugging real-world sensor noise). This role solidified my skills in ROS, Python, and motion planning, and provided me with a fundamental understanding of the challenges 
in building autonomous systems that must run on real hardware.

Project Repository: 
(Note: This repository contains no proprietary code. This README serves as a technical overview of the project, my role, and the skills applied, as the work was completed for the Karlsruhe Institute of Technology.)
