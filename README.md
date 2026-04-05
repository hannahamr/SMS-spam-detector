# SMS Spam Detection

A Machine Learning project that uses **Naive Bayes** to classify SMS messages as **Spam** or **Ham** (legitimate).

## Data
[SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)

## Project Workflow
- **Data Cleaning**: Handling missing values and removing duplicates.
- **Text Preprocessing**: Cleaning text and preparing it for analysis.
- **Vectorization**: Converting text into numerical data using `CountVectorizer`.
- **Model Training**: Implementing the `MultinomialNB` algorithm.
- **Evaluation**: Measuring performance using accuracy and classification reports.

## Results
- **Accuracy**:98.26%
- **Capability**: Successfully detects spam phrases like "Congratulations", "Free", and "Claim".

## Tools
- **Python**
- **Pandas**
- **Scikit-learn**
- **Jupyter Notebook**