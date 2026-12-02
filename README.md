# SpongeBob: Multimodal Music Structure Segmentation

**A Computational Approach to Music Structure Segmentation Using Audio Signal Processing and Multimodal Analysis**

## Overview

This repository contains the research and computational implementation of a music structure segmentation project using the SpongeBob-themed music dataset.

The project focuses on analyzing musical structures through computational methods, particularly audio signal processing and multimodal feature analysis. The objective is to identify and examine structural patterns within music recordings through quantitative feature extraction and computational analysis.

The project is developed as part of an academic research assignment.

## Repository Contents

| File | Description |
|---|---|
| `Project-KA-SpongeBob .ipynb` | Main Jupyter Notebook containing the computational workflow, data processing, feature extraction, and analysis. |
| `Proposal_Final_KA_SpongeBob_Reframing.pdf` | Final research proposal describing the research background, objectives, methodology, and project framework. |

## Research Objectives

The project is designed to:

1. Investigate musical structures through computational audio analysis.
2. Extract relevant audio features to represent musical characteristics.
3. Explore patterns and transitions within music recordings.
4. Apply computational approaches to support music structure segmentation.
5. Evaluate the potential of multimodal analysis for understanding musical organization.

## Methodology

The general computational workflow includes the following stages:

1. **Data Preparation**  
   Preparing and organizing audio recordings for computational analysis.

2. **Audio Preprocessing**  
   Processing audio signals into suitable representations for feature extraction.

3. **Feature Extraction**  
   Extracting relevant audio characteristics, potentially including:
   - Mel-Frequency Cepstral Coefficients (MFCC)
   - Chroma Features
   - Spectral Features
   - Short-Time Fourier Transform (STFT)
   - Mel Spectrogram

4. **Music Structure Analysis**  
   Examining temporal patterns, similarities, and transitions between musical segments.

5. **Segmentation and Evaluation**  
   Analyzing the resulting segmentation and assessing its performance based on the implemented methodology.

*The exact methods, parameters, and evaluation procedures are documented in the Jupyter Notebook and research proposal.*

## Requirements

The notebook is designed to run in a Python environment.

Recommended environment:

- Python 3.10 or later
- Jupyter Notebook or JupyterLab
- NumPy
- Pandas
- Matplotlib
- Librosa
- SciPy
- Scikit-learn

Additional dependencies may be required depending on the notebook implementation.

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/ArzieCode/KA_segmentasi.git
```

### 2. Navigate to the Project Directory

```bash
cd KA_segmentasi
```

### 3. Install Dependencies

```bash
pip install numpy pandas matplotlib librosa scipy scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the Main Notebook

Open:

`Project-KA-SpongeBob .ipynb`

Run the notebook sequentially, following the instructions provided in each section.

## Tools and Technologies

- **Python** — Primary programming language.
- **Jupyter Notebook** — Interactive computational environment.
- **Librosa** — Audio analysis and feature extraction.
- **NumPy & Pandas** — Numerical computation and data manipulation.
- **Matplotlib** — Data visualization.
- **SciPy & Scikit-learn** — Scientific computing and machine learning utilities.

## Project Documentation

For a detailed explanation of the research background, problem formulation, objectives, and proposed methodology, refer to:

`Proposal_Final_KA_SpongeBob_Reframing.pdf`

## Reproducibility

To reproduce the computational workflow:

1. Clone this repository.
2. Prepare the required audio dataset in the directory structure expected by the notebook.
3. Install the necessary Python dependencies.
4. Execute the notebook sequentially.
5. Review the generated outputs and visualizations.

**Note:** The audio dataset may need to be prepared separately. The repository's two primary files are the notebook and research proposal.

## Author

**Arzha Wijaya**  
GitHub: [@ArzieCode](https://github.com/ArzieCode)

## License

This repository is intended for academic and educational purposes. Please contact the author before redistributing or using the project for other purposes.

---

*Developed as an academic project exploring computational approaches to music structure segmentation.*
