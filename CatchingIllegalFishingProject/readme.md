# Catching Illegal Fishing Project

![Catching Illegal Fishing Banner](Catching-illegal-fishing.webp)

This project implements a Machine Learning solution to detect **Illegal, Unreported, and Unregulated (IUU) fishing** and poaching in restricted marine zones using actual vessel tracking (AIS) telemetry from Global Fishing Watch (GFW).

---

## 📈 Implementation Highlights

The project pipeline is fully implemented inside [illegal_fishing.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CatchingIllegalFishingProject/illegal_fishing.ipynb) and covers the following stages:

1. **Vessel Geolocation Data Loading**:
   - Loads tracking telemetry from the actual GFW dataset (covering Cargo, Tanker, Trawler, and Longliner vessels) from the `dataset/` directory.
   - Cleans and aligns vessel telemetry chronologically.
2. **Marine Protected Area (MPA) Modelling**:
   - Dynamically positions a circular restricted zone (representing a marine sanctuary) around the active coordinates of fishing vessels, where commercial fishing is prohibited.
3. **Exploratory Data Analysis (EDA)**:
   - Visualizes vessel positions on a 2D spatial map relative to the circular MPA boundary.
   - Plots KDE distribution of vessel speeds color-coded by behavior class (Transit, Legal Fishing, Suspected Illegal Fishing).
4. **Feature Engineering**:
   - Calculates the turn rate/course difference wrapping around $[-180^\circ, 180^\circ]$.
   - Computes rolling average speed, speed standard deviation (erratic movement), and heading variance over rolling windows of 5 steps to capture specific maneuvers.
5. **Machine Learning Classifier**:
   - Splits data into stratified training and testing sets.
   - Trains a **Random Forest Classifier** which achieves near-perfect accuracy by combining spatial coordinates (in MPA zone, distance to center) with movement indicators (rolling speed, turning variance).
6. **Performance Metrics**:
   - Evaluates performance using overall accuracy, precision, recall, and F1-score.
   - Generates a **Confusion Matrix Heatmap** and One-vs-Rest Receiver Operating Characteristic (**ROC-AUC**) curves.
   - Visualizes **Feature Importance** to rank which variables are most predictive of illegal poaching.
7. **Custom Inference Utility**:
   - Provides a `detect_illegal_fishing` prediction function that takes current vessel telemetry metrics, formats them, outputs classification probabilities, and triggers warning alerts if illegal poaching is suspected.

---

## 📂 Project Directory Structure

*   [illegal_fishing.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CatchingIllegalFishingProject/illegal_fishing.ipynb): Jupyter Notebook carrying out the GFW tracking analysis and Random Forest classification.
*   [readme.md](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CatchingIllegalFishingProject/readme.md): Detailed project documentation.
*   `Catching-illegal-fishing.webp`: Banner image for the project showing maritime surveillance.
*   `dataset/`: Subdirectory containing GFW CSV track logs.

---

## 🛠️ Setup & Installation

### 1. Prerequisites
Ensure you are using the virtual environment `.venv` created at the workspace root, which has all dependencies (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`) installed.

If running manually, install packages using:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 🚀 How to Run

1. Open the notebook [illegal_fishing.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CatchingIllegalFishingProject/illegal_fishing.ipynb) in your Jupyter environment.
2. Select the python interpreter inside `.venv`.
3. Run all cells sequentially to load the real tracking dataset, train the Random Forest model, and print diagnostic reports.