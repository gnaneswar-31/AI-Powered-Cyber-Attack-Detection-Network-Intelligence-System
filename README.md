# AI-Powered Cyber Attack Detection & Network Intelligence System

## Project Overview
This project uses machine learning to classify network traffic as **Normal** or **Attack** using the UNSW-NB15 dataset.

## Problem Statement
Identifying malicious network traffic is challenging as cyberattacks become more complex. This project trains a binary classifier to identify normal and potentially malicious network activity.

## Objectives
- Explore and prepare network traffic data.
- Encode categorical features and prepare numerical features.
- Train and compare machine-learning models.
- Evaluate performance using classification metrics and confusion matrices.
- Save the trained model and predict new, unlabelled traffic data.

## Dataset
**Dataset:** UNSW-NB15.

The target column `label` represents `0 = Normal` and `1 = Attack`. The `attack_cat` column describes attack categories and is excluded from the binary model inputs. The `id` column is an identifier and is also excluded from model features.

The raw dataset files are not included in this repository. Obtain them from an authorized distribution source and follow the dataset's usage terms.

## Workflow
1. Load and inspect the training and testing datasets.
2. Check data types, missing values, duplicates and class distribution.
3. Explore selected numerical feature distributions.
4. Separate input features and the binary target.
5. Encode categorical features (`proto`, `service`, and `state`) and prepare numerical features.
6. Split the training data into training and validation subsets.
7. Train Logistic Regression, Decision Tree and Random Forest models.
8. Evaluate the selected model on the provided test dataset.
9. Save the trained model and predict new network traffic records.

## Models Compared
- Logistic Regression
- Decision Tree
- Random Forest

## Validation Results
| Model | Validation Accuracy |
|---|---:|
| Logistic Regression | 93.64% |
| Decision Tree | 94.84% |
| Random Forest | 95.72% |

## Random Forest Test Results
- Accuracy: **89.36%**
- Normal: precision **0.96**, recall **0.79**, F1-score **0.87**
- Attack: precision **0.85**, recall **0.98**, F1-score **0.91**

Validation and test scores differ. The training and test datasets also have different class proportions, so interpret the test results with that distribution difference in mind.

## Project Structure
```text
AI-Cyber-Attack-Detection/
├── notebooks/       # Jupyter Notebook source code
├── models/          # Saved trained model (not committed if over GitHub file limit)
├── predictions/     # Generated prediction CSV files
├── README.md
└── requirements.txt
```

## Installation
Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook in the `notebooks/` folder and run its cells in order. Update dataset paths to match your local folder.

## Predicting New Traffic
The notebook includes a section for loading a saved model and predicting new, unlabelled traffic. The new CSV must contain the same input feature columns used during training. It should not require the target columns `label` or `attack_cat`.

Predictions are represented as:
- `0` — Normal
- `1` — Attack

## Limitations
- Performance depends on the quality and representativeness of the dataset.
- Dataset-level results do not guarantee identical performance on live network traffic.
- False positives and false negatives are possible; predictions should support, not replace, expert security investigation.

## Future Scope
- Evaluate on additional and more recent network traffic datasets.
- Improve detection of rare attacks and reduce false alarms.
- Explore explainability methods.
- Build an interface for uploading traffic data and viewing predictions.
- Test deployment in a controlled monitoring environment.

## Author
Add your name and course or institution details here.
