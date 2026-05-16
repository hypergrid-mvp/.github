# HyperGrid IaaS Architecture Scenario

## Overview

HyperGrid is a GPU-focused IaaS (Infrastructure as a Service) cloud platform that allows users to create, manage and monitor virtual machines on real datacenter infrastructure.

The platform directly manages:

- Physical Servers
- GPU Resources
- Network Infrastructure
- Storage
- Monitoring
- Billing
- Backup Systems

Users interact with the platform through a Cloud Control Panel.

---

# Main System Scenario

## 1. User Requests a Virtual Machine

The user enters the Cloud Platform panel and creates a new virtual machine request.

The user selects the VM specifications:

- CPU
- RAM
- Disk
- Network
- IP
- VLAN
- GPU resources (optional but core feature)

The infrastructure runs on real company-owned datacenter hardware and GPU servers.

---

# 2. Pay-as-you-go Billing Validation

HyperGrid uses a Pay-as-you-go financial model.

Each user has:

- Wallet
- Credit Balance
- Usage-based Billing

The platform checks whether the user has enough balance before provisioning.

Billing may be calculated based on:

- VM uptime
- CPU usage
- RAM usage
- Disk usage
- Network traffic
- GPU usage

If the balance is insufficient:

- VM creation is denied
- Existing VMs may be Suspended automatically

---

# 3. Orchestration & Intelligent Node Selection

After balance validation, the Orchestration Engine becomes active.

The scheduling and load balancing algorithm selects the best physical node based on:

- Available GPU resources
- CPU availability
- Free RAM
- Current server load
- Network optimization
- Storage availability
- Tenant placement strategy

This layer acts as the Infrastructure Brain of HyperGrid.

---

# 4. VM Provisioning using Cloud-init Templates

After selecting the target node, the system creates the VM from a preconfigured cloud-init template.

Automatic provisioning includes:

- Hostname configuration
- User creation
- SSH Key injection
- IP assignment
- VLAN configuration
- Network setup
- Initial security configuration

Provisioning is fully automated.

---

# 5. GPU Passthrough

If the user requested GPU resources, the platform enables GPU Passthrough.

This allows:

- Direct physical GPU assignment
- Near bare-metal GPU performance
- AI/ML workloads
- Rendering workloads
- CUDA workloads
- High-performance compute tasks

GPU allocation and tracking are handled by the infrastructure layer.

---

# 6. Network Isolation & SDN

HyperGrid isolates tenant infrastructure using:

- VLAN
- SDN (Software Defined Networking)
- Traffic segmentation
- Firewall rules
- Network policies

Each tenant operates inside a secure isolated virtual network.

---

# 7. VM Delivery & Lifecycle Management

After provisioning, the VM becomes available inside the user panel.

Users can:

- Start VM
- Stop VM
- Suspend VM
- Resume VM
- Reboot VM
- Delete VM
- Monitor resource usage

The platform continuously tracks VM state and infrastructure health.

---

# 8. Monitoring System

Monitoring operates in real time.

Current monitoring stack:

- Prometheus
- Node Exporter

Metrics collected:

- CPU
- RAM
- Disk
- Network

Future GPU monitoring stack:

- NVIDIA DCGM Exporter

The monitoring system feeds data into Billing and Analytics engines.

---

# 9. Billing Engine

The Billing Engine calculates usage costs dynamically.

Billing inputs include:

- Resource usage
- VM uptime
- Network traffic
- GPU consumption

The system continuously deducts costs from the user wallet.

All billing events are logged for:

- Audit
- Reporting
- Analytics
- Financial tracking

---

# 10. Logging & Audit

All infrastructure events are stored as logs.

Examples:

- VM creation
- VM deletion
- GPU allocation
- Billing events
- Network events
- User actions

This layer enables:

- Auditing
- Debugging
- Infrastructure analytics
- Security analysis

---

# 11. Backup & Restore

HyperGrid integrates with Proxmox Backup Server.

Features include:

- Manual backup
- Scheduled backup
- Restore operations
- Disaster recovery preparation

---

# 12. Automatic Suspension

If the user's balance reaches zero:

- VM may be Suspended automatically
- VM may be Powered Off
- Resource consumption stops

After wallet recharge:

- User can Resume the VM

---

# High-Level System Flow

```text
User Panel
  ↓
Select VM / GPU Plan
  ↓
Wallet & Credit Validation
  ↓
Orchestration Engine
  ↓
Load Balancer / Node Selection
  ↓
Proxmox Node
  ↓
Cloud-init Template Clone
  ↓
IP / VLAN / SDN Configuration
  ↓
GPU Passthrough
  ↓
VM Ready
  ↓
Monitoring System
  ↓
Billing Engine
  ↓
Wallet Deduction
  ↓
Logs & Audit
  ↓
Backup System
  ↓
Automatic Suspend if Balance Ends
```

---

# Core Technologies

## Backend

- NestJS
- TypeScript
- PostgreSQL
- Prisma ORM
- Redis
- BullMQ

## Infrastructure

- Proxmox VE
- Cloud-init
- VLAN
- SDN

## Monitoring

- Prometheus
- Node Exporter
- NVIDIA DCGM Exporter (future)

## Backup

- Proxmox Backup Server

---

# Vision

HyperGrid transforms physical datacenter infrastructure into a modern GPU-first cloud platform where users can provision virtual machines, consume GPU resources and pay only for real usage.
