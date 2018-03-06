## Implementation details (Python)
Prophet has a very simple interface. It uses sklearn model API. The main component is the prophet class that has the methods 'fit' and 'predict' that are analogous to sklearn API.

### Input
The input to the method needs to be a dataframe of two columns. The first column contains the date in date or datetime. The second column is the feature we intend to predict over time. Note that the second column needs to be numeric. The data that is given as input to the Prophet should contains columns with names 'ds', 'y' respectively and nothing other than that. If you name the columns anything other than them, call to the fit method throws as KeyError.

### Creating the model
The model is created using the prophet class available in the package. The class takes several arguments which will be discussed later. The arguments have default values, which means we can use default values for the arguments by passing nothing.

### Fitting the model to the data
This can be done using the fit function.

### Preparing for forecasting
The prediction is done on a dataframe with column ds (and not anything else) that has the dates for which prediction is to be made. This means we first create a dataframe with date column that contains the future dates. This dataframe can be created by a helper function, implemented in the Prophet class, called make_future_dataframe.

The make_future_dataframe function by default includes the dates from the history which can be changed using the parameted include_history=False.
The periods argument to the make_future_dataframe function is the number of days in future to predict. It creates the passed number of dates after the last date in dataframe.

The make_future_dataframe has another argument called freq which specifies the frequency at which we intend to predict. It is important to make the same frequency forecasts as the frequency of the data that is being fit to the prophet, otherwise the seasonality components kick in and often result in overfitting or unexpected trends.

### Forecasting
The forecast results can be obtained using the predict method availble in the Prophet class. The predict method will assign each row (date) in the created dataframe a predicted value which it names yhat. Along with the predicted value it assigns It assigns trends, seasonalities, daily, weekly, yearly trends and their confidence intervals.

### Plotting
There is a plot function implemented in the Prophet class which takes input the predicted dataframe(in this case the forecast dataframe).

Prophet provides another provision to plot the individual components using the method plot_components().
