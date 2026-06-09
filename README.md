# AWS Task 3 - S3 + CloudWatch + Load Balancer

## Task Overview
1. Created S3 bucket with no public access, uploaded files, viewed logs in CloudWatch
2. Launched 2 EC2 instances connected to an Application Load Balancer

## Tech Stack
- AWS S3
- AWS CloudWatch / CloudTrail
- AWS EC2
- AWS Application Load Balancer

## Part 1 - S3 + CloudWatch
- Created private S3 bucket (all public access blocked)
- Enabled CloudTrail to log S3 data events
- Uploaded files to S3
- Viewed upload activity logs in CloudWatch Log Groups

## Part 2 - EC2 + Application Load Balancer
- Launched 2 EC2 instances with nginx auto-installed via user_data
- Created Target Group with both instances
- Created Application Load Balancer forwarding to Target Group
- Traffic through ALB DNS distributes between both servers

## Architecture
Browser → ALB DNS → Target Group → webserver-1 OR webserver-2

## Screenshots
See /screenshots folder for all output proofs.
