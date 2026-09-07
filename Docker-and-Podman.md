# Docker and Podman

linorobot2 ships its own `docker/docker-compose.yaml` + `docker/Dockerfile`
(see `docs/docker.md` for the upstream-documented flow, and
`docker/README.md`). This page covers the practical parts that trip people
up, and how [Console](Console)'s Docker/Podman install mode automates them.

## Why use it

No ROS2 install on the host at all -- useful on unsupported OS versions, for
cloud-based simulation, or when you'd rather not touch the host. The image
build itself runs `install.bash` (sensor drivers included) *inside* the
container -- see [Launch File Internals](Launch-File-Internals) for how that
differs from the runtime env vars.

## The three required manual steps (that Console automates)

1. **`docker/.env`** -- `BASE_IMAGE` (`hardware`/`gazebo`/`gazebo-cuda`),
   `ROBOT_BASE` (`2wd`/`4wd`/`mecanum`), `LASER_SENSOR`/`DEPTH_SENSOR`
   (coarser names than the ROS launch-arg values -- see
   [Launch File Internals](Launch-File-Internals)), `BASE_SERIAL_PORT`,
   `ROS_DOMAIN_ID`, `GPU_ID` (for `gazebo-cuda`).
2. **Host udev rules** -- the image has the drivers, but the persistent
   `/dev/<sensor>` symlink still has to exist on the **host** (`docs/docker.md`
   says to use `install.bash --udev-only` for this; Console instead reuses
   its own native udev-rule commands from the Sensors tab, so nothing on the
   host ever runs `install.bash`).
3. **`docker-compose.yaml`'s `bringup` service `devices:`** -- has to list
   the actual host device paths (MCU serial port, laser symlink) to pass
   into the container. Console writes these into a
   `docker-compose.override.yaml` instead of editing the vendored compose
   file in place (`docker compose`/`podman compose` merge `*.override.yaml`
   automatically).

## Rootless Docker & Podman Daemon Best Practices

When running development containers and micro-ROS agents on Linux, always prefer **Rootless Docker** or **Rootless Podman**:
- **Host Permission Isolation**: Rootless containers map UID 0 inside the container to the unprivileged host user (`UID 1000`), ensuring all build artifacts and logs remain editable without `sudo`.
- **Systemd User Linger**: Ensure user lingering is enabled via `loginctl enable-linger $USER` so background agent services persist across terminal disconnects and power-cycles.
- **Socket Configuration**: Point docker clients to `export DOCKER_HOST="unix://${XDG_RUNTIME_DIR:-/run/user/$(id -u)}/docker.sock"`.
- **Automated Setup in Web UIs**: Both Linorobot2 Console and Robot Configuration Engine automatically detect whether rootless Docker is active on Linux. If inactive, they provide 1-click automated setup (`dockerd-rootless-setuptool.sh install -f`) and auto-install Docker/Podman if not found on the host system.

## micro-ROS Agent Port Conflict Resolution

![micro-ROS Agent Port Conflict Modal](images/console_agent_port_conflict_modal.png)

Before launching a containerized micro-ROS agent, Console and the Configuration Engine perform pre-flight checks to ensure no competing process, background container, or debug terminal is holding the serial port:
```bash
# Check and kill lingering processes on the port
fuser -k -TERM /dev/ttyUSB0 || fuser -k -TERM /dev/ttyACM0
# Allow kernel serial driver to settle
sleep 0.5
```
Both web applications feature interactive pre-flight conflict detection and a 1-click **🛑 Release Port** button to automatically terminate conflicting containers and processes.

## Dedicated Console Docker Compose Stack

To prevent modifying upstream `docker/` configuration files, Console ships its own
isolated stack at `tools/linorobot2_console/docker/docker-compose.yaml`:

- **Single Source of Truth Mount**:
  ```yaml
  volumes:
    - ../../../config:/home/ros/linorobot2_ws/src/linorobot2/config:rw
  ```
- **Config File Injection**: Automatically passes `config_file:=/home/ros/linorobot2_ws/src/linorobot2/config/${ROBOT_NAME:-linorobot2}_config.yaml`
  to `bringup`, `slam`, and `navigate` services.
- **Fresh Container Verification**: Validated on clean `ros:jazzy-ros-base` images
  with zero environment variables or shell modifications; all hardware kinematics,
  sensor topics, and Nav2 parameters load purely from the mounted YAML.

## 4-Mode Config Engine Launch Architecture

Console supports four distinct execution modes for firmware configuration and deployment:
1. **Mode 1 (Local Native)**: Runs `server.py` natively with host Python and local serial ports.
2. **Mode 2 (Local Docker)**: Runs inside a `python:3.11-slim` container with PlatformIO and USB passthrough.
3. **Mode 3 (Remote Native SSH)**: Connects to a remote robot SBC over SSH with interactive TTY passthrough.
4. **Mode 4 (Remote Docker SSH)**: Launches containerized deployment directly on the remote robot host.

## Podman

`podman compose` (the compose plugin) and the standalone `podman-compose`
tool are both valid, and which one is actually installed varies by system.
Console resolves this at run time:

```bash
if command -v podman-compose >/dev/null 2>&1; then COMPOSE="podman-compose"; else COMPOSE="podman compose"; fi
```

## Visualization: KasmVNC & Display Sharing

The `kasmvnc` service (`lsiobase/kasmvnc:alpine321`, host networking,
`DISPLAY=:200`) streams the complete virtual desktop to a browser at
`http://<host_ip>:3000`. Console provides a direct **"Open VNC Display (:3000) ↗"** button.

### X11 Socket Sharing for Gazebo Sim & RViz
To enable GUI services (`gazebo`, `rviz`, `rviz-nav`) to render into the
virtual display without X11 crashes, `docker-compose.override.yaml` binds
the X11 socket directory:
```yaml
services:
  kasmvnc:
    volumes:
      - /tmp/.X11-unix:/tmp/.X11-unix
```
When `kasmvnc` initializes `DISPLAY=:200`, the UNIX domain socket `/tmp/.X11-unix/X200`
is exposed to the host and all sibling containers extending `base`.

### Verified Simulation Stack
Running Gazebo with `DISPLAY=:200 docker compose up -d gazebo` runs `turtlebot3_world`
at 100% real-time factor, publishing:
- `/clock`: Simulation time synchronization.
- `/odom/unfiltered`: Simulated differential drive odometry.
- `/imu/data`: Linear acceleration with gravitational vector and angular velocity.
- `/scan`: 360-degree simulated LiDAR laser scans against obstacles.
- `/camera/*`: RGB and depth camera image streams.

## Containerized micro-ROS Agent (Zero Source Build)

Instead of compiling `micro_ros_agent` from source inside `~/uros_ws` (which requires
lengthy `colcon build` passes), use the official container image:
```bash
docker run --rm --net=host --privileged -v /dev:/dev -e ROS_DOMAIN_ID=0 microros/micro-ros-agent:$ROS_DISTRO serial --dev /dev/ttyUSB0 -b 921600
```
This is fully automated in Console's Settings tab and Config Engine Phase 2/9,
falling back to `:rolling` if the distribution tag is unreleased.

## Running services through Console vs. Tmuxinator

`docs/docker.md` describes Tmuxinator profiles (`docker/profiles/*.yml`) for
multi-pane sessions -- one command opens a tmux window with `kasmvnc` +
`gazebo`/`bringup` + `slam`/`navigate` + `rviz`/`rviz-nav` all in named
panes. Console doesn't manage Tmuxinator profiles; its Sensors tab's service
dropdown starts one `docker compose up <service>` at a time through the
same exec/console pane as everything else. For a full multi-service session
(e.g. `kasmvnc` + `bringup` + `slam` running together), either use
Tmuxinator directly, or open Console in multiple browser tabs -- each
`docker compose up <service>` occupies Console's one exec slot per action,
same as any other long-running command.


## LAN Docker Registry (optional)

To accelerate repeated builds, avoid Docker Hub pull rate limits (`toomanyrequests: You have reached your unauthenticated pull rate limit`), and distribute images instantly across several machines, you can run a Docker Registry on your own network and point Console at it. A typical deployment looks like:

| Attribute | Details |
| :--- | :--- |
| **Endpoint (HTTPS)** | `https://<your-registry-host>/` (port 443), e.g. behind Tailscale Serve or any reverse proxy |
| **Host Fallback (LAN HTTP)** | `http://192.168.1.50:5000/` |
| **Pre-Seeded Images** | `linorobot2-builder:latest` (PlatformIO, CMake, micro-ROS IDL tools)<br/>`microros/micro-ros-agent:jazzy` (and supported distros) |
| **TLS Certificate** | Provision a real certificate on the proxy — Tailscale Serve with ACME, or any reverse proxy with a valid cert. Docker and Podman then verify it natively, with **zero `--insecure-registry` configuration** and no custom CA on each SBC. |
| **Download Speed** | ~50+ MB/s over a LAN or mesh VPN link. |

### Configurable Registry in Console & Config Engine
In both **Linorobot2 Console** and **Robot Configuration Engine**, the container registry can be set via the Header Workflow Stack (`📦 Registry:`) or in the Settings tab:
- **`auto`**: Smart auto-detection. Probes the registry host you entered; if it answers, pulls from it, otherwise falls back to upstream Docker Hub. Empty host means no probe at all.
- **`cluster`**: Forces pulling from the registry host you entered, with no Docker Hub fallback probe.
- **`dockerhub`**: Bypasses registry probing and pulls directly from official Docker Hub.
- **`custom`**: The same `host:port` field, for an arbitrary registry URL.

> The registry host is site specific, so nothing is hardcoded: `auto`, `cluster` and `custom` all
> probe whatever you put in the `host:port` field, and probe nothing when it is empty.

### Unattended Boot Autostart with Containers
When using **Podman + systemd** or **Rootless Docker**, enable user lingering so containers launch upon SBC power-on without requiring an active SSH session:
```bash
loginctl enable-linger $USER
```
Linorobot2 Console's **Robot Boot Autostart** card in the Settings tab can configure this automatically in 1 click.
