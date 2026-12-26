# SynthRAD2025 Task 1 (MRI-to-sCT) — Submission Verification

> **Status**: Accompanying manuscript is currently under peer review. Source code, training configurations, and reproducibility scripts will be released in this repository upon publication.

## Official Grand Challenge Verification

This repository is linked to the official containerized submission evaluated on the **SynthRAD2025 Task 1 (MRI-to-synthetic CT)** hidden test benchmarks:

- **Algorithm Page**: https://grand-challenge.org/algorithms/synthrad2025-mri-s3res-5-fold/
- **Post-Challenge Hidden Test (`n = 223`, Rank #1)**: https://synthrad2025.grand-challenge.org/evaluation/25ef07bc-258b-4e5f-a360-d5beaaa0a4f3/
- **Preliminary Hidden Test (Rank #2)**: https://synthrad2025.grand-challenge.org/evaluation/a80cbf13-e33f-4edb-8863-e26d1d25a635/
- **Official Leaderboard**: https://synthrad2025.grand-challenge.org/evaluation/post-challenge-task-1-mri/leaderboard/

## Scope of Containerized Submission

The evaluated container implements a single-family 5-fold cross-validation 3D ResidualEncoderUNet (`nnU-Net v2` backbone) covering Abdomen, Thorax, and Head & Neck MRI-to-sCT synthesis. Detailed methodology, ablation studies, and clinical dosimetric analyses are withheld during review and will be published with the accompanying paper.

## Official Public Benchmark Summary (`Post-challenge Task 1 - MRI`, `n = 223`)

Metrics below reproduce the publicly archived Grand Challenge evaluation record (`25ef07bc-258b-4e5f-a360-d5beaaa0a4f3`):

| Category | Metric | Official Result (Mean ± SD) |
| :--- | :--- | :---: |
| Image Similarity | MAE (HU) ↓ | 62.55 ± 19.86 |
| Image Similarity | PSNR (dB) ↑ | 30.31 ± 2.72 |
| Image Similarity | MS-SSIM ↑ | 0.9412 ± 0.0448 |
| Anatomical Geometry | DICE ↑ | 0.7963 ± 0.1045 |
| Anatomical Geometry | HD95 (mm) ↓ | 5.31 ± 2.71 |
| Photon Dosimetry | GPR (2mm / 2%, %) ↑ | 98.68 ± 4.44 |
| Photon Dosimetry | Dose MAE / DVH Error ↓ | 0.0057 / 0.0098 |
| Proton Dosimetry | GPR (2mm / 2%, %) ↑ | 83.92 ± 10.12 |
| Proton Dosimetry | Dose MAE / DVH Error ↓ | 0.0240 / 0.0537 |

## Release Checklist

- [x] Official hidden-test container evaluation completed on Grand Challenge (`Rank #1`, `n = 223`)
- [ ] Full training/inference codebase and documentation (to be released upon acceptance)
