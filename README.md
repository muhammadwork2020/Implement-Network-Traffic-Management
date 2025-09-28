# 🚦 Azure Traffic Management Lab — AZ-104

This lab demonstrates how to configure and test **Azure Load Balancer** and **Azure Application Gateway** to manage public traffic across virtual machines. It’s part of my AZ-104 certification prep and showcases modular, screenshot-based documentation for secure, reproducible learning.

## 🧠 Lab Objectives

- Provision infrastructure using an ARM template  
- Configure a **Standard Public Load Balancer** for layer 4 traffic distribution  
- Deploy an **Application Gateway** for layer 7 routing with path-based rules  
- Validate routing to image and video servers via public IP

## 🛠️ Technologies Used

- Azure Resource Manager (ARM) Templates  
- Azure Load Balancer (Standard SKU)  
- Azure Application Gateway (Standard V2)  
- Virtual Machines  
- Network Security Groups  
- Public IPs and Subnets

## 🔍 Tasks Overview

### Task 1: Provision Infrastructure  
Used a custom ARM template to deploy:
- 1 Virtual Network with 3 subnets  
- 3 Virtual Machines  
- 1 Network Security Group  

### Task 2: Configure Azure Load Balancer  
- Created a Standard Public Load Balancer  
- Configured frontend IP, backend pool, health probe, and load balancing rule  
- Verified round-robin traffic between VM0 and VM1

### Task 3: Configure Azure Application Gateway  
- Created a dedicated subnet for the gateway  
- Configured frontend IP, backend pools, and routing rule  
- Added path-based routing:
  - `/image/*` → VM1  
  - `/video/*` → VM2  
- Verified routing via public IP


