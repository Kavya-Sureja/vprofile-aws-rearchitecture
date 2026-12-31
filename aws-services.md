AWS Services – VProfile Re-Architecture

1. Amazon EC2 – Elastic Compute Cloud

Purpose: Provides virtual server instances for computing tasks.

Usage in This Project:

- Hosted the application instances provisioned by Elastic Beanstalk.
- Provided a temporary environment for RDS database initialization.
- Hosted a separate EC2 instance named "Builder" for Java application build operations.

2. AWS Elastic Beanstalk

Purpose: Provides a managed platform for deploying and managing applications.

Usage in This Project:

- Hosted the VProfile Java application.
- Managed the application environment.
- Provisioned two EC2 application instances.
- Provided the environment's load balancing and Auto Scaling capabilities.

3. Amazon RDS – Relational Database Service

Purpose: Provides managed relational database hosting.

Usage in This Project:

- Hosted the application's MySQL database.
- Used MySQL Community Edition 8.4.
- Used a DB Parameter Group for database configuration.
- Used a DB Subnet Group for database network placement.

DB Instance Identifier: "vprofile-rds-rearch"

DB Parameter Group: "vprofile-rds-rearch-paramgrp"

4. Amazon ElastiCache

Purpose: Provides managed in-memory caching.

Usage in This Project:

- Provided the application's Memcached caching service.
- Used Memcached version 1.6.
- Used a Parameter Group for cache configuration.

Cache Name: "vprofile-rearch-cache"

Parameter Group: "vprofile-rearch-cache-paramgrp"

5. Amazon MQ

Purpose: Provides managed message broker services.

Usage in This Project:

- Provided RabbitMQ messaging functionality.
- Supported messaging between application components.

Messaging Engine: RabbitMQ

6. AWS Identity and Access Management (IAM)

Purpose: Manages access to AWS services and resources through users, roles and policies.

Project Context:

- IAM is an important AWS security service.
- No specific IAM configuration is documented here as a verified implementation step.

7. Additional AWS Services Covered in the Architecture

The following services were included in the broader architecture notes. Their hands-on implementation in this project is not confirmed.

7.1 Amazon CloudFront

- Purpose: Content Delivery Network (CDN).
- Role: Distributes content through a global network.

7.2 Amazon Route 53

- Purpose: Domain Name System (DNS) service.
- Role: Provides DNS routing and domain resolution.

7.3 Amazon S3 – Simple Storage Service

- Purpose: Object storage.
- Role: Can store application artifacts and other objects.

7.4 Amazon CloudWatch

- Purpose: Monitoring and observability.
- Role: Monitors AWS resources and application environments.

8. Application Build and Deployment Tools

The following tools were used alongside AWS services.

Git and GitHub

- Purpose: Source code management and version control.
- Usage: Cloned the VProfile repository and checked out the "awsrefactor" branch.

OpenJDK 21

- Purpose: Java development and runtime environment.
- Usage: Prepared the Java build environment on the Builder EC2 instance.

Apache Maven

- Purpose: Java project build and dependency management.
- Usage: Validated, tested and packaged the application.

WAR Artifact

- File: "vprofile-v2.war"
- Format: Web Application Archive.
- Usage: Deployed to AWS Elastic Beanstalk.

9. Project Summary

The project demonstrates the use of managed AWS services for application hosting and backend infrastructure.

Core Implemented Services:

- Amazon EC2
- AWS Elastic Beanstalk
- Amazon RDS
- Amazon ElastiCache
- Amazon MQ

Additional Architecture Concepts:

- Amazon CloudFront
- Amazon Route 53
- Amazon S3
- Amazon CloudWatch

These services are distinguished according to the project implementation notes to avoid claiming configurations that were not verified.
