# Quick Start & Walkthrough

**Console** is a zero-dependency browser studio for the ROS 2 / robot-computer
side of linorobot2 — install, bringup, teleop, SLAM, navigation, sensor
drivers, magnetometer calibration, parameter tuning and browser
visualization, all without hand-typing `ros2 launch` lines. It's plain
Python 3 stdlib + a browser; nothing to `pip install`.

See also: [Console](Console) (reference), [Nav2 Customization Guide](Nav2-Customization-Guide),
[Docker and Podman](Docker-and-Podman), [Troubleshooting](Troubleshooting).

---

## 0. No robot yet? Start with a simulated one

You do not need motors, encoders or a LiDAR to work through this whole guide. A
microcontroller on your desk with **nothing wired to it** is enough.

In the [Robot Configuration
Engine](https://github.com/linorobot/linorobot2_hardware) every reference build
now starts in **simulation mode**, and two designs are set up for exactly this:

| Reference build | Transport | Gives you |
| :--- | :--- | :--- |
| **Simulated Robot · Waveshare GenDrv** | USB serial | Simulated wheels + a simulated LD19 scan |
| **Simulated Robot · ESP32** | WiFi + LiDAR UDP | The same, with the scan relayed over UDP |

The firmware simulates the drivetrain (`USE_FAKE_WHEEL`) and the LiDAR
(`USE_FAKE_LD19`): `cmd_vel` drives modelled wheels whose encoders feed the real
PID, and a raycaster produces a `/scan` of a simple room. `/odom/unfiltered`,
`/imu/data` and `/scan` all behave like a real robot's.

Flash one, then come back here and follow every step below — bringup, teleop,
SLAM, map saving, navigation — with no robot present. Drive it with Console's
[virtual gamepad](Console#virtual-gamepad) and watch it in the
[Teleop RViz view](Console#rviz-view-presets).

This is the fastest way to learn Console, and it gives you a known-good software
baseline: when a real motor later misbehaves, you already know the ROS 2 side is
sound.

> ⚠️ **Turn simulation off before flashing a real robot.** A simulated config
> looks completely normal and publishes plausible topics, so a wired robot
> flashed with it will sit still while `/odom` insists it is driving. Untick
> **Fake wheel mode** and **Fake LD19 LiDAR Mode** in the config engine's
> *Robot Geometry → Simulation* section — or press **Turn off simulation** in
> the orange banner — once the drivetrain and LiDAR are actually connected.

---

## 1. Launch it

**Clone this fork** (branch `console`) into the standard ROS 2 workspace
source directory — no build, no `rosdep`, no `install.bash` / setup script
to run first. The Console is plain Python 3 stdlib; it does the ROS 2
install *for you* later from the Install tab.

```bash
mkdir -p ~/linorobot2_ws/src
git clone -b console https://github.com/hippo5329/linorobot2.git ~/linorobot2_ws/src/linorobot2
cd ~/linorobot2_ws/src/linorobot2/tools/console/web
python3 server.py 8090          # any port; 8090 is the default
```

> Don't run `linorobot2`'s `install.bash` or source a workspace `setup.bash`
> beforehand — the console clones + builds the workspace itself (**Install
> tab → Run base install**) so the version, distro branch and sensor drivers
> all match what you pick in the UI.

Open **`http://<robot-computer>:8090/`** from the robot itself or any machine
on the same LAN / Tailnet.

**Header** (on every tab): ROS distro selector (`jazzy` · `lyrical` ·
`rolling`), workspace-built indicator, and live **Bringup** /
**Agent** pills (`down` → `starting…` → `running`).

---

## 2. Install (Install tab)

**Single Source of Truth (`robot_config.yaml`).** All robot parameters, sensors,
and Nav2 tuning parameters are stored in the repo at `tools/console/config/<robot>_config.yaml`,
git-committed automatically before every action.
Console automatically generates this profile on first launch with safe defaults,
with zero `.bashrc` or `robot.env` dependencies.

**Import a firmware config or profile (optional).** Point at a
`config/custom/<name>_config.h` written by `linorobot2_hardware`'s
robot_config_engine or an existing `robot_config.yaml` profile and press **Import**
— base drive type, agent transport/baud and IMU/mag presence are read out and
pre-fill the forms (one-time file read, no live link between the two tools).

**Pick an install mode:**

| Mode | What it does |
| :--- | :--- |
| **Native** | `rosdep` + `colcon build` into `~/linorobot2_ws` on this machine. |
| **Docker / Podman** | Writes `docker/.env` + a `docker-compose.override.yaml` and builds linorobot2's own image — nothing installed on the host. See [Docker and Podman](Docker-and-Podman). |

Press **Run base install**. It runs `rosdep install` and `colcon build`
(or the Docker equivalent) to set up the workspace.

**Sensor drivers.** The **Laser sensor** and **Depth sensor** dropdowns and
their install/udev commands all come from one server-side registry
(`/api/sensors`) — LDROBOT (LD06/LD19/STL27L), RPLIDAR (A1…S3), YDLIDAR,
XV11 / RealSense, OAK-D, Astra, ZED. Tick **Skip udev rules** to install just
the driver package. In Docker mode the drivers are already inside the image;
the button then only installs the host udev rules.

---

## 3. Bringup & auto-bringup

You rarely start Bringup by hand. Teleop, SLAM, Navigation and Magnetometer
Calibration all **auto-start Bringup** first: Console launches
`launch_bringup.py` in a dedicated `bringup` runner slot, polls
`/api/status` until the base stack + micro-ROS agent are up (bounded ~40 s),
then runs your action in the `main` slot. The header pill tracks it.

The **Bringup** tab's Laser/Depth selectors set `LINOROBOT2_LASER_SENSOR` /
`LINOROBOT2_DEPTH_SENSOR` (model codes, e.g. `ld19`, `a1`, `realsense`). For
a custom serial port / baud / the WiFi-UDP LiDAR bridge, use the **Sensors /
LiDAR** tab instead.

**Micro-ROS agent** is handled for you: a Docker `microros/micro-ros-agent`
image by default (zero source build), or a native fallback chain
(`ros2 pkg prefix` → `apt` → build `~/uros_ws`). `~/uros_ws` is shared with
robot_config_engine so it's built at most once.

---

## 4. Teleop (Teleop tab)

Click **Start teleop** → Bringup auto-starts if needed → drive with a USB /
Bluetooth gamepad. Axis and scale fields are written to a temp params file
and passed straight to `teleop_twist_joy` (bypassing the hardcoded config
path in `joy_teleop.launch.py`).

---

## 5. SLAM & map saving (SLAM & Nav tab)

1. **Start SLAM** (Bringup already running → starts immediately).
2. Drive the robot around to build the occupancy grid.
3. Under **Save map**, name it (e.g. `lab`) and **Save map** →
   `linorobot2_navigation/maps/lab.yaml` + `.pgm`, and it appears in the
   Navigation map selector.

---

## 6. Sensors / LiDAR tab — serial port by physical location

- **Model** dropdown is built from the sensor registry.
- **Serial port** field takes a `/dev/serial/by-path/…` value. Press
  **↻ detect** to list connected USB serial devices with their **USB id
  (vid:pid), vendor, model, serial**, and the `/dev/ttyUSB*` each currently
  maps to. Most lidars use a generic CP2102/CH340 bridge, so those IDs look
  alike — **pick by physical USB port**; re-run detect after replugging to
  see which entry moved.
- The chosen port is stored in `console_config.json` normalised to its
  stable `by-path` form (survives reboot + replug, unlike `/dev/ttyUSBn` and
  unlike `by-id`, which cheap bridges can't populate). For LD-family lidars
  it's passed as `port_name`; for others as `lidar_serial_port:=` to
  `lasers.launch.py`.
- **Live 2D LiDAR viewer**: a lightweight HTML5 polar plot fed by
  `ros2 topic echo /scan` over SSE — works from any browser, unlike the
  driver's own local-RViz `view_*` launch files.
- Also here: the **LiDAR-over-WiFi-UDP bridge** (`socat` a firmware UDP relay
  into a local pty) — see [LiDAR over WiFi UDP](LiDAR-over-WiFi-UDP).

---

## 7. Navigation (SLAM & Nav tab)

1. Pick your saved **map**.
2. **Edit Nav2 Parameters (YAML)** opens the in-browser editors (Nav2 / EKF /
   SLAM), one per distro. Change values (`inflation_radius`, `robot_radius`,
   `max_vel_x`, …) and **Save Nav2 YAML** → `console_nav2_<distro>.yaml`.
3. **Start navigation** runs `launch_nav2.py` →
   `navigation.launch.py params_file:=console_nav2_<distro>.yaml
   distro:=<distro> depth_costmap:=…`.

### Depth camera in the costmap
Every shipped config lists `observation_sources: scan pointcloud`. At launch,
`launch_nav2.py` reads `depth_costmap` (`auto` = on iff
`LINOROBOT2_DEPTH_SENSOR` is set / `true` / `false`); when **off** it hands
nav2 a generated `console_nav2_gated_*.yaml` with `pointcloud` removed (so no
"observation buffer has not been updated" spam) — **your saved YAML is never
modified**. Console passes `true`/`false` from the Bringup depth-sensor
selection. `collision_monitor` stays lidar-only by design.

### AI Tuning Studio (same tab)
- **AI Robotics Tuning Assistant** — describe a symptom ("robot overshoots
  the goal", "map keeps spinning during SLAM", "can't get through the
  doorway"); it returns a diagnosis + concrete `nav2_patch` / `ekf_patch` /
  `slam_patch` deltas to one-click apply. Recognises the drift / overshoot /
  unreachable-goal / rotation classes plus upstream issue signatures
  (#113 & #67, #37, #76, #12 & #15).
- **9 presets** (`standard_diff`, `mecanum_omni`, `cautious_indoor`,
  `fast_open_space`, `anti_drift`, `anti_overshoot`, `destination_guarantee`,
  `smooth_rotation`, `high_res_slam`).
- **Interactive sliders** for velocity/accel limits, goal tolerances,
  inflation, EKF frequency, `v_y` / IMU-yaw fusion, SLAM resolution.

Patching is **opt-in per key** — a targeted fix never resets parameters it
wasn't given. Details: [Nav2 Customization Guide](Nav2-Customization-Guide).

### Drive-specific EKF
`ekf_2wd.yaml` / `ekf_4wd.yaml` set `odom0` `v_y = false` (differential/skid
robots must not fuse lateral velocity — wheel slip during in-place spins
otherwise integrates into phantom drift, upstream #113 / #67);
`ekf_mecanum.yaml` sets `v_y = true`. All 50 Hz, `two_d_mode: true`, IMU
angular-velocity only.

---

## 8. Export & Merge (in the YAML editors)

Take the tuned params out of the console:

| Action | Endpoint | Result |
| :--- | :--- | :--- |
| **Export bundle** | `POST /api/params/export` | `config/navigation_<distro>.yaml` (jazzy/lyrical/rolling), `config/ekf*.yaml`, `config/slam.yaml`, a self-contained **`launch/nav2.launch.py`** and a README, written to a directory you choose — runnable with `ros2 launch` without the console. |
| **Merge** | `POST /api/params/merge` | Comment-preserving, **per-key** overlay of the active config onto a target (console template, or the `linorobot2_navigation` package config) — or of a pasted external params file onto the active config. `dry_run` gives a preview; keys only in the source are reported, not written. |
| **Promote** | `POST /api/params/promote` | Whole-file copy in any of the four active ↔ template / active ↔ package directions. |

The merge keys every scalar line by its full indent-path, so duplicate leaf
names (`topic:`, `plugin:`, `observation_sources:` …) merge correctly and
the target's comments / blank lines / key order are untouched
(`yaml_merge.py`, stdlib only).

---

## 9. Visualization

- **Live 2D LiDAR** — Sensors / LiDAR tab (above).
- **3D RViz, headless** — **Start RViz via noVNC** on the SLAM & Nav tab:
  Xvfb + x11vnc + websockify → a browser page, no VNC client. Heavier than
  the rest of Console; on a 4 GB-class SBC prefer the 2D viewer unless you
  need the full map/costmap/TF view and to click 2D nav goals.
- **Gazebo simulation** — Docker service `kasmvnc` on `:3000`; one-click
  **Open VNC Display (:3000) ↗**. Gazebo and RViz share the `:200` X11
  display via `/tmp/.X11-unix`.

---

## 10. Firmware tab

Launches `linorobot2_hardware`'s robot_config_engine — in a
`python:3.11-slim` container (PlatformIO/CMake/git pre-installed) or native
host Python, with optional SSH remote execution and TTY passthrough for
flashing over the network.

---

## 11. Automated Browser Verification (Playwright)

To verify Console and Configuration Engine browser features before operating physical hardware:

```bash
# Broad UI walkthrough (25 checks)
python3 tools/console/verify_browser.py

# Modal path and USB serial port pickers (16 checks)
python3 tools/console/verify_pickers.py
```
All tests execute headlessly with pre-installed Chromium and zero external network or cloud dependencies.

---

## File layout

```
tools/console/
├── launch_bringup.py / launch_nav2.py   modular ROS 2 launchers
├── launch/                                bringup.launch.py, navigation.launch.py, slam.launch.py
├── patcher.py / yaml_merge.py            stdlib config patch + merge
├── gamepad_publisher.py                  virtual gamepad cmd_vel publisher (20 Hz, 0.5s deadman)
├── rviz/teleop.rviz                      teleop RViz preset in odom frame
├── test_console.py                       unit test suite (70/70 PASS)
├── config/                               nav2_<distro>[_mecanum].yaml, ekf_*.yaml, slam.yaml, <robot>_config.yaml
└── web/                                  server.py, index.html, app.js, style.css
```
