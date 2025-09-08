# AWS Security Automation - Auto-Remediation of Public S3 Buckets

## Overview
This project automates the detection and remediation of **public S3 buckets** using **Python, AWS Lambda, and EventBridge**.

## Features
- Scans all S3 buckets in your AWS account
- Detects buckets with public access
- Applies **Block Public Access** automatically
- Sends notification via **SNS (email/Slack)**

## Architecture
EventBridge → Lambda (Python Boto3) → S3 + SNS

## Deployment
1. Create SNS topic & subscription
2. Deploy Lambda function
3. Schedule Lambda with EventBridge

## Tech Stack
- Python (Boto3)
- AWS Lambda
- AWS S3
- EventBridge (CloudWatch Events)
- SNS (notifications)


- Slack integration
- Add unit tests (pytest + moto)
