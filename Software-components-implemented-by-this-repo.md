# Components Implemented/Provisioned

| Component | Technology | Notes |
|:--------- |:---------- |:----- |
| Data Model | - | Created data model. Customer, Merchant, Gift Card, Gift card transaction log |
| Object Store | Amazon S3 | Created S3 bucket, loaded CSV test data as per data model |
| Data Warehouse | Amazon Redshift | Provisioned an Amazon Redshift cluster. Data has been loaded |
| Data Load Scripts | SQL | Copies CSV files from S3 into Amazon Redshift |
| REST APIs | Spring Boot | Execute queries against Amazon Redshift and return results |

See [Architecture](https://github.com/arunkpatra/athena/blob/master/ARCHITECTURE.md) for details.
