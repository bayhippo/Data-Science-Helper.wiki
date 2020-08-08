# Documentation
# Introduction 
* Data Science Helper is a open source Python library that intends to save time and help with data science operations. It can make operations like: Filling NaN values, dropping columns according to a NaN percentage threshold and detect outliers.
* How to pip install: pip install datasciencehelper

<img src = "https://github.com/bayhippo/Data-Science-Helper/blob/master/data_science_helper_logo_2.png?raw=true" />

## Requirements
* Pandas
* Numpy
* Matplotlib
* Seabron
* Scipy
* Sklearn

# Function Descriptions

### what_is_DSH()
* Description: Explains what Data Science Helper library is. 
* Parameters: No parameters
* Return: No return 
       

### nan_value_vis_and_dropping()
* Description: Visualizes NaN value percentages of columns and 
if user wants, it can drop columns according to a threshold. 
* Parameters: 
1. data: Which data fucntion is going to use 
    * Value Type: Pandas dataframe 
1. features: List of data features. 
    * Value Type: List 
1. threshold_for_dropping: NaN values percentage threshold for dropping a column, 
if a column's NaN values percentage is bigger than that, fuction drops that column. 
    * Current Value: 40 
    * Value Type: Float 
1. dropping: Dropping columns that have NaN values percentages bigger than threshold, 
if user sets this parameter to 'False' then it disables all dropping operations. 
    * Current value: True 
    * Value Type: Boolean,
* Return: Data, if user sets dropping to 'True' then function returns data and droped columns. 


### fill_nan_categorical()
* Description: Fills NaN values of categorical columns with column's most frequent value 
and prints information about the feature. 
* Parameters: 
1. data: Which data fucntion is going to use. 
    * Value Type: Pandas dataframe 
1. features: List of data features. 
    * Value Type: List 
1. printing: Prints information about feature, if user sets this parameter to 'False' 
then it disables printings. 
    * Current value: True
    * Value Type: Boolean 
* Return: Data 


### fill_nan_numeric()
* Description: Fills NaN values of numeric columns with column's mean value and prints information about the feature. 
* Parameters: 
1. data: Which data fucntion is going to use. 
    * Value Type: Pandas dataframe 
1. features: List of data features. 
    * Value Type: List 
1. printing: Prints information about feature, if user sets this parameter to 'False' 
then it disables printings. 
    * Current value: True 
    * Value Type: Boolean 
* Return: Data 


### show_kdeplot()
* Description: Shows kernel denstiy estimation plots of numeric features, 
if feature has values that are less than 1 then it uses distplot. 
* Parameters: 
1. data: Which data fucntion is going to use. 
    * Value Type: Pandas dataframe 
1. features: List of data features. 
    * Value Type: List 
* Return: No return 


### show_boxplot()
* Description: Shows boxplots of numeric features. 
* Parameters: 
1. data: Which data fucntion is going to use.
    * Value Type: Pandas dataframe 
1. features: List of data features. 
    * Value Type: List
* Return: Data 


### boxcox_skewed_data()
* Description: Applies 'boxcox' transformation to skewed data according to a threshold. 
* Parameters: 
1. data: Which data fucntion is going to use. 
    * Value Type: Pandas dataframe 
1. features: List of data features. 
    * Value Type: List 
1. threshold: Skewness threshold for boxcox a feature, if a feature's skewnes is bigger than that, fuction drops that feature, 
if feature contains values that are less than 1 then function skips them. 
    * Current Value: 1.9 
    * Value Type: Float
* Return: Data 


### show_sklearn_model_results()
* Description: Draws a lineplot and shows results of a machine learning model's scores 
according to a model's parameter values. 
* Parameters: 
1. test_scores: List of test scores of model. 
    * Value Type: List 
1. train_scores: List of train scores of model
    * Value Type: List 
1. parameter_values: List of parameter values of model.
    * Value Type: List 
1. parameter_name: Name of parameter that used in model, mandatory for printings
    * Value Type: String 
1. print_best: Shows information about best parameter value for model, if user sets this parameter to 'False' 
then it disables best model operations. 
    * Current Value: True
    * Value Type: Boolean 
1. printing: Prints information about parameter values and scores, if user sets this parameter to 'False' 
then it disables printing operations. 
    * Current Value: True
    * Value Type: Boolean 
1. figsize: Adjusts figsize of plot, Current Value: (15,6). 
    * Value Type: Tuple
* Return: Best parameter value


### find_correlated_features()
* Description: Finds a feature's correlation with others and plots it.
* Parameters:
1. data: Which data fucntion is going to use.
    * Value Type: Pandas dataframe
1. features: List of data features.
    * Value Type: List
1. feature: Which feature function is going to compare with others.
    * Value Type: String
1. metric: Correlation metric   
    * Value Type: String
    * Current Value: "pearsonr
* Return: Data, dropped features


### outlier_detector()
* Description: Detects outliers using scikitlearn's LocalOutlierFactor function and plots results according to 2 features that user chose. 
The indicators that plot shows are data points(black), outlier scores(blue circle) and outliers(red).
* Parameters:
1. data: Which data fucntion is going to use.
    * Value Type: Pandas dataframe
1. features: List of data features.
    * Value Type: List
1. feature1: This feature is the first feature for outlier detector plot.
    * Value Type: String
1. feature2: This feature is the second feature for outlier detector plot.
    * Value Type: String
1. threshold: Threshold for dropping a row.
    * Value Type: Float
1. plotting: The parameter for showing outlier detector plot.
    * Value Type: Boolean
    * Current Value: True
* Return: Data, outlier scores


### find_numericlike_categorical_features()
* Description: This function's purpose is to find features that seems like numeric but categorical in real. For example number of rooms of a house seems like a numeric feature but in reality if you think it as a categorical feature  you will probably get better results. 
If you draw scatterplots of these features you can see these categorical features.
* Parameters:
1. data: Which data fucntion is going to use.
    * Value Type: Pandas dataframe
1. features: List of data features.
    * Value Type: List
1. filter_feature: A feature that chose by user for comparison(this feature should be a feature that has big variance and standard deviation). 
    * Value Type: String
* Return: No return
* **Example:**
<img src = "https://github.com/bayhippo/Data-Science-Helper/blob/master/DataScienceHelper_Images/function_example1.png?raw=true" />

### numeric_features_as_5_classes()
* Description: This function takes a numerical feature and adds a new columns to the dataset according to the feature's mean and 3 standard deviation levels. First finds the mean and standard deviation of the feature. Then seperates the feeature to 5 classes. First labels values that are less than mean as 0, then leabels values that are higher than mean but less than mean + std as 1 and goes like that until the 4 label. In 4 label function labels all values that are bigger than mean + 3std as 4.
* Note: Label values' types are string. 
* Parameters:
1. data: Which data fucntion is going to use.
    * Value Type: Pandas dataframe
1. features: List of data features.
    * Value Type: List
* Return: Data

###  categorical_features_as_binary()
* Description: This function takes a categorical feature and adds a new column to data according to the feature's most frequent value. To do that function finds the most frequent value and labels the values that are same with most frequent value as 1 and others as 0. 
* Parameters:
1. data: Which data fucntion is going to use.
    * Value Type: Pandas dataframe
1. features: List of data features.
    * Value Type: List
* Return: Data


* **Total Number of Functions:** 13

* **You can see some examples for this library:** 
* https://www.kaggle.com/mrhippo/house-price-prediction-and-analysis-with-dsh
* https://www.kaggle.com/mrhippo/titanic-prediction-and-analysis-with-dsh