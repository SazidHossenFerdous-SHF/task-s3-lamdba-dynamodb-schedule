# Scheduled DynamoDB JSON Backup to Amazon S3

A small AWS learning project that imports sample users from JSONPlaceholder into Amazon DynamoDB, then periodically exports the table's items as timestamped JSON objects in a private Amazon S3 bucket.

The project demonstrates two separate Lambda execution roles, least-privilege DynamoDB/S3 permissions, EventBridge Scheduler, and CloudWatch logs and metrics. The S3 export is a teaching example of copying table data; it is **not** a substitute for DynamoDB's native backup and point-in-time recovery features.

## What this project solves

This project shows how to automate a small data pipeline on AWS rather than manually copying data between services. It:

- Fetches sample user records from a public API and stores them in DynamoDB.
- Reuses each user's ID as the DynamoDB partition key, so rerunning the import updates existing records instead of creating duplicates.
- Runs a scheduled export of the table to timestamped JSON objects in S3, while also allowing a manual export.
- Separates the permissions for importing data, exporting data, and invoking the scheduled Lambda.
- Provides CloudWatch logs and metrics to inspect individual runs and monitor invocation outcomes.

The result is a hands-on example of serverless integration and scheduling. It is intended for learning with a small demo table; it does not provide a complete production backup or disaster-recovery solution.

## Technology stack

| Area | Technology | How it is used |
| --- | --- | --- |
| Programming language | Python | Implements both Lambda handlers. |
| AWS SDK | Boto3 | Reads and writes DynamoDB items and uploads JSON objects to S3. |
| Python standard library | `urllib.request`, `json`, `os`, `datetime`, `decimal` | Calls the sample API, handles JSON and environment variables, creates timestamped object keys, and serializes DynamoDB numeric values. |
| Sample data source | JSONPlaceholder REST API | Supplies the sample user records imported by Lambda 1. |
| Compute | AWS Lambda | Runs the import and export functions on demand and when scheduled. |
| NoSQL database | Amazon DynamoDB | Stores user records using numeric `id` as the partition key. |
| Object storage | Amazon S3 | Stores one timestamped JSON export per successful Lambda 2 run. |
| Scheduling | Amazon EventBridge Scheduler | Invokes Lambda 2 every two minutes. |
| Monitoring | Amazon CloudWatch Logs and Lambda metrics | Captures function log messages and runtime metrics such as invocations, errors, and duration. |
| Access control | AWS Identity and Access Management (IAM) | Separates Lambda execution permissions from Scheduler's permission to invoke Lambda 2. |
| Deployment format | Python ZIP packages | Packages each handler for upload to Lambda; the included archives contain `lambda_function.py`. |
| Configuration and evidence | JSON IAM policy templates and AWS Console screenshots | Documents example permissions and the deployed resources and results. |

The project does not use a web framework or a separate application server. The Lambda ZIPs contain the handler source rather than vendored dependencies; Boto3 is used by the functions through the AWS Lambda Python runtime.

## Architecture

```mermaid
flowchart LR
    API["JSONPlaceholder<br/>GET /users"] -->|10 sample users| IMPORT["Lambda 1<br/>import-jsonplaceholder-users"]
    IMPORT -->|dynamodb:PutItem| TABLE[("DynamoDB<br/>jsonplaceholder-users")]
    SCHED["EventBridge Scheduler<br/>rate(2 minutes)"] -->|invoke| EXPORT["Lambda 2<br/>export-dynamodb-to-s3"]
    TABLE -->|dynamodb:Scan| EXPORT
    EXPORT -->|s3:PutObject| BUCKET["Private S3 bucket<br/>backups/YYYY-MM-DD/*.json"]
    IMPORT -. logs and metrics .-> CW["Amazon CloudWatch"]
    EXPORT -. logs and metrics .-> CW
```

### What happens

1. **Import:** Lambda 1 makes an HTTPS request to `https://jsonplaceholder.typicode.com/users` and writes each returned user to DynamoDB. The user's numeric `id` is the table's partition key.
2. **Export:** Lambda 2 scans all pages of the DynamoDB table, sorts the items by `id`, serializes them as JSON, and uploads one object to S3.
3. **Schedule:** EventBridge Scheduler invokes Lambda 2 every two minutes. Lambda 2 can also be run manually for testing.
4. **Observe:** Both functions write application messages to CloudWatch Logs. Lambda also publishes invocation, error, duration, and other runtime metrics to CloudWatch.

## Repository structure

```text
.
├── README.MD
├── aws_screenshots/
│   ├── 1-dynamodb-table.png
│   ├── 2-lambda#1-import-users-dynamodb.png
│   ├── 3-lambda#2-export-users-to-s3.png
│   ├── 4-s3-bucket-to-export.png
│   ├── 5-dynamodb-putitem-policy.png
│   ├── 6-s3-export-policy.png
│   ├── 7-dynamodb-store-item.png
│   ├── 8-manually-export-s3.png
│   ├── 9-schedule-event.png
│   ├── 10-schedule-export-s3-2m.png
│   ├── 11-lambda#1-cloudwatch-logs.png
│   ├── 12-lambda#2-cloudwatch-manual-logs.png
│   ├── 13-lambda#2-cloudwatch-schedule-logs.png
│   ├── 14-lambda-cloudwatch-metrics#1.png
│   └── 14-lambda-cloudwatch-metrics#2.png
├── json_policies/
│   ├── lambda_backup_export_policy.json
│   └── lambda_import_putitem_policy.json
└── lambda_zips/
    ├── lambda-backup-to-s3.zip
    └── lambda-import-users.zip
```

The ZIP files contain the deployable Python code; each archive includes `lambda_function.py`. The handler for both packages is `lambda_function.lambda_handler`. The policy JSON files are templates with placeholder ARNs that must be replaced before use. The screenshots record the example AWS resources and execution results.

## AWS resources and configuration

Use an AWS account and region where Lambda, DynamoDB, S3, EventBridge Scheduler, and CloudWatch are available. AWS usage may incur charges; review the pricing for the resources and schedule you create.

### 1. Create the DynamoDB table

Create a table with:

- **Table name:** `jsonplaceholder-users`
- **Partition key:** `id` (Number)
- **Sort key:** none
- **Capacity mode:** On-demand is suitable for this small demo

The imported records include nested address and company objects. DynamoDB stores these as nested attributes.

### 2. Create a private S3 bucket

Create a bucket name that is globally unique, in the intended region. Keep **Block Public Access** enabled; the Lambda role only needs permission to write objects. The export key has this shape:

```text
backups/YYYY-MM-DD/users-HH-MM-SS-microseconds-LAMBDA_REQUEST_ID.json
```

For example:

```text
backups/2026-12-02/users-15-54-18-065233-<request-id>.json
```

The date and time in the key are generated in UTC. S3 does not require the `backups/` folder to be created in advance.

### 3. Create Lambda 1: import users

Create a Lambda function and upload `lambda_zips/lambda-import-users.zip`. Set:

- **Handler:** `lambda_function.lambda_handler`
- **Environment variable:** `TABLE_NAME=jsonplaceholder-users`
- **Execution role:** a Lambda-trusted role with `AWSLambdaBasicExecutionRole` and the permissions in [`json_policies/lambda_import_putitem_policy.json`](json_policies/lambda_import_putitem_policy.json)

Replace `REGION`, `ACCOUNT_ID`, and `TABLE_NAME` in the policy resource ARN with the actual AWS region, account ID, and table name. The policy's `dynamodb:PutItem` action is limited to that table.

The function calls the public JSONPlaceholder HTTPS endpoint. If you attach the function to a VPC, make sure it has outbound internet access (for example, through a NAT gateway); otherwise the external request can fail.

### 4. Create Lambda 2: export users

Create another Lambda function and upload `lambda_zips/lambda-backup-to-s3.zip`. Set:

- **Handler:** `lambda_function.lambda_handler`
- **Environment variables:**
  - `TABLE_NAME=jsonplaceholder-users`
  - `BUCKET_NAME=<your-unique-bucket-name>`
  - `BACKUP_PREFIX=backups` (optional; this is the default)
- **Execution role:** a separate Lambda-trusted role with `AWSLambdaBasicExecutionRole` and the permissions in [`json_policies/lambda_backup_export_policy.json`](json_policies/lambda_backup_export_policy.json)

Replace `REGION`, `ACCOUNT_ID`, `TABLE_NAME`, and `YOUR_UNIQUE_BUCKET_NAME` in the policy resource ARNs. The example policy uses the uppercase prefix `BACKUPS/*`; change it to match `BACKUP_PREFIX` exactly (the default is lowercase `backups/*`, and S3 object keys and IAM resource paths are case-sensitive). Keep the S3 resource scoped to the intended bucket prefix, for example `arn:aws:s3:::my-example-bucket/backups/*`. The role needs `dynamodb:Scan` on the table and `s3:PutObject` on the backup objects; it does not need broad S3 bucket access.

The handler follows DynamoDB `LastEvaluatedKey` values until the scan is complete, so it can process more than one scan page. This still reads the entire table for every export.

### 5. Schedule the export

In EventBridge Scheduler, create an enabled **rate-based schedule** with the expression `rate(2 minutes)` and Lambda 2 as its target. Configure a Scheduler execution role that trusts `scheduler.amazonaws.com` and can invoke **only** the export Lambda (the `lambda:InvokeFunction` permission on that function).

Keep the Scheduler role separate from Lambda 2's execution role:

- The **Scheduler execution role** is assumed by EventBridge Scheduler to invoke Lambda 2.
- The **Lambda execution role** is assumed by Lambda while the function runs. It grants Lambda 2 access to DynamoDB, S3, and CloudWatch Logs.

The Scheduler role does not grant the function permission to scan DynamoDB or write to S3, and the Lambda role does not authorize EventBridge Scheduler to invoke the function.

### 6. Run and verify

1. Manually invoke Lambda 1. A successful response reports `saved_count: 10`.
2. Confirm that the DynamoDB table contains 10 items.
3. Manually invoke Lambda 2. A successful response reports `exported_count`, `scan_pages`, and the `s3_uri`.
4. Confirm that a JSON object appears beneath the `backups/` prefix in S3.
5. Let the schedule run and check for additional objects and invocations.
6. In CloudWatch, inspect each function's log group and the Lambda metrics for invocations, errors, and duration.

## IAM roles: who needs which permission?

Each role is assumed by a different AWS service for a different part of the workflow.

| Role | Trusted service | Purpose | Example permissions |
| --- | --- | --- | --- |
| Lambda 1 execution role | `lambda.amazonaws.com` | Run the import function | `AWSLambdaBasicExecutionRole` and `dynamodb:PutItem` on the demo table |
| Lambda 2 execution role | `lambda.amazonaws.com` | Run the export function | `AWSLambdaBasicExecutionRole`, `dynamodb:Scan` on the table, and `s3:PutObject` on the backup prefix |
| Scheduler execution role | `scheduler.amazonaws.com` | Start Lambda 2 on schedule | `lambda:InvokeFunction` on Lambda 2 |

`AWSLambdaBasicExecutionRole` supplies the standard permissions to create log streams and write logs to CloudWatch Logs. It does not grant DynamoDB or S3 access.

## Answers to the project questions

### 1. What is the difference between Lambda's execution role and Scheduler's execution role?

They are assumed by different services and authorize different actions. EventBridge Scheduler assumes its role to call `lambda:InvokeFunction`. Once invoked, Lambda assumes its own execution role to write logs and access the DynamoDB table or S3 bucket. Keep each role limited to its specific task.

### 2. Why does running Lambda 1 twice not produce 20 DynamoDB users?

The table's partition key is `id`, and the source returns the same 10 IDs each time. DynamoDB `PutItem` creates an item when that key is new, but replaces the existing item when the same key already exists. So repeating the import updates the same 10 items rather than appending duplicates.

### 3. Why do Lambda 2 backups have unique timestamps and request IDs?

The S3 key includes a UTC timestamp down to microseconds and Lambda's `aws_request_id`. The timestamp makes runs easy to order; the request ID distinguishes separate Lambda invocations, including runs that occur close together. This gives each successful run its own object instead of overwriting one fixed key.

### 4. What is the difference between `print()` logs and `Invocations`/`Errors` metrics?

`print()` writes application-specific messages—such as the number of users processed or the S3 URI—to the function's CloudWatch Logs. Lambda's `Invocations` and `Errors` are service metrics: they count runtime events and outcomes over time. Logs help explain what happened during a run; metrics help monitor and graph aggregate behavior. A log message that says `SUCCESS` is not itself a metric, and an invocation can still count as an error if the handler raises an exception.

### 5. If the DynamoDB table is deleted but its JSON files remain in S3, can the original table be restored from those files alone?

The JSON files contain exported item data, so they can be used as input to a process that recreates a table and writes the items back. They do **not** include the full DynamoDB table definition or all service configuration. The partition/sort key definitions, indexes, capacity settings, streams, TTL, backup settings, IAM roles, and other infrastructure must be recreated separately. A JSON data export alone cannot automatically restore those settings. Manage the table configuration as infrastructure-as-code or use DynamoDB's native backup/restore features when those settings and recovery guarantees matter.

### 6. Why is exporting every two minutes usually a poor production backup strategy for a large DynamoDB table?

Each run scans the whole table, even when few or no items changed. On a large table, frequent full scans can consume substantial read capacity, increase cost and latency, run into throttling or Lambda duration limits, and overlap with later scheduled runs. A scan is also not a transactional point-in-time snapshot while writes continue. Frequent exports create many redundant S3 objects and require a retention plan. This schedule is useful for demonstrating event-driven automation with a tiny sample table, not as a general production backup design.

For production recovery, evaluate DynamoDB's native on-demand backups or point-in-time recovery, and use DynamoDB export to S3 where appropriate. Define recovery objectives, retention, encryption, access controls, monitoring, and restore testing for the actual workload.

## Important limitations

- This demo imports from a public sample API and is not designed for sensitive or production user data.
- Lambda 2 performs a full table scan and writes JSON records; it does not create an AWS-managed DynamoDB backup.
- A scan can span pages and the function follows those pages, but reads during concurrent table updates are not guaranteed to represent one atomic point-in-time snapshot.
- The JSON object contains item data, not table schema or AWS account configuration.
- The sample IAM policies use placeholder ARNs. Replace them with your own resource identifiers and review permissions before deployment.
- The two-minute schedule continuously creates S3 objects and incurs AWS usage. Disable or delete it when you finish the demonstration.

## Screenshots

The screenshots document example AWS Console resources and runs. Names, timestamps, account/region details, and displayed values may differ in your own account.

### DynamoDB and Lambda

| DynamoDB table | Lambda 1 import result | Lambda 2 export result |
| --- | --- | --- |
| ![DynamoDB table configuration](aws_screenshots/1-dynamodb-table.png) | ![Lambda 1 import test](aws_screenshots/2-lambda%231-import-users-dynamodb.png) | ![Lambda 2 export test](aws_screenshots/3-lambda%232-export-users-to-s3.png) |

### Permissions and stored data

| Import policy | Export policy | DynamoDB items | S3 export objects |
| --- | --- | --- | --- |
| ![DynamoDB PutItem policy](aws_screenshots/5-dynamodb-putitem-policy.png) | ![DynamoDB Scan and S3 PutObject policy](aws_screenshots/6-s3-export-policy.png) | ![Imported DynamoDB items](aws_screenshots/7-dynamodb-store-item.png) | ![JSON export objects in S3](aws_screenshots/8-manually-export-s3.png) |

### Schedule and monitoring

| Schedule details | Scheduled exports in S3 |
| --- | --- |
| ![EventBridge Scheduler configured for every two minutes](aws_screenshots/9-schedule-event.png) | ![Timestamped scheduled exports](aws_screenshots/10-schedule-export-s3-2m.png) |

| Lambda 1 logs | Manual Lambda 2 logs | Scheduled Lambda 2 logs |
| --- | --- | --- |
| ![Lambda 1 CloudWatch logs](aws_screenshots/11-lambda%231-cloudwatch-logs.png) | ![Manual Lambda 2 CloudWatch logs](aws_screenshots/12-lambda%232-cloudwatch-manual-logs.png) | ![Scheduled Lambda 2 CloudWatch logs](aws_screenshots/13-lambda%232-cloudwatch-schedule-logs.png) |

| Lambda metrics |
| --- |
| ![Lambda CloudWatch metrics](aws_screenshots/14-lambda-cloudwatch-metrics%231.png) |
| ![Additional Lambda CloudWatch metrics](aws_screenshots/14-lambda-cloudwatch-metrics%232.png) |

## References

- [AWS Lambda Python ZIP deployment](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html)
- [Writing AWS Lambda functions in Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html)
- [EventBridge Scheduler: Invoke Lambda on a schedule](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html)
- [EventBridge Scheduler: Getting started](https://docs.aws.amazon.com/scheduler/latest/UserGuide/getting-started.html)
- [DynamoDB Scan and pagination (Boto3)](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb/table/scan.html)
- [AWS Lambda permissions](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)
- [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/)
