Security Groups – AWS Re-Architecture

1. Overview

Security groups were configured to control communication between the Elastic Beanstalk application environment and the managed backend services.

The project used a backend security group named "vprofile-backend-sg".

2. Backend Security Group

Security Group Name: "vprofile-backend-sg"

The initial inbound rule allowed all traffic from the same security group.

This self-referencing rule allowed resources associated with this security group to communicate with one another.

3. Application-to-Backend Connectivity

After creating the Elastic Beanstalk environment, the security group attached to a Beanstalk EC2 instance was identified.

Its security group ID was added as an inbound traffic source in "vprofile-backend-sg".

This allowed the application environment to communicate with the backend resources associated with the backend security group.

4. Backend Services

The backend infrastructure included:

- Amazon RDS: MySQL Community 8.4
- Amazon ElastiCache: Memcached 1.6
- Amazon MQ: RabbitMQ

These services provided database, caching and messaging functionality to the VProfile application.

5. Connectivity Flow

The intended communication relationship was:

- Elastic Beanstalk application instances → Backend services
- Backend resources within the same security group → Internal communication through the self-referencing rule

6. Security Considerations

The lab configuration included an all-traffic rule. This was suitable for the recorded learning exercise but is broader than a recommended production configuration.

For production environments, inbound access should be restricted to the required service ports and trusted security group sources.

7. Summary

Security groups controlled communication between the Elastic Beanstalk application instances and the managed backend services. The configuration demonstrated security group references and internal resource communication in AWS.
