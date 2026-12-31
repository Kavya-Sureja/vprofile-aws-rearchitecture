Deployment Steps – AWS Re-Architecture

1. AWS Account and Initial Setup

1. Logged in to the AWS Management Console.

2. Created an EC2 key pair for accessing the Elastic Beanstalk EC2 instances.

3. Created the backend security group with the following configuration:
   
   - Security Group: "vprofile-backend-sg"
   - Initial Inbound Rule: All traffic
   - Source: Self-referencing security group

2. Amazon RDS Configuration

Created an Amazon RDS database instance to host the application's MySQL database.

Database Configuration:

- Database Engine: MySQL Community Edition
- Engine Version: 8.4
- DB Instance Identifier: "vprofile-rds-rearch"
- DB Parameter Group: "vprofile-rds-rearch-paramgrp"
- DB Subnet Group: Configured for the RDS instance

Retrieved the RDS endpoint for database connectivity.

3. Amazon ElastiCache Configuration

Created an Amazon ElastiCache cache for the application's caching requirements.

Cache Configuration:

- Caching Engine: Memcached
- Engine Version: 1.6
- Cache Name: "vprofile-rearch-cache"
- Parameter Group: "vprofile-rearch-cache-paramgrp"

Retrieved the cache endpoint for application connectivity.

4. Amazon MQ Configuration

Created an Amazon MQ broker for the application's messaging requirements.

Messaging Configuration:

- AWS Service: Amazon MQ
- Messaging Engine: RabbitMQ

5. AWS Elastic Beanstalk Environment Setup

1. Created an AWS Elastic Beanstalk application environment.
2. Configured the environment to host the VProfile Java application.
3. Elastic Beanstalk provisioned two EC2 application instances.
4. Identified the security group attached to a Beanstalk EC2 instance.
5. Added that security group as an inbound traffic source in "vprofile-backend-sg".
6. Updated the Elastic Beanstalk health check path to "/login".

6. Amazon RDS Database Initialization

A temporary EC2 instance was created to connect to Amazon RDS and initialize the application database.

6.1 Install Required Packages

sudo -i
apt update
apt install mysql-client git -y

6.2 Connect to Amazon RDS

The RDS endpoint was used to connect to the database:

mysql -h YOUR_RDS_ENDPOINT -u admin -p

6.3 Clone the Application Repository

git clone YOUR_PUBLIC_REPOSITORY_URL
cd vprofile-project
git checkout awsrefactor

6.4 Import the Database Backup

The SQL backup file used for initialization was:

"src/main/resources/db_backup.sql"

Executed the database import:

mysql -h YOUR_RDS_ENDPOINT -u admin -p < src/main/resources/db_backup.sql

6.5 Verify Database Initialization

mysql -h YOUR_RDS_ENDPOINT -u admin -p -e "SHOW TABLES;"

After database initialization and verification, the temporary EC2 instance was deleted.

7. Application Build Using a Builder EC2 Instance

An EC2 instance named "Builder" was used to prepare the Java build environment and generate the application WAR artifact.

7.1 Install Java and Maven

sudo -i
apt update
apt install openjdk-21-jdk -y
apt install maven -y

7.2 Clone the Application Source Code

git clone YOUR_PUBLIC_REPOSITORY_URL
cd vprofile-project
git checkout awsrefactor

7.3 Validate and Test the Project

mvn validate
mvn test

7.4 Clear the Local Maven Repository Cache

The local Maven repository cache was cleared during the build process:

rm -rf ~/.m2/repository/*

7.5 Build the Application

mvn -DskipTests install

The target directory was subsequently removed and the build was repeated:

rm -rf target
mvn -DskipTests install

Generated Build Artifact:

- File Name: "vprofile-v2.war"
- Location: "target/vprofile-v2.war"
- Format: Web Application Archive (WAR)

8. Application Deployment to Elastic Beanstalk

1. Used the generated "vprofile-v2.war" artifact for deployment.
2. Deployed the WAR artifact to the Elastic Beanstalk environment.
3. Elastic Beanstalk deployed the application to its provisioned EC2 instances.
4. Accessed the application through the AWS-generated Elastic Beanstalk endpoint during project implementation.

Deployment Platform: AWS Elastic Beanstalk

9. Application Verification

The application login page was accessed through the Elastic Beanstalk environment during project implementation.

Application Components:

- Application Hosting: AWS Elastic Beanstalk
- Application Compute: Amazon EC2 instances provisioned by Elastic Beanstalk
- Database: Amazon RDS – MySQL 8.4
- Caching: Amazon ElastiCache – Memcached 1.6
- Messaging: Amazon MQ – RabbitMQ

10. Project Implementation Notes

- Application Deployment: The VProfile WAR artifact was deployed to AWS Elastic Beanstalk.
- Database Initialization: A temporary EC2 instance was used to initialize the RDS database and was deleted after use.
- Build Environment: A separate EC2 instance named "Builder" was used for Java and Maven build operations.
- Application Availability: The application was accessed during project implementation. The AWS resources have since been cleaned up, and the application is no longer hosted.
- Domain Configuration: No custom domain was purchased or configured.
- HTTPS and SSL: The application was accessed over HTTP. HTTPS and SSL configuration are not claimed as completed.
- Security: Actual credentials, private keys and backend service endpoints are excluded from this repository.
