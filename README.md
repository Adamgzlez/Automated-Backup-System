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

*Insert screenshot*

---

### Azure Storage Account

*Insert screenshot*

---

### Blob Containers

*Insert screenshot*

---

### Azure Function

*Insert screenshot*

---

### Function Code

*Insert screenshot*

---

### Successful Backup

*Insert screenshot showing copied blob*

---

### Log Analytics Query

*Insert screenshot*

---

### Azure Monitor Alert Rule

*Insert screenshot*

---

### Action Group

*Insert screenshot*

---

### Email Notification

*Insert screenshot*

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
