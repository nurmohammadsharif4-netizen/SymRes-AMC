# SymRes-AMC

Code, results and trained weights for the paper

**"SymRes-AMC: Efficient Automatic Modulation Classification and a Temporal-Resolution Limit for Downsampling"**
Md. Nurmohammad Sharif and Md. Yeakub Ali, Department of Electronics and Telecommunication Engineering, Rajshahi University of Engineering & Technology (RUET), Bangladesh.

## Data

The datasets are not included in this repository. Download them from DeepSig: https://www.deepsig.ai/datasets

- RadioML2016.10a: `RML2016.10a_dict.pkl` (220,000 frames, 11 classes, 128 samples)
- RadioML2018.01A: `GOLD_XYZ_OSC.0001_1024.hdf5` (2,555,904 frames, 24 classes, 1,024 samples)

Splits: 6:2:2 (train/validation/test), stratified by class and SNR, split seed 2026.
RadioML2018.01A subset: 640 frames per class and SNR (239,616 / 79,872 / 79,872).

## Model names in the code

| Name in code | Name in paper |
|---|---|
| `msdse_100k` | SymRes-AMC-S |
| `msdse_100k_aa` | SymRes-AMC-S (AA) |
| `msdse_moe` | SymRes-AMC-M |
| `ms_res_se_old` | Previous model |
| `moeformer`, `abrnet`, `mcldnn`, `petcgdnn`, `resnet_oshea` | MoEformer, ABRNet, MCLDNN, PET-CGDNN, ResNet |
| `msdse_wide_p16` | Wider 16-step network with matched computation |

Endings: `_pN` stops pooling at N time steps, `_gap` uses average instead of statistics pooling, `_nodil` removes dilation, `_nose` removes SE, `_cumex` and `_cumexh` use cumulant attention (alone and hybrid), `_aa` uses anti-aliased pooling, `_r64` stops the pooling of ResNet or ABRNet at 64 steps.

## Notebooks and results

Table and figure numbers follow the paper.

| Notebook | Results folder | Used for |
|---|---|---|
| `1_main_benchmark.ipynb` | `amc_final_main_benchmark/` | Main benchmark (Tables 2 and 3) and ablation (Table 5) |
| `2_kaggle_AA_full2018_figures_stats.ipynb` | `amc_2018b_AA_subset/`, `amc_full2018_AA_full_dataset/` | SymRes-AMC-S (AA) on the 2018 subset and the full dataset (Tables 3 and 4), Fig. 3 and earlier versions of Figs. 2 and 4, paired t-tests with Holm correction |
| `3_colab_E1_E2_sweep_and_plugin.ipynb` | `amc_e1_sweep_and_plugin/` | Final-length sweep (Fig. 4) and the limit applied to ResNet and ABRNet (Table 8) |
| `4_kaggle_sps_generalization.ipynb` | `amc_sps_4_and_16sps/` | RadioML2016.10a at 4 and 16 samples per symbol (Table 6) |
| `5_kaggle_crop64.ipynb` | `amc_crop64_8sps/` | RadioML2016.10a cut to 64 samples (Table 6) |
| `6_kaggle_2018_length_sweep.ipynb` | `amc_2018_length_sweep/` | RadioML2018.01A subset, 1,024 samples, 32 to 512 final steps (Table 7) |
| `7_kaggle_mechanism_test.ipynb` | `amc_mechanism_test/` | Average pooling and no dilation at 16 and 32 final steps (Section VI) |
| `8a_kaggle_frames_256.ipynb` | `amc_2018_crop256/` | RadioML2018.01A subset cut to 256 samples (Table 7) |
| `8b_kaggle_frames_512.ipynb` | `amc_2018_crop512/` | RadioML2018.01A subset cut to 512 samples (Table 7) |
| `9_kaggle_mcldnn_baseline.ipynb`, `10_colab_mcldnn.ipynb` | `amc_mcldnn/` | MCLDNN baseline (Tables 2 and 3). The last two RadioML2018.01A runs were finished on Google Colab. |
| `11_kaggle_cpu_latency.ipynb` | `amc_cpu_latency/` | CPU latency and throughput (Tables 2 and 3) |
| `12_colab_control_runs_petcgdnn.ipynb` | `amc_control/` | Equal-computation test (Section V-D), extra seeds at 16 and 32 final steps (Table 6), PET-CGDNN (Table 2) |
| `13_figures_2_and_4.ipynb` | reads the folders above | Figs. 2 and 4 |

Other files:

- `results/amc_colab_abrnet_2018/`: ABRNet on the 2018 subset, seeds 891 and 2026, run on Google Colab.
- `results/amc_aa_and_stop64/`: SymRes-AMC-S (AA) on RadioML2016.10a (Table 5) and all seeds of ResNet and ABRNet with pooling stopped at 64 steps (Table 8). Its rows for seeds 891, 2026 and 2685 repeat those in `amc_e1_sweep_and_plugin/`.
- `results/amc_cumulant_attention/`: the two cumulant attention variants (Table 5).
- `results/shift_stability.csv`: timing-shift test (Table 9). For each model and seed, `same_pred_k` is the percentage of 20,000 test frames whose prediction does not change after a circular shift by k samples, and `acc_k` is the accuracy after the shift.

Most results folders hold `results.csv` (one row per model and seed: accuracy, macro-F1, ECE, and more) and `complexity.csv` (parameters, MACs, GPU throughput).

**MACs of MCLDNN.** The TensorFlow profiler does not count LSTM layers, so the MCLDNN values in `complexity.csv` (17.9M and 145.7M) are too low. The paper adds the LSTM part by hand: 48.6M on RadioML2016.10a and 398.4M on RadioML2018.01A. The same holds for the GRU of PET-CGDNN: `complexity.csv` shows 1.25M, and the paper reports 8.1M.

## Training

AdamW (learning rate 1e-3, weight decay 1e-2), learning rate halved after 5 epochs without validation improvement, early stopping on validation loss, NVIDIA T4 GPUs (Kaggle, Google Colab). Seeds: 2026, 891, 2685, and also 7620 and 8387 for the five-seed runs.

## Weights

`weights/` contains the trained SymRes-AMC-S (AA) models for RadioML2018.01A (Keras `.weights.h5`; build the model with notebook 2, then `model.load_weights(...)`).

## License

MIT (see `LICENSE`).
