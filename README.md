# Rental Recommendation System

## Project Overview

The **Rental Recommendation System** is a machine learning project designed to help users discover rental properties based on their preferences and interests.

Finding a suitable rental property can be challenging because users need to consider several factors, such as price, location, number of bedrooms, bathrooms, property size, and property descriptions.

This project develops and compares three recommendation techniques to provide relevant rental property recommendations:

1. **Content-Based Filtering (CBF)**
2. **User-Based Collaborative Filtering (User-Based CF)**
3. **Matrix Factorization (MF)**

The main objective is to explore how different recommendation algorithms work, compare their performance, and identify an appropriate approach for recommending rental properties.

---

## Project Objectives

- Develop a machine learning-based rental recommendation system.
- Process and prepare rental property data for recommendation.
- Implement three different recommendation techniques.
- Recommend properties based on property characteristics and user preferences.
- Compare the recommendation approaches.
- Analyze the strengths and limitations of each recommendation technique.

---

## Dataset

The primary dataset used in this project is the **Apartments for Rent Classified Dataset (100K)** from the UCI Machine Learning Repository.

**Dataset Information:**

- Original records: 99,492
- Original features: 22
- Final cleaned records: 99,403
- Rental type: Monthly rentals

### Important Features

| Feature | Description |
|---|---|
| price | Monthly rental price |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| square_feet | Property size |
| cityname | City of the property |
| state | State of the property |
| title | Property title |
| body | Property description |
| amenities | Available property facilities |
| pets_allowed | Pet policy |

### Data Preprocessing

The following preprocessing steps were performed:

- Handled missing values.
- Removed duplicate records.
- Checked invalid and negative numerical values.
- Filtered the dataset to include monthly rentals only.
- Applied logarithmic transformations to selected numerical features.
- Standardized numerical features.
- Prepared text and location features for recommendation.

---

## Recommendation Algorithms

### 1. Content-Based Filtering (CBF)

Content-Based Filtering recommends properties that are similar to a property based on its characteristics.

The system analyzes:

- Property title and description.
- Amenities.
- Location.
- Price.
- Bedrooms and bathrooms.
- Property size.

**Techniques used:**

- TF-IDF Vectorization for text features.
- Cosine Similarity for measuring text and location similarity.
- Standardization for numerical features.
- Weighted similarity to combine different feature groups.

The final hybrid similarity combines:

| Feature Group | Weight |
|---|---:|
| Text Similarity | 40% |
| Location Similarity | 30% |
| Numerical Similarity | 30% |

Properties with higher similarity scores are considered more relevant recommendations.

### 2. User-Based Collaborative Filtering (User-Based CF)

User-Based Collaborative Filtering recommends properties by identifying users with similar rental preferences.

The main idea is that users who have similar preferences may be interested in similar properties.

**Main steps:**

- Create a user-property interaction matrix.
- Calculate similarities between users using Cosine Similarity.
- Identify the most similar users.
- Select the top 50 nearest neighbors (K = 50).
- Predict user preferences based on similar users' interactions.
- Recommend properties with the highest predicted preferences.

The project uses simulated user-property interactions to support collaborative filtering because the original rental dataset does not provide actual user interaction histories.

### 3. Matrix Factorization (MF)

Matrix Factorization is another Collaborative Filtering technique that discovers hidden patterns in user preferences.

It decomposes the user-property interaction matrix into two smaller matrices:

- User latent factor matrix.
- Property latent factor matrix.

These latent factors help the system identify hidden relationships between users and properties.

**Model Configuration:**

| Parameter | Value |
|---|---:|
| Latent Factors | 50 |
| Learning Rate | 0.01 |
| Regularization | 0.02 |
| Epochs | 30 |
| Random Seed | 42 |

The model learns user and property representations through training and uses their predicted interaction scores to recommend properties.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning and similarity calculations |
| TF-IDF | Text feature extraction |
| Cosine Similarity | Similarity measurement |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development and experimentation |

---

## 📂 Project Structure

```text
Rental-Recommendation-System/
│
├── Dataset/
│   └── apartments_for_rent_classified_100K.csv
│
├── Notebooks/
│   ├── 01_Data_Preprocessing.ipynb
│   ├── 02_Content_Based_Filtering.ipynb
│   ├── 03_User_Based_CF.ipynb
│   ├── 04_Matrix_Factorization.ipynb
│   └── 05_Model_Comparison.ipynb
│
├── README.md
│
└── requirements.txt
```

*Note: The structure above is a suggested organization. Adjust the filenames and folders to match the actual project files.*

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Rental-Recommendation-System
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

Alternatively, install the main dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks and execute the cells step by step, starting with data preprocessing.

---

## 📈 Model Comparison

This project implements three recommendation approaches with different recommendation strategies.

| Algorithm | Recommendation Approach |
|---|---|
| Content-Based Filtering | Recommends properties based on property features |
| User-Based CF | Recommends properties based on similar users |
| Matrix Factorization | Discovers hidden user-property preference patterns |

The models are compared to understand their recommendation behavior, advantages, limitations, and suitability for rental recommendations.

The final model selection should be based on experimental results and appropriate evaluation metrics.

---

## Additional Dataset Testing

The project also explores testing the trained recommendation system using an additional rental dataset.

This experiment investigates whether the recommendation approaches can work with rental listings from a different dataset and examines the challenges of adapting new data to an existing recommendation system.

Differences in dataset features, text representation, and numerical preprocessing must be considered when testing on new data.

---

## Expected Outcomes

By completing this project, the system aims to:

- Generate relevant rental property recommendations.
- Demonstrate three different machine learning recommendation techniques.
- Understand the differences between content-based and collaborative filtering.
- Compare recommendation performance.
- Identify the strengths and limitations of each approach.

---

## Author

**Thoeun Soklin**

Fourth-Year Student  
Data Science and Engineering

**Project:** Machine Learning – Rental Recommendation System

---

## 📄 License

This project was developed for academic and educational purposes as part of a fourth-year final project.