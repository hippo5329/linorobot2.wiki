# linorobot2 (hippo5329 fork) wiki

This wiki covers what's specific to **this fork** and to things the
[official documentation site](https://linorobot.github.io/linorobot2/) either
doesn't cover yet or documents at a level that doesn't survive contact with
real hardware. For general ROS2/Nav2/linorobot2 concepts (base controller,
odometry, transforms, mapping, navigation), the official docs are the better
starting point -- this wiki tries not to duplicate them.

## Single Source of Truth (`tools/console/config/<robot>_config.yaml`)

This fork eliminates `robot.env` and all `~/.bashrc` mutations in favor of **`tools/console/config/<robot>_config.yaml`, inside the repository**, as the single authoritative configuration file:
- **Zero `.bashrc` footprint**: robot parameters are never written to persistent shell profiles.
- **Unified parameter authority**: hardware kinematics (`base`), sensors (`laser_sensor`, `depth_sensor`), micro-ROS transport (`port`, `baudrate`), Nav2 parameters, and EKF sensor fusion.
- **Versioned with the code**: git-committed automatically before every action, so `git log tools/console/config/` records exactly which settings each run used.
- **Multi-robot**: one `<name>_config.yaml` per robot, switched from the Console header.
- **Docker Compose mount**: the repo's `tools/console/config/` is mounted read/write into containers, so host and containers read the same file.
- **Interactive Web Studio**: in-browser YAML editor with real-time syntax checking, 1-click save/download, and modal directory/serial-port pickers.

## Start here

- **[Quick Start & Walkthrough](Quick-Start-and-Walkthrough)** -- launch the
  Console and go tab by tab: install (native / Docker), auto-bringup, teleop,
  SLAM + map save, sensors + serial-by-path, navigation with the AI Tuning
  Studio and depth-camera costmap gating, and export / merge of the tuned
  params. Read this first if you're setting up a robot.
- **[Console](Console)** -- reference for what each tab does, the virtual gamepad and RViz view presets, single source of truth (`robot_config.yaml`), zero `.bashrc` footprint, and the design decisions behind it.
- **[Docker and Podman](Docker-and-Podman)** -- using linorobot2's own
  `docker/docker-compose.yaml`, either directly or through Console's
  Docker/Podman install mode.
- **[Nav2 Customization Guide](Nav2-Customization-Guide)** -- the parameter
  reference behind Console's Nav2 editor and AI Tuning Studio: multi-distro
  Nav2 parity, drive-specific EKF fusion, SLAM Toolbox tuning, and the
  physics behind the costmap-inflation / goal-tolerance / acceleration
  numbers (with the upstream-issue fixes that motivated them).

## Reference / gotchas

These pages exist because the answer wasn't documented anywhere and took
reading the actual launch files to find out:

- **[Launch File Internals](Launch-File-Internals)** -- what
  `bringup.launch.py` actually starts (including its own micro-ROS agent),
  which values in `lasers.launch.py`/`navigation.launch.py` are real launch
  arguments vs. hardcoded literals with no override point, and what that
  means for anything built on top of these launch files.
- **[LiDAR over WiFi UDP](LiDAR-over-WiFi-UDP)** -- how
  `linorobot2_hardware`'s firmware-side raw UDP relay works, and how to
  actually consume it on the ROS2 side (nothing else documents this).
- **[Full SLAM & Nav2 with Fake Hardware](SLAM-and-Nav2-with-Fake-Hardware)** -- step-by-step tutorial running full SLAM mapping, map saving, and Nav2 autonomous navigation on a bare microcontroller using Fake Wheel Mode and Fake LD19 LiDAR simulation.
- **[Fake Wheel Mode](https://github.com/hippo5329/linorobot2_hardware/wiki/Fake-Wheel-Mode)**
  (`linorobot2_hardware` wiki) -- run the whole stack against a bare module with
  no motors, drivers or encoders attached: `cmd_vel` drives simulated wheels and
  odometry comes back, so teleop, SLAM and Nav2 work with no robot present.
  Drive it with Console's virtual gamepad and watch it in the Teleop RViz view.
- **[Troubleshooting](Troubleshooting)** -- a running list of gotchas found
  while building and testing Console against real hardware.

## ROS2 distro support

Upstream maintains a separate branch per ROS2 distro. This fork's tooling
([Console](Console) included) is written to avoid needing that: everything
reads `$ROS_DISTRO` from the environment at run time (clone/branch selection,
package names, etc.) rather than hardcoding a distro name, so the same
branch works across whichever active ROS2 release is actually sourced on the
machine it's running on, instead of maintaining parallel per-distro branches.

## Related

- [linorobot2_hardware](https://github.com/linorobot/linorobot2_hardware) --
  the microcontroller/firmware side (config-engine, the web UI for
  generating firmware config, flashing, and running the micro-ROS agent).
- [Official linorobot2 documentation](https://linorobot.github.io/linorobot2/)
  -- installation, base controller, odometry, sensors, transforms, mapping,
  navigation.
