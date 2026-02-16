# Usage Guide

## Quick Start

### 1. Environment Setup

First, create a virtual environment (recommended):

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 2. Running the Analysis

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Navigate to `notebooks/concrete_strength_model.ipynb` and run the cells sequentially.

## Notebook Structure

The main notebook is organized into the following sections:

### 1. Data Loading and Exploration
- Load the concrete strength dataset
- Examine statistical properties
- Visualize component distributions

### 2. Model Comparison
- Compare linear regression vs. neural network
- Demonstrate why neural networks are necessary for this problem

### 3. Baseline Model
- Train initial neural network with conservative hyperparameters
- Evaluate performance on test set
- Visualize predictions vs. actual values

### 4. Model Optimization
- Systematic hyperparameter tuning
- Train improved model with optimized configuration
- Compare baseline vs. optimized performance

### 5. Model Validation
- Check for overfitting/underfitting
- Residual analysis
- Training curve visualization

### 6. Mix Optimization
- Define engineering constraints
- Use differential evolution to find optimal composition
- Analyze optimal mix parameters

### 7. Component Interaction Analysis
- Explore cement-water relationships
- Generate 3D visualizations
- Compare scenarios with mean vs. optimal component values

## Customization

### Changing Model Architecture

To experiment with different architectures, modify the `hidden_layer_sizes` parameter:

```python
model = MLPRegressor(
    hidden_layer_sizes=(128, 64, 32),  # Your custom architecture
    # ... other parameters
)
```

### Adjusting Optimization Constraints

Modify the bounds and penalty functions in the optimization section:

```python
bounds = [
    (cement_min, cement_max),
    (slag_min, slag_max),
    # ... adjust as needed
]
```

### Adding New Visualizations

The notebook uses matplotlib for visualization. Add new plots:

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 6))
plt.scatter(predictions, actuals)
plt.xlabel('Your X Label')
plt.ylabel('Your Y Label')
plt.title('Your Title')
plt.show()
```

## Understanding the Results

### Model Performance Metrics

- **MAE (Mean Absolute Error)**: Average prediction error in MPa - lower is better
- **RMSE (Root Mean Squared Error)**: Penalizes large errors more - lower is better
- **R² Score**: Proportion of variance explained - closer to 1.0 is better

### Interpreting Predictions

The model outputs predicted compressive strength in MPa. Typical concrete strengths:

- **Normal strength**: 20-40 MPa
- **High strength**: 40-60 MPa
- **Very high strength**: >60 MPa

### Optimal Mix Interpretation

The optimized mix should be viewed as:
- A starting point for experimental validation
- Guidance on component proportions and ratios
- Demonstration of optimization methodology

**Important**: Always validate computationally optimized mixes through physical testing before use in construction.

## Troubleshooting

### Common Issues

**1. Notebook won't run**
- Ensure all dependencies are installed: `pip install -r requirements.txt`
- Check Python version (3.7+ required)

**2. Data not found**
- Verify `Concrete_Data.csv` is in the `data/` directory
- Check file path in notebook matches your directory structure

**3. Model training is slow**
- Reduce `max_iter` parameter
- Use smaller `hidden_layer_sizes`
- Consider using GPU acceleration (requires additional setup)

**4. Poor model performance**
- Try different hyperparameters
- Ensure data is properly standardized
- Check for data leakage between train/test sets

## Next Steps

After running the basic analysis, consider:

1. **Experiment with hyperparameters**: Try different combinations to see their effects
2. **Add cross-validation**: Implement k-fold CV for more robust evaluation
3. **Try other models**: Compare with Random Forest, Gradient Boosting, etc.
4. **Feature engineering**: Create ratio features (W/C, W/B, etc.)
5. **Multi-objective optimization**: Optimize for strength + cost + environmental impact

## Questions or Issues?

If you encounter problems or have questions about the methodology, please:
1. Check the detailed ANALYSIS.md in the `docs/` folder
2. Review the references listed in README.md
3. Open an issue on the GitHub repository

Happy modeling!
