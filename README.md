# Remote Patient Health Monitoring Using Machine Learning

## Research scope and developmental closure

How do Gaussian Naive Bayes and Random Forest compare in classifying selected MIT-BIH heartbeat classes under subject-disjoint evaluation? The tentative expectation is differing error patterns and macro-F1, without assuming superiority. This is offline annotation-centered N/V classification, not live monitoring or clinical validation.

Development is closed with incomplete tasks acknowledged. See [closure summary](docs/step_3/repository_update_summary.md). Historical execution logs are repository records, not independently confirmed runtime evidence in this review. Expanded classifier results: N/A.

## A. Reproduction guide

Use a dedicated Python environment (original Week 2 configuration specifies Python 3.12.14). From the repository root:

```bash
python -m venv .venv
# Activate .venv using the command appropriate for your operating system.
python -m pip install -r src/requirements_week2.txt
python src/run_week2_ecg.py
python src/build_week2_report.py
python src/run_week3_evidence.py
python -m unittest discover -s src -p 'test*.py' -v
```

Pinned packages: NumPy 2.3.5, pandas 2.2.3, SciPy 1.17.0, matplotlib 3.10.8, WFDB 4.3.1, scikit-learn 1.8.0, reportlab 4.4.9. See [requirements](src/requirements_week2.txt). For Week 1 use [requirements](src/requirements.txt), Jupyter/ipykernel and [notebook](src/week1_ecg_research_foundation.ipynb); execute the Week 1 cells in order. The notebook also contains Week 2 and Week 3 sections.

The baseline runner downloads .hea, .dat and .atr files from https://physionet.org/files/mitdb/1.0.0/ into data/raw/ or reuses nonempty local files. Raw files are excluded from version control. All six baseline recordings are needed for retraining. Run the Week 3 script alone to analyze saved predictions without retraining. Use `python src/validate_ecg_inputs.py /path/to/recordings 106 108 119 203 208` for input checks. Run reproduction in a separate checkout to preserve historical outputs. WFDB installation was previously reported blocked; end-to-end reproduction is not confirmed. No completed expanded experiment runner/output is established.

## B. Dataset description and data dictionary

Moody, G., & Mark, R. (2005). MIT-BIH Arrhythmia Database (version 1.0.0) [Data set]. PhysioNet. https://doi.org/10.13026/C2F305. Dataset and usage terms: https://physionet.org/content/mitdb/1.0.0/. Provider checksum authentication and independently verified retrieval dates: N/A in this review.

Recorded retained baseline support ([class support](results/week_2/class_support.csv)):

| Partition | Record | N | V |
|---|---|---:|---:|
| Train | 106 | 1506 | 520 |
| Train | 108 | 1738 | 17 |
| Train | 119 | 1542 | 444 |
| Evaluation | 100 | 2237 | 1 |
| Evaluation | 105 | 2525 | 41 |
| Evaluation | 200 | 1742 | 825 |

Totals: 5,767 training and 7,371 evaluation beats. Additional records 203 and 208 have recorded raw N/V counts 2529/444 and 1586/992 respectively; these are not retained feature counts. See [input validation records](results/step_3/training_input_validation.csv).

| Field | Meaning |
|---|---|
| record_id | Three-character recording identifier |
| subject_id | Derived subject grouping |
| sample | Reference annotation sample index |
| label / true_label | Original N (normal) or V (premature ventricular contraction) symbol |
| partition | Train or evaluation |
| previous_rr_seconds | Interval since previous reference beat, seconds |
| raw_std_mv | Population standard deviation of window, mV |
| raw_peak_to_peak_mv | Window maximum minus minimum, mV |
| morphology_00 through morphology_23 | 24 interpolated dimensionless normalized waveform values |
| majority, gaussian_nb, random_forest | Predicted N/V labels in saved prediction archive |

Raw .hea files describe signals, .dat files contain samples, .atr files contain annotations. No full AAMI superclass mapping is claimed. Reference annotations are required; raw patient recordings are not redistributed here.

## C. Parameters and experimental configurations

Authoritative configuration: [baseline protocol](src/week2_protocol.json), [expanded protocol](src/step3_selective_protocol.json).

| Setting | Value |
|---|---|
| Lead and frequency | MLII, 360 Hz |
| Window | 90 samples before, 126 after-exclusive; 216 total |
| Features | 3 timing/amplitude features + 24 morphology values |
| Normalization | Per-window z-normalization for morphology; training-only StandardScaler for learned models |
| Exclusions | Non-N/V targets, no preceding reference beat, incomplete, nonfinite or constant windows |
| Majority | DummyClassifier(strategy=most_frequent) |
| Gaussian NB | var_smoothing=1e-9 |
| Random Forest | n_estimators=100, max_depth=12, min_samples_leaf=2, class_weight=balanced, random_state=42, n_jobs=1 |
| Other parameters | Library defaults under pinned versions |
| Tuning | None; one fixed partition and seed |
| Filtering/imputation/oversampling | None |
| Metrics | Accuracy, balanced accuracy, fixed-label macro-F1, class precision/recall/F1/support, confusion matrices and per-record macro-F1 |

Records 201 and 202 share a subject and are excluded. Expanded evaluation was planned for 203 and 208 with unchanged settings and separate reporting; not executed to completion. Record 100 was inspected during foundation work, so the original evaluation is not a pristine holdout.

## D. Results tables, figures and statistical output

Existing artifacts: [summary metrics](results/week_2/metrics_summary.csv), [confusion counts](results/week_2/confusion_matrices.csv), [class metrics](results/week_2/metrics_by_class.csv), [record metrics](results/week_2/metrics_by_record.csv), [confusion figure](results/week_2/confusion_matrices.png), [record error audit](results/week_3/v_errors_by_record.csv), [record exclusion sensitivity](results/week_3/record_exclusion_sensitivity.csv), [foundation outputs](results/week_1/).

The following table is arithmetic recomputation from the committed confusion-count CSV, not a fresh prediction run. N is negative and V positive.

| Model | TN | FP | FN | TP | Accuracy | Balanced accuracy | Macro-F1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Majority | 6504 | 0 | 867 | 0 | 0.882377 | 0.500000 | 0.468757 |
| Gaussian NB | 6388 | 116 | 465 | 402 | 0.921178 | 0.722916 | 0.768504 |
| Random Forest | 5708 | 796 | 12 | 855 | 0.890381 | 0.931886 | 0.806505 |

Accuracy=(TN+TP)/total; balanced accuracy averages N and V recall; macro-F1 averages the two class F1 values. Some stored summary values differ from these count-derived values; the original files are preserved and prediction-level reconciliation is not established in this review. Random Forest has fewer false negatives and more false positives than Gaussian NB in the stored counts. V support is concentrated in record 200 (825 of 867). Record-exclusion analysis uses fixed predictions, not repeated training. Inferential statistics, confidence intervals and expanded results: N/A.

## E. Validation and test results

Historical records report 14 Week 1 checks, 30 Week 2 checks and 16 offline regression tests. These counts are recorded claims, not fresh execution results. See [baseline checks](results/week_2/validation_checks.csv), [execution summary](results/week_2/execution_summary.json), [historical regression log](results/step_3/full_regression_recheck.txt), [training fingerprints](results/step_3/training_input_sha256.txt), and [closure summary](docs/step_3/repository_update_summary.md). The closure qualification supersedes earlier assertions of independent execution. Input checks address internal consistency, not provider authentication. Independent runtime verification and full reproduction remain partial.

## F. Selected code listings

Source files: [baseline experiment](src/run_week2_ecg.py), [feature tests](src/test_ecg_features.py), [input validator](src/validate_ecg_inputs.py), [validator tests](src/test_validate_ecg_inputs.py), [record error analysis](src/run_week3_evidence.py).

Selected excerpt from the baseline feature calculation (after input validation):

```python
normalized = (x - x.mean()) / std
morphology = np.interp(np.linspace(0, len(x)-1, P["morphology_samples"]),
                       np.arange(len(x)), normalized)
return np.r_[previous_rr, std, np.ptp(x), morphology]
```

The learned models use StandardScaler inside pipelines fitted on training rows only. Saved predictions can be loaded with `np.load("results/week_2/predictions.npz", allow_pickle=False)`. The Week 3 script checks alignment, unique record/sample keys and confusion-count agreement before writing its audit tables.

## G. Research timeline and commit history

| Planned milestone | Actual repository status |
|---|---|
| Step 2 Week 1: foundation | Notebook, descriptive outputs and foundation report recorded |
| Step 2 Week 2: method and baseline | Fixed protocol, classifier code, saved outputs and baseline report recorded |
| Step 2 Week 3: preliminary evidence | Record error and sensitivity analysis recorded |
| Step 3: expanded evaluation | Input preparation and protocol documented; new classifier results unavailable |
| Final developmental closure | Partial evidence verification, experiments, results and reproduction acknowledged; documentation closed |

Milestone reports: [foundation](docs/step_2/week_1/research_foundation.pdf), [method and baseline](docs/step_2/week_2/method_and_baseline.pdf), [preliminary evidence](docs/step_2/week_3/preliminary_evidence.pdf).

Selected commit history (repository changes, not proof of execution):

- c6a6a151938157e473858899fced8929e6c9f9ba — input validation records.
- 4de4f850bd8026a8b585d65b804f3eacb0da86a8 — training fingerprints.
- 5fff7f4a8a2c7f2a78d33e90c057a675cdf12a86 — evidence review, subject to closure qualification.
- e556b6dfead16628a8e2fa8c414f2a1a8a33aa28 — developmental closure and evidence limitations.

Full dates and history: [Git history](https://github.com/Sowmya-840/FA26_Sowmya_COMP_699_A/commits/main/), or `git log --date=iso --format="%h %ad %s"`. Exact planned calendar dates and independently verified original result-producing commit: N/A in this review. The documentation closure commit is not a claim of fresh experiment execution.

## Limitations

Small convenience sample, class imbalance, reference beat locations, post-annotation samples, restricted target symbols and incomplete expanded evaluation limit generalization. No clinical reliability or real-time monitoring claim is supported.
