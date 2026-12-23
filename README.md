# Executive-Panopticon
Intelligent Exam Proctoring Using Machine Learning
# 🛡️ Executive Panopticon – Intelligent Exam Proctoring Using Machine Learning

## 📌 Project Overview

**Executive Panopticon** is an intelligent exam proctoring project that uses Machine Learning to analyze system activities and video telemetry data during online examinations.

The main objective of this project is to identify potentially suspicious activities by analyzing different behavioral indicators, including tab switching, eye gaze angle, and audio levels.

The project combines system event data and video telemetry data using timestamps to create a unified dataset. Machine Learning techniques are then applied to analyze the data and classify examination activities.

This project demonstrates how Machine Learning can support automated online examination monitoring and help identify unusual examination behavior.

---

## 🎯 Project Objectives

- To analyze system activities during online examinations.
- To monitor tab-switching behavior using system event data.
- To analyze eye gaze angle and audio levels using video telemetry data.
- To combine system events and video telemetry using timestamp-based alignment.
- To perform data cleaning and preprocessing.
- To create additional features using rolling statistical calculations.
- To train a Random Forest classification model.
- To evaluate model performance using different classification metrics.
- To identify important features contributing to the model's predictions.

---

## 🛠️ Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development and execution environment |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine Learning and model evaluation |
| Random Forest | Classification algorithm |
| CSV | Dataset storage format |

---

## 📂 Project Structure

```text
Executive-Panopticon/
│
├── Executive_Panopticon_Proctoring.ipynb
│
├── system_events (1) (1).csv
│
├── video_telemetry (1) (1).csv
│
└── README.md
```

### File Description

**1. Executive_Panopticon_Proctoring.ipynb**

The main Jupyter Notebook containing the complete project implementation, including:
- Data loading
- Data quality checks
- Timestamp identification
- Dataset merging
- Feature engineering
- Machine Learning model training
- Model evaluation
- Feature importance visualization

**2. system_events (1) (1).csv**

Contains system event information.

Dataset columns:

- `timestamp` – Records the time of the system event.
- `tab_switches` – Records tab-switching activity.
- `is_cheating` – Target label used for classification.

**3. video_telemetry (1) (1).csv**

Contains video telemetry information.

Dataset columns:

- `timestamp` – Records the time of the video telemetry observation.
- `eye_gaze_angle` – Records the eye gaze angle.
- `audio_db` – Records the audio level in decibels.

---

## ⚙️ Project Workflow

### 1. Data Collection and Loading

The project uses two CSV datasets:

- System Events Dataset
- Video Telemetry Dataset

Both datasets are loaded into Python using Pandas.

### 2. Data Quality Checking

The datasets are checked for:

- Missing values
- Duplicate records
- Dataset dimensions
- Column information

This helps understand the quality and structure of the available data.

### 3. Timestamp Identification

The project identifies timestamp columns in both datasets.

Timestamp values are converted into datetime format to support time-based data alignment.

### 4. Dataset Integration

The system events and video telemetry datasets are combined using timestamp-based nearest-neighbor alignment with Pandas `merge_asof()`.

This creates a unified dataset containing information from both sources.

### 5. Feature Engineering

Rolling statistical features are generated for numeric columns.

The project calculates:

- Rolling Mean
- Rolling Standard Deviation

These features help represent changes and variations in recorded activities over time.

### 6. Target Identification

The notebook identifies a suitable classification target column.

The `is_cheating` column from the system events dataset is used as the target label.

### 7. Data Preprocessing

The data is prepared for Machine Learning by:

- Selecting numerical features.
- Handling missing values.
- Removing columns with no usable values.
- Removing constant features.
- Separating input features and target labels.

### 8. Machine Learning Model Training

A **Random Forest Classifier** is used to train the classification model.

Model configuration:

- Number of estimators: 200
- Random state: 42
- Class weight: Balanced
- Train-test split: 80% training and 20% testing
- Missing value handling: Median imputation

The model learns patterns from the training data and predicts the target classes using the testing data.

### 9. Model Evaluation

The trained model is evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- Classification Report
- Confusion Matrix
- Average Precision
- Precision-Recall Curve

These evaluation methods help understand the classification performance of the model.

### 10. Feature Importance

The project calculates feature importance using the trained Random Forest model.

The top 15 important features are displayed using a horizontal bar chart.

This helps identify which numerical features contribute most to the model's predictions.

### 11. Save Processed Data

The processed dataset is exported into a CSV file named:

`panopticon_processed_data.csv`

---

## 🤖 Machine Learning Algorithm

### Random Forest Classifier

Random Forest is an ensemble Machine Learning algorithm that combines multiple decision trees to perform classification.

In this project, Random Forest is used to classify examination-related activities based on the available numerical features.

The model uses multiple decision trees to generate predictions and combines their outputs to determine the final classification.

The `class_weight='balanced'` setting is used to account for differences in class distribution.

---

## 📊 Model Evaluation Metrics

The project uses multiple evaluation techniques:

| Metric | Description |
|---|---|
| Accuracy | Measures the overall percentage of correct predictions. |
| Precision | Measures how many predicted positive cases are actually positive. |
| Recall | Measures how many actual positive cases are correctly identified. |
| Confusion Matrix | Displays correct and incorrect classification counts. |
| Average Precision | Summarizes performance across precision-recall thresholds. |
| Feature Importance | Identifies the most influential input features. |

Actual evaluation scores are generated when the notebook is executed.

---

## 💻 Installation and Execution

Follow these steps to run the project on your local system.

### Step 1: Install Python

Download and install Python from:

https://www.python.org/downloads/

### Step 2: Install Jupyter Notebook

Open Terminal or Command Prompt and execute:

```bash
pip install notebook
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn
```

### Step 4: Download the Project

Clone the GitHub repository:

```bash
git clone https://github.com/USERNAME/Executive-Panopticon.git
```

Replace `USERNAME` with your GitHub username.

### Step 5: Open the Project Folder

```bash
cd Executive-Panopticon
```

### Step 6: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 7: Run the Notebook

1. Open `Executive_Panopticon_Proctoring.ipynb`.
2. Ensure both CSV files are in the same folder as the notebook.
3. Run the notebook cells in sequence.
4. View the model evaluation results and visualizations.

**Note:** The notebook saves the processed dataset as `panopticon_processed_data.csv` after successful execution.

---

## 🚀 Expected Outputs

After successful execution, the notebook generates:

- Dataset information and quality checks.
- Merged system events and video telemetry data.
- Engineered numerical features.
- Random Forest classification predictions.
- Classification performance report.
- Confusion matrix visualization.
- Precision-recall curve for binary classification.
- Top 15 feature importance visualization.
- Processed dataset CSV file.

---

## 🔮 Future Improvements

The project can be enhanced further by introducing:

- Real-time examination monitoring.
- Live webcam-based eye gaze tracking.
- Advanced facial and head movement analysis.
- Real-time suspicious activity alerts.
- Integration of additional behavioral indicators.
- Comparison with other Machine Learning algorithms.
- A web-based dashboard for monitoring examination activities.
- Improved validation using independent examination datasets.

---

## ⚠️ Limitations

- The current implementation works with CSV datasets rather than live webcam or system monitoring.
- Classification performance depends on the quality and reliability of the available target labels.
- Timestamp-based alignment may introduce inaccuracies when observations are not recorded at matching times.
- The current model is a baseline implementation and requires further validation before real-world deployment.
- Model predictions should not be treated as definitive proof of cheating.

---

## 📚 Conclusion

Executive Panopticon demonstrates the application of Machine Learning in intelligent online examination monitoring.

By combining system event information and video telemetry data, the project creates a unified dataset for analyzing examination-related activities.

The Random Forest classification model is used to identify patterns in the available data and evaluate potentially suspicious behavior.

This project provides a foundation for developing more advanced and intelligent online examination proctoring systems.

---

## 👩‍💻 Project Information

**Project Name:** Executive Panopticon – Intelligent Exam Proctoring Using Machine Learning

**Domain:** Machine Learning / Artificial Intelligence

**Programming Language:** Python

**Development Environment:** Jupyter Notebook

**Algorithm:** Random Forest Classifier

**Repository:** [Add your GitHub repository link here]

---

⭐ If you find this project interesting, consider giving the repository a star!
