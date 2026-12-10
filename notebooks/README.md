# Interactive Notebooks

Hands-on, executable tutorials that accompany the
[OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/).
Each notebook is self-contained and uses a small public dataset so it can run in
seconds on a CPU.

## Available notebooks

- **[ML01:2023 Input Manipulation Attack](./ML01_2023-Input_Manipulation_Attack.ipynb)**
  ([risk description](../docs/ML01_2023-Input_Manipulation_Attack.md))

## ML01:2023 Input Manipulation Attack

This notebook trains a simple digit classifier, shows a correct prediction on a
normal image, and then applies a small gradient-guided perturbation using the
Fast Gradient Sign Method (FGSM). The prediction changes from **5 to 9** even
though no pixel moves by more than 10% of its intensity range. The notebook
includes an interactive epsilon slider, an attack-success-rate sweep, and a
discussion of why the attack works and how to defend against it.

- [Open the notebook in Google Colab](https://colab.research.google.com/github/OWASP/www-project-machine-learning-security-top-10/blob/master/notebooks/ML01_2023-Input_Manipulation_Attack.ipynb)
- [View the rendered notebook with nbviewer](https://nbviewer.org/github/OWASP/www-project-machine-learning-security-top-10/blob/master/notebooks/ML01_2023-Input_Manipulation_Attack.ipynb)
- [View the notebook source on GitHub](./ML01_2023-Input_Manipulation_Attack.ipynb)

## Running locally

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r notebooks/requirements.txt
jupyter lab notebooks/ML01_2023-Input_Manipulation_Attack.ipynb
```

The notebooks require Python 3.9 or newer. No GPU or external dataset download
is needed.
