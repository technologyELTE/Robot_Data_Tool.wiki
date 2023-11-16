## Quick Start Guide - ROS2-Foxy with Turtlebot3

Please Follow the following steps to start to communicate with Turtlebot and manually control.

- [ ] 3.1 [PC Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/#pc-setup)
- [ ] 3.2 [SBC Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/sbc_setup/#sbc-setup) (Raspberry Pi and microSD card Setup)
- [ ] 3.3 [OpenCR Setup](https://emanual.robotis.com/docs/en/platform/turtlebot3/opencr_setup/#opencr-setup)
- [ ] 3.5 [Turtlebot Bring up](https://emanual.robotis.com/docs/en/platform/turtlebot3/bringup/#bringup)
- [ ] 3.6 [Basic Operation](https://emanual.robotis.com/docs/en/platform/turtlebot3/basic_operation/#basic-operation) (teleop)

The SLAM (Simultaneous Localization and Mapping) is a technique to draw a map by estimating current location in an arbitrary space. The SLAM is a well-known feature of TurtleBot from its predecessors. The video here shows you how accurately TurtleBot3 can draw a map with its compact and affordable platform.

## [SLAM Example](https://youtu.be/pJNSxDodhDk?si=4fiu0C76jU591pIo)

- [ ] 4.1 [Run SLAM Node ](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/#run-slam-node)
- [ ] 4.2 [Run Teleoperation Node](https://emanual.robotis.com/docs/en/platform/turtlebot3/slm/#run-slam-node)
- [ ] 4.4 [Save Map](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/#run-slam-node)
- [ ] 4.5 [Map File](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/#run-slam-node)


![map](https://emanual.robotis.com/assets/images/platform/turtlebot3/slam/map.png)

The map uses two-dimensional Occupancy Grid Map (OGM), which is commonly used in ROS. The saved map will look like the figure below, where white area is collision free area while black area is occupied and inaccessible area, and gray area represents the unknown area. This map is used for the Navigation.

## Navigation
The map uses two-dimensional Occupancy Grid Map (OGM), which is commonly used in ROS. The saved map will look like the figure below, where white area is collision free area while black area is occupied and inaccessible area, and gray area represents the unknown area. This map is used for the Navigation.

- [ ] 5.1 [Run Navigation Node](https://emanual.robotis.com/docs/en/platform/turtlebot3/navigation/#navigation)
- [ ] 5.2 Estimate Initial Pose
- [ ] 5.3 Set Navigation Goal
- [ ] 5.4 Tuning Guide

![tb3_navigation2_rviz_02](https://emanual.robotis.com/assets/images/platform/turtlebot3/navigation/2d_nav_goal.png)