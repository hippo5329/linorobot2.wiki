# LiDAR over WiFi UDP

`linorobot2_hardware` (the firmware/microcontroller side of this project)
has a "LiDAR over WiFi UDP" feature, intended for PC-less robots where the
LiDAR is wired to the MCU instead of directly to a robot computer. It's
documented on the firmware side (`linorobot2_hardware.wiki`'s
Web-UI-Tutorial: *"forwards raw LiDAR serial frames to a host over UDP...
Only useful when the robot has no onboard PC"*), but **nothing documents how
to actually consume that UDP stream from ROS2** -- there's no bridge,
`socat` recipe, or driver-level UDP consumer mentioned anywhere in either
repo or wiki. This page and [Console](Console)'s Sensors tab fill that gap.

## What's actually on the wire

`firmware/lib/lidar/lidar.cpp` does a raw byte-stream relay, no framing:

```cpp
// on UART RX from the physical LiDAR, once buffered bytes exceed 128:
udp.beginPacket(LIDAR_SERVER, LIDAR_PORT);
udp.write(buf, len);
udp.endPacket();
```

No header, no sequence number, no length prefix -- just whatever bytes the
LiDAR's own UART emitted, chunked opportunistically into UDP datagrams
(≤512 bytes each). There's even a `// TODO: add TCP for reliable data packet
sequence` comment acknowledging packet loss/reordering is a known,
unaddressed risk of using UDP for this.

**The MCU is the client** -- it sends packets *to* `LIDAR_SERVER:LIDAR_PORT`
(`config/lino_base_config.h`: `LIDAR_SERVER` = the robot computer's IP,
`LIDAR_PORT` default `8889`; set via config-engine's `cfg-lidar-ip`/
`cfg-lidar-port` fields). **The robot computer just listens** on that UDP
port -- no outbound connection needed from the ROS2 side.

## Consuming it: a UDP-to-serial bridge

Every ROS2 LiDAR driver (`ldlidar_stl_ros2`, `ydlidar_ros2_driver`,
`sllidar_ros2`, ...) expects to open a local serial device, not a raw UDP
socket. `socat` turns the UDP stream into something that looks like a normal
serial port:

```bash
socat -d -d UDP-LISTEN:8889,reuseaddr PTY,link=/dev/lidar_udp_bridge,raw,echo=0,mode=666
```

Then point the driver at `/dev/lidar_udp_bridge` with `comm_mode=serial` (or
the equivalent plain serial-port parameter for other drivers) and whatever
baudrate matches the physical LiDAR's actual UART rate (the MCU's
`LIDAR_BAUDRATE` setting -- this is a raw passthrough, so the baudrate has to
match on both ends even though the transport in between is UDP).

Console's Sensors tab does exactly this for the `ldlidar_stl_ros2` family
(LD06/LD19/STL27L) -- select "LiDAR-over-WiFi-UDP bridge" as the connection
mode, set the UDP listen port to match `LIDAR_PORT`, and it starts the
`socat` bridge and the driver node together.

## This is not the same as the driver's own "UDP server/client" mode

`ldlidar_stl_ros2` also has native `comm_mode=udp_server`/`udp_client`
options -- but those are for the driver talking to a *network-attached*
LiDAR directly (a different piece of hardware/firmware entirely), unrelated
to linorobot2_hardware's raw-relay feature above. Console's Sensors tab
offers both, labeled separately, so it's clear which one actually matches
this repo's firmware feature.
