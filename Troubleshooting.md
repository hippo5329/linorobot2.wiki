# Troubleshooting

Gotchas found while building and testing [Console](Console) against real
launch files (not yet verified against real hardware -- see the note at the
bottom).

## "Two things are fighting over the serial port / UDP port"

You started Bringup, and *also* separately launched a micro-ROS agent (e.g.
from config-engine, or Console's manual agent controls, or a second
`bringup.launch.py` on the same transport). `bringup.launch.py` already
starts its own agent internally -- see
[Launch File Internals](Launch-File-Internals). Only ever have one agent per
serial device/UDP port at a time.

## "I set `lidar_serial_port`/`lidar_transport` on the command line and it did nothing"

Only `ld06`/`ld19`/`stl27l` support those arguments, and only if you launch
`ldlidar_stl_ros2_node` directly rather than going through
`bringup.launch.py`'s normal chain -- see
[Launch File Internals](Launch-File-Internals) for exactly why the normal
chain doesn't forward them.

## "I changed `linorobot2_navigation/config/navigation.yaml` and Nav2 still uses the old params" / "I passed `params_file:=...` to `navigation.launch.py` and it was ignored"

`navigation.launch.py` hardcodes its `params_file` path -- there's no
launch argument for it. Launch `nav2_bringup bringup_launch.py` directly
with your own `params_file` instead. Console's Navigation card does this
automatically when a custom params file is set.

## "RViz won't open" / "the container/SSH session just hangs"

The robot computer is almost certainly headless -- there's no display for
RViz to open a window on. Use Console's Xvfb+x11vnc+noVNC "Visualize" card
(native install) or the `kasmvnc` service (Docker/Podman install) instead of
running `rviz2` directly.

## RViz-via-VNC is slow / the robot computer is maxed out

RViz is a full Qt/OpenGL application. Running it headlessly through Xvfb
still costs real CPU (software rendering) and memory on top of whatever
Bringup/Nav2 are already using. On a small SBC (4GB-RAM class), prefer
Console's plain `/scan` canvas viewer (much cheaper -- it's just parsing
`ros2 topic echo` output) unless you specifically need the full map/costmap/
TF view.

## Docker: container has the wrong sensor driver / won't see the device

Check that `docker/.env`'s `LASER_SENSOR`/`DEPTH_SENSOR` (used at **build**
time, baked into the image) match what you're passing at **runtime**
(`LINOROBOT2_LASER_SENSOR`/`LINOROBOT2_DEPTH_SENSOR` env vars the `base`
service sets) -- see
[Launch File Internals](Launch-File-Internals#docker-build-args-vs-runtime-env-vars).
Also confirm the udev symlink actually exists on the **host**
(`ls /dev/<sensor>`) and is listed in `docker-compose.yaml`'s (or your
override's) `bringup.devices:`.

## Docker: `LASER_SENSOR=xv11` / old `ldlidar` package has no persistent device path

Only `ydlidar` (`/dev/ydlidar`) and the RPLIDAR family / `ldlidar_stl_ros2`
family (`/dev/rplidar`, `/dev/ldlidar`) get persistent udev symlinks in this
project. `xv11` and the old `ldlidar` package are stuck on whatever
`/dev/ttyUSBx`/`/dev/ttyACMx` the kernel happens to assign, which can change
across reboots or reconnects if other USB-serial devices are also attached.

---

**Note**: these are launch-file/architecture findings from reading the
actual source, verified to the extent Console's own smoke tests exercise
them (server endpoints, command generation, `import_config` parsing against
real config-engine-generated headers). Full real-hardware verification of
Console's Bringup/Teleop/SLAM/Navigation/Calibration/Docker flows is still
pending -- if something here doesn't match what you see on your robot,
that's useful to know.
