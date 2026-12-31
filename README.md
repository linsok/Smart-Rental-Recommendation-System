# Rental Recommendation System

An academic, notebook-based recommendation prototype for rental listings. The project explores content-based, collaborative-filtering, and hybrid recommendations, then brings them together in an interactive Google Colab workflow.

## What it does

- Recommends listings to existing users with content-based filtering (CBF), collaborative filtering (CF), or a hybrid of both.
- Supports new users with preference-based and cold-start recommendation strategies that do not require interaction history.
- Filters listings using user preferences such as budget, bedrooms, bathrooms, property size, location, and keywords.
- Evaluates recommendation approaches and saves models, metrics, sample recommendations, and system-validation results.

The final notebook provides an interactive Colab interface, including recommendation export.

## Recommendation methods

### Content-based filtering

Ranks listings by their similarity to a user's preferences and listing features. The saved CBF representation combines:

| Feature group | Weight |
|---|---:|
| Text | 40% |
| Location | 30% |
| Numeric features | 30% |

The numeric features include price, bedrooms, bathrooms, and square footage. Text and location similarity use vectorized listing data; the model artifacts include a 30,000-feature text matrix and a location matrix.

### Collaborative filtering

Uses simulated user-listing interactions. The saved matrix-factorization configuration uses 50 latent factors, a 0.01 learning rate, 0.02 regularization, and 30 epochs.

### Hybrid and cold-start recommendations

The final system combines normalized CBF and CF scores with equal weights (50% each). Listings without a CF score receive a neutral score rather than a fabricated prediction. Previously interacted-with listings are excluded.

For users without interaction history, the system supports preference-based, keyword-based, constraint-based, and general-catalog fallback recommendations.

## Data and evaluation

The source rental catalog is the Apartments for Rent Classified Dataset (100K), attributed in the notebooks to the UCI Machine Learning Repository. The project reports 99,492 original records and 99,403 cleaned listings with 27 features.

Because the source catalog has no user interaction history, the project creates **simulated** renter profiles and interactions. The saved experiment uses 5,000 users, 200,000 training interactions, and 50,000 test interactions. These are not observations of real renter behavior.

The corrected research summary reports the following Top-10 results across 4,801 evaluation users:

| Model | Precision@10 | Recall@10 | NDCG@10 | Hit rate |
|---|---:|---:|---:|---:|
| Hybrid | 0.00340 | 0.01118 | 0.00797 | 3.31% |
| CF | 0.00185 | 0.00527 | 0.00389 | 1.81% |
| CBF | 0.00004 | 0.00011 | 0.00009 | 0.04% |

These are results from the saved corrected experiment, not a guarantee of real-world recommendation quality. The project documentation notes that this experiment was designed after inspecting an earlier evaluation, so it is not an untouched independent final test. Functional checks validate application behavior, not user satisfaction.

**Availability limitation:** listings are historical data; the system does not verify whether a property is currently available.

## Repository contents

```text
.
├── Rental_Content_Based_Filtering.ipynb       # Cleaning, CBF, and CBF evaluation
├── Collaborative_Filtering.ipynb              # Simulated users/interactions and CF
├── Hybrid_Recommendation.ipynb                 # Hybrid model and comparison
├── 04_Model_Evaluation_and_Optimization.ipynb  # Evaluation and model optimization
├── 05_Final_Rental_Recommendation_System.ipynb # Final interactive Colab system
├── apartments_for_rent_classified_100K.csv     # Original rental catalog
└── Hybrid_Recommendation_Data/
    ├── final_cleaned_rental_dataset.csv
    ├── model files, feature matrices, and interaction splits
    ├── Corrected_Experiment/
    ├── Final_Model/
    ├── Model_Optimization/
    └── Final_Rental_System/
        ├── Documentation/
        ├── Research_Evaluation/
        ├── Sample_Recommendations/
        ├── System_Validation/
        └── Visualizations/
```

`Hybrid_Recommendation_Data/Final_Rental_System/README.md` contains additional notes about the packaged final system. The `final_system_manifest.json` records its artifact verification results.

## Getting started

### Get the project and large files

Two large artifacts are stored with Git LFS. Install Git LFS before cloning so those files are downloaded rather than leaving only pointer files:

```bash
git lfs install
git clone https://github.com/linsok/Smart-Rental-Recommendation-System.git
cd Smart-Rental-Recommendation-System
```

### Run the notebooks

The notebooks were developed for Google Colab and contain Colab-specific Drive and file paths. The documented final workflow uses a mounted Google Drive folder named `Hybrid_Recommendation_Data`.

1. Open the notebooks in the order below. Use the existing saved artifacts if you only want to explore the final system.
2. Make the original catalog available at `/content/apartments_for_rent_classified_100K.csv` for the data-cleaning workflow.
3. Make the cleaned catalog available at `/content/final_cleaned_rental_dataset.csv` for the collaborative-filtering and hybrid workflows.
4. Mount Google Drive and ensure the generated or saved artifacts are in `/content/drive/MyDrive/Hybrid_Recommendation_Data`, as expected by the notebooks.
5. Run the notebooks in sequence:
   1. `Rental_Content_Based_Filtering.ipynb`
   2. `Collaborative_Filtering.ipynb`
   3. `Hybrid_Recommendation.ipynb`
   4. `04_Model_Evaluation_and_Optimization.ipynb`
   5. `05_Final_Rental_Recommendation_System.ipynb`

The evaluation and final-system notebooks load previously saved datasets and models from Drive. If running outside Colab, adjust their Drive and `/content` paths and install compatible dependencies first. There is no root `requirements.txt`; the recorded Colab environment and package versions are in `Hybrid_Recommendation_Data/Final_Rental_System/Documentation/runtime_environment.json`.

## Validation and reproducibility

The saved final-system validation reports that all recorded final user-journey checks passed, and that dataset/model integrity checks passed. These are recorded project results, not tests run by cloning this repository.

For additional detail, see:

- `Hybrid_Recommendation_Data/Final_Rental_System/Research_Evaluation/` for the corrected research metrics and comparisons.
- `Hybrid_Recommendation_Data/Final_Rental_System/System_Validation/` for functional and artifact validation records.
- `Hybrid_Recommendation_Data/Final_Rental_System/Documentation/` for configuration, runtime, and research limitations.

## Author

**Thoeun Soklin**

Fourth-Year Student, Data Science and Engineering

This project was developed for academic and educational purposes as a fourth-year project.
