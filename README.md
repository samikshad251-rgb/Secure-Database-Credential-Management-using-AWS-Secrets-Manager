# Secure Database Credential Management using AWS Secrets Manager

## AWS Secrets Manager | Amazon RDS MySQL | AWS EC2 | AWS Lambda | IAM | VPC | SSL/TLS

- Configured Amazon RDS MySQL with credentials managed securely through AWS Secrets Manager, avoiding hardcoded database passwords.
- Created an EC2-based Python application using Boto3 to retrieve database credentials through an IAM role and establish an SSL-protected connection to the private RDS database.
- Configured an AWS Lambda function inside a VPC to securely retrieve credentials from Secrets Manager and connect to RDS MySQL using PyMySQL.
- Implemented a Secrets Manager Interface VPC Endpoint to enable private access to the credential management service without relying on a NAT Gateway.
- Enabled automatic database credential rotation with a 7-day rotation schedule.
- Verified successful database connectivity from both EC2 and Lambda by executing SQL queries and retrieving MySQL server details.

### Key Features
- Secure database credential storage and retrieval.
- IAM-based access control.
- Private VPC connectivity.
- SSL/TLS-encrypted database connections.
- Automated credential rotation.
- Serverless database connectivity using AWS Lambda.

### Architecture
EC2 / AWS Lambda → IAM Role → AWS Secrets Manager → VPC Endpoint (Lambda private access) → Amazon RDS MySQL

### Technologies Used
AWS Secrets Manager, Amazon RDS MySQL, AWS EC2, AWS Lambda, IAM, Amazon VPC, Interface VPC Endpoint, Python, Boto3, PyMySQL, SSL/TLS, Ubuntu Linux.
