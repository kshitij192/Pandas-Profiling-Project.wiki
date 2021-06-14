# Pandas Profiling
Pandas profiling is an open source Python module with which we can quickly do an exploratory data analysis with just a few lines of code. Besides, if this is not enough to convince us to use this tool, it also generates interactive reports in web format that can be presented to any person.In short, what pandas profiling does is save us all the work of visualizing and understanding the distribution of each variable. It generates a report with all the information easily available.
## Installation
### Using pip
#### Install using pip package manager by running-
`pip install pandas-profiling`
### Using conda
#### Install using the conda package manager by running-
`conda install -c conda-forge pandas-profiling`
## Getting Started
#### Start by importing packages such as-pandas and pandas profiling
`import pandas as pd`<br/>
`from pandas_profiling import ProfileReport`<br/>
#### For reading data from specified file follow the given command(give extension accordingly depending on the file type)-
`df=pd.read_csv(r"covidindia.csv")`
#### Forming dataframe-
`data=pd.DataFrame(df)`<br/>
#### Forming profile report and saving as html file
`profile=ProfileReport(df)`<br/>
`profile.to_file(output_file='covidindia.html')`

