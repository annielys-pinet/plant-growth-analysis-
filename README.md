# 🌱 What Type of Soil Is Best for Plants to Grow?

A beginner data analysis project exploring how soil type, fertilizer, watering and sunlight affect whether a plant reaches its growth milestone.

## ❓ The Question
**What type of soil is best for plants to grow?**

Anyone who grows plants (at home, in a garden or in a nursery) has to decide how to care for them. I wanted to find out which conditions actually help plants grow, so those decisions can be based on data instead of guesses.

## 📊 The Dataset
- **Name:** Plant Growth Data Classification
- **Source:** [Kaggle, by gorororororo23](https://www.kaggle.com/datasets/gorororororo23/plant-growth-data-classification)
- **Size:** about 190 plants
- **Columns:** Soil_Type, Sunlight_Hours, Water_Frequency, Fertilizer_Type, Temperature, Humidity, Growth_Milestone (1 = reached milestone, 0 = did not)

All credit for the data goes to the original author on Kaggle.

## 🪜 Steps I Followed
1. **Asked a question:** What type of soil is best for plants to grow?
2. **Found the data** on Kaggle and explored its columns.
3. **Checked the data** for size and missing values.
4. **Broke the big question into smaller ones:** Does fertilizer matter? Watering? Sunlight?
5. **Calculated success rates** (% of plants that reached their growth milestone) for each soil type combined with each factor.
6. **Made charts** to see the patterns.
7. **Wrote my findings** and a recommendation.

## 📈 Charts

### 1. Soil + Fertilizer
![Growth milestone success rate by soil and fertilizer](images/1_fertilizer_by_soil.png)

### 2. Soil + Watering Frequency
![Growth milestone success rate by soil and watering frequency](images/2_watering_by_soil.png)

### 3. Sunlight Hours
![Average sunlight hours for plants that reached the milestone vs not](images/3_sunlight_by_milestone.png)

## 🔍 Findings
1. **Fertilizer:** Organic fertilizer beat chemical fertilizer by 28 points in loam soil. But in clay soil, chemical fertilizer won (56% vs 50%).
2. **Watering:** Sandy soil watered every two weeks reached its milestone only 29% of the time.
3. **Sunlight:** Plants that reached their milestone got about 6.4 to 6.9 hours of sun per day across all three soil types. More sun was not what helped them grow.

## 💡 Recommendation
**Know your soil type first.** Then adjust water, sunlight and fertilizer to match it. There is no single "best" care plan: what works in loam soil may not work in clay or sandy soil.

## ⚠️ Limitations
- The dataset is small (about 190 plants), so results could change with more data.
- Growth_Milestone is only yes/no. It doesn't tell us how tall or healthy each plant got.

## 🛠️ Tools
- **Python**: programming language
- **pandas**: to organize and summarize the data
- **matplotlib**: to make the charts
- **Claude AI**: my tutor during the project

## 🤖 How I Used AI
I built this project with **Claude AI as my tutor**. Claude helped me write and explain the Python code and create the charts. I asked the questions, read the charts, and came up with the findings and recommendation myself. Learning to work with AI as a tool, and to check its work, is a skill I want to keep building as a data analyst.

## 📚 What I Learned
- A big question is easier to answer when you break it into smaller questions.
- A chart shows a pattern much faster than a list of numbers.
- One factor alone (like more sun) doesn't always explain the result. Conditions work together.
- Be careful with small datasets before making big decisions.

## 📂 Files
- `plant_growth_analysis.ipynb`: Python notebook with the code and comments
- `images/`: chart images used in this README

---
*Created by Annielys Pinet · [GitHub](https://github.com/annielys-pinet)*
