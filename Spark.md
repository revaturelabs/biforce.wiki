## Spark Goals
## What is Spark?
>Apache Spark is a fast and general-purpose cluster computing system. It provides high-level APIs in Java, Scala, Python and R, and an optimized engine that supports general execution graphs. It also supports a rich set of higher-level tools including Spark SQL for SQL and structured data processing, MLlib for machine learning, GraphX for graph processing, and Spark Streaming. 
[Reference: Spark documentation](https://spark.apache.org/docs/latest/index.html)

## Why is Spark?
* Speed
* * In-memory processing
* Real-time processing
* Machine Learning Capabilities
* Rich Libraries
* * SparkSQL: Help porting existing data loads into a Spark backend with minimal rewriting of the application stack. Only SQL syntax needed.

## Indicators
Indicators represent a analysis on a single battery.
### Indicator 1
>Those who scored similarly(+/- 10) on verbal tests taken in period 1
###Steps to find indicator
1. Apply filters for indicator
2. Filter those score `+-10% points`
3. Output: `Sample Size | likelyhood Battery will fail (%)`


