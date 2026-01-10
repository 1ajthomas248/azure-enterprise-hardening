# AZURE VM BACKUP & RECOVERY HARDENING LAB

### Overview

This lab focuses on hardening Azure virtual machine infrastructure by implementing enterprise-grade backup and recovery controls using Azure Recovery Services Vault. The objective is not only to enable backups, but to validate that recovery is possible and operationally understood.

Backups are treated as a security and resilience control rather than a checkbox configuration.

### Purpose

The purpose of this lab is to ensure that critical infrastructure data is protected against accidental deletion, misconfiguration, corruption, or security incidents. This lab emphasizes verification of recovery capabilities, not just backup success.

The implementation reflects how real organizations design, test, and audit backup strategies in Azure environments.

### Objectives

Deploy a Recovery Services Vault

Configure VM backup policies with layered retention

Enable backup protection for Azure virtual machines

Execute and validate an on-demand backup

Perform a file-level restore to confirm recoverability

Understand snapshot-based recovery architecture

Practice operational cleanup and validation

### Environment

Subscription: Azure subscription – Main

Resource Group: rg-vm-security-labs

Region: East US

Virtual Machine: vm-web-01 (Linux)

Backup Service: Azure Recovery Services Vault

Vault Name: rsv-enterprise-backup (or similar)

### Prerequisites

An existing Azure virtual machine (Linux or Windows)

VM must be in a running state for initial backup

Contributor or Backup Contributor permissions on the resource group

Network connectivity to Azure services

### DETAILED LAB STEPS

### PHASE 1 — Create the Recovery Services Vault

Navigate to Recovery Services Vaults

Azure Portal → Search for “Recovery Services vaults”

Select Create

Configure the vault

Subscription: Azure subscription – Main

Resource group: rg-vm-security-labs

Vault name: rsv-enterprise-backup

Region: East US (same region as the VM)

Create the vault and wait for deployment to complete

Review vault properties

Open the vault → Properties

Review storage replication type (Geo-redundant by default)

Understand that this controls durability and disaster recovery scope

### PHASE 2 — Configure Backup Policy

Navigate to backup policies

Recovery Services Vault → Backup policies

Select Add

Select workload type

Azure Virtual Machine

Configure backup schedule

Frequency: Daily

Backup time: Off-hours (example: 2:00 AM)

Configure retention policy

Instant restore retention: 7 days

Daily retention: 7 days

Weekly retention: 4 weeks

Monthly retention: 6 months

Important note:
Instant restore retention must not exceed the shortest vault retention period. This lab intentionally aligns instant restore with daily retention to avoid invalid policy configurations.

Save the backup policy

### PHASE 3 — Enable VM Backup Protection

Navigate to Backup

Recovery Services Vault → Backup

Select backup configuration

Workload location: Azure

Workload type: Virtual Machine

Select target VM(s)

Choose vm-web-01 (or applicable VM)

Assign the backup policy

Select the policy created in Phase 2

Enable backup
Azure will register the VM with the vault and install the required backup extension.

### PHASE 4 — Trigger and Monitor Initial Backup

Trigger on-demand backup

Vault → Backup items → Azure Virtual Machine

Select the VM

Choose Backup Now

Monitor backup job

Vault → Backup jobs

Verify job status progresses to Completed

Important observation:
The first backup is a full backup and may take significantly longer than subsequent incremental backups.

### PHASE 5 — Perform File-Level Restore (Validation Step)

This phase validates that backup data is actually recoverable.

Start file recovery

Vault → Backup items → Azure Virtual Machine

Select the VM

Choose File Recovery

Select a recovery point

Choose a recent successful backup

Download the recovery script

Transfer the script to the VM

Use secure copy (scp) with the correct SSH key

Place the script in the VM user’s home directory

Run the recovery script on the VM

Make the script executable

Execute using sudo

Observe recovery process

Secure TCP tunnel is established

Snapshot disks are mounted using iSCSI

One or more volumes are exposed as directories

Verify mounted volumes

Navigate to the mounted recovery directories

Confirm presence of expected files and directories

Non-mountable boot partitions may appear in output; this is expected and not an error.

### PHASE 6 — Cleanup After Restore

Unmount recovery volumes

Use the cleanup option in the recovery script
OR

Use the Azure Portal “Unmount disks” option

Confirm recovery directories are removed and tunnel is closed

Cleanup is required to avoid lingering mounts and resource usage.

### Security and Resilience Benefits

Protects VM data against deletion, corruption, or compromise

Enables rapid recovery without rebuilding infrastructure

Provides auditable recovery points

Supports compliance and operational resilience requirements

Reduces impact of incidents through tested recovery procedures

### Lessons Learned

This lab reinforced that backup hardening is an operational discipline, not a one-time configuration. Testing recovery workflows is essential to ensuring business continuity and incident readiness.

Understanding the underlying snapshot and mount process improves confidence during real-world recovery scenarios.
