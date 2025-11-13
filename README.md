## CSIRO-Image2Biomass_Prediction
The model performance is evaluated using a globally weighted coefficient of determination (R²) computed over all (image, target) pairs together.
Each row is weighted according to its target type using the following weights:

Dry_Green_g: 0.1

Dry_Dead_g: 0.1

Dry_Clover_g: 0.1

GDM_g: 0.2

Dry_Total_g: 0.5

This means that instead of calculating R² separately for each target and then averaging, a single weighted R² is computed using all rows combined, with the above per-row weights applied.

## 📌 R² Calculation (Weighted)

The weighted coefficient of determination \( R_w^2 \) is calculated as:

$$
R_w^2 = 1 - \frac{\sum_j w_j (y_j - \hat{y}_j)^2}{\sum_j w_j (y_j - \bar{y}_w)^2}
$$

where

$$
\bar{y}_w = \frac{\sum_j w_j y_j}{\sum_j w_j}
$$

---

### **🔹 Residual Sum of Squares — \( SS_{\text{res}} \)**  
Measures the total error of the model predictions:

$$
SS_{\text{res}} = \sum_j w_j (y_j - \hat{y}_j)^2
$$

---

### **🔹 Total Sum of Squares — \( SS_{\text{tot}} \)**  
Measures the total weighted variance in the data:

$$
SS_{\text{tot}} = \sum_j w_j (y_j - \bar{y}_w)^2
$$

---

### **📘 Terms**
- \( y\_j \): ground-truth value for data point \( j \)  
- \( hat\{y\}\_j \): model prediction for data point \( j \)  
- \( w\_j \): per-row weight based on target type  
- \( bar\{y\}\_w \): global weighted mean of all ground-truth values  
