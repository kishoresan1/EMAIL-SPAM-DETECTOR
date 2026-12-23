# Email Spam Detector

A machine learning web application that classifies emails and text messages as **Spam** or **Not Spam (Ham)**. It uses **CountVectorizer** for text feature extraction and **Logistic Regression** for binary classification, wrapped in an interactive **Gradio** web interface for real-time predictions.

---

## Features

- **Data Processing:** Loads, cleans, and prepares email/message datasets using `pandas` and `numpy`.
- **Feature Extraction:** Converts raw email text into numerical token-count vectors with `CountVectorizer`.
- **Machine Learning Classification:** Splits data via `train_test_split`, trains a `LogisticRegression` model, and evaluates performance using `accuracy_score`.
- **Real-Time Prediction UI:** Interactive browser interface powered by **Gradio** so users can paste any email text and get an instant classification.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Data Handling** | `pandas`, `numpy` |
| **Machine Learning** | `scikit-learn` (`train_test_split`, `CountVectorizer`, `LogisticRegression`, `accuracy_score`) |
| **Web Interface** | `gradio` |

---

## Installation

Install the required dependencies:

```bash
pip install pandas numpy scikit-learn gradio
