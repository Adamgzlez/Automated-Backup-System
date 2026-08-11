# Automated Backup System

## Overview

This project is a cloud-based automated backup solution built in Microsoft Azure. It automatically copies files from a source Azure Blob Storage container to a backup container, monitors backup operations, logs backup activity, and sends email notifications if a backup fails.

The project demonstrates serverless automation, cloud storage management, monitoring, logging, and alerting using native Azure services.

---

# Architecture

The solution uses the following Azure services:

* Azure Storage Account
* Azure Blob Storage
* Azure Function App
* Azure Monitor
* Azure Log Analytics Workspace
* Azure Monitor Alerts
* Azure Action Groups

---

# Workflow

1. Files are uploaded to the source Blob Storage container.
2. An Azure Function is triggered to begin the backup process.
3. The Function copies each blob to the backup container.
4. Azure Monitor and Log Analytics record the backup activity.
5. Azure Monitor checks for backup failures.
6. If a failure is detected, an Azure Monitor Alert triggers an Action Group.
7. The Action Group sends an email notification to the administrator.

---

# Architecture Diagram

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/a95210d4-8811-4362-a13c-db4ef730a0a5" />

---

# Technologies Used

* Microsoft Azure
* Azure Functions
* Azure Storage Accounts
* Azure Blob Storage
* Azure Monitor
* Azure Log Analytics
* Azure Monitor Alerts
* Azure Action Groups
* Python
* Azure Portal

---

# Implementation

## 1. Resource Group

Created a dedicated Azure resource group to contain all backup resources.

Example:

`rg-automated-backup`

---

## 2. Azure Storage

Created two Blob Storage containers:

### Source Container

Stores the original files uploaded by users.

### Backup Container

Stores copies of every protected file.

---

## 3. Azure Function

Created a Python Azure Function responsible for automating the backup process.

Responsibilities include:

* Reading blobs from the source container
* Copying files into the backup container
* Recording success or failure
* Returning execution status

---

## 4. Backup Process

The function automatically copies new files into the backup container.

This removes the need for manual backups while ensuring backup copies remain available.

---

## 5. Monitoring

Azure Monitor continuously tracks Function executions.

Metrics include:

* Successful backups
* Failed backups
* Function execution history
* Errors
* Runtime performance

---

## 6. Log Analytics

Log Analytics stores backup logs for investigation and troubleshooting.

Example investigations include:

* Failed backup attempts
* Function errors
* Backup execution history
* Runtime diagnostics

---

## 7. Azure Monitor Alerts

Created alert rules that monitor backup failures.

When predefined conditions are met, Azure automatically creates an alert.

---

## 8. Action Groups

Configured an Azure Action Group to notify administrators.

When a backup failure occurs:

Azure Monitor Alert

↓

Action Group

↓

Email Notification

---

# Screenshots

### Resource Group

<img width="935" height="702" alt="Resource Group 01" src="https://github.com/user-attachments/assets/fd7097f1-6331-42ae-b3ce-a01b037cfa9e" />

---

### Azure Storage Account

<img width="1093" height="479" alt="Storage Account Overview 02" src="https://github.com/user-attachments/assets/0e7e170f-17ca-4d7b-80cb-313b27423710" />

---

### Blob Containers

Overview
<img width="1050" height="304" alt="Overview of Containers - 03" src="https://github.com/user-attachments/assets/7d59dc58-4a66-498b-a859-e764fe2d5a68" />

Source File Containers
<img width="1694" height="404" alt="source-files container - 03" src="https://github.com/user-attachments/assets/6e5f6b86-2894-43ef-9e06-03449cbb45d6" />

Backup File Containers
<img width="1685" height="404" alt="backup-files container - 03" src="https://github.com/user-attachments/assets/8cf9a0ac-fe93-4e39-8153-5c222c3d34e8" />

---

### Azure Logic App Design

<img width="363" height="775" alt="Logic App Designer - 05" src="https://github.com/user-attachments/assets/9d647bad-741b-4fbb-a828-153f91340049" />

---

### Successful Backup

<img width="851" height="526" alt="Successful Run History - 06" src="https://github.com/user-attachments/assets/41f7a0e1-6119-4ae0-9d32-ee962926e449" />

---

### Failed Backup

Failed Run History
<img width="793" height="572" alt="Failed Run History - 07" src="https://github.com/user-attachments/assets/1c98ceea-5ff4-4480-ae8e-a5a86c646de9" />

Alert Rule Fired
<img width="1110" height="374" alt="alert-rule-fired - 07" src="https://github.com/user-attachments/assets/372dac9b-3174-41a2-a938-370cec0843ce" />

---

### Azure Monitor Alert Rule

<img width="1460" height="658" alt="Alert Rule -09" src="https://github.com/user-attachments/assets/8718af46-0af1-4731-9473-1ff88488bd7d" />

---

### Action Group

<img width="1010" height="501" alt="Action Group - 08" src="https://github.com/user-attachments/assets/02711fb2-c2ee-4872-87ad-57f560495eb1" />

---

### Email Notification

<img width="750" height="1001" alt="Email Alert Received - 09" src="https://github.com/user-attachments/assets/f5e2a685-2cae-4435-aa22-83df5c33ecf9" />

---

# Challenges and Troubleshooting

During development, several issues were encountered and resolved.

## Storage Permissions

Configured the Azure Function with the correct permissions to access Blob Storage.

## Function Deployment

Verified the Function executed correctly after deployment and confirmed successful blob copying.

## Alert Configuration

Initially, alert notifications did not trigger correctly.

The alert rule and Action Group configuration were reviewed and corrected until email notifications were successfully delivered.

These troubleshooting steps reinforced the importance of validating permissions, monitoring cloud resources, and testing automated workflows.

---

# Skills Demonstrated

This project demonstrates experience with:

* Cloud Infrastructure
* Serverless Computing
* Azure Storage
* Azure Blob Storage
* Python Automation
* Backup Automation
* Cloud Monitoring
* Azure Monitor
* Azure Log Analytics
* Alerting
* Action Groups
* Cloud Troubleshooting
* Cloud Operations
* Resource Management

---

# Future Improvements

Potential enhancements include:

* Incremental backups
* Blob versioning support
* Scheduled backup windows
* Backup retention policies
* File integrity validation using hashes
* Backup success dashboard
* Microsoft Teams or Slack notifications
* Infrastructure as Code using Terraform or Bicep
* Recovery automation
* Cross-region backup replication

---

# Project Outcome

The completed solution automatically protects files stored in Azure Blob Storage by creating backup copies without manual intervention. The system continuously monitors backup operations, records execution logs, and immediately notifies administrators if a backup fails.

This project demonstrates practical cloud engineering skills by combining Azure Storage, Azure Functions, monitoring, logging, and automated alerting into a reliable backup solution suitable for enterprise environments.
