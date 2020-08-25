1. Difference between firehose and Kinesis Streams : 

- Firehose is fully managed, it scales automatically 
- Firehose can send data to S3, Redshift & ES vs Stream which can send to more services


- Using Kinesis Stream you need to managed shards manually 
- Kinesis Streams can store data for up to 7 days (it belongs to **Domain 2.0: Storage**) vs Firehose 
- Use Kinesis Streams if you want to customize processing with streaming data

2. Amazon Redshift is a datawarehouse which can handle complex analytic queries running with minimal latency

3. S3 is commonly used as Datalake and Reshift as data warehouse. The Business intelligence dashboard tool is QuickSight. 

4. In order to increase high availability of Hbase data, we can use EMR FS to store data instead of HDFS and enable consistent view. In addition we can also create the cluster with multiples master nodes, and point the HBase root dir to S3 bucket. 

5. With Amazon Cloudwatch Subscriptiion you can get access to your logs in real time and push it in ES & Kibana for further investigation 

6. While building custom consumer always make sure that the parent shard completely before processing the child shards. This gives a guarantee on the order of messages. 

Glue : 

7. It's possible to enable job metrics in AWS Glue in other to estimate the number of Data processing Units (DPUs) that can be used to scale out an AWS Glue Job. **https://docs.aws.amazon.com/glue/latest/dg/monitor-debug-capacity.html**

RedShift : 

8. In other to efficiently load data in RedShift, it's recommended to proceed in two steps : 
     - the first step consist to choose a good distribution keys at the table creation as this will be used to load the data 
     - the second step consist to split the data to a multiple of the number of slices available on the cluster (eg : DS2.XL have 2 slices, DS2.8XL have 32 slices). You need to make sure that the split size is between 1 MB and 1 GB as Redshift doesn't take this in consideration. 