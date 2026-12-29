# UrbanCart – AWS 3-Tier E-Commerce Application

UrbanCart is a full-stack e-commerce web application deployed on **Amazon Web Services (AWS)** using a **3-tier architecture**.

The project demonstrates how to deploy and host a web application using separate frontend, backend, and database layers within a custom AWS VPC. It also implements secure network communication between application tiers and automated deployment using GitHub Actions.

## AWS 3-Tier Architecture

The application is deployed within a custom AWS VPC using three separate layers:

### 1. Presentation Tier (Frontend)
- React-based frontend application.
- Hosted on an EC2 instance in a private subnet.
- Nginx serves the frontend application.
- Application traffic is received through an internet-facing Application Load Balancer (ALB).

### 2. Application Tier (Backend)
- Node.js and Express.js backend application.
- Hosted on a separate EC2 instance in a private subnet.
- PM2 manages the backend application process.
- Communicates with the database through private network connectivity.

### 3. Database Tier
- MongoDB Community Server hosted on a separate EC2 instance.
- Deployed in a private subnet.
- Database access is restricted to the backend security group.

### Network Architecture
- Custom VPC with public and private subnets across multiple Availability Zones.
- Internet Gateway provides internet connectivity to the public layer.
- NAT Gateway enables outbound internet access from private subnets.
- Bastion Host provides controlled SSH access to private EC2 instances.
- Security Groups restrict communication between application tiers.


<img width="2124" height="1764" alt="image" src="https://github.com/user-attachments/assets/ad0897b7-957d-45f2-8e1b-28169c0b2486" />

## Technologies Used

| Category | Technologies |
|---|---|
| Cloud Platform | Amazon Web Services (AWS) |
| Compute | Amazon EC2 |
| Networking | VPC, Subnets, Internet Gateway, NAT Gateway, Route Tables |
| Load Balancing | Application Load Balancer (ALB) |
| Security | Security Groups, IAM |
| Frontend | React.js, Nginx |
| Backend | Node.js, Express.js |
| Database | MongoDB Community Server |
| Process Management | PM2 |
| CI/CD | GitHub Actions |
| Version Control | Git, GitHub |
| Operating System | Ubuntu Linux |

## Deployment Process

1. Created a custom VPC with public and private subnets across multiple Availability Zones.
2. Configured Internet Gateway, NAT Gateway, route tables and Security Groups.
3. Launched separate EC2 instances for the frontend, backend and database tiers.
4. Configured an Application Load Balancer to receive incoming application traffic.
5. Deployed the React frontend and configured Nginx to serve the application.
6. Deployed the Node.js backend and used PM2 to manage the application process.
7. Installed and configured MongoDB Community Server on a separate private EC2 instance.
8. Configured secure communication between the application tiers.
9. Integrated GitHub Actions for automated deployment to EC2.

## Application Features

- User registration and login.
- Product catalogue with multiple categories.
- Shopping cart and quantity management.
- Cart total calculation.
- Demo checkout confirmation.

**Note:** Checkout is for demonstration purposes only. No real payment processing is integrated.

## Security Configuration

- Deployed application and database servers in private subnets.
- Used Security Groups to control inbound and outbound traffic.
- Restricted database access to the backend Security Group.
- Used a Bastion Host for controlled SSH access to private EC2 instances.
- Stored application environment variables in a separate `.env` file.
- Excluded `.env` files and `node_modules` from Git tracking using `.gitignore`.
- Used IAM roles for EC2 access to supported AWS services.

## Project Status

- Application deployment and AWS infrastructure setup completed.
- Source code published in this GitHub repository.
- AWS infrastructure is intended for demonstration and learning purposes.

**Note:** The live AWS environment may not be available when the infrastructure is stopped or deleted.

## Project Screenshots

### Application Screenshots

**1. UrbanCart Homepage**

![UrbanCart Homepage](screenshots/application/01-UrbanCart-Homepage.png)

**2. Shoes Catalogue**

![Shoes Page](screenshots/application/02-Shoes-Page.png)

**3. Accessories Catalogue**

![Accessories Page](screenshots/application/03-Accessories-Page.png)

**4. Luggage Catalogue**

![Luggage Page](screenshots/application/04-Luggages-Page.png)

**5. Shopping Cart**

![Shopping Cart](screenshots/application/05-Shopping-Cart.png)

**6. Checkout Confirmation**

![Checkout Confirmation](screenshots/application/06-Checkout-Confirmation.png)

### AWS Infrastructure Screenshots

**1. VPC Configuration**

![UrbanCart VPC](screenshots/aws-infrastructure/07-UrbanCart-VPC.png)

**2. Subnets Overview**

![Subnets Overview](screenshots/aws-infrastructure/08A-UrbanCart-Subnets-Overview.png)

**3. Public and Private Route Tables**

![Public Route Table](screenshots/aws-infrastructure/09A-Public-Route-Table.png)

**4. NAT Gateway**

![NAT Gateway](screenshots/aws-infrastructure/11-NAT-Gateway.png)

**5. EC2 Instances**

![EC2 Instances](screenshots/aws-infrastructure/18%20%E2%80%93%20All%20EC2%20Instances%20overview.png)

**6. Application Load Balancer**

![Application Load Balancer](screenshots/aws-infrastructure/23%20%E2%80%93%20Application%20Load%20Balancer%20Configuration.png)

For additional AWS configuration and deployment evidence, see the complete [AWS Infrastructure Screenshots folder](screenshots/aws-infrastructure/).

## Repository

GitHub: https://github.com/plndevops/UrbanCart

## Author

**Pavan Kumar**

Cloud | DevOps | AWS | Linux
