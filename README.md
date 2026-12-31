Re-Architecting VProfile Web Application on AWS

1. Project Overview

- Project: VProfile AWS Re-Architecture
- Project Type: Cloud Application Re-Architecture and Deployment
- Application: Multi-tier Java Web Application
- Cloud Platform: Amazon Web Services (AWS)
- Application Hosting: AWS Elastic Beanstalk

Description:

This project demonstrates the re-architecture of the VProfile multi-tier Java web application using managed AWS services. The application uses managed database, caching and messaging services, with AWS Elastic Beanstalk for application deployment.

2. Project Objectives

- Cloud Re-Architecture: Understand how application dependencies can be moved to managed cloud services.
- Managed Database: Use Amazon RDS for relational database hosting.
- Managed Caching: Configure Amazon ElastiCache with Memcached.
- Managed Messaging: Use Amazon MQ with RabbitMQ.
- Application Deployment: Deploy the Java application through AWS Elastic Beanstalk.
- Build Automation: Build and package the application using Maven.

3. Technologies and AWS Services

3.1 Application Hosting

- AWS Service: AWS Elastic Beanstalk
- Purpose: Application environment management and deployment.
- Compute: Two EC2 application instances provisioned by Elastic Beanstalk.

3.2 Database

- AWS Service: Amazon Relational Database Service (RDS)
- Database Engine: MySQL Community Edition
- Version: 8.4
- DB Instance Identifier: "vprofile-rds-rearch"
- DB Parameter Group: "vprofile-rds-rearch-paramgrp"
- Purpose: Managed relational database hosting.

3.3 Caching

- AWS Service: Amazon ElastiCache
- Caching Engine: Memcached
- Version: 1.6
- Cache Name: "vprofile-rearch-cache"
- Parameter Group: "vprofile-rearch-cache-paramgrp"
- Purpose: Managed caching for the application.

3.4 Messaging

- AWS Service: Amazon MQ
- Messaging Engine: RabbitMQ
- Purpose: Managed message broker for application messaging.

3.5 Build and Deployment Tools

- Compute Platform: Amazon EC2
- Build Instance: "Builder"
- Java Version: OpenJDK 21
- Build Tool: Apache Maven
- Source Control: Git
- Deployment Artifact: "vprofile-v2.war"
- Deployment Platform: AWS Elastic Beanstalk

4. Application Architecture

Architecture Components

- Application Layer: AWS Elastic Beanstalk with two EC2 application instances.
- Database Layer: Amazon RDS running MySQL 8.4.
- Caching Layer: Amazon ElastiCache running Memcached 1.6.
- Messaging Layer: Amazon MQ running RabbitMQ.

Architecture Diagram

"VProfile AWS Re-Architecture Diagram" (architecture-diagram.png)

5. Implementation Workflow

Step 1 – Initial AWS Configuration

- Logged in to the AWS Management Console.
- Created an EC2 key pair.
- Created the backend security group "vprofile-backend-sg".
- Configured its initial self-referencing inbound rule.

Step 2 – Managed Backend Services

- Amazon RDS: Created the MySQL 8.4 database instance.
- Amazon ElastiCache: Configured the Memcached 1.6 cache.
- Amazon MQ: Created the RabbitMQ broker.

Step 3 – Elastic Beanstalk Environment

- Created the Elastic Beanstalk application environment.
- Provisioned two EC2 application instances.
- Updated backend security group access to include the Beanstalk instance security group.
- Configured the application health check path as "/login".

Step 4 – Database Initialization

- Created a temporary EC2 instance for database initialization.
- Installed the MySQL client and Git.
- Cloned the application repository.
- Checked out the "awsrefactor" branch.
- Imported "src/main/resources/db_backup.sql" into Amazon RDS.
- Verified the database tables.
- Deleted the temporary database initialization instance.

Step 5 – Application Build

- Prepared a separate EC2 instance named "Builder".
- Installed OpenJDK 21 and Maven.
- Cloned the application source code.
- Checked out the "awsrefactor" branch.
- Executed Maven validation and test commands.
- Generated the "vprofile-v2.war" application artifact.

Step 6 – Application Deployment

- Used the generated WAR artifact for deployment.
- Deployed the application to AWS Elastic Beanstalk.
- Accessed the application login page during project implementation.

6. Security Configuration

- Backend Security Group: "vprofile-backend-sg"
- Initial Inbound Configuration: Self-referencing all-traffic rule.
- Application Connectivity: Added the Beanstalk EC2 instance security group as an inbound traffic source.
- Documentation: Refer to "security-groups.md" for the recorded security group configuration.

7. Repository Structure

vprofile-aws-rearchitecture/
│
├── README.md
├── architecture.md
├── architecture-diagram.png
├── security-groups.md
├── deployment-steps.md
├── deployment-workflow.png
└── aws-services.md

8. Project Documentation

- README.md: Project overview, technologies and implementation summary.
- architecture.md: Application architecture and component relationships.
- architecture-diagram.png: Visual representation of the application architecture.
- security-groups.md: Backend security group configuration and connectivity.
- deployment-steps.md: Database initialization, application build and deployment steps.
- deployment-workflow.png: Visual representation of the deployment workflow.
- aws-services.md: AWS services and their roles in the project.

9. Key Learnings

- AWS Cloud: Understanding application re-architecture using managed cloud services.
- Database Management: Working with Amazon RDS and MySQL.
- Caching: Configuring Amazon ElastiCache with Memcached.
- Messaging: Working with Amazon MQ and RabbitMQ.
- Application Hosting: Deploying Java applications through Elastic Beanstalk.
- Security: Configuring security group connectivity between application and backend resources.
- Build Process: Building Java applications using OpenJDK and Maven.
- Database Initialization: Importing SQL backup files into a managed database.

10. Project Status

- Implementation: Application deployment and login-page access were completed during the project.
- Current Infrastructure: AWS resources have since been cleaned up.
- Application Availability: The application is not currently hosted or publicly accessible.
- Domain: No custom domain was purchased or configured.
- Repository Purpose: Preserves the project implementation, architecture and deployment documentation for technical reference.
