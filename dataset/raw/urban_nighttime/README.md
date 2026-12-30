# Urban Nighttime Raw Data

Download the Urban Nighttime V2I dataset from the permanent Baidu Netdisk directory below.

## Download Information

- Baidu Netdisk directory: [Urban Nighttime](https://pan.baidu.com/s/1wGR4QxGfyCCPRupGFwkbnQ)
- Extraction code: `e0tu`
- Validity: Permanent
- Netdisk path: `/SynthSoM-Twin/dataset/raw/urban_nighttime/`
- Local placement: `dataset/raw/urban_nighttime/`


## Files

The Urban Nighttime dataset contains 12,940 simulated frames (0–12,939) and 3,981 measured records.

~~~text
urban_nighttime/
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

Keep the ZIPs intact. [Data fields and inference inputs](../../README.md)

## Data fields

- Urban Daytime and Urban Nighttime share the simulated trajectory, geometry, multipath data and path loss.
- `path_loss.csv` stores `inf` at frame 6270.
