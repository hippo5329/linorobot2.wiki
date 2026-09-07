# 🗺️ Full SLAM & Nav2 Navigation with Fake Hardware (Bare Module)

This guide walks through running the complete **SLAM mapping**, **map saving**, and **Nav2 autonomous navigation** pipeline against a **bare microcontroller** (e.g. Waveshare General Driver Board ESP32 or Raspberry Pi Pico 2) without physical motors or a physical LiDAR attached.

It leverages two firmware simulation technologies in `linorobot2_hardware`:
1. **Fake Wheel Mode (`USE_FAKE_WHEEL`)**: Software DC motor back-EMF, inertia, and encoder simulation; `/cmd_vel` drives the wheels and odometry returns at a deterministic **50.0 Hz**.
2. **Fake LD19 LiDAR Simulator (`USE_FAKE_LD19`)**: Real-time 2D raycasting against a room boundary ($6\text{m} \times 4\text{m}$) and an interior obstacle wall ($1.0\text{m}$ ahead); outputs 47-byte packets @ 230,400 baud to `LIDAR_RXD`.

![Console SLAM & Nav Tab](images/console_slam_tab_verified.png)

---

## 1. Hardware Connection (Dual-Bridge Example)

The **Waveshare General Driver Board (`gendrv` ESP32)** features two onboard USB-to-UART bridges:
- **Port 1 (`/dev/ttyUSB0`)**: ESP32 micro-ROS agent communication @ 1,500,000 baud.
- **Port 2 (`/dev/ttyUSB1`)**: Wired to `LIDAR_RXD` (GPIO 4) @ 230,400 baud.

```
+-----------------------------------------------------------+
| Waveshare General Driver Board (ESP32)                    |
|                                                           |
|  [ESP32] -- GPIO 4 (LIDAR_RXD) ---> Bridge 2 RX           |
|                                         |                 |
|  USB Port 1 -----------------------> /dev/ttyUSB0 (micro-ROS 1.5M)
|  USB Port 2 -----------------------> /dev/ttyUSB1 (LD19 230.4k)
+-----------------------------------------------------------+
```

---

## 2. Step-by-Step Bringup Pipeline

### Step 2.1: Launch the micro-ROS Agent
Connects the board's firmware to the ROS 2 graph over `/dev/ttyUSB0` at 1.5M baud:

```bash
# Using containerized agent
podman run --rm --net=host --privileged -v /dev:/dev \
    docker.io/microros/micro-ros-agent:jazzy serial --dev /dev/ttyUSB0 -b 1500000

# Or native micro-ROS agent
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0 -b 1500000
```

Verify the live topics:
```bash
ros2 topic list
# /battery
# /cmd_vel
# /imu/data
# /odom/unfiltered
```

Verify deterministic 50 Hz loop rate:
```bash
ros2 topic hz /odom/unfiltered
# average rate: 50.07 Hz
```

---

### Step 2.2: Launch the LiDAR Driver
Run the standard `ldlidar_stl_ros2_node` on `/dev/ttyUSB1` @ 230,400 baud. The driver transparently accepts the firmware's emulated packet stream:

```bash
ros2 run ldlidar_stl_ros2 ldlidar_stl_ros2_node --ros-args \
    -p product_name:=LDLiDAR_LD19 \
    -p port_name:=/dev/ttyUSB1 \
    -p port_baudrate:=230400 \
    -p frame_id:=laser \
    -p topic_name:=scan
```

Verify `/scan` topic:
```bash
ros2 topic hz /scan
# average rate: 10.0 Hz (456 ranges per revolution)
```

---

### Step 2.3: Launch Robot Description & State Publisher
Publishes the robot's URDF model and TF transforms (`base_link -> laser`, `base_link -> imu_link`):

```bash
export LINOROBOT2_BASE=2wd
ros2 launch linorobot2_description description.launch.py
```

---

### Step 2.4: Launch EKF Sensor Fusion (robot_localization)
Fuses `/odom/unfiltered` and `/imu/data` into `/odom` and publishes the `odom -> base_footprint` transform:

```bash
ros2 run robot_localization ekf_node --ros-args \
    --params-file $(ros2 pkg prefix linorobot2_base)/share/linorobot2_base/config/ekf_2wd.yaml \
    -r odometry/filtered:=/odom
```

Verify TF from `odom` to `laser`:
```bash
ros2 run tf2_ros tf2_echo odom laser
```

---

## 3. SLAM Mapping & Map Saving

### Step 3.1: Start SLAM Toolbox
Launch asynchronous SLAM Toolbox mapping:

```bash
ros2 launch slam_toolbox online_async_launch.py use_sim_time:=false
```

Verify that SLAM Toolbox registers the Custom Described Lidar and begins publishing `/map`:
```bash
ros2 topic echo /map --once
```

### Step 3.2: Drive to Explore the Room
Use the **Linorobot2 Console Virtual Gamepad** (:8090) or drive using a Python script / `teleop_twist_keyboard`:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Drive forward towards the obstacle wall ($1.0\text{m}$ ahead), steer around it, and circle back. The simulated odometry advances, the IMU reports realistic yaw rates, and the emulated raycaster updates the laser scan dynamically.

![Console Virtual Gamepad](images/console_teleop_verified.png)

### Step 3.3: Save the Map
Once the room boundaries and obstacle wall are mapped, save the map:

```bash
ros2 run nav2_map_server map_saver_cli -f ~/linorobot2_ws/src/linorobot2/linorobot2_navigation/maps/fake_ld19_map
```

This writes:
- `fake_ld19_map.yaml` (metadata & resolution)
- `fake_ld19_map.pgm` (occupancy grid)

![Generated SLAM Map](images/fake_ld19_slam_map.png)

---

## 4. Autonomous Navigation with Nav2

Once the map is saved, stop `slam_toolbox` and launch the unified Nav2 navigation stack using the new map:

```bash
export LINOROBOT2_BASE=2wd
ros2 launch linorobot2_navigation navigation.launch.py \
    map:=$(ros2 pkg prefix linorobot2_navigation)/share/linorobot2_navigation/maps/fake_ld19_map.yaml \
    sim:=false \
    autostart:=true
```

### 4.1: Initialize AMCL Pose
Publish the initial estimated pose:
```bash
ros2 topic pub --once /initialpose geometry_msgs/msg/PoseWithCovarianceStamped \
    '{header: {frame_id: "map"}, pose: {pose: {position: {x: 0.0, y: 0.0, z: 0.0}, orientation: {w: 1.0}}}}'
```

Verify AMCL localization:
```bash
ros2 topic echo /amcl_pose --once
```

### 4.2: Send Navigation Goals
Send an autonomous navigation goal:
```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
    '{pose: {header: {frame_id: "map"}, pose: {position: {x: 2.5, y: -0.5, z: 0.0}, orientation: {w: 1.0}}}}'
```

Nav2 plans a global path avoiding the central obstacle wall, and the local controller commands `/cmd_vel` to drive the fake wheels to the target destination!

---

## 5. Visualizing via Browser (Linorobot2 Console)

In **Linorobot2 Console** (:8090):
1. Navigate to **SLAM & Nav**.
2. Select **Teleop -- robot driving in the odom frame** preset.
3. Click **Start RViz (noVNC)** to view real-time odometry arrows, laser pointcloud, TF frames, and occupancy grid map directly inside the browser window!
