UK Bond Yield Direction Prediction Using Machine Learning

Project Overview

This project explores whether historical UK government bond yields can help predict the direction of the 10-year UK government bond yield over the next 21 trading observations.

I used Python to collect, clean and analyse historical yield data, create features, train machine-learning models and evaluate their performance.

Research Question

Can historical UK 10-year government bond yields help predict whether the yield will increase or decrease over the next 21 trading observations?

Data

Source: Bank of England historical government bond yield data

Period: 2016–2024

Variable: UK 10-year nominal spot yield

Cleaned observations: 2,273

The original Excel workbooks are not included in this repository. The cleaned datasets are available in data/processed/.

The original data can be obtained from the Bank of England's historical yield curve data.

Methods

The project involved:

Data cleaning and preparation using pandas

Exploratory data analysis

Feature engineering using historical yield changes and rolling volatility

Chronological training and testing split

Logistic regression classification

Model evaluation using accuracy, confusion matrices and ROC-AUC

I compared three logistic regression models with a simple majority-class baseline.

Results

All three logistic regression models achieved 46.09% test accuracy.

The majority-class baseline also achieved 46.09%.

The models predicted no yield increases at the default classification threshold.

The five-feature logistic regression model achieved a ROC-AUC of 0.6632.

The models did not outperform the baseline in classification accuracy. The results show why it is important to evaluate machine-learning models critically rather than assume that adding features will improve performance.

Project Report and Figures

Read the full project report

Model comparison chart

ROC curve

Tools and Libraries

Python

pandas

NumPy

Matplotlib

scikit-learn

Jupyter Notebook

Visual Studio Code

Limitations and Future Work

This is an initial exploratory project. It uses historical bond yield information only and does not include wider economic variables such as inflation, interest rates or economic growth.

Future improvements could include testing additional economic indicators, comparing other classification algorithms and evaluating performance across multiple time periods.

Acknowledgement

AI tools were used to support learning, explain concepts, assist with debugging and help organise documentation. The project workflow and reported results were checked against the author's notebook.