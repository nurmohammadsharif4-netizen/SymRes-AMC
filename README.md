# SymRes-AMC

Code, results and trained weights for the paper

**"SymRes-AMC: Efficient Automatic Modulation Classification and a Symbol-Resolution Rule for Downsampling"**
Md. Nurmohammad Sharif, Department of Electronics and Telecommunication Engineering, Rajshahi University of Engineering & Technology (RUET), Bangladesh.

## Data

The datasets are not included in this repository. Download them from DeepSig: https://www.deepsig.ai/datasets

- RadioML2016.10a: `RML2016.10a_dict.pkl` (220,000 frames, 11 classes, 128 samples)
- RadioML2018.01A: `GOLD_XYZ_OSC.0001_1024.hdf5` (2,555,904 frames, 24 classes, 1,024 samples)

Splits: 6:2:2 (train/validation/test), stratified by class and SNR, split seed 2026.
RadioML2018.01A subset: 640 frames per class and SNR (239,616 / 79,872 / 79,872).

## Notebooks

| File | Produces |
|---|---|
| `notebooks/1_main_benchmark.ipynb` | Main benchmark on RadioML2016.10a and the 2018 subset (Tables 2, 3) and the ablation (Table 5). Run name `amc_final`. |
| `notebooks/2_kaggle_AA_full2018_figures_stats.ipynb` | Final model SymRes-AMC-S (AA) on RadioML2018.01A: subset runs (run name `amc_2018b`, seeds 2026, 891, 2685) and the full-dataset run (`amc_full2018`, seed 2026); Table 4, Figs. 2 to 4; paired t-tests with Holm correction. |
| `notebooks/3_colab_E1_E2_sweep_and_plugin.ipynb` | Resolution sweep (E1, Fig. 4) and the rule applied to ResNet and ABRNet (E2, Table 6). Run name `amc_e1`. |

All models were trained with AdamW (lr 1e-3, weight decay 1e-2), learning rate halved after 5 epochs without validation improvement, early stopping on validation loss, on NVIDIA T4 GPUs (Kaggle, Google Colab).

## Results

Each folder in `results/` holds the files written by one run: `results.csv` (one row per model and seed: accuracy, macro-F1, ECE, and more), `per_snr.csv`, `per_class.csv`, `complexity.csv` (parameters, MACs, throughput).

| Folder | Contents |
|---|---|
| `results/amc_final_main_benchmark/` | Main benchmark and ablations (5 seeds on 2016, 3 seeds on the 2018 subset) |
| `results/amc_e1_sweep_and_plugin/` | Sweep over the final length and stop-at-64 runs |
| `results/amc_colab_abrnet_2018/` | ABRNet on the 2018 subset, seeds 891 and 2026 (run on Google Colab) |
| `results/amc_2018b_AA_subset/` | SymRes-AMC-S (AA), 2018 subset, 3 seeds |
| `results/amc_full2018_AA_full_dataset/` | SymRes-AMC-S (AA), full RadioML2018.01A, seed 2026 (63.11% OA) |

`results/shift_stability.csv`: timing-shift test (Table 7). For each model and seed, `same_pred_k` is the percentage of 20,000 test frames whose prediction does not change after a circular shift by k samples, and `acc_k` is the accuracy after the shift.

## Weights

`weights/` contains the trained SymRes-AMC-S (AA) models for RadioML2018.01A (Keras `.weights.h5`; build the model with notebook 2, then `model.load_weights(...)`).

## License

MIT (see `LICENSE`).

## Sampling-rate experiments (Table VI of the paper)
- notebooks/4_kaggle_sps_generalization.ipynb -> results/amc_sps_4_and_16sps/
  RadioML2016.10a resampled to 4 samples per symbol (64 samples) and 16 samples per symbol (central 128 samples).
- notebooks/5_kaggle_crop64.ipynb -> results/amc_crop64_8sps/
  Original 8 samples per symbol, central 64 samples (no resampling).
SymRes-AMC-S stops pooling at 8, 16, 32, 64 (or 128) steps, seeds 2026, 891, 2685.


## RadioML2018 final-length sweep (Section V-D, "Long frames")
- notebooks/6_kaggle_2018_length_sweep.ipynb -> results/amc_2018_length_sweep/
  SymRes-AMC-S on the 400K subset, final lengths 32, 128, 256, 512 steps, seeds 2026, 891, 2685.
