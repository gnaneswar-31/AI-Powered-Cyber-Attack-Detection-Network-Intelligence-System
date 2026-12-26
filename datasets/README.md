# Dataset Download Links

This project uses the **UNSW-NB15** network intrusion detection dataset.

The raw CSV files are not stored in this GitHub repository because the files are large. Download them from one of the sources below and keep them in a local `datasets/` folder when running the notebook.

## Recommended source: Official UNSW page

- [UNSW-NB15 dataset — UNSW Canberra Cyber](https://research.unsw.edu.au/projects/unsw-nb15-dataset)

Open the official page and follow its dataset download instructions. Obtain these two files:

- `UNSW_NB15_training-set.csv`
- `UNSW_NB15_testing-set.csv`

## Alternative mirror

- [UNSW-NB15 dataset on Kaggle](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15)

A file-level mirror is also available on Hugging Face:
- [Training CSV](https://huggingface.co/datasets/Mouwiya/UNSW-NB15/resolve/main/UNSW_NB15_training-set.csv)
- [Dataset files](https://huggingface.co/datasets/Mouwiya/UNSW-NB15/tree/main)

Check the source's terms and dataset citation requirements before reuse. The official UNSW page should be preferred.

## Local folder layout

After downloading, arrange the files on your computer like this:

```text
AI-Cyber-Attack-Detection/
├── datasets/
│   ├── UNSW_NB15_training-set.csv
│   └── UNSW_NB15_testing-set.csv
├── notebooks/
│   └── AI_Cyber_Attack_Detection.ipynb
└── predictions/
    └── cyber_attack_predictions.csv
```

The CSV files are intentionally excluded from this repository; this folder contains download instructions and source links only.
