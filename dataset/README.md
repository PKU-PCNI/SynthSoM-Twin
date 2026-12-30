# Dataset

## First release · 60 GHz

Download a scene from Baidu Netdisk and place its contents under `dataset/raw/<scene>/`. Keep the ZIP files intact. Each scene has 13 archives. The two downloads total 64,322,172,249 bytes.

| Scenario | Baidu Netdisk directory | Extraction code | Validity |
|---|---|---|---|
| Suburban Daytime (`suburban_daytime`) | [Open directory](https://pan.baidu.com/s/1C4c9BRjU3hqhsZ5S3ey_3g) | `e6qa` | Permanent |
| Urban Nighttime (`urban_nighttime`) | [Open directory](https://pan.baidu.com/s/1wGR4QxGfyCCPRupGFwkbnQ) | `e0tu` | Permanent |

| Scene | Conditions | Simulation frame IDs | Measured records |
|---|---|---|---:|
| [Suburban Daytime](raw/suburban_daytime/) | Low traffic | 0–14,023 | 7,012 |
| [Urban Nighttime](raw/urban_nighttime/) | Medium traffic | 0–12,939 | 3,981 |

## Archive layout

~~~text
<scene>/
├── communication/
│   └── mmwave_60ghz/
│       └── multi/
│           ├── beam_powers.zip
│           ├── path_data.zip
│           └── path_loss.zip
├── geometry/
│   └── rsf-rx.zip
├── real_world/
│   └── dataset.zip
└── sensing/
    ├── rsf/
    │   └── multi/
    │       ├── camera_data.zip
    │       ├── depth_data.zip
    │       ├── lidar_data.zip
    │       └── radar_data.zip
    └── vehicle/
        └── multi/
            ├── camera_data.zip
            ├── depth_data.zip
            ├── lidar_data.zip
            └── radar_data.zip
~~~

## Inference inputs

Both tasks use nine ZIPs per scene. Download `geometry/rsf-rx.zip` and all four sensing archives from each of `rsf/multi/` (roadside) and `vehicle/multi/` (onboard). The model reads distance, azimuth and elevation from `rsf-rx/rsf_veh_dis_angle_multi/rsf_veh_dis_angle.csv`. It combines RGB and depth with LiDAR and radar points from both views. Urban Nighttime also includes an overhead camera stream.

## Communication and measurements

- `beam_powers.zip` contains per-frame beam labels. `path_data.zip` contains multipath parameters. `path_loss.zip` contains `path_loss.csv`.
- `real_world/dataset.zip` contains independently indexed measurements.
- Urban Daytime and Urban Nighttime capture the same intersection under different lighting conditions.

[Run inference](../README.md#run-inference)
