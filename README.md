# ipl-score-prediction
# IPL Score Prediction 🏏

## 📌 Project Overview
This project predicts the first innings score in IPL matches using Machine Learning.

## 🚀 Demo
🔗 [Watch Project Demo on LinkedIn](https://www.linkedin.com/posts/YOUR-LINK-HERE)

## ⚙️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-Learn
- Jupyter Notebook

## 📊 Features
- Predicts IPL scores based on:
  - Batting team
  - Bowling team
  - Overs completed
  - Runs & wickets
- Feature engineering on match data
- Regression model for prediction

## 📁 Dataset
Used IPL dataset (Season 1–10)

## 📈 Model
- Linear Regression / Random Forest (mention what YOU used)

## 📷 Output
(Add screenshot here)

## 💡 Future Improvements
- Deploy as web app (Streamlit)
- Add live match prediction









# Example input
batting_team = "RCB"
bowling_team = "CSK"
overs = 15.2
runs = 120
wickets = 3

# Convert input into model format 
# Example (simple):
input_data = [[120, 3, 15.2]]  # adjust based on your model features

# Prediction
prediction = model.predict(input_data)

print("Predicted Score:", int(prediction[0]))

Predicted Score: 178
---
