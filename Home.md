# Apache Spark:
Apache Spark is a fast and general-purpose cluster computing system. It provides high-level APIs in Java, Scala, Python and R, and an optimized engine that supports general execution graphs. It also supports a rich set of higher-level tools including Spark SQL for SQL and structured data processing, MLlib for machine learning, GraphX for graph processing, and Spark Streaming.

### Installations:
* Java 8 needs to be installed on native machine.
* Scala needs to be installed on Native machine.
* Intellij with Scala Plugin needs to be installed.
* sbt installation required.
* Spark shell needs to be installed (not required for ICP though)

### Limitations:
* Scala and apache-sparkcore dependencies are tightly coupled, any miss in the version will result in downloading dependecies error. 
* All the implementation for the ICPs are done reading the local file, not from HDFS.


## ICP Problems:

## 1. Spark Programming:   
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. Present your use case in map reduce paradigm as shown below (for word count)

### * Word Count  
This problem is about dealing the word count from the values from the input text file and then writing it to the output directory.  
Algorithm:  
algorithm applies transformations like flatmap and map to do the mapper part adding 1 against all the words, which then uses transformation as reduceByKey to further reduce and do the count. Actions would be it saves files as text.  
Inputs:  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/in_wordcount_Screenshot%20from%202019-10-15%2018-02-00.png)  
output:  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/out_wordcount_Screenshot%20from%202019-10-15%2017-58-22.png)  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/out_wordcount_Screenshot%20from%202019-10-15%2017-59-01.png)  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/out_wordcount_Screenshot%20from%202019-10-15%2017-59-08.png)

### * Inverted Index  
Inverted Index problem is about mapping the words that are not in stopwords repetetion in each documents and the name of the document they are repeated in.  
Algorithm:  
algorithm reads the stop words and then applies filter to not count these stop words and then read the whole pages of the files and then map one against other to get the final word repetetions level in each file and then finally maps the word, repetetions and file name.    
Inputs:  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/in_inverted_Screenshot%20from%202019-10-15%2018-02-47.png)  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/in_inverted_Screenshot%20from%202019-10-15%2018-02-55.png)  
output:  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/out_inverted_Screenshot%20from%202019-10-15%2018-03-21.png)  
  
### * Grouping With Managers  
Every manager would have reporting employees who would be grouped as with managers and then printed into output directory.  
Algorithm:  
algorithm applies map to split out each key and value from the input read text file and then applies groupByKey to map the reporting employees to the managers.  
Inputs:  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/in_group_Screenshot%20from%202019-10-15%2018-06-18.png)  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/in_group_Screenshot%20from%202019-10-15%2018-06-30.png)  
  
output:  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/out_group_Screenshot%20from%202019-10-15%2018-06-46.png)
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/out_group_Screenshot%20from%202019-10-15%2018-06-53.png)
## 2. Secondary Sorting:   
Secondary Sorting in Map ReduceSecondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.  
Algorithm:  
algorithm reads the key values based values and then maps to the RDD using trasnformation logic map and then followed by the usage of the list to club the values with same key and then sort them out before writing to the final output. The partition logic is used as HashPartioner of value 10 (at the time of transformation) using **partionBy**.      
inputs:  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/in_secondary_Screenshot%20from%202019-10-15%2018-09-04.png)
outputs:  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/out_secondary_Screenshot%20from%202019-10-15%2018-09-16.png)  
![](https://github.com/charantej224/icp8_bigdata_hadoop_spark/blob/master/images/out_secondary_Screenshot%20from%202019-10-15%2018-09-45.png)  