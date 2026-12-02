UK Bond Yield Direction Prediction Using Machine Learning

1. Introduction

For this project, I wanted to explore whether machine learning could help predict the direction of UK government bond yields.

I focused on the 10-year UK government bond yield and tried to answer one question:

Can historical bond yields help us predict whether the 10-year yield will increase or decrease over the next 21 trading observations?

I chose this topic because I wanted to learn more about the connection between financial markets, data analysis and machine learning.

2. Data Collection

I used historical UK government bond yield data from the Bank of England, covering 2016 to 2024.

The original Excel file contained a large amount of information about different bond maturities. I selected the 10-year nominal spot yield because it was the main focus of my research question.

I then used Python and pandas to extract the relevant dates and yields, remove missing values and organise the data.

After cleaning, I had 2,273 observations.

This was one of the first important things I learned: before building a machine-learning model, the original data needs to be understood and prepared properly.

3. Preparing the Data

Once I had the 10-year yield data, I started creating additional features that might help the model identify patterns.

I created five features:

Yield_10Y: The current 10-year bond yield.

Daily_Change: How much the yield changed compared with the previous observation.

Rolling_Volatility: How much daily yield changes varied over the previous 21 observations.

Change_5D: How much the yield changed over the previous five observations.

Change_21D: How much the yield changed over the previous 21 observations.

I also created a target variable called Target_Up_21D.

It tells us whether the yield was higher 21 trading observations into the future.

A value of 1 means the yield increased, while 0 means it decreased or stayed the same.

After preparing the features and target, the final modelling dataset contained 2,231 observations.

4. Building the Machine Learning Model

I used logistic regression because it is a common starting point for binary classification problems.

The aim was to teach the model to identify whether the future bond yield would increase or not.

I divided the data chronologically:

Training data: 1,763 observations.

Testing data: 447 observations.

I kept the observations in date order because financial data is time-dependent. I also left a gap of 21 observations between the training and testing periods to reduce overlap between future target windows.

I used StandardScaler to put the input features on comparable scales.

I then tested three logistic regression versions:

A model using three features.

A model using five features.

A model using five features with balanced class weights.

I also created a simple majority-class model to use as a baseline for comparison.

5. Results

The results were not what I initially expected.

All three logistic regression models achieved 46.09% accuracy on the test data. The majority-class baseline also achieved 46.09%.

The models predicted that the yield would not increase for every test observation.

The confusion matrix showed that the five-feature model correctly identified 206 actual decreases, but missed all 241 actual increases.

I also calculated the ROC-AUC score, which was 0.6632.

This result suggests that the model's probability predictions had some ability to distinguish between increases and decreases, even though its final classifications were poor.

The two additional features and balanced class weights did not improve the model's accuracy.

6. What I Learned

Although the model did not produce the predictions I hoped for, the project helped me understand several important parts of a machine-learning workflow.

I learned how to:

Work with a large and messy Excel dataset.

Extract and clean financial data using Python.

Create features from historical time-series data.

Build a target variable for a prediction problem.

Divide historical data into training and testing periods.

Train logistic regression models.

Evaluate models using accuracy, confusion matrices and ROC-AUC.

Compare machine-learning results against a simple baseline.

One of the biggest lessons was that adding more features or changing model settings does not automatically improve predictions.

I also learned why it is important to examine how a model makes predictions rather than looking at accuracy alone.

7. Limitations and Future Improvements

There are several things I would like to improve in future versions.

The model currently uses only historical bond yield information. It does not include other factors that could influence bond markets, such as inflation, Bank of England interest rates, economic growth or global interest rates.

I also used one chronological test period. Testing the model across several different periods would provide a better understanding of how consistent its performance is.

In future work, I would like to explore additional economic indicators, compare different machine-learning algorithms and investigate whether the model performs differently under different market conditions.

8. Conclusion

This project started as an attempt to predict the direction of UK government bond yields using machine learning.

The models I tested did not outperform the simple baseline in classification accuracy. However, completing the project gave me practical experience in collecting financial data, preparing datasets, creating features, training models and evaluating results.

Most importantly, I learned that machine learning is not simply about producing predictions. It is also about testing ideas, understanding mistakes and being honest about what the results show.

This project is an initial step in my interest in quantitative finance, financial technology and data-driven research.

Tools Used

Python

pandas

NumPy

Matplotlib

scikit-learn

Jupyter Notebook

Visual Studio Code

GitHub

AI tools were used to support learning, explain Python and machine-learning concepts, assist with debugging, and help organise and edit project documentation. The project experiments and reported results were checked against the author's notebook.