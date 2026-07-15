# TR-103: 3rd Year Training Portfolio
### Guru Nanak Dev Engineering College, Ludhiana

Welcome to the training portfolio repository for the **TR-103 3rd Year Training** program at **Guru Nanak Dev Engineering College (GNDEC), Ludhiana**. This repository showcases machine learning and data science projects implemented during the course of the training.

---

## 📂 Project Portfolios

The repository contains five major implementation projects:

### 1. 🎵 [Music Genre Classification](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/MusicGenreClassification)
A system designed to extract feature signatures from music tracks and classify them into their corresponding genres.
*   **Techniques:** Mel-Frequency Cepstral Coefficients (MFCC) feature extraction, multivariate Gaussian KL-Divergence distance calculation, and custom K-Nearest Neighbors (KNN) classifier built from scratch.
*   **Files:**
    *   [music_genre.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/MusicGenreClassification/music_genre.ipynb) - Feature extraction and training.
    *   [test.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/MusicGenreClassification/test.ipynb) - Single track testing and inference.
    *   [README.md](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/MusicGenreClassification/README.md) - Detailed project documentation.

### 2. 📊 Customer Segmentation ([click to get link](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CustomerSegmentation))
A market basket analysis project grouping mall customers based on demographics and buying behavior patterns.
*   **Techniques:** Exploratory Data Analysis (EDA), K-Means Clustering, cluster optimization (Elbow Method, Silhouette analysis, and Gap Statistic), and Principal Component Analysis (PCA) for cluster visualization.
*   **Files:**
    *   [segmentation.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CustomerSegmentation/segmentation.ipynb) - Segmentation pipeline.
    *   [README.md](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CustomerSegmentation/README.md) - Detailed project documentation.

### 3. 📝 [Sentiment Analysis](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/SentimentAnalysis)
A text-mining and natural language processing project implementing both lexicon-based sentiment analysis and machine learning-based text classification.
*   **Techniques:** Tidy data word tokenization, sentiment dictionary mapping, rolling trajectory analysis, word clouds, TF-IDF vectorization, and Logistic Regression classification.
*   **Files:**
    *   [analysis.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/SentimentAnalysis/analysis.ipynb) - Unified notebook for literature (Jane Austen) sentiment analysis & movie review (IMDb) sentiment classification.
    *   [README.md](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/SentimentAnalysis/README.md) - Detailed project portfolio documentation.

### 4. ⚓ [Catching Illegal Fishing](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CatchingIllegalFishingProject)
A machine learning classification pipeline detecting illegal, unreported, and unregulated (IUU) fishing and poaching activities in protected waters using satellite AIS geolocation data.
*   **Techniques:** AIS telemetry simulation, spatial geospatial analysis, custom feature engineering (rolling average speeds, course heading variances), and Random Forest classification.
*   **Files:**
    *   [illegal_fishing.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CatchingIllegalFishingProject/illegal_fishing.ipynb) - Vessel tracking simulation and ML modeling notebook.
    *   [readme.md](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CatchingIllegalFishingProject/readme.md) - Detailed project documentation.

### 5. 🦴 [Bone Segmentation in MRI Scans](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/BoneSegmentationMRIScans)
A medical image processing and deep learning project to automate the segmentation of bones from Magnetic Resonance Imaging (MRI) scans.
*   **Techniques:** U-Net deep learning architecture (Encoder-Decoder), NIfTI medical image processing (`nibabel`), image resizing and normalization (`opencv-python`), and training callbacks (Early Stopping, Model Checkpoint, learning rate decay).
*   **Files:**
    *   [BoneSegmentationMRIScans.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/BoneSegmentationMRIScans/BoneSegmentationMRIScans.ipynb) - Core Jupyter Notebook with data preprocessing, U-Net architecture, training callbacks, and visual evaluation.
    *   [README.md](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/BoneSegmentationMRIScans/README.md) - Detailed project documentation.

---

## 🛠️ Global Repository Setup

To run any of the project portfolios in this repository, set up your Python environment as follows:

1.  **Clone or Navigate to the Workspace Directory:**
    ```bash
    cd "d:/AI-ML Project Tutorials/TR-103 Training"
    ```

2.  **Install Global Dependencies:**
    Each project contains its own `requirements.txt` / dependency installers. You can install all dependencies collectively using:
    ```bash
    pip install pandas numpy scipy matplotlib seaborn scikit-learn python_speech_features wordcloud tensorflow keras opencv-python nibabel tqdm
    ```

---

## 🎓 About Guru Nanak Dev Engineering College (GNDEC)
Guru Nanak Dev Engineering College, Ludhiana (established in 1956) is one of the oldest and most prestigious engineering institutions in Punjab. This portfolio showcases practical hands-on application of advanced data science and artificial intelligence models developed as part of the student curriculum and industrial training modules.
