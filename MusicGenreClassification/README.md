# Music Genre Classification using KNN

This project implements a **Music Genre Classification** system in Python from scratch. It utilizes **Mel-Frequency Cepstral Coefficients (MFCC)** for extracting spectral features from audio (`.wav`) files and uses the **K-Nearest Neighbors (KNN)** algorithm to classify audio tracks into genres (e.g., blues, classical, country, disco, hiphop, jazz, metal, pop, reggae, rock).

---

## 🎵 Project Architecture

The classification workflow consists of:
1.  **Feature Extraction:** Extracting MFCC features from raw audio signals using `python_speech_features`. The mean and covariance matrix of these features are calculated to represent each audio track.
2.  **Distance Metric (Kullback-Leibler Divergence):** Implementing a multivariate diagonal Gaussian KL-divergence-based distance function to measure distance between two audio feature instances.
3.  **K-Nearest Neighbors (KNN) Classifier:** Writing a custom KNN classifier from scratch that searches for the $k$ nearest music features in the training dataset and performs classification based on a majority vote.
4.  **Dataset Serialization:** Saving the processed features into a binary dataset file (`my.dat`) using the `pickle` module for quick loading.

---

## 📂 Project Directory Structure

*   [music_genre.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/MusicGenreClassification/music_genre.ipynb): Notebook to process the raw audio dataset, extract features, save them, train the KNN model, and evaluate prediction accuracy.
*   [test.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/MusicGenreClassification/test.ipynb): Notebook to test the model by classifying a new, unseen audio wave file.
*   [requirement.py](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/MusicGenreClassification/requirement.py): Python script to install all external library dependencies automatically.
*   [requirements.txt](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/MusicGenreClassification/requirements.txt): List of python library dependencies.

---

## 🛠️ Setup & Installation

### 1. Prerequisites
Ensure you have **Python 3.8+** installed.

### 2. Install Dependencies
Run the installation script:
```bash
python requirement.py
```
Or use the standard command:
```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run

### Step 1: Preprocess and Train
1. Open the training notebook [music_genre.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/MusicGenreClassification/music_genre.ipynb).
2. Set the `directory` path variable to your local dataset folder (containing subfolders of genres with `.wav` audio files).
3. Run all cells. This generates the processed binary feature file `my.dat` and evaluates classification accuracy.

### Step 2: Test on New Audio
1. Open the testing notebook [test.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/MusicGenreClassification/test.ipynb).
2. Set the path to your query audio file in `wav.read("__path_to_new_audio_file_")`.
3. Run the notebook to predict and output the genre of the audio file.
