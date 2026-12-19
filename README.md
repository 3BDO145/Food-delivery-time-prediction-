# Food Delivery Time Prediction

A regression project that predicts **food delivery time** in minutes from distance, traffic, weather, and preparation time. The final model is deployed as a live web app.

---

## 📸 App Preview

![UI Screenshot](assets/Screenshot2.png)

---

## 🎯 Objective

Predict delivery time accurately to help food delivery services optimize logistics and improve customer experience.

## 📂 Dataset

- Source: [Food Delivery Time Prediction](https://www.kaggle.com/datasets/denkuznetz/food-delivery-time-prediction) (Kaggle), 1,000 orders and 9 columns.
- Features used in the final model:
  - `Distance_km`
  - `Preparation_Time_min`
  - `Weather` (one-hot encoded)
  - `Traffic_Level` (one-hot encoded)
- Target: `Delivery_Time_min`

---

## 🔍 Data Preparation

- **Missing values** (30 per column in `Weather`, `Traffic_Level`, `Time_of_Day`, and `Courier_Experience_yrs`):
  - Filled categorical columns with the mode.
  - Filled `Courier_Experience_yrs` with the median.
- **Duplicates:** none found.
- **Outliers:** checked `Distance_km`, `Preparation_Time_min`, and `Courier_Experience_yrs` with the IQR method. No outliers were found, so no rows were removed.
- **Feature selection:** used Label Encoding only to inspect the correlation matrix, then dropped `Order_ID`, `Time_of_Day`, `Vehicle_Type`, and `Courier_Experience_yrs` based on their low correlation with the target.

  ![Correlation Matrix](assets/download.png)

- **Encoding:** applied One-Hot Encoding (`get_dummies`, `drop_first=True`) to `Weather` and `Traffic_Level` before modeling, to avoid implying an order between category values.

---

## 📊 Feature Insights

Based on the Linear Regression coefficients:

- `Distance_km` has a strong positive relationship with delivery time.
- Low traffic (`Traffic_Level_Low`) reduces the expected delivery time.
- Weather conditions such as `Snowy` and `Foggy` increase delays.

![Feature Importance](assets/download%20(4).png)

---

## 📈 Model Training & Evaluation

The data was split 80/20 into train and test sets (`random_state=42`). All results below are on the test set.

| Model | MAE | MSE | RMSE | R² | Adjusted R² |
|-------|-----|-----|------|----|-------------|
| **Linear Regression** | **6.0984** | **79.7831** | **8.9321** | **0.8220** | **0.8145** |
| Ridge Regression | 6.1055 | 80.0719 | 8.9483 | 0.8214 | 0.8139 |
| Lasso Regression | 6.2275 | 84.0258 | 9.1666 | 0.8125 | 0.8047 |

Linear Regression scored best on every metric, although the gap with Ridge is very small. I chose it for deployment because it is the simplest model and performs at least as well as the others.

### Actual vs Predicted

| Model | Plot |
|-------|------|
| Linear | ![Linear](assets/Screenshot1.png) |
| Ridge  | ![Ridge](assets/download(5).png) |
| Lasso  | ![Lasso](assets/download(6).png) |

### Delivery Time vs Distance

![Distance Relationship](assets/download(1).png)

---

## 🚀 Deployment

The model is deployed as a live app built with Streamlit and hosted on Hugging Face Spaces.

🔗 [Try the live app](https://huggingface.co/spaces/abdelrhman145/food_delivery_time_prediction)

---

## 🛠️ Tools Used

- Python
- Pandas, NumPy
- Seaborn, Matplotlib
- Scikit-learn
- Streamlit, Hugging Face Spaces

---

## 🔭 Possible Improvements

- Add cross-validation for a more reliable estimate.
- Compare tree-based models such as Random Forest and XGBoost.
- Test whether the dropped features (`Courier_Experience_yrs`, `Vehicle_Type`, `Time_of_Day`) improve the results.
