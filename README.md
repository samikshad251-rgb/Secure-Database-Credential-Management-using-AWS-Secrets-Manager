# Secure Database Credential Management using AWS Secrets Manager

An AWS cloud security project demonstrating secure database credential storage, retrieval and automatic rotation using AWS Secrets Manager, Amazon RDS MySQL, EC2 and AWS Lambda.

---

## 1. Project Overview

Secure management of database credentials is an important part of cloud security. Storing database usernames and passwords directly in application code can expose sensitive information and create security risks.

This project demonstrates how AWS Secrets Manager can securely store and manage Amazon RDS MySQL credentials.

An EC2-based Python application and an AWS Lambda function retrieve database credentials securely using IAM permissions instead of hardcoding passwords.

The project also demonstrates private VPC connectivity, SSL/TLS-protected database connections and automatic credential rotation through AWS Secrets Manager.

## 2. Objectives

- Understand secure database credential management in AWS.
- Store RDS MySQL credentials using AWS Secrets Manager.
- Retrieve credentials programmatically using Python and Boto3.
- Configure IAM roles and permissions for secure secret access.
- Establish secure database connectivity from EC2 and Lambda.
- Configure Lambda inside a private VPC environment.
- Create a Secrets Manager Interface VPC Endpoint.
- Enable automatic database credential rotation.
- Verify successful database connectivity.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| AWS Secrets Manager | Secure storage and management of database credentials |
| Amazon RDS MySQL | Managed relational database |
| AWS EC2 | Virtual machine for running Python database connection scripts |
| AWS Lambda | Serverless function for database connectivity |
| AWS IAM | Role-based access to Secrets Manager |
| Amazon VPC | Network isolation and private connectivity |
| Interface VPC Endpoint | Private access to Secrets Manager |
| Python | Application logic |
| Boto3 | AWS service interaction |
| PyMySQL | Python MySQL database connectivity |
| SSL/TLS | Encrypted database connection |
| Ubuntu Linux | EC2 operating environment |

## 4. Project Architecture

**EC2 Application / AWS Lambda**

↓  

**IAM Execution Role**

↓  

**AWS Secrets Manager**

↓  

**Secrets Manager Interface VPC Endpoint (Lambda private access)**

↓  

**Amazon RDS MySQL**

### Architecture Explanation

**1. Amazon RDS MySQL:** A managed MySQL database configured with private network access.

**2. AWS Secrets Manager:** Stores the RDS database username and password securely and manages automatic credential rotation.

**3. AWS IAM:** Provides EC2 and Lambda with permissions to retrieve the required secret without embedding credentials in application code.

**4. AWS EC2:** Runs a Python application that retrieves database credentials using Boto3 and connects to RDS using PyMySQL.

**5. AWS Lambda:** Executes a serverless Python function that retrieves the database credentials and establishes a connection to RDS.

**6. Interface VPC Endpoint:** Allows the Lambda function to communicate with Secrets Manager privately through the VPC without requiring a NAT Gateway.

**7. SSL/TLS:** Protects the database connection using the Amazon RDS CA certificate bundle.

## 5. Project Implementation

### 5.1 Amazon RDS MySQL Setup

- Created an Amazon RDS MySQL database instance.
- Configured the database inside an AWS VPC.
- Disabled public accessibility to keep the database private.
- Configured database credentials to be managed through AWS Secrets Manager.
- Identified the RDS endpoint and port for application connectivity.

### 5.2 AWS Secrets Manager Configuration

- Used AWS Secrets Manager to securely manage RDS database credentials.
- Configured the RDS-managed secret.
- Retrieved secret values programmatically using Python Boto3.
- Avoided hardcoding database passwords in application scripts.
- Enabled automatic credential rotation with a 7
