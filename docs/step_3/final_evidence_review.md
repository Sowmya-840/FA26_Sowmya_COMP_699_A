# Final evidence review

The supplied repository archive was extracted and its existing offline suite executed with `python -m unittest discover -s src -p 'test*.py' -v`: 16 tests passed (0.009 seconds). The existing validator was run with `python src/validate_ecg_inputs.py /tmp/sow_raw 106 108 119 203 208`, using the extracted training archive and supplied additional recordings. All five passed internal signal checks; N/V counts were 1507/520, 1739/17, 1543/444, 2529/444 and 1586/992 respectively. SHA-256 hashes of all nine training files matched the recorded fingerprints. These checks do not authenticate provider provenance.

Independent recomputation using NumPy and scikit-learn on the archive's saved predictions found 7,371 unique record/sample keys. With labels ordered N,V, the confusion matrices (TN, FP, FN, TP) and metrics were:

| Model | TN | FP | FN | TP | Accuracy | Balanced accuracy | Macro-F1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Majority | 6504 | 0 | 867 | 0 | .882377 | .500000 | .468757 |
| Gaussian NB | 6388 | 116 | 465 | 402 | .921178 | .722916 | .768504 |
| Random Forest | 5708 | 796 | 12 | 855 | .890381 | .931886 | .806505 |

These reproduce saved baseline outputs, not fresh training. Random Forest improves macro-F1 and balanced accuracy relative to Gaussian NB but produces 680 additional false positives and 453 fewer false negatives. Gaussian NB has higher accuracy. The tentative expectation of differing error patterns is supported on this fixed evaluation, not a claim of universal superiority. Ventricular support is concentrated in record 200; the small inspected evaluation sample, reference beat locations, N/V-only scope and post-annotation window limit generalization. No clinical or live monitoring validation was performed.

## Reproduction and unresolved work

From the repository root, install the pinned environment with `python -m pip install -r src/requirements_week2.txt`, then run `python src/run_week2_ecg.py` and `python src/run_week3_evidence.py`. The first command requires access to the dependencies; the baseline runner requires all six original recordings. Raw files remain outside version control. Offline tests and the validator can be run independently as above (replace /tmp/sow_raw with the local recording directory). Existing predictions can be loaded with numpy.load(..., allow_pickle=False); compare true_label against each model array with labels N,V.

A fresh attempt to install wfdb==4.3.1 returned “No matching distribution found”. New feature extraction, retraining and expanded evaluation were not performed. Original evaluation recordings 100, 105 and 200 were not supplied for this audit. Expanded performance metrics and new figures: N/A. The original protocol and baseline outputs were not modified. The final report should distinguish archive-based verification from full end-to-end reproduction.
