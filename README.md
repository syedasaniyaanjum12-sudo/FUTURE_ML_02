# 🎫 Support Ticket Classification & Prioritization Using Machine Learning

## 📌 Project Overview

Customer support teams receive thousands of support tickets daily. Manually reviewing and categorizing these tickets can be time-consuming and inefficient.

This project aims to automate customer support ticket classification using **Machine Learning and Natural Language Processing (NLP)**.

The system analyzes the textual content of customer support tickets, predicts the appropriate support category, and assigns a priority level using rule-based logic.

By automating ticket classification and prioritization, this solution helps support teams improve efficiency, organize incoming requests, and identify tickets that require faster attention.

## 🎯 Project Objectives

- Automate customer support ticket classification.
- Apply NLP techniques to process textual data.
- Classify tickets into 8 different support categories.
- Implement rule-based ticket prioritization.
- Reduce manual ticket categorization efforts.
- Improve customer support workflow efficiency.

## 📂 Dataset Description

**Dataset Name:** `all_tickets_processed_improved_v3(in).csv`

| Attribute | Description |
|---|---|
| Total Records | 47,837 |
| Text Column | `Document` |
| Target Column | `Topic_group` |
| Number of Categories | 8 |
| Data Type | Textual Data |

The `Document` column contains customer support ticket descriptions, while `Topic_group` represents the corresponding ticket category.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| NLTK | Text preprocessing |
| Scikit-learn | Machine Learning |
| TF-IDF | Text feature extraction |
| LinearSVC | Text classification |
| Joblib | Model serialization |

## ⚙️ Project Workflow

The project follows these major steps:

### 1. Data Collection
- Load the customer support ticket dataset using Pandas.
- Understand the dataset structure and available features.

### 2. Data Preprocessing
- Handle missing values.
- Remove unnecessary characters and noise.
- Clean and normalize textual data.
- Prepare text for NLP processing.

### 3. Exploratory Data Analysis (EDA)
- Analyze ticket category distribution.
- Identify the most frequent support categories.
- Visualize ticket patterns and class distribution.
- Understand the characteristics of the dataset.

### 4. Feature Extraction
- Apply TF-IDF (Term Frequency-Inverse Document Frequency).
- Convert textual information into numerical feature vectors.
- Prepare the data for machine learning.

### 5. Model Training
- Split the dataset into training and testing sets.
- Train a Linear Support Vector Classifier (LinearSVC).
- Learn patterns from ticket descriptions and their categories.

### 6. Model Evaluation
Evaluate model performance using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 7. Ticket Prioritization
Implement rule-based logic to assign priority levels based on predefined keywords and conditions.

### 8. Prediction
- Accept new customer support ticket descriptions.
- Predict the ticket category.
- Assign a priority level.
- Display the classification results.

## 🤖 Machine Learning Model

This project uses a **TF-IDF Vectorizer combined with Linear Support Vector Classification (LinearSVC)**.

### TF-IDF Vectorizer

TF-IDF converts textual data into numerical representations by calculating the importance of words within documents.

It helps the model identify meaningful words and patterns in customer support tickets.

### LinearSVC

LinearSVC is a supervised machine learning algorithm based on Support Vector Machines.

It is used to classify incoming support tickets into one of the eight predefined categories.

**Model Pipeline:**

Customer Ticket → Text Preprocessing → TF-IDF Vectorization → LinearSVC → Predicted Category

## 🚦 Ticket Prioritization System

In addition to ticket classification, this project implements a rule-based prioritization system.

Tickets are assigned one of three priority levels:

| Priority | Description |
|---|---|
| 🔴 High | Urgent issues requiring immediate attention |
| 🟡 Medium | Issues requiring attention within a reasonable timeframe |
| 🟢 Low | General queries and non-urgent requests |

**Important:** The original dataset does not contain priority labels. Therefore, priority assignment is implemented separately using predefined rules based on ticket content.

The priority system is rule-based and does not represent a machine learning prediction.

## 📊 Model Evaluation

The classification model will be evaluated using the following performance metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall prediction correctness |
| Precision | Measures how many predicted categories are correct |
| Recall | Measures how many actual category instances are identified |
| F1-score | Balances precision and recall |
| Confusion Matrix | Identifies correct and incorrect classifications |

*Actual evaluation results will be updated after model training and testing.*


## ⭐ Acknowledgements

Thanks to the open-source Python and Machine Learning communities for providing the tools and libraries used in this project.

If you find this project useful or interesting, consider giving this repository a ⭐.
