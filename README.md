# Smart Canteen – AI-Based Food Demand Prediction

## Project Overview
Smart Canteen is an AI-based food demand prediction system developed to help college canteens estimate the quantity of food required for the next day.

The system uses Machine Learning to predict food demand based on the selected food item, day, student attendance, examination days, and holidays. It helps reduce food wastage and avoid food shortages.

## Objectives
- Predict the required quantity of food.
- Reduce food wastage in college canteens.
- Avoid preparing too much or too little food.
- Support better food planning using Machine Learning.

## Technologies Used
- **Programming Language:** Python
- **Frontend:** HTML, CSS
- **Backend:** Flask
- **Machine Learning:** Scikit-learn
- **Data Processing:** Pandas
- **Visualization:** Matplotlib
- **Model:** Random Forest Regressor
- **Deployment:** Render
- **Version Control:** GitHub

## Features
- Predicts food demand for the next day.
- Supports different food items such as Idli, Dosa, Meals, and Fried Rice.
- Takes student attendance and day details as input.
- Considers examination days and holidays.
- Displays predicted food quantity.
- Calculates surplus and shortage.
- Maintains prediction history.
- Provides graphical representation of food demand.
- Allows users to download prediction history.

## Machine Learning Algorithm
This project uses the **Random Forest Regression** algorithm.

The model is trained using historical canteen data. It learns patterns between student attendance, food items, days, holidays, and examination days to estimate future food demand.

## Project Structure
```text
Smart-Canteen-Prediction/
│
├── static/
│   ├── style.css
│   ├── prediction_graph.png
│   └── food_demand_graph.png
│
├── templates/
│   └── index.html
│
├── app.py
├── model.py
├── model.pkl
├── train_model.py
├── canteen_data.csv
├── prediction_history.csv
├── requirements.txt
└── Procfile
```

## Installation and Execution

### 1. Clone the repository
```bash
git clone https://github.com/arrkadumuraalih-create/Smart-Canteen-Prediction.git
```

### 2. Open the project folder
```bash
cd Smart-Canteen-Prediction
```

### 3. Install required libraries
```bash
pip install -r requirements.txt
```

### 4. Run the application
```bash
python app.py
```

### 5. Open in browser
```text
http://127.0.0.1:5000/
```

## Expected Outcome
The system predicts the expected food demand and helps canteen management make better food preparation decisions, reducing unnecessary food wastage and shortages.

## Future Enhancements
- Use real-time student attendance data.
- Improve prediction accuracy with larger datasets.
- Add more food items.
- Provide weekly and monthly demand analysis.

## Author
**Mokshitha**

## Project Domain
Artificial Intelligence and Machine Learning
