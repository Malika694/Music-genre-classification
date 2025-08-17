# 🎵 Music Genre Classification

This project focuses on building a machine learning model to classify music tracks into different genres using the **GTZAN Dataset**. The dataset contains audio tracks categorized into 10 genres such as blues, classical, country, disco, hiphop, jazz, metal, pop, reggae, and rock.

## 📂 Dataset

We use the [GTZAN Dataset - Music Genre Classification](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification) from Kaggle.

* **10 Genres**: Blues, Classical, Country, Disco, Hiphop, Jazz, Metal, Pop, Reggae, Rock
* **1000 audio tracks** (30 sec each, WAV format)
* **Feature files**: Includes pre-computed MFCCs and spectrograms

---

## 🚀 Project Workflow

1. **Data Preprocessing**

   * Extracted features such as MFCCs, Chroma, Mel Spectrograms, etc.
   * Normalized and prepared data for training.

2. **Exploratory Data Analysis (EDA)**

   * Visualized feature distributions across genres.
   * Explored correlations between audio features and genres.

3. **Modeling**

   * Implemented multiple ML/DL models (e.g., CNN, RNN, MLP, or traditional ML).
   * Evaluated performance using accuracy, precision, recall, and F1-score.

4. **Evaluation & Results**

   * Compared models to determine the best-performing architecture.
   * Achieved strong accuracy in predicting music genres.

---

## 🛠️ Tech Stack

* **Python**
* **Jupyter Notebook**
* **Libraries**:

  * `numpy`, `pandas`, `matplotlib`, `seaborn`
  * `librosa` (audio processing)
  * `scikit-learn` (ML models & evaluation)
  * `tensorflow` / `keras` (deep learning)

---

## 📊 Results

* Built models that effectively classify songs into genres.
* Deep learning (CNN/RNN) generally outperformed traditional ML approaches.
* Visualized training/validation accuracy and loss curves.

---

## 📦 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/music-genre-classification.git
   cd music-genre-classification
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Download the dataset from Kaggle:
   [GTZAN Dataset - Kaggle](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification)

4. Place the dataset in the project folder structure:

   ```
   ├── data
   │   ├── genres_original
   │   ├── features_30_sec.csv
   │   └── features_3_sec.csv
   ├── Task_6_Music_Genre_Classification.ipynb
   ```

5. Run the notebook:

   ```bash
   jupyter notebook Task_6_Music_Genre_Classification.ipynb
   ```

---

## 🔮 Future Improvements

* Experiment with transfer learning using pre-trained audio models (e.g., VGGish, YAMNet).
* Use spectrogram images with CNNs for better feature extraction.
* Deploy the model as a web app using **Streamlit** or **Flask**.

---

## ✨ Acknowledgements

* [GTZAN Dataset on Kaggle](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification)
* Librosa library for audio processing
* TensorFlow/Keras for deep learning models


