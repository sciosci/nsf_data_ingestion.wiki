Cloudera's Spark distribution lags behind the official distributions of Spark. For example, the latest production-ready version of Spark supported by Cloudera is 1.6, and they have in _beta_ the version 2.0. But Spark is already in 2.1. So this guide will describe how to compile the latest version of Spark for Cloudera.

1. Download the source code of the latest version of Spark from https://spark.apache.org (At the time of writing this article, this version is 2.1)
2. Unzip it in one of the computers of your cluster.
3. Modify the `pom.xml` file in the root of the spark folder and add the following entry in the `repositories` tag.

```xml
<repository>
   <id>cloudera</id>
   <url>https://repository.cloudera.com/artifactory/cloudera-repos/</url>
</repository>
```
4. Find the version of Hadoop that Cloudera uses by running `hadoop version`. Typically, this would something like `Hadoop 2.6.0-cdh5.9.1`, where `2.6.0` is the Hadoop version and `cdh5.9.1` is the Cloudera version.
5. Install `maven` (you can see how to do this http://maven.apache.org/install.html)
6. Assuming that the version of Hadoop returned by the system is `2.6.0-cdh5.9.1`, then run the following command
``` bash
./dev/make-distribution.sh --tgz --name cdh5.9.1 -Pyarn \
-Phadoop-2.6 -Phadoop-provided \
-Dhadoop.version=2.6.0-cdh5.9.1 -Phive -Phive-thriftserver
```
replacing the versions accordingly
7. 
