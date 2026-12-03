# Machine Learning-Based Prediction of Metformin Removal

This repository contains the experimental dataset and computational notebooks accompanying the study entitled **"Machine Learning-Based Prediction of Metformin Removal from Synthetic Wastewater Using TiO₂ Photocatalyst under UVA-LED Irradiation."**

The repository provides the data and computational materials required to support the machine-learning analyses reported in the manuscript.

## Repository Contents

| File | Description |
|---|---|
| `DATA.csv` | Experimental dataset containing 113 observations |
| `supplementary materials (Code1).ipynb` | First computational notebook |
| `supplementary materials (Code2).ipynb` | Second computational notebook |
| `License` | Repository license |

## Installation and Reproducibility

### 1. Clone the repository

```bash
git clone https://github.com/metaforminpaper/Paper.git
```

### 2. Navigate to the project directory

```bash
cd Paper
```

### 3. Create a virtual environment (recommended)

For Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

For macOS/Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install the required libraries

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

### 5. Run the computational notebooks

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the computational notebooks available in the repository:

- `supplementary materials (Code1).ipynb`
- `supplementary materials (Code2).ipynb`

Execute the notebook cells in their intended order to reproduce the corresponding computational procedures.

### 6. Load the experimental dataset

The experimental dataset is provided as `DATA.csv` in the repository's root directory. The dataset can be loaded using:

```python
import pandas as pd

data = pd.read_csv("DATA.csv")
```

Ensure that the notebook is executed from the project directory so that the dataset path is correctly resolved.


