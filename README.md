# CropSense-AI
An interactive web-based crop yield prediction and agricultural data analytics application designed to explore how crop type, cultivation season, geographical location, cultivated area, and crop year influence agricultural yield in India.
📌 Project Overview

CropSense AI is an agricultural analytics project that provides estimated crop yield values based on selected agricultural parameters.

The application combines a crop yield estimation interface with interactive visualizations to help users explore crop-wise yield patterns, historical trends, and seasonal variations.

The project focuses on making agricultural data easier to understand through an interactive and visually appealing dashboard.

🎯 Project Objectives

Estimate crop yield based on agricultural input parameters.

Explore differences in crop productivity across Indian states.

Analyze seasonal variations in agricultural yield.

Visualize historical crop yield trends.

Present agricultural insights through an interactive dashboard.

✨ Key Features

1. Crop Yield Estimation

Users can select:

Crop type

Agricultural season

Indian state

Cultivated area (hectares)

Crop year

The application calculates an estimated yield in tonnes per hectare and estimates total production.

2. Interactive Data Visualizations

The dashboard includes:

Average Yield by Crop: Compares average yields across selected crops.

Yield Trend Over Years: Displays historical yield trends for Rice, Wheat, and Maize.

Season-wise Average Yield: Compares agricultural productivity across different seasons.

3. Prediction History

Maintains a session-based history of recent predictions, allowing users to review previously entered parameters and estimated yields.

4. Crop-specific Insights

Displays descriptive insights about individual crops and their seasonal productivity.

🛠️ Technology Stack

Technology

Purpose

HTML5

Application structure

CSS3

Styling and responsive interface

JavaScript

Prediction calculations and application logic

Chart.js

Interactive data visualizations

Google Fonts

Typography

📊 Dataset Information

The application interface references an Indian crop production dataset with the following characteristics:

Dataset name: crop_production.csv

Records displayed: 246,091

Crops: 124

States: 33

Time period: 1997–2015

The current application contains predefined crop-wise statistics and visualization data. The original dataset is not included in this repository.

⚙️ Working Methodology

The current implementation uses a rule-based estimation approach.

The estimated yield is calculated using:

Crop-specific average yield.

Seasonal productivity multiplier.

State productivity index.

Year-based adjustment factor.

Cultivated area adjustment.

A small deterministic variation factor.

The estimated yield is expressed in tonnes per hectare.

Total production is estimated using:

Total Production = Predicted Yield × Cultivated Area

Note: The current HTML implementation does not execute a trained Random Forest model. The Random Forest model and evaluation metrics displayed in the interface are not validated outputs of an actual model execution.

🚀 How to Run the Project

No separate installation is required.

Download or clone this repository.

Open the project folder.

Locate crop_yield_predictor_v2.html.

Open the HTML file in Google Chrome or another modern browser.

Select the required agricultural parameters.

Click Predict Yield to view the estimated output.

An internet connection is required for externally loaded fonts and Chart.js.

📸 Application Screenshots
1. Homepage
<img width="1900" height="880" alt="image" src="https://github.com/user-attachments/assets/2aa9ed7a-dcb1-4ece-8c2f-9d4d1ea0fff8" />
2. Input Parameters
<img width="562" height="878" alt="image" src="https://github.com/user-attachments/assets/bd85c316-8f95-4408-a39e-565004c19da9" />
3. Prediction Result
<img width="1010" height="297" alt="image" src="https://github.com/user-attachments/assets/fd11e2c4-ebf0-4402-be66-24dc9518b952" />
4. Crop Comparison
<img width="937" height="417" alt="image" src="https://github.com/user-attachments/assets/16555e70-df4e-42da-a8b8-e5cca1442aa6" />
5. Historical Yield Trends
<img width="895" height="360" alt="image" src="https://github.com/user-attachments/assets/9a27bad1-8e19-442d-89ce-bd43c54da4b3" />
6. Seasonal Analysis
<img width="910" height="365" alt="image" src="https://github.com/user-attachments/assets/69b49fad-0dac-481f-bf7b-962467a34c81" />
7. Prediction History
<img width="910" height="252" alt="image" src="https://github.com/user-attachments/assets/469a063a-3f9c-4422-b8b3-e71359dc88eb" />



🔮 Future Enhancements

Integrate an actual trained Random Forest Regression model.

Add proper model evaluation using R², RMSE and MAE.

Connect the application to the original agricultural dataset.

Introduce additional environmental features such as rainfall, temperature and soil conditions.

Expand state-wise and district-wise agricultural analysis.

Deploy the application for public access.

👩‍💻 Project Details

Project Name: CropSense AI – India Crop Yield Prediction

Domain: Data Analytics | Machine Learning | Agriculture

Application Type: Interactive Web Application

This project demonstrates the use of web technologies and data-driven agricultural analysis to explore crop productivity patterns in India.
