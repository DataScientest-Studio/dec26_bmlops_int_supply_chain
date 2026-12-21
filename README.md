Customer Satisfaction Radar
==============================

A machine learning service that identifies dissatisfied customers from the text of their reviews, so that critical cases can be handled first.

Customer feedback is a key signal of supply chain quality: it reveals product defects, delivery delays, damage, and mismatches between the product and its description. Reading every review manually does not scale, so this project automates the first step: flagging dissatisfied customers.

The project uses [Amazon Reviews 2023](https://amazon-reviews-2023.github.io/) dataset and focuses on building a complete, reproducible MLOps pipeline: data ingestion, model training, experiment tracking, deployment, and monitoring.

Environment Setup
------------

This project uses [uv](https://docs.astral.sh/uv/) to manage Python and its dependencies.

### 1. Install uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

See the [uv installation guide](https://docs.astral.sh/uv/getting-started/installation/) for other options.

### 2. Create the virtual environment and install dependencies

From the project root, run:

```bash
uv sync
```

This creates the `.venv` folder and installs all dependencies from `uv.lock`, including development dependencies such as `ipykernel`.

### 3. Activate the virtual environment

```bash
# macOS / Linux
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\activate
```

To deactivate it, run `deactivate`.

You can also run commands without activating the environment by using `uv run`, for example `uv run python src/models/train_model.py`.


Project Organization
------------

    ├── LICENSE
    ├── README.md          <- The top-level README for developers using this project.
    ├── data
    │   ├── external       <- Data from third party sources.
    │   ├── interim        <- Intermediate data that has been transformed.
    │   ├── processed      <- The final, canonical data sets for modeling.
    │   └── raw            <- The original, immutable data dump.
    │
    ├── logs               <- Logs from training and predicting
    │
    ├── models             <- Trained and serialized models, model predictions, or model summaries
    │
    ├── notebooks          <- Jupyter notebooks. Naming convention is a number (for ordering),
    │                         the creator's initials, and a short `-` delimited description, e.g.
    │                         `1.0-jqp-initial-data-exploration`.
    │
    ├── references         <- Data dictionaries, manuals, and all other explanatory materials.
    │
    ├── reports            <- Generated analysis as HTML, PDF, LaTeX, etc.
    │   └── figures        <- Generated graphics and figures to be used in reporting
    │
    ├── requirements.txt   <- The requirements file for reproducing the analysis environment, e.g.
    │                         generated with `pip freeze > requirements.txt`
    │
    ├── src                <- Source code for use in this project.
    │   ├── __init__.py    <- Makes src a Python module
    │   │
    │   ├── data           <- Scripts to download or generate data
    │   │   └── make_dataset.py
    │   │
    │   ├── features       <- Scripts to turn raw data into features for modeling
    │   │   └── build_features.py
    │   │
    │   ├── models         <- Scripts to train models and then use trained models to make
    │   │   │                 predictions
    │   │   ├── predict_model.py
    │   │   └── train_model.py
    │   │
    │   ├── visualization  <- Scripts to create exploratory and results oriented visualizations
    │   │   └── visualize.py
    │   └── config         <- Describe the parameters used in train_model.py and predict_model.py

--------

<p><small>Project based on the <a target="_blank" href="https://drivendata.github.io/cookiecutter-data-science/">cookiecutter data science project template</a>. #cookiecutterdatascience</small></p>
