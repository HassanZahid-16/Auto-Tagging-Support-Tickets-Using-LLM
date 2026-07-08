# Auto Tagging Support Tickets Using Large Language Models (LLMs)

## Objective

The objective of this project is to automatically classify customer support tickets into relevant categories using Large Language Models (LLMs). The project compares Zero-Shot and Few-Shot Prompting techniques to evaluate their effectiveness in support ticket classification.

---

## Dataset

This project uses the **Customer Support Tickets Dataset**.

**Source:**
https://www.kaggle.com/datasets/suraj520/customer-support-ticket-dataset

The dataset file (`customer_support_tickets.csv`) is included in this repository under the `DataSet` folder.


## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Hugging Face Transformers
- Google FLAN-T5
- Scikit-learn

---

## Methodology

The project follows the steps below:

1. Load the Customer Support Tickets dataset.
2. Perform data preprocessing and remove missing values.
3. Explore ticket category distribution.
4. Visualize support ticket categories.
5. Load the FLAN-T5 Large Language Model.
6. Perform Zero-Shot Prompting.
7. Perform Few-Shot Prompting.
8. Generate predictions for support tickets.
9. Compare Zero-Shot and Few-Shot predictions.
10. Evaluate model performance using classification metrics.

---

## Prompting Techniques

### Zero-Shot Prompting

The model predicts the ticket category without any training examples.

### Few-Shot Prompting

The model is provided with a few labeled examples before predicting the ticket category.

---

## Evaluation Metrics

The following evaluation metrics are used:

- Accuracy Score
- Classification Report
- Confusion Matrix

---

## Visualizations

The project includes visualizations such as:

- Ticket Category Distribution
- Confusion Matrix
- Accuracy Comparison (Zero-Shot vs Few-Shot)

---

## Key Results

- Successfully classified customer support tickets using Large Language Models.
- Compared Zero-Shot and Few-Shot Prompting approaches.
- Evaluated the effectiveness of prompt engineering for automated ticket classification.
- Demonstrated how Few-Shot Prompting can improve prediction quality over Zero-Shot Prompting.
