In cluster that we have, we cannot simply add package file to Jupyter notebook. Here is an example on how to download the packages and put it into HDFS.

First, we can download repository, for example `titipata/pubmed_parser` that we will use in this case

```bash
git clone https://github.com/titipata/pubmed_parser
```

In the repository, run this line to create `egg` file:

```
python setup.py bdist_egg
```

It will put `egg` file in `pubmed_parser/dist` folder e.g. `pubmed_parser-0.1.dev0-py3.5.egg`

Now, we can put this `egg` file into Hadoop DFS using 

```bash
hdfs dfs -put pubmed_parser-0.1.dev0-py3.5.egg /user/deacuna/eggs/
```

You can list all `eggs` file using `hdfs dfs -ls /user/deacuna/eggs/` 

And in Spark notebook, we can add this following line to include `egg` file

```python
sc.addPyFile('hdfs:///user/deacuna/eggs/pubmed_parser-0.1.dev0-py3.5.egg')
```