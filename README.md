# 🩺 Agent-Based Breast Cancer Grading from Mammography Images

An end-to-end, agent-centric orchestration system designed to classify mammography images into specific breast cancer grades. This repository contains the final project for the **Deep Learning** course at the **Iran University of Science and Technology (IUST)**, focusing on rigorous dataset exploration, systematic experimental design, and reproducible model evaluation.

## 🧠 Methodology & Architecture
The system evaluates paired mammography images (~1000 samples) and predicts the severity of breast cancer using an agent-based approach for model selection and aggregation. 

The classification task is structured into two primary reporting levels:
1. **Multi-Class Grading (5 Levels):**
   - Grades 1 & 2: Benign
   - Grade 3: Borderline
   - Grades 4 & 5: Malignant
2. **Derived Semantic Grouping:** Aggregating the predictions into 3 broader clinical categories (Benign, Borderline, Malignant).

## 📊 System Outputs
For each input image, the agent pipeline outputs:
- The predicted specific cancer grade (1 to 5).
- Probabilities/Scores for each of the 5 distinct grades.
- The derived semantic group with an aggregated confidence level.
- A concise explanatory statement regarding the model's certainty.

## 💻 Installation & Usage

1. Clone this repository:
   ```bash
   git clone [https://github.com/Momath2881/breast-cancer-agent-classifier.git](https://github.com/Momath2881/breast-cancer-agent-classifier.git)