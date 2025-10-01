# AI Fake News Detector

A machine learning-based system that classifies news articles as **FAKE** or **REAL** using natural language processing and supervised learning techniques.

## Overview

This project implements a binary classification model to detect fake news articles. It uses TF-IDF (Term Frequency-Inverse Document Frequency) vectorization for feature extraction and a Passive Aggressive Classifier for training and prediction.

## Features

- **Text Classification**: Automatically classifies news articles as fake or real
- **TF-IDF Vectorization**: Converts text data into numerical features for machine learning
- **Passive Aggressive Classifier**: Robust algorithm for online learning and text classification
- **Performance Metrics**: Provides accuracy scores and confusion matrix for model evaluation
- **Large Dataset Support**: Handles substantial news datasets for training

## Dataset

The project uses a CSV dataset (`news.csv`) containing:
- **title**: News article headlines
- **text**: Full article content
- **label**: Classification labels (FAKE or REAL)

## Requirements

### Python Dependencies

```bash
pip install numpy pandas scikit-learn
```

Or install all dependencies at once:

```bash
pip install -r requirements.txt
```

### Required Libraries

- `numpy`: Numerical computing
- `pandas`: Data manipulation and analysis
- `scikit-learn`: Machine learning algorithms and tools
  - `TfidfVectorizer`: Text feature extraction
  - `PassiveAggressiveClassifier`: Classification algorithm
  - `train_test_split`: Data splitting utilities
  - `accuracy_score`, `confusion_matrix`: Evaluation metrics

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/RadmehrVafadar/AI-fake-news-detector.git
   cd AI-fake-news-detector
   ```

2. **Install dependencies**:
   ```bash
   pip install numpy pandas scikit-learn
   ```

3. **Ensure the dataset is in place**:
   - Make sure `news.csv` is in the project root directory

## Usage

### Running the Detector

Execute the main script:

```bash
python run.py
```

### What the Script Does

1. **Data Loading**: Reads the news dataset from `news.csv`
2. **Data Preprocessing**: Extracts text content and labels
3. **Train-Test Split**: Splits data into 80% training and 20% testing sets
4. **Feature Extraction**: 
   - Uses TF-IDF vectorization with English stop words removal
   - Sets maximum document frequency to 70% to filter common terms
5. **Model Training**: Trains a Passive Aggressive Classifier
6. **Prediction & Evaluation**: 
   - Makes predictions on test set
   - Calculates accuracy score
   - Generates confusion matrix

### Expected Output

```
Accuracy: XX.XX%
[[true_negatives false_positives]
 [false_negatives true_positives]]
```

## Model Details

### Algorithm: Passive Aggressive Classifier

- **Type**: Online learning algorithm
- **Iterations**: 50 maximum iterations
- **Advantages**: 
  - Effective for large-scale text classification
  - Robust to outliers
  - Good performance on sparse data

### Feature Extraction: TF-IDF Vectorization

- **Stop Words**: English stop words removed
- **Max Document Frequency**: 0.7 (ignores terms in >70% of documents)
- **Purpose**: Converts text to numerical features while reducing noise

## Project Structure

```
AI-fake-news-detector/
├── run.py          # Main script for training and evaluation
├── news.csv        # Dataset with news articles and labels
└── README.md       # Project documentation
```

## Performance

The model's performance can be evaluated using:
- **Accuracy Score**: Overall correctness of predictions
- **Confusion Matrix**: Detailed breakdown of true/false positives and negatives

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## Future Enhancements

- [ ] Implement additional classification algorithms (SVM, Random Forest)
- [ ] Add cross-validation for better model evaluation
- [ ] Include feature importance analysis
- [ ] Create a web interface for real-time news checking
- [ ] Add data preprocessing pipeline for cleaning text
- [ ] Implement ensemble methods for improved accuracy

## License

This project is available for educational and research purposes.

## Acknowledgments

- Dataset providers for the news classification data
- Scikit-learn community for machine learning tools
- DataFlair for educational resources and guidance

---

**Note**: This project is designed for educational purposes to demonstrate machine learning applications in text classification and fake news detection. 
