# Welcome to the SparkInterviewNotes wiki!
![image](https://user-images.githubusercontent.com/16176176/215335307-6e98c14f-8582-4153-8c01-5369d96346e4.png)![image](https://user-images.githubusercontent.com/16176176/215335380-ddd0e656-96f6-40d6-839a-dc7ad29d770d.png)
**Q.What are frequently asked interview question in spark ?**
**Q. What is Apache Spark and why is it used?**

Apache Spark is an open-source, big data processing framework designed for fast, large scale data processing and real-time analytics. It's used for processing large amounts of data across multiple nodes in a distributed computing environment.
**Q.What are the key features of Apache Spark?**

Key features of Spark include: in-memory computing, lazy evaluation, micro-batch processing, support for multiple programming languages, and a flexible API.
**Q.How does Spark compare to Hadoop MapReduce?**

Spark is faster than Hadoop MapReduce due to its in-memory computing capability. Spark also supports real-time data processing and provides a more user-friendly API compared to MapReduce.
**Q.What is RDD in Spark?**

RDD (Resilient Distributed Dataset) is the core abstraction in Spark for representing distributed datasets. It's an immutable, partitioned collection of elements that can be processed in parallel.
**Q.What are the different types of transformations in Spark?**

Types of transformations in Spark include: map, filter, flatMap, union, and groupByKey.
**Q.What is Spark SQL and what is it used for?**

Spark SQL is a module in Spark that provides an interface for working with structured data using SQL-like queries. It's used for querying large data sets stored in Hadoop Distributed File System (HDFS), Apache HBase, or other data sources.
What is Spark Streaming and what is it used for?

Spark Streaming is a module in Spark that allows real-time data processing. It's used for processing data streams in real-time, such as log data, sensor data, and social media feeds.
**Q.What is a Spark cluster manager and what are the different types of cluster managers available?**

A Spark cluster manager is responsible for managing the allocation of resources and scheduling of tasks in a Spark cluster. Different types of cluster managers include: Standalone, Apache Mesos, Apache Hadoop YARN, and Kubernetes.




**Q. What is spark ?**

Apache Spark is an open-source, distributed computing system used for big data processing and analytics. It was designed to handle large-scale data processing tasks, such as those encountered in big data and machine learning applications, more efficiently than traditional big data systems like Hadoop MapReduce.

Spark provides a fast and flexible data processing framework that can be used for a variety of tasks, including:

* Batch Processing: Spark can process large datasets in batch mode, making it a good fit for tasks like data extraction, transformation, and loading (ETL) and data warehousing.

* Stream Processing: Spark supports real-time stream processing, allowing it to handle data in motion, such as log data or social media feeds, in near-real-time.
* Machine Learning: Spark provides a scalable machine learning library, MLlib, which can be used to build and deploy large-scale machine learning models.

* Graph Processing: Spark provides a graph processing library, GraphX, which can be used to analyze and manipulate graph-structured data, such as social networks.

* Spark's key strengths include its fast in-memory data processing capabilities, its ability to scale across a cluster of commodity hardware, and its support for a wide range of programming languages, including Scala, Python, and Java.

**Q. What is the difference between action and transformation in spark ?**

In Apache Spark, an action and a transformation are two distinct types of operations that can be performed on RDDs (Resilient Distributed Datasets) or DataFrames.

* Transformation: A transformation is a operation that produces a new RDD/DataFrame from an existing one. Transformations are lazy operations in Spark, meaning that they do not produce any results until an action is called. Examples of transformations include map, filter, and reduce.

* Action: An action is an operation that returns a value to the driver program or writes data to an external storage system. Actions trigger the computation of transformations, causing the RDD/DataFrame to be evaluated. Examples of actions include count, first, collect, and saveAsTextFile.

  In summary, transformations define a set of operations to be performed on an RDD/DataFrame, but the actual computation does not occur until an action is called. Actions are the operations that initiate the computation of the transformations and produce a result.

**Q. Describe spark architecture ?**

Apache Spark's architecture is a combination of several components that work together to provide a fast and flexible platform for large-scale data processing. Here are the key components of Spark's architecture:

* Spark Core: The Spark Core is the foundation of the Spark architecture and provides the basic functionality for Spark, including the task scheduler, memory manager, and the Resilient Distributed Dataset (RDD) API.

* Spark SQL: Spark SQL is a module for structured data processing that allows you to query data using SQL as well as the Spark API. It includes the DataFrame API, which provides a programmatic interface for working with structured data.

* Spark Streaming: Spark Streaming is a module for real-time stream processing that allows you to process data in real-time as it arrives. It provides a high-level API for processing streaming data, including windowing and state management.

* Spark MLlib: Spark MLlib is a module for machine learning that provides a library of algorithms for data analysis, including classification, regression, clustering, and recommendation.

* Spark GraphX: Spark GraphX is a module for graph processing that provides a high-level API for graph analytics, including graph algorithms and graph data structures.

* Cluster Manager: Spark can run on a variety of cluster managers, including standalone clusters, Apache Mesos, Apache Hadoop YARN, and Kubernetes. The cluster manager is responsible for allocating resources, such as CPU, memory, and network bandwidth, to the Spark application.

   In summary, Spark's architecture is designed to provide a fast and flexible platform for large-scale data processing by combining a powerful core, several modules for different data processing tasks, and a variety of cluster managers for resource allocation.

**Q. Describe the difference between persistence and broadcast ?**

In Apache Spark, "**persistence**" refers to the process of storing an RDD or Dataset in memory or disk so it can be reused efficiently across parallel operations. Persisted RDDs can be unpersisted when they are no longer needed.

On the other hand, "**broadcast**" is a mechanism to efficiently send a read-only variable to all worker nodes, so they can access it without needing to send the data over the network multiple times. This is useful for data that is small enough to fit in memory, but too large to fit on the stack of each worker node.
