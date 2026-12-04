# Iris Data Workflow

## Project Description

This project explores the Iris dataset to understand how flower measurements vary across species. It provides a reproducible notebook that cleans the data, summarizes its features, and visualizes patterns in the measurements.

## What Was Built

- Data-cleaning functions for species labels and missing values.
- Exploratory analysis of summary statistics, species groups, and correlations.
- Three visualizations and a discussion of findings and limitations.

The notebook prepares for a classification workflow but does not yet train or evaluate a model.

## Dataset

The project uses the [UCI Iris dataset](https://archive.ics.uci.edu/dataset/53/iris). The data file is included in this repository under `ai-programming-foundations-project/iris/`.

## How to Run the Project

Clone the repository and enter its root directory:

```bash
git clone https://github.com/polarbeargo/ai-programming-foundations-project.git
cd ai-programming-foundations-project
```

From the repository root, create and activate a Python virtual environment. The pinned dependencies were generated and tested with Python 3.13.5 on macOS:

```bash

python3 -m venv .venv
source .venv/bin/activate
```

On Windows, activate it with `.venv\Scripts\activate` instead.

### Install dependencies

```bash
python -m pip install -r requirements.txt
```

The file was generated with `pip freeze` from a clean environment after running the notebook. It pins the notebook libraries, Jupyter, and their installed dependencies. It does not contain package hashes, and dependencies can vary by Python version and platform.

### Open and run the notebook

Start Jupyter from the notebook's directory so its relative dataset path resolves correctly:

```bash
cd ai-programming-foundations-project
jupyter notebook
```

Open ` data_workflow.ipynb` in the Jupyter file browser and select **Run All**. Note that the notebook filename starts with a space.

Alternatively, open the notebook in VS Code, select the `.venv` Python environment as its kernel, and run all cells. Ensure the notebook's working directory is `ai-programming-foundations-project` so `iris/iris.data` can be found.