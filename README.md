# Banglore-House-Prediction-Project

***Predict apartment / house prices Bengaluru using the Real Estate factors***

### Problem statement:
**Accurately estimating** home prices in cities (eg. Bengaluru) is difficult
due to strong location effects and heterogeneous amenities (location, BHK, 
bathrooms, and square foot), this project provides a **fast 
predictor** with a clean UI and an API so users can obtain fair price estimates
from a few inputs.


### Dataset:
data/Bengaluru_House_Data.csv used for model training with engineered features and
locations.

notebook/Bangalore_house_price_prediction.ipynb documents EDA, cleaning, feature engineering,
training, and validation.


### Tech stack:
**Modeling:** Python, NumPy, Pandas, sk-learn, Joblib for persisted artifacts.

**Backend/API:** FastAPI, Pydantic, Uvicorn.

**Frontend:** HTML ,CSS, JAVASCRIPT.

---

### Project structure:

- **data/Bengaluru_House_Data.csv:** raw/clean training data used in the
notebook.


- **models/**

  bangalore_house_price_prediction_xgb_model.json | .joblib

  model_artifacts.json — version, ordered input feature list


- **notebooks/Banglore_house_price_prediction.ipynb:** EDA, feature 
engineering, training.


- **server/model.py:** artifact loading, feature construction, and 
prediction utilities for both UI and API.


- **server/routes.py:** FastAPI app exposing and endpoint


- **ui:**  Frontend interface built using HTML, CSS, and JavaScript to collect user inputs such as location, BHK, bathrooms, and square footage, and send them to the prediction logic.


---


### How to run:

1. Environment:

   Python 3.12 recommended to use.

2.  Start UI or Start API:
    Open 'index.html' in your browser OR Use VSCode live server
    OR
    uvicorn server.routes:app --reload

---


### Got Result:
- **People can easily predict the house price for bangalore by providing know inputs.**


- **Get timeless accurate result, and remove hard consideration.**

- **Needful people, can choose the right house by using this system.**
  
- ![Output Screenshot](Screenshots/BHP_output.png)



---


### Results / metrics:
**Reported accuracy:** **81%** on held‑out evaluation.

**Inference features include engineered terms:** bath_per_bhk, 
rooms_per_1000sqft, sqft_per_bhk, plus numeric inputs and
location one‑hots. 

---

### Key implementation details:
- **Artifact‑driven inference:** model_artifacts.json maintains ordered
feature list to avoid train‑serve skew.

- **Dual loaders supported:** native XGBoost Booster (.json) and Joblib
estimator (.joblib).

- **API contract:** request body with fixed numeric inputs and a location, 
response returns a numeric price.


---

### Future improvements:

- **Incorporate additional subtle features that have an indirect impact on
house prices.**

- **Make the model adaptable so it can be applied to other cities as well.**

- **Report regression metrics (RMSE, MAE) with k‑fold CV and spatial 
hold‑out to make more robust model.**


---


### Commit and versioning

#### Prefer focused commits, e.g.:

**feat(ui):** Add sqft and location controls

**feat(api)**: Expose /bangalore-house-price-predict

**chore(models)**: Add artifacts and pinned versions

**Tag releases, e.g., v1.0 for the first working demo.**


---


### License:
Recommend MIT or Apache‑2.0.




