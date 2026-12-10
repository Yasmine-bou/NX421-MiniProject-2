# NX-421 – Mini Project 2

Neural Signals and Signal Processing – EPFL, 2026  
**Group AN – Variant 2: Random Forest**

Yasmine Bouattour · Noah Perruchoud · Cyrine Naouar · Omar Ben Omar · Mohamed Yassine Boudriga

## Project overview

In this project, we investigate how surface electromyography (EMG) signals can be used to decode hand movements and predict finger joint angles.

We use Random Forest models for both classification and regression. Our main objective is to understand how EMG features, differences between subjects and signal processing choices affect decoding performance.

The project is divided into three parts.

## Part 1 – Single-subject classification

[Notebook: 01_single_subject_classification.ipynb](01_single_subject_classification.ipynb)

We classify 12 finger movements using EMG recordings from Subject 2 of the NinaPro DB1 dataset.

- EMG visualization, preprocessing and recording quality assessment.
- Training, validation and test splits based on complete repetitions.
- Extraction of six time-domain features: MAV, STD, MaxAV, RMS, WL and SSC.
- Random Forest hyperparameter optimization using Leave-One-Repetition-Out cross-validation.
- Comparison of mutual information (MI) and principal component analysis (PCA) for feature reduction.
- Performance evaluation using accuracy, macro F1-score and confusion matrices.

The selected Random Forest uses all 60 features and achieves a test accuracy of **83.33%**, with a mean cross-validation macro F1-score of **0.906**.

Although PCA achieves higher accuracy on the small test set, we retain the full-feature model because it performs best during cross-validation.

## Part 2 – Generalization across subjects

[Notebook: 02_cross_subject_generalization.ipynb](02_cross_subject_generalization.ipynb)

We extend the classification pipeline to all 27 subjects of NinaPro DB1, giving a total of 3,240 movement trials.

- Application of the preprocessing and feature extraction pipeline from Part 1.
- Assessment of recording quality, constant channels and potential signal abnormalities.
- Analysis of feature correlations, mutual information and inter-subject variability.
- Classification of Subject 2 using a model trained on the other 26 subjects.
- Leave-One-Subject-Out (LOSO) cross-validation using the Random Forest configuration selected in Part 1.
- Analysis of statistical uncertainty using subject-level bootstrap intervals.
- Investigation of the effects of recording quality, trial duration and training subject composition.

The mean LOSO accuracy is **33.18%**, with a mean macro F1-score of **0.286**.

Compared with within-subject classification, performance decreases substantially when the model is applied to unseen subjects. The results highlight the importance of inter-subject variability and training dataset composition.

## Part 3 – Joint angle regression

[Notebook: 03_joint_angle_regression.ipynb](03_joint_angle_regression.ipynb)

We use Subject 1 of NinaPro DB8 to predict five finger joint angles (3, 6, 8, 11 and 14) from EMG signals.

- EMG visualization and band-pass filtering between 20 and 450 Hz.
- Training, validation and test splits based on complete repetitions.
- Sliding windows of 200 ms with a step of 50 ms.
- Feature extraction, normalization and correlation analysis.
- Investigation of window length and feature selection.
- Multi-output Random Forest regression and comparison with linear regression and a mean-prediction baseline.
- Evaluation of prediction performance across the five joints and estimation of statistical uncertainty.

The final Random Forest uses 48 features (MAV, RMS and WL across 16 EMG channels).

It achieves a mean test **R² of 0.820** and a mean normalized RMSE of **9.86%**, outperforming linear regression.

## Main results

| Part | Evaluation | Main result |
|---|---|---:|
| Part 1 | Within-subject test accuracy | 83.33% |
| Part 2 | Mean LOSO accuracy | 33.18% |
| Part 2 | Mean LOSO macro F1-score | 0.286 |
| Part 3 | Mean test R² | 0.820 |
| Part 3 | Mean test nRMSE | 9.86% |

Overall, the results show that Random Forest models can decode movements and estimate joint angles from EMG signals. However, generalization across subjects remains challenging.

All experiments are performed offline. Real-time prosthesis control and generalization across recording sessions are not evaluated.

## Repository structure

```text
NX421-MiniProject-2/
├── data/
│   ├── DB1/
│   ├── DB8/
│   └── README.md
├── 01_single_subject_classification.ipynb
├── 02_cross_subject_generalization.ipynb
├── 03_joint_angle_regression.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

Each notebook contains the methodology, implementation, results, figures and discussion for the corresponding part.

## Datasets

We use two datasets from the NinaPro database:

- [NinaPro DB1](https://ninapro.hevs.ch/instructions/DB1.html): Exercise 1, all 27 subjects, 10 EMG channels sampled at 100 Hz.
- [NinaPro DB8](https://ninapro.hevs.ch/instructions/DB8.html): Subject 1, acquisition 1, 16 EMG channels sampled at 2,000 Hz.

The datasets are not included in this repository.

After downloading and extracting the data, organize the MATLAB files as follows:

```text
data/
├── DB1/
│   ├── S1_A1_E1.mat
│   ├── S2_A1_E1.mat
│   ├── ...
│   └── S27_A1_E1.mat
└── DB8/
    └── S1_E1_A1.mat
```

Further instructions are available in [data/README.md](data/README.md).

## Environment and installation

The project was developed using JupyterLab in Neurodesk with the `Python [conda env:base]` kernel (Python 3.13).

The main Python libraries used are:

- NumPy
- Pandas
- SciPy
- Matplotlib
- Seaborn
- Scikit-learn

To install the required dependencies, run:

```bash
pip install -r requirements.txt
```

## Running the notebooks

1. Clone or download this repository.
2. Download the NinaPro datasets and place them in the corresponding data folders.
3. Install the required Python libraries.
4. Open JupyterLab from the repository root.
5. Run the notebooks in order, from Part 1 to Part 3.

The experiments use fixed random seeds for reproducibility. The notebooks can be executed independently once the required datasets are available.

Part 2 saves intermediate predictions in `checkpoints/` to avoid repeating completed fits. This folder is not included in the repository; a fresh run recomputes everything (set `SAVE_PROGRESS = False` to disable checkpoints entirely).

## Contributions

| Member | Contribution |
|---|---|
| Yasmine Bouattour | Part 2 (cross-subject generalization); revision of Part 1 hyperparameter optimization with Leave-One-Repetition-Out cross-validation; report and slides of Parts 1–2 |
| Noah Perruchoud | Part 1 (single-subject classification); report revision |
| Cyrine Naouar | Part 3 (joint angle regression); report and slides of Part 3 |
| Omar Ben Omar | Revision of the code and the report |
| Mohamed Yassine Boudriga | Revision of the code and the report |

All members contributed to the video.

## Use of AI tools

Claude (Anthropic) and ChatGPT (OpenAI) were used for code development, review and debugging, suggestions on the evaluation design (Leave-One-Repetition-Out cross-validation in Part 1, bootstrap intervals and sensitivity analyses in Parts 2–3), restructuring of the Part 2 notebook, and drafting and language editing of the report.

These suggestions substantially influenced the Part 1 selection protocol, the additional analyses of Parts 2–3 and the wording of the report. All numbers come from our own execution of the notebooks on the NinaPro data in Neurodesk; we re-ran every notebook, checked that the report matches the outputs and figures, and remain responsible for the final implementation, results and conclusions.

- Anthropic. (2026). *Claude* [Large language model]. https://claude.ai
- OpenAI. (2026). *ChatGPT* [Large language model]. https://chatgpt.com

## References

- Atzori, M., et al. (2014). Electromyography data for non-invasive naturally-controlled robotic hand prostheses. *Scientific Data*, 1, 140053. https://doi.org/10.1038/sdata.2014.53
- Breiman, L. (2001). Random forests. *Machine Learning*, 45(1), 5–32.
- Krasoulis, A., Vijayakumar, S., & Nazarpour, K. (2019). Effect of user practice on prosthetic finger control with an intuitive myoelectric decoder. *Frontiers in Neuroscience*, 13, 891. https://doi.org/10.3389/fnins.2019.00891

## Deliverables

- Three completed Jupyter notebooks.
- Written report.
- Recorded presentation.

**Submission deadline:** Thursday, 17 December 2026, at 16:00 on Moodle.
