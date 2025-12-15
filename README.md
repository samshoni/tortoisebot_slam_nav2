# Tortoisebot SLAM + Nav2 Navigation (ROS 2 Humble)

Working setup for running **SLAM** (mapping) and **Nav2** (localization + path planning) on **Tortoisebot** in **ROS 2 Humble** using **Gazebo + RViz**.

This repo contains the Tortoisebot ROS 2 packages + my launch/config workflow to:
- bring up the robot in simulation
- build a map with SLAM
- save the map
- load the map and navigate using Nav2 (AMCL + planners + controllers)

---

## System Requirements

- Ubuntu 22.04
- ROS 2 Humble installed
- Gazebo (classic) + RViz2
- Nav2 packages (Humble)

Verify ROS:
```bash
printenv ROS_DISTRO
# should print: humble

Repository Layout

    src/tortoisebot/ → Tortoisebot ROS2 packages

    maps/ → saved maps (optional, if included)

1) Create a ROS 2 Workspace

mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/samshoni/tortoisebot_slam_nav2.git
# copy tortoisebot packages into the workspace src
cp -r tortoisebot_slam_nav2/src/tortoisebot .

2) Install Dependencies

cd ~/ros2_ws
source /opt/ros/humble/setup.bash
rosdep update
rosdep install --from-paths src --ignore-src -r -y

3) Build

cd ~/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash

4) SLAM (Mapping) in Simulation
Terminal 1 — Bringup (Gazebo + robot + TF + sensors)

source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 launch tortoisebot_bringup bringup.launch.py use_sim_time:=True

Terminal 2 — Start SLAM

source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 launch tortoisebot_slam slam.launch.py use_sim_time:=True

Teleop (if needed)

Use your teleop method (keyboard/joystick) and drive the robot around to build a complete map.
5) Save the Map

Save into ~/maps (recommended):

mkdir -p ~/maps
ros2 run nav2_map_server map_saver_cli -f ~/maps/lab

This creates:

    ~/maps/lab.yaml

    ~/maps/lab.pgm

(Optional) If you want the map inside the repo:

mkdir -p ~/ros2_ws/src/tortoisebot_slam_nav2/maps
cp ~/maps/lab.yaml ~/maps/lab.pgm ~/ros2_ws/src/tortoisebot_slam_nav2/maps/

6) Nav2 Navigation (Localization + Planning)
Terminal 1 — Bringup again

source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 launch tortoisebot_bringup bringup.launch.py use_sim_time:=True

Terminal 2 — Start Nav2 (load saved map)

Use your absolute map path (DO NOT use ~ inside nav2 map arg):

source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash

ros2 launch tortoisebot_navigation navigation.launch.py \
  use_sim_time:=True exploration:=False map:=/home/$USER/maps/lab.yaml

RViz (Nav2 view)

Open RViz using Nav2 default config:

rviz2 -d /opt/ros/humble/share/nav2_bringup/rviz/nav2_default_view.rviz \
  --ros-args -p use_sim_time:=True

Critical Nav2 steps (don’t skip)

    Set Fixed Frame = map

    Click 2D Pose Estimate → set the robot’s initial pose on the map
    (AMCL won’t publish map->odom until you do this)

    Click Nav2 Goal → send a navigation goal
