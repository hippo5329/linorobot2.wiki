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

## Podman

`podman compose` (the compose plugin) and the standalone `podman-compose`
tool are both valid, and which one is actually installed varies by system.
Console resolves this at run time:

```bash
if command -v podman-compose >/dev/null 2>&1; then COMPOSE="podman-compose"; else COMPOSE="podman compose"; fi
```

## Visualization: KasmVNC, not RViz-over-noVNC

The `kasmvnc` service (`lsiobase/kasmvnc:alpine321`, host networking,
`DISPLAY=:200`) streams the whole virtual display to a browser at
`http://<host_ip>:3000`. This is the Docker-path equivalent of Console's own
native Xvfb+x11vnc+noVNC "Visualize" card (see [Console](Console)) -- if
you're running the Docker/Podman path, use `kasmvnc`, since it's already
included and already covers Gazebo as well as RViz. Console's native noVNC
feature exists for the *native* install path, which has no equivalent
built in.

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
