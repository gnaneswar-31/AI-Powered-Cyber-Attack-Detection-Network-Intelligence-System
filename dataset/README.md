# Dataset download links

This project uses the **UNSW-NB15** network intrusion detection dataset.

The raw CSV files are not stored in this repository because they are large. Download the files from a trusted source and keep them in a local `dataset/` folder when running the notebook.

## Download sources

1. **Official UNSW source:** [UNSW-NB15 dataset page](https://research.unsw.edu.au/projects/unsw-nb15-dataset)
2. **Kaggle dataset page:** [UNSW-NB15 on Kaggle](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15)

From the downloaded dataset, use these files:

- `UNSW_NB15_training-set.csv`
- `UNSW_NB15_testing-set.csv`

The official UNSW page is the preferred source. On Kaggle, sign in if required and download the dataset archive, then extract the two CSV files.

## Local folder layout

After downloading, place the files on your computer like this:

```text
AI-Cyber-Attack-Detection/
├── dataset/
│   ├── UNSW_NB15_training-set.csv
│   └── UNSW_NB15_testing-set.csv
├── notebooks/
│   └── AI_Cyber_Attack_Detection.ipynb
└── predictions/
    └── cyber_attack_predictions.csv
```

Only this README with download links is kept in GitHub; the large dataset CSV files are not uploaded. Check the dataset source's terms and cite the original dataset publication when using it.
