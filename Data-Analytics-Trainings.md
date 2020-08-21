1. Difference between firehose and Kinesis Streams : 

- Firehose is fully managed, it scales automatically 
- Firehose can send data to S3, Redshift & ES vs Stream which can send to more services


- Using Kinesis Stream you need to managed shards manually 
- Kinesis Streams can store data for up to 7 days (it belongs to **Domain 2.0: Storage**) vs Firehose 
- Use Kinesis Streams if you want to customize processing with streaming data

2. Amazon Redshift is a datawarehouse which can handle complex analytic queries running with minimal latency

3. S3 is commonly used as Datalake and Reshift as data warehouse. The Business intelligence dashboard tool is QuickSight. 