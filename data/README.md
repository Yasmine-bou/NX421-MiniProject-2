# Datasets – NX-421 Mini Project 2

## Overview

This project uses two datasets from the NinaPro database for EMG signal processing, movement classification and joint angle regression.

The datasets are not included in this GitHub repository and must be downloaded locally by each group member.

Official website: https://ninapro.hevs.ch/index.html

## 1. NinaPro DB1 – Parts 1 and 2

Download page: https://ninapro.hevs.ch/instructions/DB1.html

### Required data

- Part 1: Subject 2, Exercise 1.
- Part 2: All 27 subjects, Exercise 1.
- Exercises 2 and 3 are not required.

### Download instructions

Download the ZIP archives `s1.zip` to `s27.zip` from the official DB1 website.

Extract only the files corresponding to Exercise 1 (`S*_A1_E1.mat`) and place them inside the `data/DB1/` folder.

Alternatively, from the repository root, use the following Bash commands to automatically download and extract the required files:

```bash
mkdir -p /tmp/ninapro data/DB1

for i in {1..27}; do
    echo "Processing subject $i..."
    wget -O "/tmp/ninapro/s${i}.zip" \
    "https://ninapro.hevs.ch/files/DB1/Preprocessed/s${i}.zip" &&
    unzip -tq "/tmp/ninapro/s${i}.zip" &&
    unzip -j "/tmp/ninapro/s${i}.zip" "*_E1.mat" \
    -d data/DB1/ &&
    rm "/tmp/ninapro/s${i}.zip" || break
done
```

The ZIP archives are downloaded into temporary storage and removed after successful extraction to avoid unnecessary storage usage.

The DB1 folder should contain 27 MATLAB files, with a total size of approximately 97 MB.

## 2. NinaPro DB8 – Part 3

Download page: https://ninapro.hevs.ch/instructions/DB8.html

### Required data

- Subject 1, Exercise 1, Acquisition 1.
- File: `S1_E1_A1.mat`.

### Download instructions

From the repository root, run the following Bash commands:

```bash
mkdir -p data/DB8

wget -O data/DB8/S1_E1_A1.mat \
"https://ninapro.hevs.ch/files/DB8/S1_E1_A1.mat"
```

The DB8 folder should contain only the required MATLAB dataset (`S1_E1_A1.mat`), approximately 1 GB.


## 3. Expected folder structure

```text
data/
├── README.md
├── DB1/
│   ├── .gitkeep
│   ├── S1_A1_E1.mat
│   ├── S2_A1_E1.mat
│   ├── ...
│   └── S27_A1_E1.mat
└── DB8/
    ├── .gitkeep
    └── S1_E1_A1.mat
```

## 4. Important notes

- A total of 28 MATLAB files is required for the complete mini project.
- Keep the same folder structure and filenames to ensure compatibility with the notebooks.
- Do not upload datasets or ZIP archives to GitHub.
- Dataset files are excluded from version control using `.gitignore`.
- Only this README and the `.gitkeep` placeholder files are tracked inside the data directory.
- The datasets should be properly cited in the final report.