---
description: Lynx S10 激光雷达原语 — 把 rslidar_sdk 的 PointCloud2 声明为 lidar3d，可选把融合 2D 扫描声明为 lidar
---

# lynx_lidar — Lynx S10 3D lidar primitive

S10 装有两台 RoboSense Airy 雷达，由 NX 上的 `rslidar_sdk`（`~/rslidar_ws`）驱动，
已原生发布标准 `sensor_msgs/PointCloud2`：

| 话题 | frame | 说明 |
|---|---|---|
| `/airy_201/points` | `airy_201` | 前雷达 — 竖装（pitch +90°），扫描面为竖直圆盘 |
| `/airy_202/points` | `airy_202` | 后雷达 — 竖装朝后（同一支架绕 base_link Z 转 180°），覆盖后半空间 |
| `/LIDAR/POINTS` | — | 机器人 LIO 融合点云，仅感知栈运行时发布（备选） |

本原语确认流存活后，把其中一个话题声明为 `robonix/primitive/lidar/lidar3d`；
若部署配置了 `scan_topic`，再把同一融合结果投影出的 2D 扫描声明为
`robonix/primitive/lidar/lidar`（供 slam_toolbox 这类只吃 LaserScan 的引擎）。

> 前后雷达由部署侧 `scripts/lio_cloud_merge.py` 统一融合一次：
> `/scanner/cloud_lio`（前雷达系，XYZIRT）给 FAST-LIO，
> `/scanner/cloud_merged`（`base_link`，XYZ）给 RTAB-Map 和 Nav2，
> `/scanner/scan_nav` 给 costmap/WebUI。融合时在 `base_link` 下用矩形自过滤
> （0.68 x 0.46 m 步态包络 + 余量）去掉机器人自身的腿/机身；本原语声明的
> `lidar3d` 就是这个融合后的点云。

## 接口

### `robonix/primitive/lidar/lidar3d` — topic_out (`sensor_msgs/PointCloud2`)

单向输出流，指向配置的源话题（默认前雷达 `/airy_201/points`，竖直扫描）。

### `robonix/primitive/lidar/lidar` — topic_out (`sensor_msgs/LaserScan`)

可选。仅在配置了 `scan_topic` 时声明，通常指向部署融合器
`scripts/lio_cloud_merge.py` 的 `/scanner/scan_nav`（`base_link`、720 bins、
12 m、sensor-data QoS、10 Hz）。slam_toolbox 用这个契约做 2D 建图/定位；
rtabmap 不需要它。未配置时本原语只声明 `lidar3d`，行为与旧版本一致。

## 为什么只暴露一台

两台雷达在不同 frame（`airy_201` / `airy_202`），把两帧点云合并成单条
`lidar3d` 需要 TF 变换到公共坐标系；这里不自行融合，交给机器人 LIO 融合源
（`/LIDAR/POINTS`）或后续的 TF 合并层。需要同时覆盖两台时，把 `points_topic`
切到融合源，或另加一个 provider。

## Config（部署清单 `config:`）

| key | default | 含义 |
|-----|---------|------|
| `points_topic` | `/airy_201/points` | 源点云话题（前雷达，竖装朝前；`/airy_202/points` 为后雷达，竖装朝后） |
| `qos` | `reliable` | `lidar3d` 声明的 QoS（rslidar_sdk 为 RELIABLE） |
| `scan_topic` | 空 | 若设置，则把该 LaserScan 话题声明为 `lidar2d`（如 `/scanner/scan_nav`） |
| `scan_qos` | `best_effort` | `lidar2d` 声明的 QoS（融合器发 sensor-data） |
| `sentinel_timeout_s` | `15.0` | 等待首帧点云/扫描的超时 |

## 注意

rslidar_sdk 节点起来并注册了发布者，但如果雷达没上电/没有 UDP 数据，话题上
不会真的有点云；本原语会保持 `Deferred` 直到点云真正流动。配置了
`scan_topic` 时，两条流都确认后才声明契约——任何一条没数据都会保持
`Deferred`，不会先广告一个空端点。
