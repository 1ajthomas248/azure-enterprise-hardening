# AZURE BASTION LAB
### Overview
This lab demonstrates how to securely administer Azure virtual machines using Azure Bastion, eliminating the need for public IP addresses on VMs. The goal was to replace direct SSH access over the internet with a private, browser-based access model that aligns with enterprise security best practices.

This lab is part of the Azure Pre-Capstone Foundations series and focuses on reducing attack surface while maintaining operational access.

### Objectives

Deploy Azure Bastion in an existing virtual network

Remove public IP access from a Linux virtual machine

Validate secure SSH access using Azure Bastion

Confirm that direct internet-based SSH access is blocked

### Environment

Azure Subscription: Main

Resource Group: rg-vm-security-labs

Region: East US

Virtual Network: vm-web-01-vnet

Virtual Machine: vm-web-01 (Linux)

Bastion Host: web01-bastion

### Architecture Summary
Prior to this lab, the virtual machine was accessed using a public IP address over SSH. After deploying Azure Bastion, administrative access is provided through the Azure Portal using Bastion, and the virtual machine no longer has a public IP address.

All SSH traffic now flows through Azure’s internal backbone network, improving security and auditability.

### Lab Steps Summary

### Step 1: Remove VM Public IP
Detached the public IP address from the virtual machine’s network interface. Verified that the VM retained only a private IP address.

<img width="512" height="260" alt="image" src="https://github.com/user-attachments/assets/2b30f184-0233-4f7a-a6dd-e52ee27466a6" />

### Step 2: Prepare Network for Bastion
Created a dedicated subnet named AzureBastionSubnet within the virtual network with a /26 address range, as required by Azure Bastion.

<img width="512" height="129" alt="image" src="https://github.com/user-attachments/assets/eff8e10d-88b7-4863-ae12-ea6ceef8f39a" />

### Step 3: Deploy Azure Bastion
Deployed an Azure Bastion host in the same region and virtual network as the VM. Created a new, dedicated public IP address for Bastion.

<img width="455" height="512" alt="image" src="https://github.com/user-attachments/assets/fd7c9359-1e77-4c37-ab0a-fd29e7adf5d0" />

### Step 4: Validate Bastion Connectivity
Connected to the virtual machine using SSH through Azure Bastion in the Azure Portal. Verified that access was successful only when the VM was running.

<img width="512" height="429" alt="image" src="https://github.com/user-attachments/assets/28e65eeb-7913-4d37-be34-c3a04212d1dc" />

### Security Benefits

Eliminates exposed SSH ports on the internet

Removes public IPs from virtual machines

Centralizes administrative access through Azure

Improves auditability and aligns with zero-trust principles

### Lessons Learned
This lab reinforced the importance of designing for secure access rather than relying on perimeter exposure. Azure Bastion provides a clean and enterprise-ready solution for managing virtual machines without increasing attack surface.

Operational troubleshooting, such as verifying VM power state and understanding browser behavior, is a critical part of real-world cloud administration.
