# Home Sales Analysis with PySpark

This project uses Spark SQL to analyze 33,287 home sales and test how data storage and caching affect query time. The notebook calculates average sale prices by sale year, year built, and property features, then benchmarks one query across three ways of reading the same data.

## Benchmark results

The benchmark groups homes by view rating, keeps ratings with an average sale price of at least $350,000, and sorts by rating. All three versions returned the same 50 rows, in the same order.

| Data source | Median query time |
| --- | ---: |
| Uncached CSV | 224 ms |
| Parquet partitioned by year built | 197 ms |
| Cached CSV | 153 ms |

Caching reduced median query time by about 32% compared with uncached CSV. These are local results from six timed runs per version after warm-up using PySpark 4.0.1 with two worker threads. The timings exclude cache creation and Parquet conversion. The query does not filter by year built, so this test does not isolate the benefit of partitioning.

## Run the notebook

Open [Home_Sales.ipynb](Home_Sales.ipynb) in Jupyter with Java, PySpark 4.0.1, and `findspark` installed. If `findspark` can’t locate Spark, set `SPARK_HOME` to your Spark installation. Run the cells in order. The notebook fetches the coursework CSV from Amazon S3 and writes the Parquet output to `p_home_sales`. It includes a single timed pass per version; the table above comes from a separate repeated benchmark.
