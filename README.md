VProfile – AWS Cloud Re-Architecture

1. Project Overview

This project focuses on re-architecting the VProfile multi-tier Java application on AWS Cloud by replacing self-managed backend infrastructure with AWS managed services.

The application uses AWS Elastic Beanstalk for deployment and managed services for database, caching and messaging.

2. Project Objectives

- Move backend components to AWS managed services.
- Reduce infrastructure administration overhead.
- Build flexible and scalable cloud infrastructure.
- Deploy the Java application using Elastic Beanstalk.
- Integrate managed database, caching and messaging services.

3. AWS Architecture Components

3.1 Application Hosting

- AWS Elastic Beanstalk
- Amazon EC2 instances
- Elastic Load Balancing
- Auto Scaling

3.2 Database Layer

- Amazon RDS
- MySQL Community 8.4
- RDS DB Parameter Group
- RDS DB Subnet Group

3.3 Caching Layer

- Amazon ElastiCache
- Memcached 1.6
- ElastiCache Parameter Group

3.4 Messaging Layer

- Amazon MQ
- RabbitMQ

3.5 Application Delivery and Storage

- Amazon CloudFront
- Amazon S3
- Amazon Route 53

4. Infrastructure Configuration

4.1 Security Groups and Key Pair

- Created an EC2 key pair for instance access.
- Configured Security Groups for the backend services.
- Updated backend Security Group rules to allow required communication from the Elastic Beanstalk environment.

4.2 Amazon RDS Configuration

- Created an RDS instance using MySQL Community 8.4.
- Configured the RDS DB Parameter Group and DB Subnet Group.
- Used a temporary EC2 instance with the MySQL client to connect to RDS.
- Initialized the application database using the SQL file from the VProfile source code.
- Verified database initialization by checking the tables.

4.3 Amazon ElastiCache Configuration

- Configured ElastiCache using Memcached 1.6.
- Created an ElastiCache Parameter Group.
- Prepared the managed caching service for application integration.

4.4 Amazon MQ Configuration

- Configured Amazon MQ using RabbitMQ.
- Prepared the managed message broker for application integration.

4.5 Elastic Beanstalk Configuration

- Created an Elastic Beanstalk application environment.
- Deployed the application using two instances.
- Updated the environment health check path to "/login".
- Configured backend Security Group access for the Beanstalk instances.

5. Application Build and Deployment

- Cloned the VProfile source code from GitHub.
- Installed OpenJDK 21 and Apache Maven.
- Performed Maven validation and testing.
- Built the Java application and generated the WAR (Web Application Archive) artifact.
- Deployed the WAR artifact to the Elastic Beanstalk environment.

6. Application Access

The application was accessed using the AWS-generated Elastic Beanstalk DNS endpoint:

"vprorearch.us-east-1.elasticbeanstalk.com"

No custom domain was purchased or configured.

7. Application Delivery Architecture

The project covered the role of the following services in application delivery:

- Amazon CloudFront: Content Delivery Network (CDN).
- Amazon Route 53: DNS resolution.
- Elastic Load Balancing: Distributes incoming application traffic.
- Elastic Beanstalk: Manages the application environment and instances.

8. Technologies and Services Used

AWS: EC2, Elastic Beanstalk, RDS, ElastiCache, Amazon MQ, CloudFront, S3, Route 53, Elastic Load Balancing, Auto Scaling and Security Groups.

Application and Build Tools: Linux, Git, GitHub, Git Bash, OpenJDK 21, Apache Maven and Apache Tomcat.

Backend Technologies: MySQL, Memcached and RabbitMQ.

9. Key Learnings

- Understanding AWS application re-architecture.
- Integrating managed database, caching and messaging services.
- Configuring backend connectivity and Security Groups.
- Initializing an RDS database using a temporary EC2 instance.
- Building and deploying a Java application using Maven and Elastic Beanstalk.
- Understanding load balancing, Auto Scaling and content delivery.

10. Project Outcome

Deployed the VProfile Java application in an AWS Elastic Beanstalk environment with managed backend services, including Amazon RDS, ElastiCache and Amazon MQ.
