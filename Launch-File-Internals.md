# Launch File Internals

Practical notes on what `linorobot2_bringup`/`linorobot2_navigation`'s launch
files actually do, found by reading them directly while building
[Console](Console). None of this is covered by the official docs at the
level of "which of these are real launch arguments vs. hardcoded literals,"
which matters a lot if you're building anything on top of these files.

## `bringup.launch.py` already starts its own micro-ROS agent

`bringup.launch.py` includes `default_robot.launch.py` (unless
`custom_robot:=true`), which has its own `micro_ros_agent` `Node` --
serial or udp4, using `base_serial_port`/`micro_ros_transport`/
`micro_ros_port`/`micro_ros_baudrate`. **Don't launch a second, separate
agent alongside Bringup** -- two agents fighting over the same serial device
or UDP port will both fail. This is exactly why Console's Bringup action
doesn't call its own agent-launch helper; everything else (Teleop, SLAM,
Navigation, magnetometer calibration) assumes Bringup -- with its bundled
agent, base driver, and sensor topics -- is already running elsewhere
(the same two-terminal convention the top-level README's Quickstart uses).

## Sensor selection is an env var, not a launch argument

`sensors.launch.py` reads `LINOROBOT2_LASER_SENSOR`/`LINOROBOT2_DEPTH_SENSOR`
from the environment (`os.getenv(...)`), not from a `ros2 launch key:=value`
argument. Export them before calling `ros2 launch linorobot2_bringup
bringup.launch.py`.

## Hardcoded values with no launch-argument override

Several parameters in `lasers.launch.py` are plain Python dict literals
passed straight into a `Node`'s `parameters=[...]`, not
`LaunchConfiguration`s -- so nothing on the `ros2 launch ... key:=value`
command line can change them:

| Sensor | Hardcoded value |
|---|---|
| `ydlidar` | `port: '/dev/ydlidar'` (persistent udev symlink), `baudrate: 128000` |
| `xv11` | `port: '/dev/ttyACM0'` (**not** persistent), `baud_rate: 115200` |
| `ldlidar` (old package) | `serial_port: '/dev/ttyUSB0'` (not persistent) |
| `ld06`/`ld19`/`stl27l` | `port_baudrate` (230400/230400/921600) |
| RPLIDAR family (`a1`.."s3") | `serial_port: '/dev/rplidar'` (persistent) |

Only `ld06`/`ld19`/`stl27l` (the `ldlidar_stl_ros2` package) *do* expose
`lidar_transport`/`lidar_serial_port`/`lidar_server_ip`/`lidar_server_port`
as real `DeclareLaunchArgument`s on `lasers.launch.py` itself -- but
`sensors.launch.py`'s `IncludeLaunchDescription` for `lasers.launch.py` only
forwards the `sensor` argument, not those four, so they're unreachable
through the normal `bringup.launch.py` → `default_robot.launch.py` →
`sensors.launch.py` → `lasers.launch.py` chain. **The only way to actually
use a custom serial path, baudrate, or UDP transport for these three models
is to run the `ldlidar_stl_ros2_node` directly** with
`--ros-args -p port_name:=... -p port_baudrate:=... -p comm_mode:=...`,
bypassing the wrapper launch files entirely -- which is what Console's
Sensors tab does.

Note also there's a naming mismatch between where each config surfaces this
sensor: `docker/.env.example`'s `LASER_SENSOR` values (`ldlidar`, `rplidar`,
`ydlidar`, `xv11`) are a coarser grouping than `lasers.launch.py`'s own
`sensor` argument choices (`ld06`/`ld19`/`stl27l` are all just "`ldlidar`" in
`.env`; `a1`/`a2`/.../`s3` are all just "`rplidar`"). They're not the same
vocabulary.

## `navigation.launch.py`'s `params_file` is also hardcoded

```python
nav2_config_path = PathJoinSubstitution(
    [FindPackageShare('linorobot2_navigation'), 'config', 'navigation.yaml']
)
...
IncludeLaunchDescription(
    PythonLaunchDescriptionSource(nav2_launch_path),
    launch_arguments={ ..., 'params_file': nav2_config_path, ... }.items()
)
```

`params_file` is a plain path, not a `LaunchConfiguration` -- there's no
`ros2 launch linorobot2_navigation navigation.launch.py params_file:=...`
that works. Since Nav2's own recommended parameters/defaults change release
to release, that bundled `config/navigation.yaml` can go stale. To use a
different params file (e.g. whatever your installed `nav2_bringup` package
currently ships as its own defaults), launch `nav2_bringup bringup_launch.py`
directly instead of going through `linorobot2_navigation`'s wrapper --
Console's Navigation card does this automatically when you fill in a custom
params file path.

## Docker build args vs. runtime env vars

`docker/docker-compose.yaml`'s `build.build.args` (`ROBOT_BASE`,
`LASER_SENSOR`, `DEPTH_SENSOR`, ...) only affect the **image build** --
they're consumed by `docker/Dockerfile`, which runs `install.bash` *inside*
the image to install sensor drivers. The `base` service's `environment:`
block (`LINOROBOT2_BASE`, `LINOROBOT2_LASER_SENSOR`,
`LINOROBOT2_DEPTH_SENSOR`) is a separate, runtime-only pass of the same
values, read by `description.launch.py`/`gazebo.launch.py`/
`sensors.launch.py` the same way native `bringup.launch.py` reads them. If
you rebuild the image with a different `LASER_SENSOR` in `docker/.env` but
don't also update it for the running containers (or vice versa), the
container has drivers for one sensor and is configured to launch another.


## The Solution: `config/<robot>_config.yaml` as the Single Source of Truth

To resolve the fragmentation between launch arguments, environment variables, and Docker build args, the Linorobot2 ecosystem establishes `<linorobot2>/config/<robot>_config.yaml` as the **Single File of Truth**:

```yaml
linorobot2:
  base: 2wd                     # 2wd | 4wd | mecanum
  laser_sensor: ld19            # ydlidar | xv11 | ld06 | ld19 | stl27l | a1 ... s3
  depth_sensor: realsense       # realsense | astra | zed | oakd | none
  micro_ros_transport: serial   # serial | udp
  micro_ros_port: /dev/ttyACM0  # serial device or IP
  micro_ros_baudrate: 1500000   # baud rate
  madgwick: true                # IMU filter
```

### Key Architectural Advantages:
1. **Zero Shell Footprint**: Completely eliminates `robot.env` and removes all `export LINOROBOT2_*` commands from `~/.bashrc`.
2. **Unified Launch Dispatch**: `launch_bringup.py` and `launch_nav2.py` dynamically parse `robot_config.yaml` at runtime and pass exact parameters into child nodes without modifying user shell profiles.
3. **Container Consistency**: The repo's `config/` is mounted into containers via `- ../../../config:/home/ros/linorobot2_ws/src/linorobot2/config:rw`, ensuring host and container environments execute with identical parameters.
4. **Versioned Configuration**: Console git-commits the file before every action as `config(<robot>): auto-commit before <action>`, so the exact configuration of any past run is recoverable from `git log config/`.
5. **Live In-Browser Studio**: Console's Settings and Bringup tabs provide an interactive YAML editor with real-time bidirectional syncing, formatting preservation, and 1-click import/export.