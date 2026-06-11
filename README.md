# Terraform AWS High Availability Web Application

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform to provision a highly available web application environment on AWS.

The infrastructure includes:

* Custom VPC
* Two Public Subnets across different Availability Zones
* Internet Gateway
* Route Tables
* Security Groups
* Two EC2 Web Servers
* Application Load Balancer (ALB)
* Target Group
* Health Checks
* S3 Bucket

## Architecture

The Application Load Balancer distributes incoming traffic between two EC2 instances deployed in separate Availability Zones, ensuring high availability and fault tolerance.

## Technologies Used

* Terraform
* AWS EC2
* AWS VPC
* AWS S3
* AWS Application Load Balancer
* Linux
* Apache Web Server
* VS Code
* PowerShell

## Deployment Steps

### Initialize Terraform

terraform init

### Validate Configuration

terraform validate

### Review Execution Plan

terraform plan

### Deploy Infrastructure

terraform apply

## Infrastructure Components

### Networking

* VPC: 10.0.0.0/16
* Public Subnet 1: 10.0.0.0/24
* Public Subnet 2: 10.0.1.0/24

### Compute

* EC2 Instance 1
* EC2 Instance 2

### Load Balancing

* Application Load Balancer
* Target Group
* Health Checks

### Storage

* S3 Bucket

## Key Features

* Infrastructure as Code
* Automated Web Server Configuration
* Load Balancing
* High Availability Architecture
* Multi Availability Zone Deployment
* Reusable Terraform Configuration

## Screenshots

Screenshots of Terraform deployment, AWS resources, and load balancing validation are available in the screenshots folder.

## Author

Ninad Tawde
MSc Cloud Native Computing
