# Sentiment Analysis using Machine Learning

This project implements a Sentiment Analysis system to classify movie reviews
as Positive or Negative using Machine Learning techniques.

## Dataset
- IMDB Movie Reviews Dataset (50,000 reviews)
- Balanced dataset with 25,000 positive and 25,000 negative reviews

## Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression
- Matplotlib

## Project Workflow
1. Data loading and preprocessing
2. Text cleaning and normalization
3. Feature extraction using TF-IDF
4. Model training using Logistic Regression
5. Model evaluation (Accuracy, Precision, Recall, F1-score)
6. Custom sentence prediction

## Results
- Achieved approximately **88% accuracy** on test data
- Model performs well on both positive and negative classes

## How to Use
- Open the notebook in the `code/` folder to view the complete implementation
- Trained model and vectorizer are saved for reuse
- Use the custom prediction function to test new sentences

## Sample Prediction
Input: "The movie was amazing and I loved it"
Output: Positive
