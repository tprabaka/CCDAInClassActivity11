# Handson-L11-AWS-Core-Services
---
## **Prerequisites**

- Need to create a AWS account

## **Setup Instructions**

### **1. Project Structure**

```
CCDAInClassActivity11/
├── CSV Output/*
├── queries/
│   ├── Query1
│   ├── Query2
│   ├── Query3
│   ├── Query4
|   └── Query5
├── CloudWatch_Logs
└── README.md
```
- **CloudWatch_Logs.py/**: Screen of cloudwatch logs when web scraping using glue.  
- **queries/**: Screenshot of queries I used to ge tthe CSV files
- **CSV Output/**: CSV of results from the queries
- **README.md**: Assignment instructions and guidelines.

## **Overview**

In this assignment, I created an S3 bucket, load a CSV file into S3, set up an IAM role, create a
Glue crawler to crawl raw data, and use Athena to query the crawled database.

## **Objectives**

By the end of this assignment, I was able to use AWS and work with a few fundamental services to query a database.

1. Configure Amazon S3 Buckets to load raw data and store the processed data.
2. Create an IAM role with S3 and Glue access for the crawler that will be created next.
3. Create a crawler in Glue Studio to auto-load the raw data into tables.
4. Run the Crawler and open CloudWatch to monitor its status.
5. Open Athena Editor to query the Database that has been crawled using the Glue crawler.

---

## **Outputs**

I took screenshots of the queries and it is avaialble in queries folder and the results of the queries are there in the CSV Output.

1. Task 1 - Query1

2. Task 2 - Query2

3. Task 3 - Query3

2. Task 4 - Query4

2. Task 5 - Query5

---
## **Errors and Resolutions**

- Faced some issues with the SQL queries as I did not use the correct key word but got resolved.