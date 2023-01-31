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

**Q.What is Spark Streaming and what is it used for?**

Spark Streaming is a module in Spark that allows real-time data processing. It's used for processing data streams in real-time, such as log data, sensor data, and social media feeds.

**Q.What is a Spark cluster manager and what are the different types of cluster managers available?**

Ans:  Spark cluster manager is responsible for managing the allocation of resources and scheduling of tasks in a Spark cluster. Different types of cluster managers include: Standalone, Apache Mesos, Apache Hadoop YARN, and Kubernetes.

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

**Q. How to optimize spark jobs ?**

Ans:
* Data partitioning
* Data caching
* Compression
* Broadcast variables
* Executor memory configuration
* Use of SparkSQL and Dataframes
* Reuse of RDDs and persist them
* Reduce the number of shuffles
* Parallelism level configuration
* Use vectorized operations and column pruning.

**Q.what is Executor memory configuration in spark and how it can improve performance ?**

Ans:
Executor memory configuration in Apache Spark refers to the amount of memory allocated to each executor that runs on a worker node in a cluster. By optimizing the executor memory, you can improve the performance of Spark applications by allowing them to store more data in memory and reducing disk I/O.

When you set the executor memory higher, Spark can cache more data in memory, which can speed up future processing. However, if the executor memory is set too high, it can lead to increased garbage collection overhead and negatively impact performance.

To optimize executor memory configuration, you should consider factors such as the size of your data and the number of cores available in your cluster. A general guideline is to allocate 60-70% of available memory to the executor, leaving the rest for overhead.

You can configure executor memory in Spark through the spark.executor.memory configuration property in the Spark configuration file or by setting the --executor-memory command-line option when you start a Spark application.

**Q.How do Parallelism level configuration optimize spark job and how to configure them ?**

Ans :
* Parallelism level configuration in Spark refers to the number of parallel tasks that can be executed concurrently within a single stage of a Spark application. Increasing the parallelism level can improve the performance of Spark jobs by distributing the processing workload across multiple cores, reducing processing time.

* To configure the parallelism level, you can set the "spark.default.parallelism" configuration property in the Spark configuration file or the --conf spark.default.parallelism command-line option. The ideal value for the parallelism level depends on several factors, including the number of cores available in your cluster, the size of your data, and the type of operations being performed.

* A good starting point is to set the parallelism level equal to the total number of cores in your cluster divided by the number of executors. However, you may need to experiment to determine the optimal value, as it can vary depending on the specifics of your environment and the workload of your Spark job.

* It's important to note that setting the parallelism level too high can lead to increased overhead and decreased performance, while setting it too low can limit the processing capacity of your Spark job.

Shuffling in Spark refers to the process of redistributing data across different partitions to support certain operations, such as grouping, joining, and aggregating data. While shuffling is an essential aspect of Spark's processing model, it can also be a performance bottleneck, as it requires significant I/O and network resources.

**Q. How Reducing number of shuffles help in optimize spark job ?**
Ans : Reducing the number of shuffles in a Spark job can help optimize performance by reducing the amount of I/O and network overhead. This can be achieved by:

* Minimizing the number of transformations that require shuffling, such as reduceByKey and groupByKey.
* Using operations that avoid shuffling where possible, such as map and filter.
* Repartitioning data appropriately to minimize the need for shuffling.
* Combining multiple operations into a single stage to reduce shuffling overhead.
* Using broadcast variables to distribute small lookup tables to all executors instead of shuffling the data.
By reducing the number of shuffles, you can improve the performance of your Spark job by reducing I/O and network overhead, and by allowing Spark to process data more efficiently.

**Q. what is column pruning in spark and how it helps in optimize spark job ?**

Ans : Column pruning in Spark refers to the process of selecting only the relevant columns from a data source that are required to support the operations in a Spark job, rather than processing the entire dataset. This optimization technique can significantly improve the performance of Spark jobs by reducing the amount of data that needs to be processed and stored in memory.

* By pruning unnecessary columns, Spark can use less memory, reduce disk I/O, and minimize network traffic, as it needs to transfer and process only the relevant data. Additionally, pruning columns can also improve query performance by reducing the time required to scan and filter the data.

* To enable column pruning in Spark, you need to use DataFrames or SparkSQL, as these APIs allow Spark to analyze the query plan and determine which columns are required for processing. The column pruning optimization is automatically performed by Spark, so there is no need for explicit configuration.

* It's important to note that column pruning can have a significant impact on performance, especially when working with large datasets, so it's a best practice to always use DataFrames or SparkSQL when processing data in Spark.

**Q. How to run spark jobs in parallel ?**

Ans : To run Spark jobs in parallel, you can follow these steps:

Partition your data: The first step to parallel processing in Spark is to partition your data into smaller chunks that can be processed independently. This is typically done by using the "repartition" or "coalesce" operations.

* **Set the parallelism level**: The parallelism level determines the number of parallel tasks that will be executed in a single stage of your Spark job. You can set the parallelism level using the "spark.default.parallelism" configuration property or the "--conf spark.default.parallelism" command-line option.

* **Configure the executor memory**: The executor memory determines the amount of memory that will be allocated to each executor running on a worker node. You can configure the executor memory using the "spark.executor.memory" configuration property or the "--executor-memory" command-line option.

* **Execute your Spark job**: Once you have partitioned your data and configured the parallelism level and executor memory, you can execute your Spark job by submitting it to the Spark cluster.

It's important to note that parallel processing in Spark requires a cluster of machines, so you will need access to a cluster or a cloud-based Spark service in order to run your jobs in parallel. Additionally, the optimal parallelism level and executor memory configuration will depend on the specifics of your environment and the workload of your Spark job, so you may need to experiment to determine the best settings.

**Q. What are the different kind of memory in spark ?**

Ans : In Spark, there are several types of memory used for various purposes:

**Executor memory**: This is the memory used by each executor process in a Spark cluster. It is used to store the data that is processed by the executor, as well as the overhead of the Spark execution engine. The executor memory is configurable and can be set using the "spark.executor.memory" configuration property.

**Driver memory**: This is the memory used by the Spark driver process, which is responsible for coordinating the execution of tasks across the Spark cluster. The driver memory is also configurable and can be set using the "spark.driver.memory" configuration property.

**Storage memory**: This is the memory used by Spark to cache the intermediate results of transformations, as well as the final results of actions. The storage memory is managed by Spark's storage layer, and is used to store RDDs and DataFrames in memory for fast access. The storage memory can be configured using the "spark.memory.storageFraction" and "spark.memory.fraction" configuration properties.

**Shuffle memory**: This is the memory used by Spark for shuffling operations, such as groupByKey, reduceByKey, and join. The shuffle memory is used to store the intermediate results of shuffling operations, and can be configured using the "spark.shuffle.memoryFraction" configuration property.

**Off-heap memory**: This is memory that is not part of the Java heap, and is used by Spark for storing large RDDs and DataFrames that cannot fit in the Java heap. Off-heap memory can be used to overcome Java heap size limitations, and can be configured using the "spark.memory.offHeap.enabled" and "spark.memory.offHeap.size" configuration properties.

It's important to properly configure the various memory settings in Spark to ensure optimal performance and to avoid out-of-memory errors.

Q. Frequently asked spark sql interview questions ?

Ans : Here are some of the most frequently asked questions in Spark SQL interviews:


These questions test the candidate's understanding of the fundamentals of Spark SQL, as well as their knowledge of the Spark SQL architecture, data processing and optimization, and security. The candidate's ability to explain complex concepts in a clear and concise manner, and their hands-on experience with Spark SQL, will also be important factors in determining their suitability for the role.

**Q.what does property spark.driver.maxResultSize does ?**

Ans :
The property "spark.driver.maxResultSize" in Apache Spark sets the maximum size of data that can be collected from the executors and returned to the driver as the result of an action. This setting is used to prevent the driver from running out of memory when collecting a large amount of data from the executors. The default value is typically 1 GB.

**Q.what does property spark.executor.instances does ?**

Ans:The property "spark.executor.instances" in Apache Spark sets the number of executor instances to launch for a Spark application. The number of executor instances determines the parallelism of a Spark application, as each executor runs multiple tasks concurrently. The default value is determined by the cluster manager (e.g. YARN, Mesos) used to launch the application.