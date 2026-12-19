# Fredformer family: frequency-debiased deep learning for time series

This repository collects the code of our line of work on frequency bias and
frequency-domain stationarity in time-series forecasting.

| Work | Venue | Code |
|---|---|---|
| **Fredformer**: Frequency Debiased Transformer for Time Series Forecasting | KDD 2024 | [`fredformer_v2/`](fredformer_v2/) (original release: [chenzRG/Fredformer](https://github.com/chenzRG/Fredformer)) |
| **Fredformer-v2**: Frequency-Debiased Transformer with Stationarity-Aware Frequency Weighting for Time Series Forecasting | journal extension of Fredformer (under review) | [`fredformer_v2/`](fredformer_v2/) |
| **Fredformer+** | — | coming soon |
| **TIFO**: Time-Invariant Frequency Operator for Stationarity-Aware Representation Learning in Time Series | KDD 2027 | [`tifo/`](tifo/) |

Each folder is self-contained: it has its own README, requirements and run
scripts. Run the commands of a work from inside its folder.

## TIFO (KDD 2027)

Code, frozen run configurations and per-run results of every experiment in the
paper: [`tifo/README.md`](tifo/README.md).
The extended version of the paper (all appendices) is
[`tifo/paper/TIFO_KDD2027_extended.pdf`](tifo/paper/TIFO_KDD2027_extended.pdf).

## Fredformer and Fredformer-v2

See [`fredformer_v2/README.md`](fredformer_v2/README.md). This folder was
imported with its history from
[xihaopark/Fredformer-v2](https://github.com/xihaopark/Fredformer-v2).

## Citation

```bibtex
@inproceedings{piao2027tifo,
  title     = {TIFO: Time-Invariant Frequency Operator for Stationarity-Aware Representation Learning in Time Series},
  author    = {Piao, Xihao and Chen, Zheng and Zhu, Lingwei and Matsubara, Yasuko and Sakurai, Yasushi},
  booktitle = {Proceedings of the 33rd ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD)},
  year      = {2027}
}

@inproceedings{piao2024fredformer,
  title     = {Fredformer: Frequency Debiased Transformer for Time Series Forecasting},
  author    = {Piao, Xihao and Chen, Zheng and Murayama, Taichi and Matsubara, Yasuko and Sakurai, Yasushi},
  booktitle = {Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD)},
  year      = {2024}
}
```

## License

[`tifo/`](tifo/) is released under the MIT license in [LICENSE](LICENSE);
adapted third-party code keeps its original license
(see [`tifo/THIRD_PARTY_NOTICES.md`](tifo/THIRD_PARTY_NOTICES.md)).
