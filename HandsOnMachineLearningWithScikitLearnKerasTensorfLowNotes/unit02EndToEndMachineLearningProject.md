# Chapter 02 – End-to-End Machine Learning Project

## 1. Machine Learning Project Lifecycle

1. Look at the big picture.
2. Get the data.
3. Discover and visualize the data.
4. Prepare the data.
5. Select and train a model.
6. Fine-tune the model.
7. Present the solution.
8. Launch, monitor, and maintain the system.

## 2. Working with Real Data

Learning Machine Learning with real-world datasets is more beneficial than using artificial datasets.

### Dataset Sources

- UC Irvine Machine Learning Repository
- Kaggle
- AWS Open Data
- Data Portals
- OpenDataMonitor
- Wikipedia
- Quandl

### California Housing Dataset

The dataset is based on the 1990 California census.

**Objective:** Predict the median housing price of a district using its features.

**Features:**

- Longitude
- Latitude
- Population
- Median income
- Housing-related metrics

## 3. Look at the Big Picture

Before building a Machine Learning model, understand the business objective.

### Frame the Problem

- What is the business objective?
- How will the model be used?
- What is the existing solution?
- How should model performance be measured?
- What type of Machine Learning problem is it?

### Problem Classification

| Concept | Type |
|---|---|
| Learning | Supervised Learning |
| Task | Regression |
| Input | Multiple features |
| Output | Single value |
| Regression type | Multiple Univariate Regression |
| Training approach | Batch Learning |

### Existing Solution

Housing prices are manually estimated by experts using complex rules.

**Problems:**

- Costly
- Time-consuming
- Inaccurate estimates

## 4. Data Pipelines

A data pipeline is a sequence of data-processing components that transform input data into useful outputs.

```text
Raw Data
   ↓
Data Preparation
   ↓
Machine Learning Model
   ↓
Predictions
   ↓
Downstream System
```

### Advantages

- Modular architecture.
- Independent components.
- Fault tolerance.
- Easier maintenance.

### Disadvantages

- Component failures may go unnoticed.
- Stale data can reduce system performance.
- Requires proper monitoring.

## 5. Performance Measures

### Root Mean Square Error (RMSE)

Measures prediction error while penalizing larger errors more heavily.

$$
RMSE(X,h)=\sqrt{\frac{1}{m}\sum_{i=1}^{m}
\left(h(x^{(i)})-y^{(i)}\right)^2}
$$

Alternatively:

$$
RMSE=\sqrt{\frac{1}{m}\sum_{i=1}^{m}
(\hat{y}_i-y_i)^2}
$$

### Mean Absolute Error (MAE)

Measures the average absolute difference between predicted and actual values.

$$
MAE(X,h)=\frac{1}{m}\sum_{i=1}^{m}
\left|h(x^{(i)})-y^{(i)}\right|
$$

Alternatively:

$$
MAE=\frac{1}{m}\sum_{i=1}^{m}
|\hat{y}_i-y_i|
$$

### RMSE vs MAE

| RMSE | MAE |
|---|---|
| Uses squared errors | Uses absolute errors |
| More sensitive to outliers | Less sensitive to outliers |
| Penalizes large errors heavily | Penalizes errors linearly |
| Related to L2 norm | Related to L1 norm |

## 6. Mathematical Notations

| Symbol | Meaning |
|---|---|
| $m$ | Number of instances |
| $x^{(i)}$ | Feature vector of the ith instance |
| $y^{(i)}$ | Actual target value |
| $\hat{y}^{(i)}$ | Predicted value |
| $X$ | Feature matrix |
| $h$ | Hypothesis or prediction function |

### Prediction Function

$$
\hat{y}=h(x)
$$

For the ith instance:

$$
\hat{y}^{(i)}=h(x^{(i)})
$$

## 7. Vector Norms

| Norm | Description |
|---|---|
| $L_0$ | Number of non-zero elements |
| $L_1$ | Manhattan norm |
| $L_2$ | Euclidean norm |
| $L_\infty$ | Maximum absolute value |

### L0 Norm

Counts the number of non-zero elements.

### L1 Norm

$$
\|x\|_1=\sum_{i=1}^{n}|x_i|
$$

### L2 Norm

$$
\|x\|_2=\sqrt{\sum_{i=1}^{n}x_i^2}
$$

### L-Infinity Norm

$$
\|x\|_\infty=\max_i|x_i|
$$

Higher-order norms give greater importance to large absolute values.

## 8. Check the Assumptions

Always verify assumptions before developing a model.

For example, if the downstream system only requires housing price categories:

- Cheap
- Medium
- Expensive

Then classification may be more appropriate than regression.

## 9. Create the Workspace

### Create a Project Directory

```bash
export ML_PATH="$HOME/ml"
mkdir -p "$ML_PATH"
cd "$ML_PATH"
```

### Create an Isolated Environment

```bash
python3 -m venv my_env
source my_env/bin/activate
```

### Install Required Libraries

```bash
pip install jupyter numpy pandas matplotlib scipy scikit-learn
```

### Start Jupyter Notebook

```bash
jupyter notebook
```

## 10. Important Takeaways

- Understand the business objective before selecting an algorithm.
- Use real-world datasets whenever possible.
- Identify the correct Machine Learning problem type.
- Select an appropriate performance metric.
- Verify assumptions before implementation.
- Use isolated environments to avoid dependency conflicts.
- Monitor deployed systems continuously.

---

**Book:** Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow

**Chapter:** 02 – End-to-End Machine Learning Project

# Get the Data – Machine Learning

## 1. Download the Dataset
- Download and extract `housing.tgz` using `urllib`, `tarfile`, and `os`.
- Store the dataset in `datasets/housing/`.
- Automate data fetching for repeatability.

## 2. Load and Explore Data
- `pd.read_csv()` → Loads CSV into a DataFrame.
- `housing.head()` → Displays the first 5 rows.
- `housing.info()` → Shows data types, rows, and non-null counts.
- `housing.describe()` → Returns numerical statistics.
- `value_counts()` → Counts categorical values.
- `housing.hist(bins=50, figsize=(20,15))` → Visualizes numerical distributions.

## 3. Dataset Statistics
- **Rows:** 20,640
- **Attributes:** 10
- **Missing values:** 207 in `total_bedrooms`.
- **Categorical feature:** `ocean_proximity`.
- **Target:** `median_house_value`.

## 4. Statistical Measures
- **Mean:** Average value.
- **Std:** Measures data dispersion.
- **Min/Max:** Smallest and largest values.
- **25% (Q1):** First quartile.
- **50% (Q2):** Median.
- **75% (Q3):** Third quartile.

## 5. Key Observations
- Some features and target values are capped.
- Features have different scales → Feature scaling needed.
- Right-skewed distributions may require transformation.
- Missing values require handling.
- Create a test set before further exploration.
