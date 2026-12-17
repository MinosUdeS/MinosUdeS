# Third-Party Notices

This repository contains or references third-party software components and resources developed by their respective authors and organizations.

The Minos project is distributed under the MIT License, except for third-party components listed below, which remain subject to their respective licenses.

Redistribution of third-party components must comply with the applicable license terms. Nothing in this document overrides or replaces the original license files or copyright notices included with those components.

---

## 1. Software included in this repository

### 1.1 SLAMTEC LiDAR ROS 2 Driver

- **Component:** `src/sllidar_ros2`
- **Copyright:** SLAMTEC / RoboPeak
- **License:** BSD 2-Clause License
- **License file:** `src/sllidar_ros2/LICENSE`
- **Repository:** https://github.com/Slamtec/sllidar_ros2

The SLAMTEC LiDAR ROS 2 driver and associated SDK are distributed under the BSD 2-Clause License.

The original copyright notices and license terms must be preserved when redistributing this component.

### 1.2 Intel RealSense ROS 2 Components

- **Component:** `src/realsense_d415`
- **Copyright:** Intel RealSense
- **License:** Apache License 2.0
- **Reference repository:** https://github.com/IntelRealSense/realsense-ros

Some files in this package originate from or are based on the Intel RealSense ROS 2 ecosystem.

Original copyright notices and license terms must be preserved. The Apache License 2.0 applies to the relevant upstream components and files.

### 1.3 EasyProfile

- **Component:** `src/imu/external/EasyProfile`
- **Copyright:** SYD Dynamics ApS
- **License:** BSD 3-Clause License

This component contains third-party code developed by SYD Dynamics ApS.

The original copyright and license notices present in the source files must be retained.

### 1.4 serialib

- **Component:** `src/imu/external/serialib`
- **Copyright:** Original serialib authors
- **License:** MIT License (subject to confirmation of the exact imported version)
- **Reference repository:** https://github.com/imabot2/serialib

The repository includes a version of serialib used for serial communication.

The license of the exact imported version should be verified before redistribution. If confirmed as MIT-licensed, the original MIT license notice must be included with the component.

---

## 2. External dependencies

The following projects are referenced or used as dependencies but are not necessarily redistributed as source code in this repository.

Their respective licenses apply when they are obtained or redistributed separately.

| Component | License | Project |
|---|---|---|
| RTAB-Map ROS | BSD 3-Clause | https://github.com/introlab/rtabmap_ros |
| Universal Robots RTDE ROS 2 Publisher | BSD 3-Clause | https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver |
| ROS 2 Navigation (Nav2) | Apache 2.0 | https://github.com/ros-navigation/navigation2 |

Other ROS 2 packages and system dependencies may be subject to additional licenses.

---

## 3. Copyright and license preservation

When redistributing third-party components:

- Preserve existing copyright notices.
- Preserve the original license files and license notices.
- Comply with the conditions of the applicable license.
- Do not imply endorsement by third-party authors or organizations.

For components distributed under the Apache License 2.0, refer to the original license for additional requirements, including notices concerning modified files.

---

## 4. Questions and contributions

If you believe a third-party component or asset has been incorrectly attributed, or if a license notice is missing, please contact the Minos project maintainers so that the issue can be reviewed.

---

*This document is provided for informational purposes. It does not replace the original license texts or constitute legal advice.*
