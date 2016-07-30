Welcome to the wiki_stats wiki!

This project parses wikipedia page view statistics. Currently it ranks wikipedia pages based on how many views they had within an hourly, daily, monthly, or yearly time frame using [Apache Spark](http://spark.apache.org/). It also plots the ranks using the [python seaborn package](https://stanford.edu/~mwaskom/software/seaborn/).  
The log data can be obtained from these sources:  
*   https://aws.amazon.com/datasets/wikipedia-traffic-statistics-v2/
*   https://aws.amazon.com/datasets/wikipedia-page-traffic-statistic-v3/
*   https://dumps.wikimedia.org/other/pagecounts-raw/


This project demonstrates a number of important and hard to find programming techniques:  
* Parsing the file name of the input and creating columns of data from the file names using Spark's input_file_name method.
* Using Spark Window and dense_rank modules to rank ordered data within categories. The categories are time frames in this case.
* Tokenizing, porting, and removing stop words from a Spark DataFrame column.



***

Files included in this project are:  

**[wiki_stats.py](https://github.com/ari99/wiki_stats/blob/master/wiki_stats.py)** - The main script to submit to spark. Calls the methods in operations.py. Saves ranking csv's into s3 for hourly, daily, monthly, and yearly timeframes.  
**[operations.py](https://github.com/ari99/wiki_stats/blob/master/operations.py)** - Contains most of the logic.  
**[plotter.py](https://github.com/ari99/wiki_stats/blob/master/plotter.py)** - Plots the csv files created by wiki_stats.py. See the plots wiki page.



