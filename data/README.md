# Concrete Compressive Strength Dataset

## Overview

This dataset contains 1,030 concrete samples relating mix composition and curing age to measured compressive strength.

It is used in this project to train and evaluate a neural-network regression model for concrete strength prediction.

## Variables

| Variable | Unit | Role |
|---|---|---|
| Cement | kg/m³ | Input |
| Blast Furnace Slag | kg/m³ | Input |
| Fly Ash | kg/m³ | Input |
| Water | kg/m³ | Input |
| Superplasticizer | kg/m³ | Input |
| Coarse Aggregate | kg/m³ | Input |
| Fine Aggregate | kg/m³ | Input |
| Age | days | Input |
| Concrete Compressive Strength | MPa | Target |

The dataset contains no missing values.

## Source

The dataset is attributed to Prof. I-Cheng Yeh of Chung-Hua University, Taiwan.

Reference:

Yeh, I.-C. (1998). *Modeling of strength of high-performance concrete using artificial neural networks*. Cement and Concrete Research, 28(12), 1797–1808.

## File

The dataset used by the notebook is stored as:

    data/Concrete_Data.csv

The CSV includes a header row containing the original variable names.

## Loading the Data

Using pandas:

    import pandas as pd

    data = pd.read_csv("data/Concrete_Data.csv")

## Notes

The variables have substantially different numerical scales, so feature standardisation is applied before neural-network training.

The model should not be relied upon for predictions far outside the range represented by the training data. Any computationally identified concrete mix should be experimentally validated before practical use.
