VProfile – AWS Re-Architecture

1. Architecture Overview

The VProfile application was re-architected on AWS Cloud by moving its database, caching and messaging components to managed AWS services.

AWS Elastic Beanstalk was used to deploy and manage the Java application, while Amazon RDS, Amazon ElastiCache and Amazon MQ provided the backend services.

The project also covered AWS concepts such as load balancing, Auto Scaling, content delivery and DNS as part of the broader re-architecture design.

2. Implemented Architecture Components

2.1 Application Hosting Layer

AWS Elastic Beanstalk

- Managed application deployment environment.
- Hosted the VProfile Java application.
- Provisioned two EC2 application instances.
- Managed the underlying application environment.

Elastic Load Balancing

- Used as part of the Elastic Beanstalk environment.
- Distributed application requests across the application instances.

Auto Scaling

- Provided application instance scaling capability through the Elastic Beanstalk environment.
- Supported adjustment of application capacity based on configured requirements.

2.2 Database Layer

Amazon RDS – MySQL Community 8.4

- Provided managed relational database functionality.
- Stored the application's persistent data.
- Used an RDS DB Parameter Group for database configuration.
- Used an RDS DB Subnet Group for database network placement.

2.3 Caching Layer

Amazon ElastiCache – Memcached 1.6

- Provided managed in-memory caching.
- Supported caching of application data.
- Used an ElastiCache Parameter Group for configuration.

2.4 Messaging Layer

Amazon MQ – RabbitMQ

- Provided managed message broker functionality.
- Supported messaging between application components.

3. Application Request and Backend Flow

The deployed application was accessed through its AWS-generated Elastic Beanstalk endpoint.

The application environment handled incoming requests through its load balancing layer and distributed them across the provisioned application instances.

The application instances communicated with the managed backend services:

- Amazon RDS: MySQL database operations.
- Amazon ElastiCache: Memcached caching operations.
- Amazon MQ: RabbitMQ messaging operations.

These backend services provide separate capabilities to the application; they are not sequential components in a single request path.

4. Backend Infrastructure and Connectivity

4.1 Database Connectivity

- The application used the Amazon RDS MySQL endpoint for database connectivity.
- A temporary EC2 instance was used to initialize the database.
- The MySQL client was used to connect to RDS and import the application database backup.
- The temporary instance was deleted after database initialization.

4.2 Caching Connectivity

- The application used Amazon ElastiCache with Memcached for caching operations.
- The cache endpoint was retrieved for application connectivity.

4.3 Messaging Connectivity

- The application used Amazon MQ with RabbitMQ for message broker functionality.

4.4 Security Group Configuration

- Created the backend security group "vprofile-backend-sg".
- Initially configured a self-referencing inbound rule.
- Added the Elastic Beanstalk EC2 instance security group as an inbound traffic source.
- Configured backend connectivity through security group rules.

Refer to "security-groups.md" for the documented security group configuration.

5. Application Build and Deployment Architecture

The application build and deployment process involved:

1. Cloning the VProfile source code from GitHub.
2. Checking out the "awsrefactor" branch.
3. Preparing an EC2 build instance named "Builder".
4. Installing OpenJDK 21 and Apache Maven.
5. Building the Java application using Maven.
6. Generating the "vprofile-v2.war" deployment artifact.
7. Deploying the WAR artifact to the Elastic Beanstalk environment.

Build Environment: Amazon EC2

Java Version: OpenJDK 21

Build Tool: Apache Maven

Deployment Artifact: "target/vprofile-v2.war"

Deployment Platform: AWS Elastic Beanstalk

6. Application Scaling and Load Balancing

- Elastic Beanstalk managed the application environment.
- The environment provisioned two EC2 application instances.
- The load balancing layer distributed requests across the application instances.
- Auto Scaling provided the capability to adjust application capacity.

7. Additional AWS Architecture Concepts

The project notes also covered the following services as part of the broader AWS architecture design. Their hands-on implementation is not claimed here.

7.1 Amazon CloudFront

- AWS Content Delivery Network (CDN).
- Covered as a content delivery layer in the architecture design.

7.2 Amazon Route 53

- AWS DNS service.
- Covered as a DNS component in the intended application request flow.

7.3 Amazon S3

- AWS object storage service.
- Covered as a possible storage location for application deployment artifacts.

7.4 Amazon CloudWatch

- AWS monitoring and observability service.
- Covered as a monitoring component for AWS infrastructure.

8. Application Access

The application was accessed using the AWS-generated Elastic Beanstalk DNS endpoint:

"vprorearch.us-east-1.elasticbeanstalk.com"

- Custom Domain: No custom domain was purchased or configured.
- Access Protocol: HTTP.
- HTTPS/SSL: Not claimed as a completed configuration.
- Current Availability: The application is no longer hosted because the AWS resources have been cleaned up.

9. AWS Architecture Diagram

The following diagram represents the confirmed core components of the VProfile AWS re-architecture.

"VProfile AWS Re-Architecture Diagram" (architecture-diagram.png)

10. Architecture Summary

The re-architected VProfile application demonstrates the use of AWS managed services for application hosting and backend infrastructure.

Elastic Beanstalk manages the Java application environment, while Amazon RDS, Amazon ElastiCache and Amazon MQ provide managed database, caching and messaging capabilities.

The project demonstrates how a traditional multi-tier Java application can be re-architected using managed AWS services.
