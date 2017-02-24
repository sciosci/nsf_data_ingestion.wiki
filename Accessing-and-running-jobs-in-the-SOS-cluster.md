# SOS Cluster

The Science of Science cluster provides access to Hadoop and Spark. It currently has 6 computers totalling 176 cores and 386 GB of RAM.

# Access

## Jupyterhub

There is a [Jupyterhub](https://github.com/jupyterhub/jupyterhub) instance running in https://ist-deacuna-s1.syr.edu:8000. This address has a self-signed SSL certificate and therefore browsers will warn you that it is not secure. You should ignore this warning and continue to the website.

The Jupyterhub server will ask you for the username and password that you have in the S1 server. The encryption with SSL will prevent people spying on the network to see that information. Once logged in, you will see your home directory and you will be able to create Jupyter notebooks.

Currently, there are two _kernels_ available to launch:

1. Python 3.5
2. Scala 2.11

# Spark on Jupyter notebook with Python kernel

To connect to the cluster within a Jupyter notebook, follow these steps:

1) Set the `SPARK_HOME` environmental variable to `/opt/cloudera/parcels/CDH-5.8.0-1.cdh5.8.0.p0.42/lib/spark`
```python
import os
os.environ['SPARK_HOME'] ="/opt/cloudera/parcels/CDH-5.8.0-1.cdh5.8.0.p0.42/lib/spark"
```
2) Find Spark package and configurations in the system
```python
import findspark
findspark.init()
```
3) Create `SparkConf` object. _Please be mindful that there are several users using the system_ You can request more than the example below

```python
import pyspark
conf = pyspark.SparkConf().\
    setAppName('test_app').\
    set('spark.yarn.appMasterEnv.PYSPARK_PYTHON', '/home/deacuna/anaconda3/bin/python').\
    set('spark.yarn.appMasterEnv.PYSPARK_DRIVER_PYTHON', '/home/deacuna/anaconda3/bin/python').\
    setMaster('yarn-client').\
    set('executor.memory', '500m').\
    set('spark.yarn.executor.memoryOverhead', '4098').\
    set('spark.sql.codegen', 'true').\
    set('spark.yarn.executor.memory', '500m').\
    set('yarn.scheduler.minimum-allocation-mb', '500m').\
    set('spark.dynamicAllocation.maxExecutors', '3').\
    set('jars', 'hdfs://eggs/graphframes-0.1.0-spark1.6.jar').\
    set('spark.driver.maxResultSize', '4g')
```

The most important option is to limit the number of executors `spark.dynamicAllocation.maxExecutors` and the memory used by each executor `executor.memory`. You can increase these values, but again be mindful of other users.

4) Create the Spark context and Hive context from these configurations

```python
from pyspark.sql import SQLContext, HiveContext
sc = pyspark.SparkContext(conf=conf)
sqlContext = HiveContext(sc)
```
After running these lines, you should be able to access the dashboard http://ist-deacuna-s1.syr.edu:4040 

You can now use the `sc` variable to access the cluster.

## Hadoop Distributed File System (HDFS)

There is a Hadoop File system in the SOS cluster. For example, you can access the `PUBMED` publications as follows

```python
pubmed_df = sqlContext.read.parquet('/user/deacuna/s2/medline_lastview.parquet')
# then, display the first couple of entries
pubmed_df.show()
```

Remember to release the resources at the end of your script:

```python
sc.stop()
```


## Launch Spark 2.0

Cloudera recently released a version of [Spark 2.0](https://spark.apache.org/docs/2.0.0/) that installed in the cluster. 

To run it, you need to specify a different `SPARK_HOME`:

```python
import os
os.environ['SPARK_HOME'] ="/opt/cloudera/parcels/SPARK2/lib/spark2"
import findspark
findspark.init()
```

And to launch cluster, the options are different now

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.\
    appName("MEDLINE-TFIDF").\
    enableHiveSupport().\
    config('spark.yarn.appMasterEnv.PYSPARK_PYTHON', '/home/deacuna/anaconda3/bin/python').\
    config('spark.yarn.appMasterEnv.PYSPARK_DRIVER_PYTHON', '/home/deacuna/anaconda3/bin/python').\
    getOrCreate()
```

There is no more `SparkContext` and `SQLContext`. Now, it's all `SparkSession`. For example, you can use `spark` to read from a parquet file

```python
medline_df = spark.read.parquet("/user/deacuna/s2/medline_lastview.parquet")
```

## Launch custom Spark 2.1

Spark 2.1 is not officially supported by Cloudera at all. But there is a custom version in the cluster that can be used. To access this version, simply change the path to the `SPARK_HOME` while calling `findspark.init` as follows:

```python
import findspark
findspark.init('/opt/spark-2.1.0-bin-cdh5.9.1/')
```

and then create the Spark context as follows:

```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.getOrCreate()
```

If you are running out of memory in the driver or executor, or you need to return more memory to the driver, you can ask for more resources to Yarn as follows (but please be gentle):

```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.\
    config('spark.executor.memory', '5g').\
    config('spark.driver.memory', '5g').\
    config('spark.driver.maxResultSize', '3g').\
    config('spark.dynamicAllocation.maxExecutors', 20).\
getOrCreate()
```

where:

1. `spark.executor.memory` would be the memory allocated to each executor
2. `spark.driver.memory` would be the memory allocated to the driver (when you need to manipulate big datasets in the client for example)
3. `spark.driver.maxResultSize` if the executor need to return a big dataset, you want to increase this value (e.g., after doing an `rdd.collect()`
4. `spark.dynamicAllocation.maxExecutors` how many executors maximum you want Yarn to allocate. **please be mindful of other people using the cluster**

## Using external packages

Sometimes you want to extend the capabilities of Spark by loading custom packages on demand. For example, one useful such package is spark-xml (https://github.com/databricks/spark-xml) or graphframes (https://graphframes.github.io/index.html).

To load this packages, you need to modify the environmental variable `PYSPARK_SUBMIT_ARGS` in the following way. For example, if you want to read XML files, you need the package spark-xml. You need to run the following lines *before* creating the Spark session:

```python
import os
import findspark
os.environ['PYSPARK_SUBMIT_ARGS'] = "--packages com.databricks:spark-xml_2.11:0.4.1 pyspark-shell"
findspark.init('/opt/spark-2.1.0-bin-cdh5.9.1/')

spark = SparkSession.builder.\
    appName("MEDLINE-TFIDF").\
    enableHiveSupport().\
    config('spark.yarn.appMasterEnv.PYSPARK_PYTHON', '/home/deacuna/anaconda3/bin/python').\
    config('spark.yarn.appMasterEnv.PYSPARK_DRIVER_PYTHON', '/home/deacuna/anaconda3/bin/python').\
    getOrCreate()
```

Now, you would be able to read XML files in HDFS as follows:

```python
df = spark.read.format('com.databricks.spark.xml').options(rowTag='book').load('books.xml')
```

Read more about other options of Spark XML here https://github.com/databricks/spark-xml


