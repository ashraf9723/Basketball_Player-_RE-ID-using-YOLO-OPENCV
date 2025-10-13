# Stock Market Trend Prediction

This project, developed for the Roadlyft Screening Round, implements a deep learning model to predict stock market trends from historical data. The primary goal is to classify the trend of the next 5 candles (data points) as **Uptrend**, **Downtrend**, or **Neutral**. he model is built using a Long Short-Term Memory (LSTM) network, a type of recurrent neural network well-suited for time-series data.

---

## How to Run the Code

1.  **Environment**: This project is designed to run in a cloud-based notebook environment like Google Colab or Kaggle.
2.  **Upload Dataset**: Upload the `large_32.csv` file to your notebook session's file storage.
    * In **Google Colab**, use the "Files" tab on the left sidebar.
    * In **Kaggle**, add the dataset via the "Input" tab on the right sidebar.
3.  **Update File Path (if needed)**: If using Kaggle, update the file path in the first code cell to match the location of the uploaded dataset (e.g., `/kaggle/input/your-dataset-name/large_32.csv`).
4.  **Execute Cells**: Run all the cells in the notebook sequentially from top to bottom. The code handles all steps, including data loading, preprocessing, label generation, model training, and evaluation.

---

## Model Architecture

The core of this project is a sequential LSTM model built with TensorFlow/Keras. LSTMs are chosen for their ability to learn long-term dependencies in sequential data, which is essential for financial time series.

The architecture is as follows:
* **Input Layer**: Accepts sequences of shape `(60, 27)`, representing 60 past time steps with 27 features each.
* **LSTM Layer 1**: 50 units, `return_sequences=True` to pass information to the next LSTM layer.
* **Dropout Layer**: 20% dropout rate for regularization to prevent overfitting.
* **LSTM Layer 2**: 50 units.
* **Dropout Layer**: 20% dropout rate.
* **Dense Layer**: A standard fully connected layer with 25 units and a `ReLU` activation function.
* **Output Layer**: A Dense layer with 3 units (one for each class) and a `softmax` activation function to output class probabilities.

The model is compiled using the `adam` optimizer and `categorical_crossentropy` as the loss function, which is standard for multi-class classification.

---

## Performance and Evaluation

The model achieves a high overall test accuracy of **94%**. However, a detailed look at the classification report reveals a critical performance issue stemming from severe class imbalance in the dataset.

### Classification Report

| Class | Precision | Recall | F1-Score | Support |
| :--- | :--- | :--- | :--- | :--- |
| **Downtrend** | 0.00 | 0.00 | 0.00 | 306 |
| **Uptrend** | 0.00 | 0.00 | 0.00 | 229 |
| **Neutral** | 0.94 | 1.00 | 0.97 | 8711 |
| **Accuracy**| | | **0.94** | **9246** |



### Analysis

* **Misleading Accuracy**: The high accuracy is deceptive. It is almost entirely driven by the model's excellent performance on the **"Neutral"** class, which constitutes the vast majority of the dataset.
* **Failure on Minority Classes**: The model completely fails to identify the **"Uptrend"** and **"Downtrend"** classes, with precision, recall, and F1-scores of zero. This indicates that the model has learned a trivial strategy: predict "Neutral" for nearly every input to minimize its loss function. This is a classic symptom of an untrained model dealing with imbalanced data.

---

## Challenges and Suggestions for Improvement

The primary challenge is the **severe class imbalance**. The model's poor performance on minority classes makes it unsuitable for practical use in its current state. The following improvements are recommended:

1.  **Address Class Imbalance**: This is the most critical step.
    * **Class Weighting**: Assign higher weights to the minority classes (Uptrend, Downtrend) during model training. This will penalize the model more for misclassifying these important instances.
    * **Resampling Techniques**: Implement data-level strategies like **SMOTE** (Synthetic Minority Over-sampling Technique) to generate synthetic examples of the minority classes or **Random Under-sampling** to reduce the number of majority class examples.
2.  **Hyperparameter Tuning**: Systematically tune model parameters such as the LSTM units, dropout rates, learning rate, and the input `window_size` to find a more optimal configuration.
3.  **Explore Alternative Architectures**: While LSTM is a strong choice, other architectures like Gated Recurrent Units (GRUs) or Transformer-based models with attention mechanisms could potentially capture the underlying patterns more effectively.

---

## Assumptions Made

* **Data Integrity**: The dataset `large_32.csv` was assumed to be clean with no significant missing values requiring imputation.
* **Feature Selection**: The non-numeric `KAMA COLOR` column was excluded. All other technical indicators were deemed relevant and used as input features.
* **Window Size**: A look-back window of 60 time steps was chosen as a reasonable default for providing historical context for predictions. This is a hyperparameter that could be optimized.
