The wiki_stats.py is a self-contained Spark Python file, so it can be run locally or in an IDE as long as you have Python setup to include Apache Spark.  



**To run on Amazon EMR:**  
  For spark-submit options enter:  
`    --packages org.apache.hadoop:hadoop-aws:2.7.2,com.databricks:spark-csv_2.10:1.0.3 --py-files /home/hadoop/operations.py`  
  For application location, enter where you put wiki_stats.py on the master node, for example:  
`    /home/hadoop/wiki_stats.py`
