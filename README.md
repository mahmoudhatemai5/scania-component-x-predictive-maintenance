# SCANIA Component X: Predictive Maintenance

Starter repository for a predictive-maintenance project on the SCANIA Component X dataset: multivariate sensor time series from a fleet of trucks, with repair records and vehicle specifications.

This is scaffolding. It holds the project layout, the environment and the documentation. No models have been trained and no results are reported here yet.

## About the dataset

SCANIA Component X is a real-world multivariate time series dataset collected from an anonymized engine component ("Component X") of a fleet of trucks from SCANIA, Sweden. It combines operational readouts from on-board sensors, repair records from workshop visits, and vehicle specifications, and keeps confidentiality through anonymization: relative times instead of timestamps, omitted variable names, anonymized vehicle IDs, and scaled or perturbed values.

It was released so that researchers outside the company can work with real industrial data and so that the field gets a common benchmark for predictive maintenance. It suits classification, regression, survival analysis and anomaly detection.

## The record

| Field | Value |
| --- | --- |
| Title | SCANIA Component X Dataset: A Real-World Multivariate Time Series Dataset for Predictive Maintenance |
| Version | 3 (published 2025-04-09) |
| DOI | https://doi.org/10.5878/bnh5-ka77 |
| Record page | https://researchdata.se/en/catalogue/dataset/2024-34 |
| Publisher / research principal | Scania CV AB |
| Data collector | Scania CV AB |
| Other research principal | Stockholm University, Department of Computer and Systems Sciences (DSV) |
| Creators | Tony Lindgren, Olof Steinert, Oskar Andersson Reyna, Zahra Kharazian, Sindri Magnússon |
| Licence | Creative Commons Attribution 4.0 International (CC BY 4.0) |
| Access level | Data are openly accessible |
| Personal data | No |
| Language | English |
| Contact | Tony Lindgren, tony@dsv.su.se |

Earlier versions of the same record: version 2, https://doi.org/10.5878/jvb5-d390 (2024-07-03), and version 1, https://doi.org/10.58141/1w9m-yz81 (2024-02-20).

## Accessing the data

The record page lists 11 files with open access, 1.54 GiB in total, and they download directly from researchdata.se. No request, registration or approval step is involved, and the files are published under CC BY 4.0, so attribute the dataset when you use it.

| File | Size | What it holds |
| --- | --- | --- |
| `train_operational_readouts.csv` | 1.14 GiB | Operational readouts over time for the training vehicles |
| `train_tte.csv` | 337.32 KiB | Time-to-event (repair) records for the training vehicles |
| `train_specifications.csv` | 1.03 MiB | Vehicle specifications, training set |
| `validation_operational_readouts.csv` | 205.61 MiB | Readouts for validation vehicles, cut at a random readout |
| `validation_labels.csv` | 37.83 KiB | Class label of the last readout for each validation vehicle |
| `validation_specifications.csv` | 226.33 KiB | Vehicle specifications, validation set |
| `test_operational_readouts.csv` | 204.94 MiB | Readouts for test vehicles, cut at a random readout |
| `test_labels.csv` | 37.78 KiB | Class label of the last readout for each test vehicle |
| `test_specifications.csv` | 226.23 KiB | Vehicle specifications, test set |
| `2024_IDA_challenge_v2.pdf` | 226.2 KiB | IDA challenge description |
| `Scania_Component_X.pdf` | 3.13 MiB | Data descriptor paper |

The files are CSV (plus the two PDFs under documentation). The data descriptor paper describes the training readouts as 1,122,452 rows from 23,550 vehicles and 107 columns: `vehicle_id`, `time_step`, and 105 anonymized features. Validation readouts are 196,227 rows from 5,046 vehicles, and test readouts are 198,140 rows from 5,045 vehicles, both with the same 107 columns. The features are numerical counters and histograms, with histogram bins named `variableid_binindex`.

Validation and test labels place each vehicle's last readout in one of five windows before failure: class 0 for more than 48 time steps, 1 for 48 to 24, 2 for 24 to 12, 3 for 12 to 6, and 4 for 6 to 0. Class 0 holds almost all of the rows, so the label sets are strongly imbalanced.

Download the files into `data/` (that folder is gitignored, so the dataset never enters the repository).

## What this project will do

- Load the three tables per split (readouts, specifications, labels or time-to-event) and join them on `vehicle_id`.
- Explore the readouts: sampling intervals, how the counters drift over a component's life, and how the histograms shift as failure approaches.
- Build baselines for the two supervised framings the dataset supports: multi-class classification of the time-to-failure window, and survival or time-to-event modelling on the repair records.
- Evaluate with metrics that suit the class imbalance, keeping validation for model choice and the test split for the final read.

Numbers will be reported by the notebooks that produce them. Nothing is claimed here in advance.

## Repository layout

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/            # dataset files after download (contents gitignored)
├── models/          # trained models and generated artifacts (contents gitignored)
├── notebooks/       # exploration and modelling notebooks
└── src/             # reusable Python code
```

## Environment

Python 3.11 or newer. Create a virtual environment and install the stack:

```
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

The training readouts are over a gigabyte, so load them with `pandas.read_csv` and an explicit `dtype` map (or convert once to Parquet) rather than relying on inference.

## Citation

Dataset:

> Lindgren, T., Steinert, O., Andersson Reyna, O., Kharazian, Z., & Magnússon, S. (2025). SCANIA Component X Dataset: A Real-World Multivariate Time Series Dataset for Predictive Maintenance (Version 3) [Dataset]. Scania CV AB. https://doi.org/10.5878/bnh5-ka77

Data descriptor paper:

> Kharazian, Z., Lindgren, T., Magnússon, S., Steinert, O., & Andersson Reyna, O. (2025). SCANIA Component X dataset: a real-world multivariate time series dataset for predictive maintenance. Scientific Data, 12, 493. https://doi.org/10.1038/s41597-025-04802-6

## Licence

The dataset is published by Scania CV AB under CC BY 4.0. The code in this repository carries no licence yet.
