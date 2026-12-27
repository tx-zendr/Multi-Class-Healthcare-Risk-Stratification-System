# Multi-class healthcare risk stratification

[main.ipynb](main.ipynb) compares five classifiers on the included [CSV dataset](Health_Risk_Dataset.csv). Each predicts one of four labels from eight observations. This is an educational experiment and has not been validated for clinical decisions.

## Run the notebook

Start in the cloned repository with Python 3.12 and create a virtual environment using `python -m venv .venv`. Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS or Linux.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab main.ipynb
```

Keep the CSV beside the notebook. Restart the kernel and run all cells in order to regenerate the classification reports and explanation plots. Training the ensembles and neural network can take several minutes.

## Evaluation

- The notebook excludes patient IDs, encodes consciousness and maps the target to Normal, Low, Medium and High in that order.
- A stratified split reserves 20% of rows for testing. Neural network early stopping uses a separate validation subset drawn from the remaining training data.
- Compare per-class recall and macro F1 across logistic regression, decision tree, random forest, XGBoost and the neural network. Check the support column before interpreting scores for small classes.
- LIME explains individual predictions. The SHAP summary uses the decision tree's held-out feature rows. These explanations describe model behavior and do not establish causation.
