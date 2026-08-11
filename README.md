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

*Insert Architecture Diagram Here*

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

*Resource Group Screenshot*

---

### Azure Storage Account

*Storage Account Overview Screenshot*

---

### Blob Containers

#### Overview

*Overview of Containers Screenshot*

#### Source File Container

*Source Container Screenshot*

#### Backup File Container

*Backup Container Screenshot*

---

### Azure Logic App Design

*Logic App Designer Screenshot*

---

### Successful Backup

*Successful Run History Screenshot*

---

### Failed Backup

#### Failed Run History

*Failed Run History Screenshot*

#### Alert Rule Fired

*Alert Rule Fired Screenshot*

---

### Azure Monitor Alert Rule

*Alert Rule Screenshot*

---

### Action Group

*Action Group Screenshot*

---

### Email Notification

*Email Alert Screenshot*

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
