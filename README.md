# NX-421 – Mini Project 2

Neural Signals and Signal Processing – EPFL, 2026

## Project overview

The goal of this mini-project is to understand how EMG signals can be used to predict hand movements and finger joint angles. This has practical applications in the control of robotic prostheses and assistive devices.

Our group is assigned **Variant 2 (Random Forest)**. We will therefore use Random Forest for both classification and regression throughout the project.

## Part 1 – Single-subject classification

In this first part, we work with subject 2 from the NinaPro DB1 dataset (Exercise 1, 12 movements).

The main tasks are:

- Visualize and preprocess the EMG signals.
- Split the data into training, validation and test sets.
- Extract and visualize at least five different features.
- Train a Random Forest classifier and optimize its hyperparameters.
- Evaluate the classification performance.
- Apply two feature selection or dimensionality reduction methods and compare the results.

## Part 2 – Generalization across subjects

In this part, we extend our analysis to all 27 subjects from DB1. We want to see how well our model performs on subjects it has never seen before.

The main tasks are:

- Apply the same preprocessing and feature extraction pipeline as in Part 1.
- Compare features across subjects.
- Train on 26 subjects and test on one unseen subject.
- Perform Leave-One-Subject-Out (LOSO) cross-validation.
- Study the impact of the number of training subjects on classification performance.

## Part 3 – Regression for joint angles

For the last part, we use subject 1 from the NinaPro DB8 dataset. Instead of predicting movement classes, we aim to predict five finger joint angles (3, 6, 8, 11 and 14) from EMG signals.

The main tasks are:

- Visualize, preprocess and split the time-series data.
- Apply sliding windows.
- Extract and normalize features.
- Analyze the correlation between features.
- Train a Random Forest regressor.
- Evaluate and compare the prediction performance across the five joint angles.

## Repository structure

```
NX421-MiniProject-2/
├── data/
│   ├── DB1/
│   ├── DB8/
│   └── README.md
├── drafts/
│   ├── part1/
│   ├── part2/
│   └── part3/
├── 01_single_subject_classification.ipynb
├── 02_cross_subject_generalization.ipynb
├── 03_joint_angle_regression.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

The three main notebooks will contain the final implementation, results and discussion for each part. The `drafts/` folder is used for individual work before combining everything into the final notebooks.

## Data

We use two datasets from the NinaPro database:

- [DB1](https://ninapro.hevs.ch/instructions/DB1.html): all 27 subjects, Exercise 1.
- [DB8](https://ninapro.hevs.ch/instructions/DB8.html): subject 1, file `S1_E1_A1.mat`.

The datasets are not uploaded to GitHub. Instructions for downloading and organizing them can be found in [data/README.md](data/README.md).

## Environment

We work with Jupyter notebooks in Neurodesk using the `Python [conda env:base]` kernel.

The required Python libraries are listed in `requirements.txt`. If needed, they can be installed using:

```bash
pip install -r requirements.txt
```

## Deliverables

- Code repository with the three completed notebooks.
- Written report (maximum 5 pages + optional 1-page appendix).
- Recorded presentation (maximum 5 minutes).

**Submission deadline: Thursday, 17 December 2026, at 16:00 on Moodle.**