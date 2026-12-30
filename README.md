# SynthSoM-Twin

SynthSoM-Twin is a framework for generating a multi-modal sensing-communication digital-twin dataset and studying Sim2Real transfer across wireless communication scenarios.

## 📌 Overview

Based on the construction architecture of the SynthSoM dataset, the SynthSoM-Twin dataset further completes the digital twin reconstruction of real-world scenarios in DeepSense 6G, achieving spatio-temporal consistency between the physical world and the simulation environment. The dataset covers two typical V2I scenarios, including urban and suburban scenarios. Data acquisition and construction comprehensively consider three types of scenario conditions: multi-frequency bands, multi-perspectives, and multi-vehicle traffic densities.

The reconstructed digital-twin scenarios include two components: static scenes and dynamic objects. Real 3D reconstruction models are used to restore static scenes, while multi-modal detection and tracking algorithms are used to restore dynamic object types and trajectories. The constructed SynthSoM-Twin dataset contains 70,000 synchronized RGB images, 70,000 depth maps, 70,000 LiDAR point clouds, 20,000 millimeter-wave radar point clouds, and 70,000 large- and small-scale channel-fading samples. Experimental results show that injecting less than 15% of real-world data can balance model performance and real-world data cost, indicating that a suitable digital-twin dataset can reduce measurement costs by an average of 85%.

![SynthSoM-Twin dataset overview](https://cdn-uploads.huggingface.co/production/uploads/69cf2558a553c0a282fcdce9/_IpJvUXbxJ8NyFUSS48gY.png)

## First release

The first release includes two 60 GHz scenes and eight checkpoints for path loss and beam prediction.

| Resource | Contents | Local directory |
|---|---|---|
| [Dataset downloads and extraction codes](dataset/README.md) | Suburban Daytime and Urban Nighttime, 13 ZIPs each | `dataset/raw/<scene>/` |
| [Weight downloads and extraction codes](models/README.md) | CNN, LSTM, MLP and Transformer for both tasks | `models/<family>/<task>/` |
| [Inference code and extraction code](code/inference/README.md) | Path loss and beam prediction | `code/inference/` |

## Run inference

[Download the inference ZIP](https://pan.baidu.com/s/1mroe6eieQFOigmM2pIr_aw) with extraction code `st6m`. Extract `SynthSoM-Twin_Inference_Code.zip` at the repository root to create `code/inference/` alongside `dataset/` and `models/`.

1. Use a CUDA-enabled PyTorch environment. The tested setup used Python 3.10.16, PyTorch 2.6.0+cu124, torchvision 0.21.0, NumPy 2.2.6, SciPy 1.15.2, Pillow 11.0.0, Matplotlib 3.9.0, timm 1.0.14 and einops 0.8.1.
2. Install the CUDA extensions `pointnet2_ops` (tested with 3.0.0) and `selective_scan_cuda` from Mamba for your PyTorch and CUDA versions.
3. Place `geometry/rsf-rx.zip` and the eight sensing ZIPs in the [scene directory](dataset/README.md#archive-layout). The scripts read the ZIPs directly.
4. Download the [checkpoint](models/README.md) for the selected task and model. Run the commands from the repository root.

~~~bash
python -c "import torch, pointnet2_ops, selective_scan_cuda; assert torch.cuda.is_available()"
~~~

### Path loss for Urban Nighttime

Use `models/cnn/path_loss/path_loss_CNN.pth`.

~~~bash
python code/inference/infer_path_loss.py --scene urban_nighttime --model CNN --frames 0 64
~~~

`outputs/urban_nighttime/path_loss_CNN.json` stores the predicted path loss in dB (`path_loss_db`) for each frame.

### Beam prediction for Suburban Daytime

Use `models/transformer/beam_power/beam_power_Transformer.pth`.

~~~bash
python code/inference/infer_beam_power.py --scene suburban_daytime --model Transformer --frames 0 64
~~~

`outputs/suburban_daytime/beam_power_Transformer.json` stores 64 beam scores (`logits`) and the indices of the three highest-scoring beams (`top3_zero_based`) for each frame.

### Options

| Argument | Meaning |
|---|---|
| `--model` | `CNN`, `LSTM`, `MLP`, `Transformer` or `all` (default) |
| `--scene` | Defaults to `urban_nighttime` for path loss and `suburban_daytime` for beam prediction |
| `--frames` | Space-separated zero-based frame IDs, default `0 1` |
| `--batch-size` | Default 2. |
| `--root` | Directory containing `dataset/raw/` and `models/`. Defaults to the repository root. |
| `--data-root`, `--models-root` | Override the `dataset/raw/` and `models/` paths independently |
| `--out` | Output directory, default `outputs/` under the current working directory |

## Code layout after extraction

~~~text
code/
└── inference/
    ├── network/
    │   ├── __init__.py
    │   ├── CrossModalGenerativeNetwork.py
    │   ├── ECAResNet.py
    │   ├── legacy.py
    │   ├── MambaVision.py
    │   ├── MambaVision_utils.py
    │   ├── ops.py
    │   ├── point_nn.py
    │   ├── point_nn_model_utils.py
    │   └── radar_encoder.py
    ├── infer_beam_power.py
    ├── infer_path_loss.py
    ├── inference.py
    └── prepare.py
~~~

`prepare.py` reads synchronized samples from the ZIPs. `inference.py` checks the weights, runs the selected networks and writes JSON predictions. The two entry points select the task.

## 📜 Citation

J. Chen, Z. Huang, X. Cai, X. Cheng, and L. Yang, “SynthSoM-Twin: A Framework to Generate Multi-Modal Sensing-Communication Digital-Twin Dataset for Sim2Real Transfer,” *IEEE Transactions on Machine Learning in Communications and Networking*, vol. 5, pp. 1–17, 2027. [DOI 10.1109/TMLCN.2026.3754388](https://doi.org/10.1109/TMLCN.2026.3754388)

~~~bibtex
@article{chen2027synthsomtwin,
  author  = {Chen, Junlong and Huang, Ziwei and Cai, Xuesong and Cheng, Xiang and Yang, Liuqing},
  title   = {{SynthSoM-Twin}: A Framework to Generate Multi-Modal Sensing-Communication Digital-Twin Dataset for {Sim2Real} Transfer},
  journal = {IEEE Transactions on Machine Learning in Communications and Networking},
  volume  = {5},
  pages   = {1--17},
  year    = {2027},
  doi     = {10.1109/TMLCN.2026.3754388}
}
~~~

## License

See the [project license](LICENSE). The NVIDIA copyright and licensing notice in `code/inference/network/MambaVision.py` applies to that file.
