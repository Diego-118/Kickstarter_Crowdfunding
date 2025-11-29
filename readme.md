# 🎓 Kickstarter Crowdfunding Dataset Analysis

## 🔍 About This Project
Crowdfunding is a jungle. Most startups fail. In this project, I go beyond the historical analysis to build 3 Machine Learning models capable of predicting whether a startup will reach its funding goal in advance. Using Python, I uncovered  patterns like: What is the ideal funding goal? Which categories have an advantage? And why is our model choice critical for an investor?

## 📊 What’s in the Dataset?
I worked with Kickstarter data from 2016 and 2018. After extensive cleaning (including nonsense variables, null values, etc), we focused on factors that exist before launch:

💰 Goal (USD Real): The requested funding goal, adjusted to USD.
📅 Duration (Days): The length of the campaign.
🗺️ Country & Currency: Geographic factors.
🏷️ Main Category: The project's primary category.
✅ Success (Target): Whether the project was successfully funded (1) or not (0).

## 📈 Key Findings
Our Exploratory Data Analysis (EDA) and Machine Learning (ML) results offer powerful insights:

✅ Stability across the years is key. The success pattern remained almost identical between 2016 and 2018. This makes our model robust and applicable to future launches, not just past data. 
✅ The financial goal is, by far, the most predictive variable. Projects with low goals (<$1,000) have a much higher success rate than ambitious ones. 
✅ Model Choice: Prioritizing Recall (67%). We selected the Balanced Random Forest model,because an investor must prioritize finding 67% of all real successes (high Recall) over absolute certainty (high Precision). In business terms, the investor values the model's ability to detect and cover all opportunities, minimizing the risk of missing a major success ("the next Facebook"). This strategy is more profitable in the long run, even if it means accepting a slightly lower confidence level and making a few more false investments.
✅ Beware of the Trap: It was crucial to eliminate variables like pledged and backers to avoid Data Leakage. Without this cleanup, the model would be useless for real-world decision-making. 
✅ Category Polarization: Performing arts (Dance, Theater) have a low risk, while Technology and Journalism require very modest goals to succeed.

## 🛠 How to Use This Project
Want to explore the data yourself? Follow these steps:
1️⃣ Clone this repository:
   ```bash
   git clone https://github.com/Diego-118/Kickstarter_Crowdfunding.git
   ```
2️⃣ Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3️⃣ Run the analysis script:
   ```bash
   SQL 01_Data_Preparation
   python 01_Data_Cleaning.py, 02_Exploratory_Data_Analysis.py, 03_ML_Model.py
   ```

## 📂 File Structure
- `data/` 📁 → Contains the original dataset and the cleaned dataset of kickstarter projects.
- `visualizations/` 📒 → Relevant graphs with exploratory analysis.
- `scripts` 🖥️ → Main script for statistical analysis.
- `sql_queries` 🖥️ → SQL script to perform exploration of dataset.
- `requirements.txt` 📜 → List of dependencies.
- `README.md` 📖 → This file!
- `Reports.md` 📄 → Summary of our key takeaways.

## 🙌 Get Involved
Have ideas for improvements? Open an issue or submit a pull request! 🚀
