This is a step-by-step guide to run this project

## 1. Clone this repository
Quickly copy over this project along with all files

## 2. Ascertain list of tickers to download
The code refers to a defined list of tickers to query Yahoo! Financials.  Feel free to add or remove as you wish, however it is recommended to use the tickers contained in [this file](https://github.com/rianashwin/Forecasting-SPDR-Gold-Trust-ETF-Prices--PRD-/blob/main/DATA/List%20of%20Tickers.xlsx).

## 3. Recreate environment

We will need to install the required packages. We can easily do this using the yml file provided, and running the following within conda.

    conda env create -f environment.yml


## 4. Run pipeline

Once the packages have been installed, we can run the pipeline. 

First activate the environment accordingly. Navigate to the root folder of this project and then run the following:

    python .\CODE\DEVELOPMENT\RUN_PIPELINE.py

This script will run data acquisition, preprocessing, modelling, forecasting and saving results. Refer [here]() for further explanations.

The script will print messages in the console, updating details around forecasting horizon and validation errors. 

Once done, we can run the following to activate the Flask endpoint running in localhost:

    python .\CODE\DEVELOPMENT\GET_FORECASTS.py

We can test this endpoint by going to ht<span>tp://<span>127.0.0.1:5000/latest/all to get all forecasts or ht<span>tp://<span>127.0.0.1:5000/latest/1 to obtain forecast for t=1 (replace 1 with any number between 1 and 90 to obtain relevant forecast). Refer [here]() for further explanations.