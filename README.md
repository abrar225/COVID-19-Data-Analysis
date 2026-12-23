<img src=".github/project-cover.svg" width="100%" alt="COVID-19 Analysis, with a case curve being drawn and a forecast opening out from it">

# COVID-19 Data Analysis

One notebook that follows COVID-19 case trends, compares three ways to predict them and looks 30 days ahead.

[Open the notebook](this_is_my_project_complete_this_so_i_can_export_.ipynb) · [Run it in Colab](https://colab.research.google.com/github/abrar225/COVID-19-Data-Analysis/blob/main/this_is_my_project_complete_this_so_i_can_export_.ipynb)

## What it covers

1. **Prepare:** download the case and death records, then smooth the daily numbers.
2. **Explore:** chart how cases and deaths changed over time.
3. **Compare:** linear regression, a random forest and ARIMA (2,1,2), measured with MAE, RMSE and R².
4. **Forecast:** project 30 days ahead with ARIMA and show the confidence range.
5. **Discuss:** what a forecast like this could mean for hospital planning.

The notebook picks ARIMA because it follows the time series directly and gives a confidence range.

## Run it

Colab needs no setup. On your own computer:

```bash
git clone https://github.com/abrar225/COVID-19-Data-Analysis.git
cd COVID-19-Data-Analysis
pip install jupyter numpy pandas matplotlib seaborn scikit-learn statsmodels
jupyter notebook
```

Run the cells from top to bottom. An early cell downloads the data, so you need a connection.

## Read the results with care

This is a study of past data. Don't use it for current health decisions.
