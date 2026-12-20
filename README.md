# AWS Cost Spike Alert System

## Project Overview

The **AWS Cost Spike Alert System** is a serverless cloud project that automatically analyzes AWS cost data uploaded as a CSV file to Amazon S3 and sends email notifications when unusual cost increases are detected.

The project uses AWS Lambda with Python, NumPy, and Pandas to process and analyze cost data. Amazon S3 triggers the Lambda function whenever a new CSV file is uploaded, and Amazon SNS sends an email notification when a cost spike is identified.

This project demonstrates event-driven serverless architecture, automated data processing, AWS service integration, and cost monitoring.

## AWS Architecture

![AWS Architecture](Screenshots/AWS%20Architecture.png) 

The project follows an event-driven serverless architecture using Amazon S3, AWS Lambda, and Amazon SNS.
```mermaid
flowchart TD
    A[Cost Data CSV File] --> B[Amazon S3 Bucket]
    B -->|Object Created Event| C[AWS Lambda Function]
    D[Lambda Layer<br/>NumPy and Pandas] -.-> C
    C -->|Read CSV| B
    C --> E[Cost Spike Detection]
    E -->|Spike Detected| F[Amazon SNS Topic]
    F --> G[Email Notification]
    C --> H[Amazon CloudWatch Logs]
```

## Project Workflow

![Project Workflow](Screenshots/Project%20Workflow.png)

1. A cost data CSV file is uploaded to the Amazon S3 bucket.
2. The S3 event notification automatically triggers the Lambda function when a new CSV file is created.
3. Lambda retrieves the uploaded CSV file from S3.
4. Pandas processes the data, while NumPy supports numerical analysis.
5. The function applies the Interquartile Range (IQR) method to identify unusual cost increases in total and individual service costs.
6. If a cost spike is detected, Lambda publishes an alert to the configured SNS topic.
7. Amazon SNS sends an email notification to the subscribed email address.
8. Lambda execution details and logs are available in Amazon CloudWatch.

```mermaid
flowchart TD
    A([Start]) --> B[Upload CSV to S3]
    B --> C[S3 Object Created Event]
    C --> D[Trigger Lambda Function]
    D --> E[Read CSV from S3]
    E --> F[Process Cost Data using Pandas]
    F --> G[Analyze Costs using IQR Method]
    G --> H{Cost Spike Detected?}
    H -->|Yes| I[Publish Alert to SNS]
    I --> J[Send Email Notification]
    H -->|No| K[No Alert Required]
    J --> L[Execution Logs in CloudWatch]
    K --> L
    L --> M([End])
```

## AWS Services and Technologies Used

| Service / Technology | Purpose |
|---|---|
| Amazon S3 | Stores uploaded cost data CSV files and triggers Lambda on object creation. |
| AWS Lambda | Executes the Python cost analysis function automatically. |
| AWS Lambda Layers | Provides NumPy and Pandas dependencies to Lambda. |
| Amazon SNS | Publishes cost spike alerts and sends email notifications. |
| AWS IAM | Provides permissions for Lambda to access S3 and publish messages to SNS. |
| Amazon CloudWatch | Stores Lambda execution logs and helps monitor function execution. |
| Python 3.13 | Implements the cost analysis logic. |
| Pandas | Reads, processes, filters, and sorts CSV cost data. |
| NumPy | Supports numerical calculations used in cost analysis. |

## Implementation Details

### 1. Amazon S3 Configuration
- Created an S3 bucket to store cost data in CSV format.
- Uploaded the cost data CSV file.
- Configured an S3 event notification for object creation events.
- Added a `.csv` suffix filter to trigger Lambda when a CSV file is uploaded.

### 2. AWS Lambda Configuration
- Created a Lambda function named `cost-spike-detection`.
- Configured the runtime as Python 3.13.
- Used the ARM64 architecture.
- Configured the Lambda handler to process S3 event notifications.
- Added the required environment variable for SNS integration.

### 3. Lambda Layer Configuration
Created and attached a custom Lambda layer containing:
- NumPy
- Pandas
- Required supporting Python packages

This allows the Lambda function to use external Python libraries without including them directly in the function's deployment package.

### 4. Cost Spike Detection Logic
The Python function:
- Retrieves the uploaded CSV file from Amazon S3.
- Reads and processes the cost data using Pandas.
- Filters out the service total row.
- Removes the tax column when present.
- Sorts the cost data.
- Uses the Interquartile Range (IQR) method to identify unusually high costs.
- Calculates percentage increases for detected cost spikes.

### 5. Amazon SNS Configuration
- Created an SNS topic named `mysnstopic`.
- Subscribed an email address to the topic.
- Confirmed the email subscription.
- Configured Lambda to publish notifications to the SNS topic when a cost spike is detected.

### 6. IAM Permissions
Configured the Lambda execution role with the required permissions:

- `s3:ListBucket` – Allows Lambda to access the S3 bucket.
- `s3:GetObject` – Allows Lambda to retrieve uploaded CSV files.
- `sns:Publish` – Allows Lambda to publish cost spike notifications.

### 7. CloudWatch Monitoring
Used Amazon CloudWatch Logs to monitor Lambda executions, review processing details, and troubleshoot errors.

## Project Screenshots

### 1. Amazon S3 Bucket
Shows the S3 bucket created to store cost data CSV files.

![S3 Bucket](Screenshots/01-s3-bucket.png)


### 2. CSV File Upload
Shows the cost data CSV file uploaded to the S3 bucket.

![CSV Upload](Screenshots/02-csv-upload.png)


### 3. S3 Event Notification
Shows the S3 event notification configuration connecting object creation events to the Lambda function.

![S3 Event Notification](Screenshots/03-s3-event-notification.png)



### 4. AWS Lambda Function
Shows the configured Lambda function used for cost spike detection.

![Lambda Function](Screenshots/04-lambda-function.png)


### 5. Lambda Layer
Shows the custom Lambda layer containing NumPy and Pandas dependencies.

![Lambda Layer](Screenshots/05-lambda-layer.png)


### 6. Successful Lambda Execution
Shows the successful execution of the Lambda function.

![Lambda Successful Execution](Screenshots/06-lambda-successful-execution.png)


### 7. SNS Email Subscription
Shows the email subscription configured for the SNS topic.


![Email Subscription](Screenshots/07-email-subscription.png)


### 8. Lambda Environment Variables
Shows the environment variable configured to connect Lambda with the SNS topic.

![Lambda Environment Variables](Screenshots/08-Lambda%20environment%20variables.png)


### 9. IAM Permissions
Shows the IAM permissions assigned to the Lambda execution role for S3 access and SNS publishing.


![IAM Permissions](Screenshots/09-iam-permissions.png)


### 10. Cost Spike Email Alert
Shows the email notification received when the system detects an unusual cost increase.

![Cost Spike Email Alert](Screenshots/10-Cost%20spike%20email%20alert.png)



## Testing and Validation

The project was tested through both manual Lambda execution and automatic S3 event triggering.

- Verified that Lambda could retrieve and process the uploaded CSV file.
- Confirmed successful execution of the cost analysis function.
- Verified that SNS published the cost spike notification.
- Received the email alert after confirming the SNS subscription.
- Uploaded a new CSV file directly to S3 and verified that it automatically triggered Lambda and sent an email notification without manually invoking the Lambda test event.

The end-to-end S3 → Lambda → SNS → Email workflow was successfully validated.

## Challenges and Troubleshooting

During implementation, the following issues were encountered and resolved:

- **Python Dependencies:** Configured a custom Lambda layer with compatible NumPy and Pandas packages for Python 3.13 and ARM64.
- **S3 Access Permissions:** Updated the Lambda execution role to allow the required S3 bucket and object access.
- **S3 Object Retrieval:** Corrected the S3 event test data to reference the correct CSV object key.
- **SNS Publishing Permissions:** Added the required `sns:Publish` permission to the Lambda execution role.
- **Automatic Triggering:** Configured and verified the S3 event notification to invoke Lambda automatically after CSV uploads.

## Through this project, I gained hands-on experience with:

- Building event-driven serverless applications on AWS.
- Configuring Amazon S3 event notifications.
- Developing and deploying Python AWS Lambda functions.
- Managing Python dependencies using Lambda Layers.
- Processing CSV data using Pandas and NumPy.
- Implementing cost spike detection using statistical analysis.
- Integrating AWS Lambda with Amazon SNS for email alerts.
- Configuring IAM permissions and monitoring Lambda executions using CloudWatch.

This project demonstrates how AWS serverless services can be integrated to automate cloud cost data analysis and generate email alerts when unusual cost increases are detected.

It provided practical experience in Python-based serverless development, event-driven architecture, AWS service integration, IAM configuration, and automated monitoring.
