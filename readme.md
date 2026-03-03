# Automated EBS volume Backup using AWS Lambda
## Project Overview

This project implements an automated backup solution for Amazon EBS volumes using AWS Lambda and Amazon EventBridge. The solution creates snapshots of EBS volumes across multiple AWS regions. It supports both manual execution and fully automated scheduled backups, eliminating the need for human intervention while ensuring data protection and disaster recovery readiness.

### Architecture Components
* AWS Lambda (Python 3.14)
* Amazon EC2 and EBS
* Amazon EventBridge (Scheduled Rule)
* AWS IAM
* Boto3 (AWS SDK for Python)

### Architecture Diagram 
![alt text](<ChatGPT Image Feb 14, 2026, 05_18_40 PM.png>)

## Part 1: Manual Snapshot Creation Using Lambda
### 1. Lambda Function Creation
* Created a Lambda function named volume-backup
* Runtime: Python 3.14
* Timeout configured to 1 minute 30 seconds
![alt text](<Screenshot 2026-02-14 122343.png>)
![alt text](<Screenshot 2026-02-14 124120.png>)
![alt text](<Screenshot 2026-02-14 124215.png>)

### 2. IAM Role Configuration
* An IAM role was created to allow Lambda to interact with EC2 resources.
* Role Name: lambda-ec2-full-access-role
* Trusted Entity: AWS Lambda
* Attached Policy: AmazonEC2FullAccess
![alt text](<Screenshot 2026-02-14 123728.png>)
![alt text](<Screenshot 2026-02-14 123808.png>)
![alt text](<Screenshot 2026-02-14 123919-1.png>)
![alt text](<Screenshot 2026-02-14 124031.png>)


This role enables Lambda to:

* Describe AWS regions
* Describe EBS volumes
Create snapshots
* The role was attached to the Lambda function under the Execution Role configuration.

### 3. Verification Before Execution

Before testing, EC2 Snapshots were checked to confirm no existing snapshots were present.
![alt text](<Screenshot 2026-02-14 124442.png>)
### 4. Lambda Function Code

 ![alt text](<ChatGPT Image Feb 14, 2026, 04_59_21 PM.png>)

* After deploying the code, the Lambda function was executed manually using the Test feature. Snapshots were successfully created in all regions where EBS volumes existed.

## Part 2: Automated Snapshot Scheduling Using EventBridge

Manual execution requires user interaction. To automate the process, Amazon EventBridge was configured with a scheduled rule.

### 1. Create EventBridge Rule

* Rule Name: rule-1
* Rule Type: Schedule Pattern
* Schedule Frequency: Every 15 days (configurable as per requirement)
![alt text](<Screenshot 2026-02-14 125325.png>)
![alt text](<Screenshot 2026-02-14 125511.png>)
![alt text](<Screenshot 2026-02-14 125735.png>)

### 2. Configure Target
* Target Type: Lambda Function
* Selected Function: volume-backup
![alt text](<Screenshot 2026-02-14 125847.png>)
![alt text](<Screenshot 2026-02-14 130116.png>)

Once created, EventBridge automatically triggers the Lambda function based on the defined schedule.
### Final Output 
![alt text](<Screenshot 2026-02-14 130211.png>)
## Automation Workflow

1. EventBridge triggers the Lambda function at the scheduled interval.
2. Lambda retrieves all available AWS regions.
3. It scans each region for EBS volumes.
4. Snapshots are created for all discovered volumes.
5. Backups are completed without manual intervention.

For testing purposes, the schedule can be temporarily set to a shorter duration (e.g., 15 minutes). In production environments, it can be configured for longer intervals such as 15 days.

## Security and Permissions
The IAM role ensures secure communication between Lambda and EC2 services. Proper permission configuration is critical for:
* Cross-service interaction
* Snapshot creation
* Region and volume discovery
For production environments, it is recommended to implement the principle of least privilege instead of using full EC2 access.

## Key Features
* Multi-region EBS snapshot creation
* Fully automated scheduled backups
* Serverless architecture
* Scalable and cost-efficient solution
* Minimal operational overhead
* Improved disaster recovery readiness

## Conclusion

This project demonstrates a complete serverless backup automation strategy using AWS Lambda and EventBridge. It covers:
* IAM role configuration
* Manual snapshot execution
* Scheduled automation
* Multi-region backup implementation
The solution provides a reliable and scalable method for protecting EBS volumes through automated snapshot management in AWS.