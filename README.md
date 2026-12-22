# Industrial Equipment Predictive Maintenance

## Project Overview

This project explores the use of machine learning for predictive maintenance of industrial equipment using the AI4I 2020 Predictive Maintenance Dataset.

The objective is to analyse equipment operating conditions and identify patterns associated with machine failures. Three classification algorithms were implemented and compared to examine their ability to predict potential equipment failures.

The project was developed as part of my industrial training at the National Centre for Artificial Intelligence and Robotics (NCAIR).

## Project Objectives

- Explore and understand the AI4I 2020 dataset through Exploratory Data Analysis (EDA).
- Identify relationships between equipment operating variables and machine failures.
- Apply machine learning classification techniques to predict equipment failures.
- Compare the performance of different classification models.

## Machine Learning Models

The following algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset

The project uses the AI4I 2020 Predictive Maintenance Dataset, which contains simulated industrial equipment data, including operational measurements and machine failure indicators.

Dataset source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)

## Project Structure

```text
industrial-equipment-predictive-maintenance/
│
├── predictive_maintenance.ipynb
├── AI4I 2020 Predictive Maintenance Dataset.csv
├── README.md
└── requirements.txt
```

## Installation and Usage

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate to the project directory:

   ```bash
   cd industrial-equipment-predictive-maintenance
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the Jupyter Notebook:

   ```bash
   jupyter notebook predictive_maintenance.ipynb
   ```

### Note on the Graphical User Interface

The project includes a Tkinter-based graphical interface for interacting with the trained models. Since Tkinter requires a local desktop environment, the GUI may not work in cloud-based notebook platforms such as Google Colab.

The data analysis and machine learning sections can be explored independently without running the GUI.

## Author

**Ponsah Moses Tali**

Mechatronics Engineering Student  
Bells University of Technology

## Acknowledgements

National Centre for Artificial Intelligence and Robotics (NCAIR), for the industrial training experience.