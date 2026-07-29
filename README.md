Installation

Clone the repository

git clone https://github.com/metaforminpaper/Paper

Navigate to the project folder

cd Paper

(Optional) Create and activate a virtual environment
For Windows:

python -m venv venv
venv\Scripts\activate
For macOS/Linux:

python3 -m venv venv
source venv/bin/activate

Install required libraries

pip install pandas numpy scikit-learn matplotlib jupyter

Open Jupyter Notebook file
To open via browser:

jupyter notebook
Then click on "Metaformin_Code(1).ipynb" from the file list.


Change your path Dataset & Run all cell
Inside the notebook, find the cell with pd.read_csv and change it to:

data = pd.read_csv('DATA.csv')
Then run all cells (Cell menu -> Run All)
