# Inference weights

Place each PTH file in the matching model and task directory. Inference verifies its SHA-256 checksum. Use `--model all` to run all four checkpoints for one task.

~~~text
models/
├── cnn/
│   ├── beam_power/
│   │   └── beam_power_CNN.pth
│   └── path_loss/
│       └── path_loss_CNN.pth
├── lstm/
│   ├── beam_power/
│   │   └── beam_power_LSTM.pth
│   └── path_loss/
│       └── path_loss_LSTM.pth
├── mlp/
│   ├── beam_power/
│   │   └── beam_power_MLP.pth
│   └── path_loss/
│       └── path_loss_MLP.pth
└── transformer/
    ├── beam_power/
    │   └── beam_power_Transformer.pth
    └── path_loss/
        └── path_loss_Transformer.pth
~~~

## Download Locations

| Model | Task | Baidu Netdisk link | Extraction code | Validity |
|---|---|---|---|---|
| CNN | Path-loss generation | [Open directory](https://pan.baidu.com/s/1dH_eVhJFsPpF-MBDtgYDsw) | `wpxa` | Permanent |
| CNN | Beam-power generation | [Open directory](https://pan.baidu.com/s/16WLsiDxyVP4jrQcgjd1h_Q) | `f2e7` | Permanent |
| LSTM | Path-loss generation | [Open directory](https://pan.baidu.com/s/1HJNxy4dIqoPZj01zKf1rrA) | `e7da` | Permanent |
| LSTM | Beam-power generation | [Open directory](https://pan.baidu.com/s/1TxtaLXqjQQ8HtaEkYRfaaQ) | `ilvd` | Permanent |
| MLP | Path-loss generation | [Open directory](https://pan.baidu.com/s/1TJfjJaSbR1Y6cZLD9QhXTA) | `mt2c` | Permanent |
| MLP | Beam-power generation | [Open directory](https://pan.baidu.com/s/1RIjsGOqnmtB4N9QeMFl80A) | `6i49` | Permanent |
| Transformer | Path-loss generation | [Open directory](https://pan.baidu.com/s/1L6c4DCrPhcgp6Lsn6AqYWQ) | `20je` | Permanent |
| Transformer | Beam-power generation | [Open directory](https://pan.baidu.com/s/1aq2C3lS4CLTvv0m0SazOTg) | `cps1` | Permanent |

## Reproducibility

Point-NN uses batch statistics. For reproducible predictions, use the same frame order and batch size.
