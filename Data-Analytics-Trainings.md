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

Glue : 

6. It's possible to enable job metrics in AWS Glue in other to estimate the number of Data processing Units (DPUs) that can be used to scale out an AWS Glue Job. **https://docs.aws.amazon.com/glue/latest/dg/monitor-debug-capacity.html**
