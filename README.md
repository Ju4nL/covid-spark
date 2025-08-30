 

python -m venv .venv
.venv\Scripts\activate   # (Windows) en PowerShell: .venv\Scripts\Activate.ps1
pip install pyspark==3.5.1 ipykernel pandas pyarrow
python -m ipykernel install --user --name pyspark-3.5
