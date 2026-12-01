# Concrete Compressive Strength Prediction

A machine-learning project using neural-network regression to predict concrete compressive strength from mix composition and curing age, followed by constrained optimisation to identify high-strength candidate mixes.

---

## Project Overview

The project uses a dataset of 1,030 concrete samples with eight input variables describing mix composition and curing age.

A feedforward neural network was trained to model the nonlinear relationship between these inputs and measured compressive strength. The resulting surrogate model was then combined with constrained optimisation to search for high-strength concrete compositions within defined engineering bounds.

---

## Dataset

The dataset contains 1,030 observations with the following input features:

- Cement (kg/m³)
- Blast furnace slag (kg/m³)
- Fly ash (kg/m³)
- Water (kg/m³)
- Superplasticizer (kg/m³)
- Coarse aggregate (kg/m³)
- Fine aggregate (kg/m³)
- Age (days)

**Target variable:** Concrete compressive strength (MPa)

**Source:** I-Cheng Yeh, Chung-Hua University

Yeh, I.-C. (1998). *Modeling of strength of high-performance concrete using artificial neural networks*. Cement and Concrete Research, 28(12), 1797–1808.

---

## Methodology

### Pipeline at a glance

```mermaid
flowchart LR
    A["1,030 samples<br/>8 inputs"] --> B["Standardise and<br/>train/test split"]
    B --> C["Neural-network regressor<br/>96-64-32, early stopping"]
    C --> D["Evaluate: MAE, RMSE, R2<br/>and residuals"]
    D --> E["Use as surrogate model"]
    E --> F["Constrained optimisation<br/>(differential evolution)"]
    F --> G["Candidate high-strength mix<br/>(model-predicted)"]
```

### 1. Data Preparation

The input variables were separated from the compressive-strength target and standardised before model training.

The dataset was divided into training and test sets so model performance could be evaluated on unseen data.

### 2. Neural-Network Regression

The final model used scikit-learn's `MLPRegressor` with:

- Hidden layers: 96, 64 and 32 neurons
- Activation: ReLU
- Optimiser: Adam
- Batch size: 16
- Early stopping
- L2 regularisation

The architecture was selected after exploring different network configurations and training parameters.

### 3. Model Evaluation

Performance was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² score
- Train/test comparison
- Residual analysis

### 4. Constrained Mix Optimisation

The trained neural network was used as a surrogate model inside a differential-evolution optimisation algorithm.

The search was constrained using practical mix-design limits, including:

- Total binder: 300–500 kg/m³
- Water-to-binder ratio: 0.32–0.55
- Fine aggregate ratio: 0.35–0.45
- Individual variables bounded within the 5th–95th percentile range of the training data

---

## Results

### Predictive Performance

The final model achieved:

| Metric | Result |
|---|---:|
| MAE | 3.45 MPa |
| RMSE | 5.06 MPa |
| Test R² | 0.90 |
| Training R² | 0.98 |

The model captured most of the variation in compressive strength while maintaining reasonable performance on unseen test data.

### Candidate High-Strength Mix

The constrained optimisation identified a candidate mix with a predicted compressive strength of approximately **90.9 MPa**.

| Component | Amount |
|---|---:|
| Cement | 227.2 kg/m³ |
| Blast furnace slag | 236.0 kg/m³ |
| Fly ash | 5.7 kg/m³ |
| Water | 156.1 kg/m³ |
| Superplasticizer | 9.7 kg/m³ |
| Coarse aggregate | 1103.6 kg/m³ |
| Fine aggregate | 831.3 kg/m³ |
| Curing age | 99 days |

Additional mix parameters:

- Water-to-binder ratio: 0.333
- Total binder content: 468.3 kg/m³
- Fine aggregate ratio: 0.430

This result should be interpreted as a model-predicted candidate within the optimisation constraints rather than an experimentally validated optimum.

---

### Figures

**Predicted against measured strength on unseen test data.** Points close to the dashed line are accurate predictions.

![Predicted against actual strength](images/plot_05.png)

**Prediction errors.** Residuals are centred on zero, with a small number of larger misses in either direction.

![Residual distribution](images/plot_07.png)

**Training loss.** The loss falls steeply and then flattens, and early stopping ends training.

![Training loss curve](images/plot_06.png)

**Strength response surface.** Predicted strength against cement and water content, with the other components held at their mean values (left) and at the optimised mix (right).

![Strength response surfaces](images/plot_08.png)

---

## Technologies

- Python
- pandas
- NumPy
- scikit-learn
- SciPy
- Matplotlib
- Jupyter Notebook

---

## Project Structure

    concrete-strength-prediction/
    ├── data/
    │   ├── Concrete_Data.csv
    │   └── README.md
    ├── notebooks/
    │   └── concrete_strength_model.ipynb
    ├── docs/
    │   ├── ANALYSIS.md
    │   └── USAGE.md
    ├── requirements.txt
    └── README.md

---

## Running the Project

Clone the repository:

    git clone https://github.com/DadoCode/concrete-strength-prediction.git
    cd concrete-strength-prediction

Install the dependencies:

    pip install -r requirements.txt

Launch the notebook:

    jupyter notebook notebooks/concrete_strength_model.ipynb

---

## Key Skills Demonstrated

- Regression modelling
- Neural-network design and tuning
- Model validation
- Feature scaling and preprocessing
- Constrained optimisation
- Numerical analysis
- Engineering interpretation of machine-learning results

---

## Limitations and Future Work

The optimisation is based on predictions from the trained surrogate model rather than experimental validation.

Potential extensions include:

- Comparing the neural network with Random Forest and Gradient Boosting models
- Adding cross-validation for more robust model selection
- Engineering additional mix-ratio features
- Extending the optimisation to include cost and environmental impact
- Experimentally validating predicted high-strength mixes

---

## Reference

Yeh, I.-C. (1998). *Modeling of strength of high-performance concrete using artificial neural networks*. Cement and Concrete Research, 28(12), 1797–1808.
