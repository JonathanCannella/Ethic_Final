# CS 6603 Final Project

This notebook analyzes fairness in student outcomes using the Open University Learning Analytics Dataset.

## Setup

Install **Python 3.12**, then clone the repository and open it in Terminal or PowerShell.

```bash
git clone https://github.com/JonathanCannella/Ethic_Final.git
cd Ethic_Final
```

Keep `name_Final_Project.ipynb`, `requirements.txt`, and `studentInfo.csv` in the same folder. If you need the CSV, download the dataset and extract `studentInfo.csv`. [UCI dataset](https://archive.ics.uci.edu/dataset/349/open%2Buniversity%2Blearning%2Banalytics%2Bdataset)

## Install dependencies and launch JupyterLab

**macOS or Linux**

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab
```

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

## Run the notebook

1. In the JupyterLab browser window, open `name_Final_Project.ipynb`.
2. If prompted for a kernel, select **Python 3 (ipykernel)**.
3. Choose **Run → Run All Cells** to generate the tables and charts.

If you use VS Code, install the **Python** and **Jupyter** extensions, open the project folder, and select the **`.venv`** Python environment as the notebook kernel.
