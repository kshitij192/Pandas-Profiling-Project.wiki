# Pandas Profiling
Pandas profiling is an open source Python module with which we can quickly do an exploratory data analysis(EDA) with just a few lines of code. Besides, if this is not enough to convince us to use this tool, it also generates interactive reports in web format that can be presented to any person.In short, what pandas profiling does is save us all the work of visualizing and understanding the distribution of each variable. It generates a report with all the information easily available.Pandas allows importing data from various file formats such as CSV, JSON, Microsoft Excel.<br/>

**Exploratory Data Analysis**-In statistics, exploratory data analysis is an approach of analyzing data sets to summarize their main characteristics, often using statistical graphics and other data visualization methods. A statistical model can be used or not, but primarily EDA is for seeing what the data can tell us beyond the formal modeling or hypothesis testing task.<br/>
One of the nice points of the generated report is the warnings that appear at the beginning. It tells us the variables that contain NaN values, variables with many zeros, categorical variables etc.Pandas Profilling is a very nice package which can help to those who are new to Data Science and can start their carrier by exploring these generated report and learn many new terms about statistics.
## Installation of pandas and pandas-profiling package
### Using pip
#### Install using pip package manager by running-
`pip install pandas`
`pip install pandas-profiling`
### Using conda
#### Install using the conda package manager by running-
`conda install -c conda-forge pandas`
`conda install -c conda-forge pandas-profiling`
## Getting Started
We can generate report through two interfaces-through widgets and through a HTML report.But here we will generate report through HTML file.
#### Start by importing packages such as-pandas and pandas profiling-
`import pandas as pd`<br/>
`from pandas_profiling import ProfileReport`<br/>
#### For reading data from specified file follow the given command(give extension accordingly depending on the file type)-
`df=pd.read_csv(r"covidindia.csv")`
#### Forming profile report and saving as html file with output file name 'CovidIndia.html'
`profile=df.profile_report(title="Covid India Dataset",plot={"dpi": 800, "image_format": "png"})`<br/>
`profile.to_file(output_file='CovidIndia.html')`<br/>

Now we can see that the it generates profile reports with the file name covidindia in the form of HTML file.Through `profile.to_widgets` the HTML report can be included in a Jupyter notebook.We can also obtain a json file through _.json_ extension.We can also specify the resolution and format of the image.<br/>

For large datasets we use minimal mode-This is a default configuration that disables expensive computations (such as correlations and duplicate row detection).<br/>
Syntax-<br/>

`profile = ProfileReport(df, minimal=True)`<br/>
`profile.to_file("CovidIndia.html")`<br/>

We can also select a sample of data to generate a profile report.For example-to select the first n rows of data if actual data is too large.
## Analysis of Profile Report-Here we are going to learn almost everything about profile report.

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
**Correlations**: Spearman,Pearson,Kendall,Phik<br/>
**Missing values matrix,count,heatmap**<br/>

Meanings of some of the important terms in report:


So,here we are going to analyse about the various information about covid-19 in India and can get a wonderful results through pandas-profiling package. 
## Conclusion
Hence pandas-profiling is a good package but it cannot be used to solve all the problems as the information inside it is too much and sometimes we does not need that much information.Generally with the increase in the size of the data the time to generate the report also increases a lot and for that we should have a powerful computer for getting our work to be done faster.Sometimes we can also take sample of the data to analyse it and through generated report we can understand it and can take major decision about what will happen in future.

**_For more reference visit:https://pandas-profiling.github.io/pandas-profiling/docs/master/rtd/_**



 




