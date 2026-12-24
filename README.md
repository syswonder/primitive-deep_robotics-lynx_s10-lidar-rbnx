# primitive-lynx_lidar

Robonix 3D lidar primitive for the DeepRobotics Lynx S10 ("山猫"). The S10 has
two RoboSense Airy lidars driven by `rslidar_sdk` (`~/rslidar_ws`) on the NX,
publishing standard `sensor_msgs/PointCloud2`:

| topic | frame | notes |
|-------|-------|-------|
| `/airy_201/points` | `airy_201` | front lidar — VERTICAL scan (pitched +90°) (default source) |
| `/airy_202/points` | `airy_202` | back lidar — VERTICAL mount facing backward |
| `/LIDAR/POINTS` | — | robot LIO-fused cloud (only when perception stack runs) |

Exposed Robonix capabilities: `robonix/primitive/lidar/lidar3d` (one lidar,
configurable) and, when the deployment sets `scan_topic`,
`robonix/primitive/lidar/lidar` (2D LaserScan, for engines such as
slam_toolbox that cannot consume a cloud).

The deployment's `scripts/lio_cloud_merge.py` is the single merger for both
clouds. It publishes `/scanner/cloud_lio` (front lidar frame, XYZIRT) for
FAST-LIO and `/scanner/cloud_merged` (base_link, XYZ) for RTAB-Map and Nav2,
plus `/scanner/scan_nav` (forwarded as the merged 2D scan for the costmaps).
A `base_link` rectangular self-filter (0.68 x 0.46 m gait envelope + margin)
keeps the robot's own legs/body out of all three products. This primitive
declares the merged cloud as `lidar3d`, and optionally `/scanner/scan_nav` as
`lidar2d`.

## External dependencies

| dependency | pinned version | how it is used |
|------------|----------------|----------------|
| `rslidar_sdk` | v1.5.20 (`8b4b4b7`) | `scripts/install.sh` downloads the pinned commit into `$RSLIDAR_WS/src/rslidar_sdk`, applies the XYZIRT/BEST_EFFORT patches, writes `config/rslidar_config.yaml`, and builds with colcon; `scripts/start.sh` runs `rslidar_sdk_node` |
| `rs_driver` | v1.5.20 (`897b14d`) | submodule of `rslidar_sdk`; fetched and locked explicitly at the pinned commit into `$RSLIDAR_WS/src/rslidar_sdk/src/rs_driver` |
| `rslidar_msg` | v1.5.10 (`fe8a95c`) | downloaded from GitHub and built alongside the driver for `rslidar_msg/msg/RslidarPacket` |
| ROS 2 Humble, `colcon`, `libpcap-dev` | system install | driver and wrapper build/runtime |
| `rbnx` + `robonix-api` | Robonix install (`rbnx path robonix-api`) | primitive runtime (`lynx_lidar.main`) |
| RoboSense Airy lidars | hardware (UDP) | point cloud and IMU source |

The driver is not vendored in the package: `scripts/install.sh` downloads the
pinned commits on demand (shallow, single-commit fetch, into the workspace),
trying `RSLIDAR_GIT_MIRROR` and then GitHub directly. A local `third_party/`
tree, if present, is used only as an offline fallback (`RSLIDAR_SOURCE=bundled`
forces it); it is no longer part of the package and can be deleted. Keep the
pins at the top of `scripts/install.sh` in sync when upgrading the driver.
`rbnx codegen` (build) additionally needs the Robonix source tree registered
with `rbnx setup`.

## Build & run

```sh
rbnx codegen -p . --mcp
bash scripts/start.sh
```

`scripts/start.sh` publishes the `base_link -> airy_201` (front, pitched) static
TF from the S10 URDF, launches `rslidar_sdk_node`, then runs the primitive; the
driver and TF publisher are torn down with the primitive.

If the driver workspace is missing (fresh NX, wiped `~/rslidar_ws`), `start.sh`
calls `scripts/install.sh` automatically: it downloads the pinned `rslidar_sdk`
+ `rs_driver` + `rslidar_msg` commits into the workspace, applies the
deployment config/patches (XYZIRT, BEST_EFFORT point cloud, Airy ports/host
address) and builds with `ENABLE_IMU_DATA_PARSE=ON`. The install is idempotent
— nothing happens once the binary exists — and can be run by hand:

```sh
bash scripts/install.sh            # install if missing
FORCE=1 bash scripts/install.sh    # re-apply config/patches and rebuild
```

Overrides: `RSLIDAR_WS` (default `~/rslidar_ws`), `RSLIDAR_SOURCE`
(`auto` default, `remote` download-only, `bundled` use local `third_party/`),
`RSLIDAR_SDK_REF` / `RSLIDAR_MSG_REF` / `RSLIDAR_RS_DRIVER_REF` (pinned
commits), `RSLIDAR_GIT_MIRROR` (default `https://gh-proxy.org/`, empty = fetch
github.com directly), `LIDAR_HOST_IP` (default `10.21.33.100`),
`LYNX_LIDAR_AUTO_INSTALL=0` to disable auto-install. Source of truth for the
driver config: `config/rslidar_config.yaml`.

See `CAPABILITY.md`. The rslidar topics have no flowing data until the lidar is
powered and returning UDP; the primitive stays Deferred until then.
