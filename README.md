# CellState-Transformer
Transformer-based representation learning for single-cell transcriptomic profiles.


![Python](https://img.shields.io/badge/Python-3.10-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-deep%20learning-red)
![Status](https://img.shields.io/badge/status-active-success)
![License](https://img.shields.io/badge/license-MIT-green)
![Notebook](https://img.shields.io/badge/Jupyter-demo-orange)


# Concept 

Gene values + Gene identity embeddings
                ↓
        Transformer Encoder
                ↓
         Cell embedding vector
                ↓
      Cell state classification


## 📁 Repository Structure

```
cellstate-transformer
│
├── README.md
├── environment.yml
│
├── data
│   └── synthetic_sc_expression.csv
│
├── notebooks
│   └── cellstate_transformer_demo.ipynb
│
├── src
│   ├── preprocessing.py
│   ├── dataset.py
│   ├── model.py
│   ├── train.py
│   └── visualization.py
│
├── figures
│
├── generate_synthetic_data.py
└── run_demo.py



```


We have 3 cell states, for example:

healthy cardiomyocyte-like

stressed cardiomyocyte-like

fibrotic/inflammatory-like

