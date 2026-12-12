# Doctor-Predictor

> **Status: Archived / Not Maintained (2018)**
> This was my **first machine learning project**, built in **2018**, and is preserved here strictly for archival and historical reference. It is no longer actively maintained.

## Overview

**Doctor-Predictor** is a Python desktop GUI application (built with `tkinter`) for training and evaluating medical classification datasets using four `scikit-learn` classifiers:

- **Random Forest Classifier** (`RandomForestClassifier`)
- **Extra Trees Classifier** (`ExtraTreesClassifier`)
- **Linear Discriminant Analysis** (`LinearDiscriminantAnalysis`)
- **Gaussian Naive Bayes** (`GaussianNB`)

The application trains all four models, selects the highest-accuracy classifier for inference on sample patient records, generates exploratory visualizations (`seaborn`, `matplotlib` 3D & `parallel_coordinates`), and optionally logs prediction records to Firebase.

*(UI screenshots are included in the [`Screenshots/`](Screenshots/) directory.)*

## Included Datasets (`DataFile/`)

| Dataset | Training Data | Sample Patient Record |
|---|---|---|
| **Parkinson's Disease (Speech Features)** | `DataFile/pd_speech_features.csv` | `DataFile/parkinson_patient.csv` |
| **Breast Cancer** | `DataFile/BreastCancerData.txt` | `DataFile/BreastCancerPatient.txt` |
| **Blood Transfusion** | `DataFile/blood.txt` | `DataFile/bloodPatient.txt` |

## Legacy Environment & Notes (2018)

Originally developed in **Python 3** (circa 2018) on Windows using:
- `tkinter`, `scikit-learn`, `pandas`, `numpy`, `matplotlib` (`mpl_toolkits.mplot3d`), `seaborn`, and `python-firebase`

Because this codebase is archived from 2018:
- Update the local file path variables (`self.FILE` and `self.KEYS`) in `doctorPredictor.py` before running locally.
- Older `python-firebase` / `scikit-learn` / `matplotlib` APIs may require minor adjustments on modern Python 3.12+ environments.

## Author

**Sakib Abrar Hossain** — [biostoicstician.github.io](https://biostoicstician.github.io/)
