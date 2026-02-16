# Concrete Compressive Strength Dataset

## Overview

This dataset contains measurements of concrete compressive strength as a function of its composition and age. The data was collected through laboratory testing and represents a wide range of concrete mix designs.

## Dataset Information

- **Instances**: 1,030 observations
- **Features**: 8 input variables, 1 output variable
- **Data Type**: Multivariate, quantitative
- **Missing Values**: None
- **Format**: CSV

## Variable Descriptions

| Variable | Type | Unit | Range | Description |
|----------|------|------|-------|-------------|
| Cement | Input | kg/m³ | 102-540 | Cement content per cubic meter |
| Blast Furnace Slag | Input | kg/m³ | 0-359 | Ground granulated blast furnace slag |
| Fly Ash | Input | kg/m³ | 0-200 | Pulverized fuel ash |
| Water | Input | kg/m³ | 121-247 | Water content per cubic meter |
| Superplasticizer | Input | kg/m³ | 0-32 | High-range water reducer admixture |
| Coarse Aggregate | Input | kg/m³ | 801-1145 | Crushed stone or gravel (>4.75mm) |
| Fine Aggregate | Input | kg/m³ | 594-993 | Sand (≤4.75mm) |
| Age | Input | days | 1-365 | Curing time before strength testing |
| **Compressive Strength** | **Output** | **MPa** | **2.3-82.6** | **Target variable** |

## Data Characteristics

### Component Roles

**Binder Materials:**
- **Cement**: Primary binder, produces calcium-silicate-hydrate (C-S-H)
- **Blast Furnace Slag**: Supplementary cementitious material (SCM), slow-reacting
- **Fly Ash**: SCM, improves long-term strength and durability

**Water:**
- Activates cement hydration
- Affects workability and final porosity
- Lower water content → higher strength (but requires admixtures)

**Chemical Admixture:**
- **Superplasticizer**: Improves flowability without adding water, enables lower W/C ratios

**Aggregates:**
- **Coarse**: Provides structural skeleton, affects fracture properties
- **Fine**: Fills voids, affects workability and finish

**Curing Time:**
- Strength develops over time as hydration continues
- Most rapid gains in first 28 days, but continues for months

### Distribution Summary

```
Component          Mean      Std Dev   Min      Max
─────────────────────────────────────────────────
Cement            281.17    104.51    102.00   540.00
Blast Furn. Slag   73.90     86.28      0.00   359.40
Fly Ash            54.19     64.00      0.00   200.10
Water             181.57     21.35    121.75   247.00
Superplasticizer    6.20      5.97      0.00    32.20
Coarse Aggregate  972.92     77.75    801.00  1145.00
Fine Aggregate    773.58     80.18    594.00   992.60
Age                45.66     63.17      1.00   365.00
─────────────────────────────────────────────────
Strength           35.82     16.71      2.33    82.60
```

## Data Quality

✓ **No missing values**  
✓ **Raw, unscaled data** (preprocessing required for ML)  
✓ **Real laboratory measurements**  
✓ **Wide range of mix designs** (good for training)  
✓ **Well-documented** provenance and collection methodology

## Usage Notes

### Preprocessing Required

Before training models:
1. **Standardization/Normalization**: Features have different scales
2. **Train-Test Split**: Maintain randomness and check for temporal bias
3. **Outlier Detection**: Although minimal outliers, check extremes

### Important Considerations

1. **Age Variable**: 
   - Can be treated as continuous or categorical (1-day, 7-day, 28-day, etc.)
   - Nonlinear relationship with strength

2. **Component Correlations**:
   - Some components may be correlated (e.g., slag and fly ash often substituted for cement)
   - Consider multicollinearity if using linear models

3. **Physical Constraints**:
   - Not all combinations are practically feasible
   - Water-to-binder ratio typically ranges 0.3-0.6 for structural concrete
   - Total binder content usually 300-500 kg/m³

4. **Extrapolation Risk**:
   - Models trained on this data shouldn't predict far outside observed ranges
   - New mixes should be validated experimentally

## Data Source and Citation

**Original Owner and Donor:**  
Prof. I-Cheng Yeh  
Department of Information Management  
Chung-Hua University, Taiwan

**Publication:**  
Yeh, I-Cheng (1998). "Modeling of strength of high performance concrete using artificial neural networks," *Cement and Concrete Research*, Vol. 28, No. 12, pp. 1797-1808.

**Dataset Donated:** August 3, 2007

**License:** Reuse is unlimited with retention of copyright notice and citation.

## Related Publications

1. Yeh, I-Cheng (1998). "Modeling Concrete Strength with Augment-Neuron Networks," *J. of Materials in Civil Engineering*, ASCE, Vol. 10, No. 4, pp. 263-268.

2. Yeh, I-Cheng (1999). "Design of High Performance Concrete Mixture Using Neural Networks," *J. of Computing in Civil Engineering*, ASCE, Vol. 13, No. 1, pp. 36-42.

3. Yeh, I-Cheng (2006). "Analysis of strength of concrete using design of experiments and neural networks," *Journal of Materials in Civil Engineering*, ASCE, Vol. 18, No. 4, pp. 597-604.

## File Format

**CSV Structure:**
```
Cement,Blast Furnace Slag,Fly Ash,Water,Superplasticizer,Coarse Aggregate,Fine Aggregate,Age,Concrete compressive strength
540.0,0.0,0.0,162.0,2.5,1040.0,676.0,28,79.99
540.0,0.0,0.0,162.0,2.5,1055.0,676.0,28,61.89
...
```

**No header row in original file** - you may need to add column names during loading.

## Loading the Data

### Python (pandas)
```python
import pandas as pd

columns = ['Cement', 'Blast_Furnace_Slag', 'Fly_Ash', 'Water', 
           'Superplasticizer', 'Coarse_Aggregate', 'Fine_Aggregate', 
           'Age', 'Compressive_Strength']

data = pd.read_csv('data/Concrete_Data.csv', names=columns)
```

### Python (NumPy)
```python
import numpy as np

data = np.loadtxt('data/Concrete_Data.csv', delimiter=',')
X = data[:, :-1]  # Features
y = data[:, -1]   # Target
```

## Questions?

For questions about the dataset, refer to the original publication or contact the repository maintainer.
