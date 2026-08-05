# Data Folder

## Dataset

This project uses the **Toronto Building Permits** dataset obtained from the **City of Toronto Open Data Portal**.

The dataset is **not included** in this repository because of GitHub web upload limitations and to keep the repository lightweight.

## Download Instructions

1. Visit the Toronto Open Data Portal.
2. Download the **Building Permits** dataset in CSV format.
3. Rename the downloaded file to:

```
building_permits.csv
```

4. Place the file in this folder so that the project structure looks like:

```text
predictive-analytics-toronto-permits/
│
├── Data/
│   ├── building_permits.csv
│   └── README.md
│
├── Notebooks/
│   └── construction_permit_prediction.ipynb
```

## Running the Notebook

The notebook loads the dataset using the following relative path:

```python
data_path = Path("../Data/building_permits.csv")
```

Once the dataset has been placed in this folder, the notebook can be executed without modifying any file paths.

## Data Source

**Toronto Open Data Portal**

Dataset: **Building Permits**

https://open.toronto.ca/

---

**Note:** The dataset is publicly available and can be downloaded free of charge from the City of Toronto Open Data Portal.