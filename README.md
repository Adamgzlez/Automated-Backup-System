# Automated Backup System

## Overview

This project is an enterprise-style automated backup solution built in Microsoft Azure. It automatically copies files between Azure Blob Storage containers, monitors backup activity, detects failures, and sends email notifications using Azure Monitor and Action Groups.

The project demonstrates serverless automation, cloud storage management, monitoring, logging, and alerting using native Azure services.

---

# Architecture

The solution uses the following Azure services:

* Azure Storage Account
* Azure Blob Storage
* Azure Logic App
* Azure Monitor
* Azure Monitor Alerts
* Azure Action Groups
* Log Analytics

---

# Workflow

1. Files are uploaded to the source Azure Blob Storage container.
2. An Azure Logic App is triggered to begin the backup process.
3. The Logic App copies each blob to the backup container.
4. Azure Monitor and Log Analytics record the backup activity.
5. Azure Monitor checks for backup failures.
6. If a failure is detected, an Azure Monitor Alert triggers an Action Group.
7. The Action Group sends an email notification to the administrator.

---

# Architecture Diagram

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/05c9f314-415b-442e-afd5-f98bf9bec6a2" />

---

# Technologies Used

* Microsoft Azure
* Azure Logic App
* Azure Storage Accounts
* Azure Blob Storage
* Azure Monitor
* Azure Monitor Alerts
* Azure Action Groups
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

## 3. Azure Logic App

Created an Azure Logic App responsible for automating the backup process.

Responsibilities include:

* Reading blobs from the source container
* Copying files into the backup container
* Recording success or failure
* Returning execution status

---

## 4. Backup Process

The Azure Logic App automatically copies new files into the backup container.

This removes the need for manual backups while ensuring backup copies remain available.

---

## 5. Monitoring

Azure Monitor continuously tracks Logic App workflow executions.

Metrics include:

* Successful backups
* Failed backups
* Logic App run history
* Errors
* Runtime performance

---

## 6. Log Analytics

Log Analytics stores backup logs for investigation and troubleshooting.

Example investigations include:

* Failed backup attempts
* Logic App execution errors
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

<img width="935" height="702" alt="Resource Group 01" src="https://github.com/user-attachments/assets/4541e0ab-4ec8-455b-9e56-f176fe60d0b8" />

---

### Azure Storage Account

<img width="1093" height="479" alt="Storage Account Overview 02" src="https://github.com/user-attachments/assets/78f8efa2-b83f-4e32-b8e1-72c9d108872b" />

---

### Blob Containers

#### Overview

<img width="1050" height="304" alt="Overview of Containers - 03" src="https://github.com/user-attachments/assets/c0a12edd-2a9f-4c98-b1d6-059c3766b0c3" />

#### Source File Container

<img width="1694" height="404" alt="source-files container - 03" src="https://github.com/user-attachments/assets/35613cdf-c6b8-43c6-979d-f1de4f1c06b9" />

#### Backup File Container

<img width="1685" height="404" alt="backup-files container - 03" src="https://github.com/user-attachments/assets/b4c71f69-d252-4210-90b8-959980621809" />

---

### Azure Logic App Design

<img width="363" height="775" alt="Logic App Designer - 05" src="https://github.com/user-attachments/assets/b59af5d9-ebbf-400f-918b-5025014a50c9" />

---

### Successful Backup

<img width="851" height="526" alt="Successful Run History - 06" src="https://github.com/user-attachments/assets/fb82d616-da76-4d29-8e1d-fdf2849d472c" />

---

### Failed Backup

#### Failed Run History

<img width="793" height="572" alt="Failed Run History - 07" src="https://github.com/user-attachments/assets/bec4d22b-87ca-49c9-9e64-d0df87ffce13" />

#### Alert Rule Fired

<img width="1110" height="374" alt="alert-rule-fired - 07" src="https://github.com/user-attachments/assets/be8dda23-ce66-4045-a3c2-8925eb4585ba" />

---

### Azure Monitor Alert Rule

<img width="1460" height="658" alt="Alert Rule -09" src="https://github.com/user-attachments/assets/a11881ef-ea2e-4fa9-879f-8feb279637a1" />

---

### Action Group

<img width="1010" height="501" alt="Action Group - 08" src="https://github.com/user-attachments/assets/e6986d0a-8483-408e-931c-8360a3dba36d" />

---

### Email Notification

<img width="750" height="1001" alt="Email Alert Received - 09" src="https://github.com/user-attachments/assets/2ea0f965-0480-41f7-828e-0cf0bc4b46c1" />

---

# Challenges and Troubleshooting

During development, several issues were encountered and resolved.

## Storage Permissions

Configured the Azure Logic App with the correct permissions to access Azure Blob Storage.

## Logic App Validation

Verified the Logic App executed successfully and confirmed blobs were copied into the backup container.

## Alert Configuration

Initially, alert notifications did not trigger correctly.

The alert rule and Action Group configuration were reviewed and corrected until email notifications were successfully delivered.

These troubleshooting steps reinforced the importance of validating permissions, monitoring cloud resources, and testing automated workflows.

---

# Skills Demonstrated

This project demonstrates experience with:

* Cloud Infrastructure
* Serverless Computing
* Azure Logic Apps
* Workflow Automation
* Azure Storage
* Azure Blob Storage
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

This project demonstrates practical cloud engineering skills by combining Azure Storage, Azure Logic Apps, monitoring, logging, and automated alerting into a reliable backup solution suitable for enterprise environments.
