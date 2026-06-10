# Simulation Sample AMR Simple Motion

simulation_sample_amr_simple_motion is a ROS 2 package providing simple movement control of QRB Autonomous Mobile Robots (AMRs) within a simulated environment. It provides:

* Keyboard-driven teleoperation for forward/backward translation and clockwise/counter-clockwise rotation.

The node reads single-key commands from the terminal and publishes the corresponding velocity commands to `/qrb_robot_base/cmd_vel`, driving the AMR in the simulator.

## 🔎 Table of contents
  * [ROS topics](#-ros-topics)
  * [Supported targets](#-supported-targets)
  * [Usage](#-usage)
  * [Build from source](#-build-from-source)
  * [License](#-license)

## ⚓ ROS topics

| Topic | Type | Description |
| ----- | ---- | ----------- |
| /qrb_robot_base/cmd_vel | geometry_msgs/msg/Twist | AMR movement control message |

## 🎯 Supported targets

- Qualcomm Dragonwing™ IQ-10

---

## 🚀 Usage

### Prerequisites

#### Simulation environment setup on host

Refer to the `Quick Start` of [QRB ROS Simulation](https://github.com/qualcomm-qrb-ros/qrb_ros_simulation) to set up the simulation development environment and build the `QRB ROS Simulation` project on your host machine. Ensure that the device and the host are on the same local network and can communicate with each other via ROS 2.

#### Launch the QRB Robot Base AMR on host

```bash
ros2 launch qrb_ros_sim_gazebo gazebo_robot_base.launch.py namespace:=qrb_robot_base enable_laser:=false
```

### Start the ROS 2 node on device

```bash
source /opt/ros/jazzy/setup.bash
ros2 run simulation_sample_amr_simple_motion simple_motion
```

The output for these commands:

```bash
=== AMR Simple Motion Control Usage: ===
i - Forward movement
, - Backward movement
j - Counter-clockwise rotation
l - Clockwise rotation
k - Stop
q - Quit program
=========================================

Input command >
```

---

## 👨‍💻 Build from source

Source is located at `sources/quic-qrb-ros/qrb_ros_samples/simulation_sample_amr_simple_motion/` in the workspace.

```bash
cd build-utils/ubuntu/
python3 build.py --gen-debians --package ros-jazzy-simulation-sample-amr-simple-motion
```

Built `.deb` files are output to:

```
<workspace>/debian_packages/oss/ros-jazzy-simulation-sample-amr-simple-motion/
```

### Build dependencies

- rclpy
- geometry_msgs

## 📜 License

Project is licensed under the [BSD-3-Clause-Clear](https://spdx.org/licenses/BSD-3-Clause-Clear.html) License.
