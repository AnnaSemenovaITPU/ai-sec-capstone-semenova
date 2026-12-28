# PhishGuard AI

**AI Security Capstone Project**

**Author:** Anna Semenova  
**Dataset:** UCI Phishing Websites (ID 327)  
**Subject:** AI in Cybersecurity

## 1. Problem and Dataset

PhishGuard AI is an academic phishing-detection prototype developed to evaluate phishing detection performance, adversarial robustness, differential privacy and security monitoring.

The project uses the UCI Phishing Websites dataset, which contains 11,055 observations and 30 encoded website features. Exploratory analysis identified the following dataset characteristics:

| Finding | Result |
|---|---:|
| Observations | 11,055 |
| Input features | 30 |
| Missing values | 0 |
| Duplicate records | 47.09% |
| Unique feature vectors | 5,785 |
| Feature vectors with conflicting labels | 64 |
| Phishing prevalence | 44.31% |

These dataset limitations, particularly repeated feature vectors and conflicting labels, informed the experimental design and interpretation of results.

## 2. Experimental Methodology

To examine the potential effect of feature-vector overlap on model evaluation, the project compares two experimental configurations:

- **Experiment A:** a standard stratified 80/20 train-test split (`random_state=42`).
- **Experiment B:** a group-aware split that prevents identical feature vectors from appearing in both the training and test sets.

In Experiment A, 1,428 of 2,211 test observations (64.59%) have feature vectors that also appear in the training data. Experiment B eliminates exact feature-vector overlap without removing any observations.

Both setups use Random Forest and a PyTorch MLP as baseline classifiers. The MLP takes 30 input features, passes them through two hidden layers (64 and 32 neurons), and returns two class logits. The scaler is fitted only on the training partition of each baseline MLP; Random Forest uses the original encoded features. Phishing is the positive class.

The workflow is split across six notebooks:

| Notebook | Purpose |
|---|---|
| [01 — Baseline](notebooks/01_baseline.ipynb) | Data analysis, integrity controls and baseline classification |
| [02 — Threat Model](notebooks/02_threat_model.ipynb) | STRIDE, MITRE ATLAS and risk assessment |
| [03 — Adversarial Robustness](notebooks/03_adversarial_robustness.ipynb) | FGSM and PGD evaluation |
| [04 — Robustness Defence](notebooks/04_adversarial_training.ipynb) | Interval-based and adversarial training |
| [05 — Differential Privacy](notebooks/05_differential_privacy.ipynb) | DP-SGD and privacy–utility evaluation |
| [06 — Monitoring](notebooks/06_data_drift_monitoring.ipynb) | Statistical drift detection and security governance |

## 3. Threat Model and EU AI Act Classification

Using STRIDE and MITRE ATLAS, the threat model covers nine potential security threats, including data poisoning, model evasion, model tampering, membership inference, supply-chain compromise, and unsafe artefact loading. Security threats are assessed separately from methodological risks such as train-test overlap and conflicting class labels.

Because PhishGuard AI is a controlled research prototype rather than a deployed commercial tool, its research activities fall under the lens of Articles 2(6) and 2(8) of the EU AI Act. If this model were ever deployed as a standalone phishing detector, it would provisionally sit outside the high-risk category under Article 6 and Annex III—though any shift in intended purpose would require a fresh assessment. Here, Articles 15 and 72 serve as practical technical and governance benchmarks rather than proof of regulatory compliance.

The full threat register, risk scores, and mitigation decisions are documented in [Notebook 2](notebooks/02_threat_model.ipynb).

## 4. Classification and Robustness Results

### 4.1 Clean Baselines

| Model | Experiment | Precision | Recall | F1 | ROC-AUC |
|---|---|---:|---:|---:|---:|
| Random Forest | A | 97.93% | 96.43% | 97.17% | 99.64% |
| Random Forest | B | 93.95% | 95.22% | 94.58% | 99.27% |
| MLP | A | 97.62% | 96.12% | 96.86% | 99.63% |
| MLP | B | 95.69% | 94.70% | 95.19% | 99.15% |

Both classifiers achieved lower F1-scores under group-aware evaluation. This suggests that feature-vector overlap may influence reported performance, although differences in partition composition also need to be considered.

![Baseline MLP confusion matrices](results/figures/08_mlp_confusion_matrices.png)

### 4.2 Adversarial Robustness

To test sensitivity under perturbation, FGSM and PGD attacks were run at three budgets: 0.05, 0.10, and 0.20. Performance decreased as the perturbation budget increased. However, checking the generated samples against the original feature domains showed that none of the generated samples satisfied every observed feature-domain constraint. In practice, that means these drops reflect mathematical sensitivity in the model rather than proven, real-world phishing evasion.

![Adversarial robustness evaluation](results/figures/12_robustness_comparison.png)

### 4.3 Comparative Model Results

All models were evaluated under clean conditions
and using FGSM and PGD at a perturbation budget
of 0.10 in standardised feature space.

| Experiment | Model | Clean F1 | FGSM F1 | PGD F1 | Actual privacy ε |
|---|---|---:|---:|---:|---:|
| A | Baseline MLP | 96.86% | 78.02% | 76.83% | None |
| A | Interval-based training | 92.63% | 89.61% | 89.55% | None |
| A | Adversarial training | 96.27% | 90.19% | 89.54% | None |
| A | DP-SGD | 90.56% | 87.43% | 87.39% | 1.9919 |
| A | DP-SGD | 91.08% | 87.28% | 87.28% | 7.9984 |
| B | Baseline MLP | 95.19% | 75.76% | 75.09% | None |
| B | Interval-based training | 91.73% | 88.82% | 88.72% | None |
| B | Adversarial training | 94.31% | 87.43% | 86.11% | None |
| B | DP-SGD | 90.47% | 86.58% | 86.58% | 1.9919 |
| B | DP-SGD | 90.66% | 87.04% | 87.04% | 7.9984 |

The baseline and defensive training results come from
Notebook 4. The DP-SGD robustness results come from
the additional evaluation in Notebook 5.

The training-only standardisation was reconstructed
for DP-SGD evaluation. An input adapter preserved
the original model weights and clean predictions.

Both defensive training methods improved empirical
robustness. The DP-SGD models also showed smaller
F1-score decreases than the original MLP baselines,
although their clean performance was lower.

Differences in preprocessing and training settings
prevent attributing this improvement exclusively
to differential privacy.

![Defence comparison](results/figures/f1_comparison.png)

**Experimental evidence:**
- [Defence results](results/metrics/defence_summary.csv)
- [DP-SGD robustness results](results/metrics/dp_robustness_metrics.csv)

## 5. Differential Privacy Results

Private MLPs were trained from scratch with Opacus and DP-SGD using target privacy budgets of ε = 2 and ε = 8 (with δ fixed at 0.00001). To assess the privacy–utility trade-off, matched non-private reference models were trained alongside them:

| Model | Experiment A F1 | Experiment B F1 |
|---|---:|---:|
| Non-private reference | 93.92% | 85.61% |
| DP-SGD, target ε = 2 | 90.56% | 90.47% |
| DP-SGD, target ε = 8 | 91.08% | 90.66% |

The two experiments showed different results. In Experiment A, DP-SGD reduced F1-score relative to the matched non-private reference. In Experiment B, both private models achieved higher F1 and recall but lower ROC-AUC. These results reflect single training runs and do not establish that differential privacy improves model performance in general. Moving from target ε = 2 to ε = 8 made only a modest difference in F1-score.

Differential privacy helps limit disclosure of individual training records (such as membership inference), connecting directly to GDPR Articles 5(1)(f), 25, and 32. Recital 26 and Article 35 are also covered in [Notebook 5](notebooks/05_differential_privacy.ipynb). However, record-level privacy is not the same as user-level privacy, full anonymisation, or GDPR compliance.

![Privacy–utility trade-off](results/figures/privacy_utility_tradeoff.png)

## 6. Monitoring and Incident Response

To test monitoring without real timestamps, class-prevalence shifts were simulated using the original held-out test records. Feature distributions were then compared with chi-square tests using Bonferroni correction:

| Scenario | Significant features in A | Significant features in B |
|---|---:|---:|
| Control | 0 | 0 |
| Low phishing prevalence | 4 | 3 |
| High phishing prevalence | 8 | 5 |

Statistical drift checks provide early warning signals but should be combined with performance monitoring and artefact integrity verification. In Experiment B, the control sample also triggered a false negative rate alert despite no significant feature drift, illustrating the need to account for sampling variability.

![Drift detection comparison](results/figures/drift_detection_comparison.png)

If a drift or security alert fires, the proposed incident response workflow follows seven steps:

1. Detection and evidence collection.
2. Alert validation and triage.
3. Investigation.
4. Risk assessment.
5. Approval of corrective measures.
6. Recovery and performance verification.
7. Documentation and risk register review.

By design, alerts trigger human investigation rather than automatic retraining. The thresholds used here are illustrative starting points and would need operational tuning before production use.

## 7. Security Governance and Compliance Mapping

| Threat or risk | Project control | NIST AI RMF | EU AI Act benchmark | OWASP ML Top 10 |
|---|---|---|---|---|
| Dataset tampering | Dataset fingerprint verification | MAP, MEASURE | Article 15 | ML02 |
| Adversarial evasion | Robustness testing and defensive training | MEASURE, MANAGE | Article 15 | ML01 |
| Model tampering | Artefact integrity verification | GOVERN, MEASURE | Article 15 | ML10 |
| Training record disclosure | Differentially private training | MEASURE, MANAGE | Article 15 | ML04 |
| Dependency compromise | Version pinning and integrity checks | GOVERN, MANAGE | Article 15 | ML06 |
| Distribution shift | Statistical and performance monitoring | MEASURE, MANAGE | Articles 15 and 72 | ML08, indirectly related |

This mapping connects the project's safeguards to widely recognised frameworks; it does not claim full regulatory compliance or complete protection against every threat listed. Also note that natural distribution shift is distinct from an intentional model-skewing attack.

## 8. Limitations and Ethics

- Duplicate records and conflicting labels limit how cleanly the findings generalise.
- Encoded tabular features do not capture the full behaviour of live websites.
- Robustness tests reflect controlled mathematical perturbations rather than real-world exploits.
- DP-SGD privacy accounting applies strictly to individual training runs on fixed splits.
- Secure random number generation is turned off for the academic DP experiment.
- Because the dataset lacks timestamps, distribution shift had to be simulated.
- Monitoring thresholds and response roles are proposed concepts, not production-validated rules.

All experiments were strictly limited to the project's own models and a public benchmark dataset. Any AI assistance used during development is documented in the project-level submission declaration.

## 9. Reproducibility and How to Run

The computational notebooks were run in Google Colab using Python 3.13.18 and CPU-based PyTorch. Direct dependency versions are saved in [requirements.txt](requirements.txt). One minor note on versioning: the ART version was captured during final dependency verification rather than at initial install, and installation of all pinned packages in a fresh environment has not been independently tested.

To reproduce the workflow, run the notebooks in order using a fresh Colab runtime for each and supply the required artefacts from `results/`:

1. Run **Notebook 1** to prepare the dataset, splits, scalers, and baseline model artefacts.
2. Review the threat model in **Notebook 2**.
3. Run **Notebook 3** using the saved baseline artefacts and feature domains.
4. Run **Notebook 4** using the baseline artefacts along with Stage 3 metrics and the manifest.
5. Run **Notebook 5** using the saved split indices and baseline manifest.
6. Run **Notebook 6** using the original baseline models, scalers, and split artefacts.

Where applicable, the reproducibility seed is set to `42`. DP-SGD intentionally draws fresh randomness, so exact classification numbers may vary slightly between runs. All exported metrics, figures, and model artefacts are stored in `results/`.

## 10. References

1. [UCI Machine Learning Repository — Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing+websites)
2. [MITRE ATLAS](https://atlas.mitre.org/)
3. [Microsoft STRIDE Threat Modelling](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)
4. [Adversarial Robustness Toolbox](https://adversarial-robustness-toolbox.readthedocs.io/)
5. [Abadi et al. (2016). Deep Learning with Differential Privacy](https://arxiv.org/abs/1607.00133)
6. [Opacus Documentation](https://opacus.ai/)
7. [NIST AI Risk Management Framework 1.0](https://doi.org/10.6028/NIST.AI.100-1)
8. [Regulation (EU) 2024/1689 — EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng)
9. [Regulation (EU) 2016/679 — GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng)
10. [OWASP Machine Learning Security Top 10](https://owasp.github.io/www-project-machine-learning-security-top-10/)
11. [Lipton et al. (2018). Detecting and Correcting for Label Shift with Black Box Predictors](https://proceedings.mlr.press/v80/lipton18a.html)
