# AWS Serverless API Gateway (Terraform)

This repository demonstrates a production-grade serverless REST API provisioned using **Terraform**. It follows the **Serverless API Pattern**, a core requirement for the AWS Certified Solutions Architect - Associate (SAA-C03) exam.

## 🏗️ Architecture Overview

The application is built for maximum scalability and zero management overhead by utilizing AWS managed serverless services. The request flow is as follows:

1.  **Entry Point:** Users make HTTP requests to an **Amazon API Gateway** REST endpoint.
2.  **Routing:** API Gateway uses a catch-all **Proxy Resource** to forward all incoming paths and methods to the backend.
3.  **Compute Layer:** An **AWS Lambda** function processes the incoming request, executing business logic and interacting with the data store.
4.  **Data Layer:** Data is persisted in **Amazon DynamoDB**, a serverless NoSQL database that provides single-digit millisecond performance at any scale.

## 🛠️ SAA-C03 Design Patterns Covered

- **Design Resilient Architectures (Domain 1):** Serverless components like API Gateway, Lambda, and DynamoDB are inherently highly available and distributed across multiple zones by AWS.
- **Design High-Performing Architectures (Domain 3):** 
    - **On-Demand Scaling:** Every layer of this stack scales automatically based on request volume.
    - **Low Latency:** DynamoDB provides high-performance data access without the overhead of connection pooling or server management.
- **Design Secure Architectures (Domain 2):** 
    - **IAM Least Privilege:** The Lambda function has a dedicated execution role with permissions restricted to only the specific DynamoDB table it needs.
    - **Resource-Based Permissions:** Explicit Lambda permissions ensure that only the authorized API Gateway can trigger the backend code.

## 🚀 Technical Components

- **API Management:** REST API Gateway with Proxy Integration and Environment Stages.
- **Compute:** Serverless AWS Lambda with environment variable injection.
- **Database:** DynamoDB Table with On-Demand billing (Pay-per-request).
- **Security:** Granular IAM Roles, Inline Policies, and Cross-Service Invoke Permissions.
- **Infrastructure as Code:** 100% automated via Terraform with a state-managed lifecycle.

## 💻 Local Development

This project is optimized for testing using **LocalStack**.

### Prerequisites
- [Terraform](https://www.terraform.io/downloads)
- [Docker](https://www.docker.com/products/docker-desktop)
- [LocalStack](https://localstack.cloud/)

### Deployment
1. Start LocalStack: `docker-compose up -d`
2. Initialize Terraform: `terraform init`
3. Deploy Infrastructure: `terraform apply -auto-approve`
