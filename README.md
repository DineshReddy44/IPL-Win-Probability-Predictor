# 🏏 IPL Win Probability Predictor

A machine learning-based web application that predicts the winning probability of teams in a live match of the Indian Premier League (IPL).

---

## 📌 Overview

This project uses historical IPL match data to estimate the win probability of the batting and bowling teams during a match. It takes real-time match inputs and provides instant predictions using a trained machine learning model.

---

## 🚀 Features

- Real-time win probability prediction  
- Supports multiple IPL teams  
- Considers match location (city)  
- Interactive UI built with Streamlit  
- Fast and accurate predictions using ML model  

---

## 🧠 How It Works

The model takes the following inputs:
- Batting Team  
- Bowling Team  
- Host City  
- Target Score  
- Current Score  
- Overs Completed  
- Wickets Fallen  

It calculates:
- Runs left  
- Balls left  
- Wickets remaining  
- Current Run Rate (CRR)  
- Required Run Rate (RRR)  

These features are passed into a trained machine learning model to predict the winning probability of both teams.

---

## ⚙️ Tech Stack

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Streamlit  

---


