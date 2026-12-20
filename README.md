# Emergency Message Classifier (NLP & ML)

An NLP text classification model that identifies real disaster/emergency alerts from noisy social media messages to assist emergency response triage.

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib
- **Techniques:** Text Preprocessing, TF-IDF Vectorization, Logistic Regression, Multinomial Naive Bayes

## Results (7,613 Samples)
- **Model:** Logistic Regression (TF-IDF, n-grams 1–2, balanced class weights)
- **Accuracy:** 78.7%
- **F1-Score:** 0.82 (Not Emergency) | 0.75 (Emergency)

![Confusion Matrix](confusion_matrix.png)
