# Server & Virtualization Infrastructure

## Overview
Administration and support of a three-node Proxmox VE cluster with Ceph distributed storage and additional QNAP NAS storage provided over NFS.

## Context
The environment consists of three physical server nodes running Proxmox VE. Ceph uses OSDs distributed across the three nodes and a three-monitor configuration. A QNAP NAS is integrated as additional network storage using NFS.

## Challenges
Maintaining visibility across compute and storage layers, troubleshooting virtual machine and storage issues, and ensuring changes are planned to reduce operational risk.

## Approach
Supported the Proxmox environment and its virtual machines; monitored cluster and storage health; investigated infrastructure alerts and service interruptions; and used backup, testing, and rollback considerations when making changes. QNAP NFS provides an additional storage target. The exact recovery and availability design must be documented separately if formal HA is configured.

## Technologies & Tools
Proxmox VE, Ceph, OSD, MON, QNAP NAS, NFS, Linux, virtual machines.

## Results
Maintained and supported a consolidated virtualization and distributed-storage environment. Do not describe the environment as highly available unless Proxmox HA and recovery behavior have been configured and tested.

## Key Takeaways
Cluster membership, distributed storage, backup strategy, and service availability are related but distinct concerns. Documenting dependencies and recovery steps improves incident response.

## Suggested Supporting Evidence
Sanitized architecture diagram; anonymized cluster status; example VM inventory with names and addresses removed; backup/restore test record.

> **Confidentiality note:** This case study is a high-level description. Do not publish internal addresses, credentials, customer data, private keys, proprietary source code, or screenshots containing confidential information.
