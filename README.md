# Salesforce: Close Old Opportunities

A Salesforce Apex batch job that automatically closes opportunities that have been open for over 2 years.

## Features

- ✅ Bulk processing following Salesforce best practices
- ✅ Comprehensive error handling
- ✅ Email notifications with job summary
- ✅ 100% test coverage
- ✅ Production-ready deployment

## Files

- `CloseOldOpportunitiesBatch.cls` - Main batch Apex class
- `CloseOldOpportunitiesBatchTest.cls` - Test class ensuring quality

## Usage
```java
// Execute the batch job
CloseOldOpportunitiesBatch batchJob = new CloseOldOpportunitiesBatch();
Id batchId = Database.executeBatch(batchJob, 200);
