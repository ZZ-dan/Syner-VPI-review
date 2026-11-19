# Syner-VPI Workstation 0.4.3 private review build

This local Windows research build contains the Electron launcher, backend code, dependencies and historical model weights. It excludes all bundled real CT, masks, study-state files, case-level inputs/results and real-case screenshots. Real-case routes and buttons are disabled. Model weights are unchanged; their recorded SHA256 values are preserved. The source installation is unchanged.

Download the [private review prerelease](https://github.com/ZZ-dan/Syner-VPI-review/releases/tag/0.4.3-review). Repository and assets are visible only to authorised accounts.

## Installation and use

Extract the entire archive to a local folder and run Syner-VPI Workstation.exe. A separately prepared 64-bit Python 3.12 environment with the imaging dependencies is required. Use Select Python if the launcher cannot find it. See resources/backend/requirements-offline.txt. This is not a fully self-contained portable Python distribution.

The review build uses a separate SynerVPI-review data directory and SynerVPI-review-0.4.3 Electron profile. It does not ship existing patient runtime folders. Import only research data for which the user has local authorization. Review the mask before feature extraction. The archived K40 tool includes a synthetic CSV smoke-test input.

## Distinct historical workflows and manuscript correspondence

The two software workflows are historical/exploratory demonstrations. Neither is a verified end-to-end deployment of the final manuscript model.

The legacy CT pathway uses label1_v3_541VPI through demo/inference.py. Its four component models record fit_N=1505, rather than the manuscript development n=1576. Its Syner meta model uses four branch probabilities, nested OOF generation and logistic C=0.1, rather than the manuscript's 44 inputs, lambda=1 and final fusion without OOF. Its Pleural-Aware implementation combines radiomic features with ResNet embeddings. CT-derived tri-planar input equivalence remains unverified.

The separate archived K40 pathway in current_model.py accepts numeric features plus four supplied branch probabilities. Its full_model training_n is 3057 across the pooled data. It offers full_refit, five_fold_mean and archived oof_replay modes. These do not establish independent external validation of the final manuscript model. The status flag current_ct_classifier_available=False describes this K40 path, not every function in the legacy CT workflow.

The exact correspondence of code, weights and final manuscript training/inference must be resolved before claiming reproducibility. These findings do not independently change the study's reported validation results.

## Research limitations

Research use only. No clinical clearance, clinical probability calibration or prospective validation is claimed. The 0.500 primary threshold and 0.170115 development-derived exploratory cutoff must not direct patient management. The bundled nnU-Net fold_0 checkpoint is not evidence of cohort-level segmentation accuracy.

## Distribution and citation

Prepared for a private manuscript-review repository only. No open-source license is granted or selected. Third-party software and weights retain their applicable terms. The citation template requires confirmed software authors, repository URL and archival DOI. Do not upload patient data, the original installer, or the original validation folder. See REVIEW_BUILD_MANIFEST.json and SMOKE_TEST.json for the checks actually completed.
