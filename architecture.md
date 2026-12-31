VProfile – AWS Re-Architecture

1. Architecture Overview

The VProfile application was re-architected on AWS Cloud by moving its database, caching and messaging components to managed AWS services.

AWS Elastic Beanstalk was used to deploy and manage the Java application, while Amazon RDS, Amazon ElastiCache and Amazon MQ provided the backend services.

The architecture also covers load balancing, Auto Scaling, content delivery and DNS.

2. Architecture Components

2.1 Application Hosting Layer

AWS Elastic Beanstalk

- Managed application deployment environment.
- Hosted the VProfile Java application.
- Environment deployed with two application instances.
- Managed the underlying application infrastructure.

Elastic Load Balancing

- Distributes incoming application requests across the application instances.
- Used as part of the Elastic Beanstalk environment.

Auto Scaling

- Supports application instance scaling based on configured requirements.
- Works with the Elastic Beanstalk environment.

2.2 Database Layer

Amazon RDS – MySQL Community 8.4

- Provides managed relational database functionality.
- Stores the application's persistent data.
- Uses an RDS DB Parameter Group for database configuration.
- Uses an RDS DB Subnet Group for database network placement.

2.3 Caching Layer

Amazon ElastiCache – Memcached 1.6

- Provides managed in-memory caching.
- Reduces repeated database access for cacheable application data.
- Uses an ElastiCache Parameter Group for configuration.

2.4 Messaging Layer

Amazon MQ – RabbitMQ

- Provides managed message broker functionality.
- Supports communication through messaging between application components.

2.5 Application Delivery Layer

Amazon CloudFront

- Acts as a Content Delivery Network (CDN).
- Provides the content delivery layer in the planned architecture.

Amazon Route 53

- Provides DNS functionality in the planned application delivery architecture.

Amazon S3

- Provides object storage for application artifacts.

3. Application Request Flow

The architecture notes describe the following intended request flow:

1. Users access the application through the DNS entry.
2. Route 53 resolves the application domain.
3. CloudFront acts as the content delivery layer.
4. Requests reach the Application Load Balancer.
5. The load balancer distributes requests across the Elastic Beanstalk application instances.
6. The application instances process requests and communicate with the managed backend services.

The application backend consists of:

- Amazon RDS for MySQL database operations.
- Amazon ElastiCache for Memcached caching.
- Amazon MQ for RabbitMQ messaging.

These services provide separate backend capabilities to the application.

4. Backend Infrastructure and Connectivity

4.1 Database Connectivity

The application connects to the Amazon RDS MySQL endpoint for database operations.

A temporary EC2 instance was used to initialize the database by connecting to the RDS endpoint with the MySQL client.

4.2 Caching Connectivity

The application uses the Amazon ElastiCache Memcached service for caching operations.

4.3 Messaging Connectivity

The application uses Amazon MQ with RabbitMQ for message broker functionality.

4.4 Security Group Configuration

Backend Security Groups were updated to allow the required communication from the Elastic Beanstalk application environment.

Internal communication rules were also configured for backend connectivity.

5. Application Deployment Architecture

The application deployment process involved:

1. Cloning the VProfile source code from GitHub.
2. Installing OpenJDK 21 and Maven.
3. Building the Java application using Maven.
4. Generating the WAR deployment artifact.
5. Deploying the WAR artifact to the Elastic Beanstalk environment.
6. Running the application using the managed application instances.

The project architecture also included Amazon S3 for application artifact storage.

6. Application Scaling and Load Balancing

Elastic Beanstalk managed the application environment, including its load balancing and Auto Scaling capabilities.

The environment was deployed with two application instances.

The load balancer distributed incoming requests across the registered application instances, while Auto Scaling provided the capability to adjust application capacity.

7. Application Monitoring

CloudWatch is an AWS monitoring service relevant to the application infrastructure.

The project notes identify the application environment's load balancing and Auto Scaling components as part of the managed infrastructure.

8. Application Access

The application was accessed using the AWS-generated Elastic Beanstalk DNS endpoint:

"vprorearch.us-east-1.elasticbeanstalk.com"

No custom domain was purchased or configured.

9. AWS Architecture Diagram

The following diagram illustrates the VProfile AWS re-architecture, including application hosting, managed backend services and the application delivery layer.

"VProfile AWS Re-Architecture Diagram" (architecture-diagram.png)

10. Architecture Summary

The re-architected VProfile application uses AWS managed services to reduce the need to maintain individual backend servers.

Elastic Beanstalk manages application deployment, while Amazon RDS, ElastiCache and Amazon MQ provide managed database, caching and messaging capabilities.

The architecture demonstrates how a traditional multi-tier application can be moved towards a managed AWS infrastructure model.
