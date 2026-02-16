# Concrete Compressive Strength Prediction

A machine learning project exploring neural network-based surrogate modeling for predicting concrete compressive strength based on mix composition and age.

## Project Overview

This project demonstrates the application of feedforward neural networks to model the complex, nonlinear relationships between concrete mix components and compressive strength. The goal was to build a predictive model that could optimize concrete compositions for maximum strength while maintaining practical engineering constraints.

## What I Learned

Through this project, I developed skills in:

- **Neural Network Architecture**: Designing and tuning multilayer perceptrons for regression tasks
- **Hyperparameter Optimization**: Systematic exploration of activation functions, optimizers, learning rates, and regularization
- **Constrained Optimization**: Using differential evolution algorithms with practical engineering constraints
- **Data-Driven Materials Science**: Bridging machine learning with domain knowledge in concrete engineering
- **Model Validation**: Implementing proper train/test splits, residual analysis, and overfitting detection

## Technical Stack

- **Python 3.x**
- **scikit-learn**: MLPRegressor, StandardScaler, model evaluation
- **pandas & numpy**: Data manipulation and numerical computing
- **matplotlib**: Visualization of results and model performance
- **scipy**: Optimization algorithms (differential_evolution)

## Dataset

The dataset contains 1,030 observations of concrete compressive strength measurements with 8 input features:

- Cement (kg/m³)
- Blast Furnace Slag (kg/m³)
- Fly Ash (kg/m³)
- Water (kg/m³)
- Superplasticizer (kg/m³)
- Coarse Aggregate (kg/m³)
- Fine Aggregate (kg/m³)
- Age (days)

**Target Variable**: Concrete Compressive Strength (MPa)

**Data Source**: Prof. I-Cheng Yeh, Chung-Hua University  
**Citation**: Yeh, I-Cheng (1998). "Modeling of strength of high performance concrete using artificial neural networks," *Cement and Concrete Research*, Vol. 28, No. 12, pp. 1797-1808.

## Key Results

### Model Performance

The optimized neural network achieved:
- **MAE**: 3.45 MPa
- **RMSE**: 5.06 MPa
- **R² Score**: 0.90

These results demonstrate strong predictive accuracy with good generalization to unseen data.

### Optimal Concrete Mix

Using constrained optimization, the model identified an optimal composition yielding **90.9 MPa** compressive strength:

| Component | Amount |
|-----------|--------|
| Cement | 227.2 kg/m³ |
| Blast Furnace Slag | 236.0 kg/m³ |
| Fly Ash | 5.7 kg/m³ |
| Water | 156.1 kg/m³ |
| Superplasticizer | 9.7 kg/m³ |
| Coarse Aggregate | 1103.6 kg/m³ |
| Fine Aggregate | 831.3 kg/m³ |
| Curing Age | 99 days |

**Mix Parameters**:
- Water-to-binder ratio: 0.333
- Total binder content: 468.3 kg/m³
- Fine aggregate ratio: 0.430

## Project Structure

```
concrete-strength-prediction/
│
├── data/
│   └── Concrete_Data.csv          # Dataset
│
├── notebooks/
│   └── concrete_strength_model.ipynb   # Main analysis notebook
│
├── results/
│   └── (generated plots and outputs)
│
├── docs/
│   └── ANALYSIS.md                # Detailed analysis documentation
│
├── requirements.txt               # Python dependencies
└── README.md                      # This file
```

## Getting Started

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/concrete-strength-prediction.git
cd concrete-strength-prediction
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook notebooks/concrete_strength_model.ipynb
```

## Methodology

### 1. Model Selection
After comparing linear regression with neural networks on complex nonlinear data, I selected a feedforward neural network (MLPRegressor) due to its ability to capture the complex interactions between concrete components.

### 2. Initial Model Architecture
- **Layers**: [200, 150] neurons
- **Activation**: Logistic sigmoid
- **Optimizer**: SGD with momentum
- **Regularization**: L2 (alpha=0.1)

### 3. Optimization Strategy
Through systematic hyperparameter tuning, I developed an improved model:
- **Layers**: [96, 64, 32] neurons (pyramidal structure)
- **Activation**: ReLU
- **Optimizer**: Adam
- **Batch size**: 16
- **Early stopping**: Enabled with validation split

### 4. Mix Optimization
Used differential evolution algorithm with constraints:
- Total binder: 300-500 kg/m³
- Water-to-binder ratio: 0.32-0.55
- Fine aggregate ratio: 0.35-0.45
- Search space bounded by 5th-95th percentiles of training data

## Key Insights

1. **Component Interactions**: The relationship between cement and water content is strongly nonlinear, with optimal strength achieved at high cement and low water content.

2. **Supplementary Materials**: Blast furnace slag contributes significantly to long-term strength development, supporting the use of supplementary cementitious materials.

3. **Curing Time**: The model identified ~100 days as optimal curing age, aligning with literature showing continued strength gain beyond the standard 28-day mark.

4. **Model Generalization**: Small gap between training (R²=0.98) and test (R²=0.90) performance indicates good generalization without overfitting.

## Future Improvements

- Implement ensemble methods (Random Forest, Gradient Boosting)
- Add cross-validation for more robust hyperparameter selection
- Explore feature engineering (ratios, interactions)
- Develop interactive visualization dashboard
- Extend to multi-objective optimization (strength + cost + environmental impact)

## References

### Dataset
- Yeh, I-Cheng (1998). "Modeling of strength of high performance concrete using artificial neural networks," *Cement and Concrete Research*, Vol. 28, No. 12, pp. 1797-1808.

### Key Literature
- Zhe et al. (2022). "Endowing Strength to Calcium Silicate Hydrate (C-S-H) Powder by Cold-Fusion"
- Dastgerdi et al. (2019). "Fracture properties and brittleness of self-compacting concrete"
- Ramachandran et al. (2003). *Concrete admixtures handbook*
- Neville, A. M. (1995). *Properties of Concrete* (4th ed.)

## License

This project is available under the MIT License. The dataset is used with attribution to Prof. I-Cheng Yeh as specified in the original publication.

## Acknowledgments

Dataset provided by Prof. I-Cheng Yeh, Department of Information Management, Chung-Hua University, Taiwan.
