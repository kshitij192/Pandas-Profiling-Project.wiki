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
We can generate report through two interfaces-through widgets and through a HTML report.But here we will generate report through HTML file.
#### Start by importing packages such as-pandas and pandas profiling-
`import pandas as pd`<br/>
`from pandas_profiling import ProfileReport`<br/>
#### For reading data from specified file follow the given command(give extension accordingly depending on the file type)-
`df=pd.read_csv(r"covidindia.csv")`
#### Forming dataframe-
`data=pd.DataFrame(df)`<br/>
#### Forming profile report and saving as html file with output file name 'CovidIndia.html'
`profile=df.profile_report()`<br/>
`profile.to_file(output_file='CovidIndia.html',plot={"dpi": 800, "image_format": "png"})`<br/>

Now we can see that the it generates profile reports from a pandas **Dataframe** with the file name covidindia in the form of HTML file.Through `profile.to_widgets` the HTML report can be included in a Jupyter notebook.We can also obtain a json file through _.json_ extension.We can also specify the resolution and format of the image.

For large datasets we use minimal mode-This is a default configuration that disables expensive computations (such as correlations and duplicate row detection).<br/>
Syntax-<br/>
`profile = ProfileReport(df, minimal=True)`<br/>
`profile.to_file("CovidIndia.html")`<br/>

We can also select a sample of data to generate a profile report.For example-to select the first n rows of data if actual data is too large,
## Analysis of Profile Report
### pandas_profiling extends the pandas DataFrame with df.profile_report() for quick data analysis.

**Reproduction**:Analysis started,Analysis finished,Duration,Version,Command line,Download configuration<br/>
**Warnings**<br/>
**Type inference**: detect the types of columns in a dataframe such as categorical and numerical.<br/>
**Dataset statistics**: Number of variable,Number of observation,Missing cells,Missing cells(%),Duplicate rows,Duplicate rows(%),Total size in memory 
Average record size in memory<br/>
**Essentials**: type,unique values,missing values,infinite<br/>
**Quantile statistics**: minimum value,5th percentile,Q1,median,Q3,95th percentile,maximum,range,interquartile range<br/>
**Descriptive statistics**: mean,standard deviation,variance,sum,median absolute deviation,coefficient of variation,kurtosis,skewness<br/>
**Most frequent values**<br/>
**Histogram**<br/>
**Extreme Values**:minimum and maximum five values<br/>
**Correlations**: Spearman,Pearson,Kendall matrices,Phik<br/>
**Missing values matrix,count,heatmap**<br/>
## Pandas profiling disadvantages
The main disadvantage of pandas profiling is its use with large datasets. With the increase in the size of the data the time to generate the report also increases a lot.

**_For more reference visit:https://pandas-profiling.github.io/pandas-profiling/docs/master/rtd/_**



 




