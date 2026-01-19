
# Cloud Honeynet & SOC Architecture (Azure)

## Overview

This project demonstrates the design, deployment, and hardening of a **Cloud-based Honeynet integrated with a Security Operations Center (SOC)** using Microsoft Azure services.

The lab focuses on:

* Exposing controlled attack surfaces
* Collecting and centralizing security telemetry
* Detecting malicious activity using SIEM
* Demonstrating **security posture improvement** through architectural hardening

The project includes **before-and-after security architecture diagrams**, showing how attack exposure is reduced through proper network segmentation, private access, and security controls.

---

## Objectives

* Deploy intentionally exposed Azure resources to attract malicious traffic (honeynet)
* Collect logs from multiple Azure services
* Centralize telemetry in Log Analytics
* Detect and investigate attacks using Azure Sentinel (SIEM)
* Harden the architecture using Azure security best practices
* Visually document security improvements

---

## Architecture Components

### Core Azure Services

* **Azure Virtual Machines (VMs)**
  Honeypot systems exposed to the internet (pre-hardening)

* **Network Security Groups (NSGs)**
  Used to control inbound and outbound traffic

* **Azure SQL Database**
  Target for authentication and injection attempts

* **Azure Active Directory (Azure AD)**
  Identity and authentication logging source

* **Log Analytics Workspace**
  Central log ingestion and analysis platform

* **Azure Sentinel (SIEM)**
  Security monitoring, detection rules, incidents, and dashboards

* **Azure Storage (Blob Storage)**
  Storage analytics and access logs

* **Azure Key Vault**
  Secret access logging and monitoring

* **Azure Activity Logs**
  Subscription-level control plane events

---

## Architecture Diagrams

### 1. Cloud Honeynet + SOC

This diagram shows how telemetry flows from exposed Azure resources into Log Analytics and Azure Sentinel, enabling detection, alerting, and SOC visibility.

**Key highlights:**

* Honeypot VMs exposed to the public internet
* Multiple log sources feeding Log Analytics
* Sentinel generating incidents, alerts, and attack maps

![Cloud Honeynet + SOC](./docs/2.png)

---

### 2. Architecture Before Hardening

This diagram represents the **insecure baseline state**.

**Characteristics:**

* Public-facing VMs
* Wide-open NSG rules
* No network segmentation
* No private endpoints
* Large attack surface

This setup intentionally increases exposure to observe real-world attack behavior.

![Architecture Before/After Hardening](./docs/1.png)

---

### 3. Architecture After Hardening

This diagram represents the **secured and production-ready state**.

**Security Improvements:**

* Virtual Network (VNet) isolation
* Subnet-level segmentation
* Private Endpoints (PE) for sensitive services
* Firewall (FW) enforcing traffic inspection
* Restricted NSG rules
* Controlled egress to the public internet

This demonstrates **defense-in-depth** and **attack surface reduction**.

---

## Logging & Detection Flow

1. Attacker traffic reaches honeypot resources
2. NSG Flow Logs capture network activity
3. VM, SQL, Azure AD, Key Vault, Storage, and Activity Logs are generated
4. Logs are ingested into Log Analytics Workspace
5. Azure Sentinel:

   * Correlates events
   * Triggers analytics rules
   * Generates incidents and alerts
   * Visualizes attacks on dashboards and maps

---

## Security Concepts Demonstrated

* Honeypots & deception technology
* Centralized logging and SIEM integration
* Network segmentation
* Zero Trust principles
* Private Endpoints vs public exposure
* Defense-in-depth
* SOC workflows and incident response
* Cloud attack surface reduction

---

## Tools & Technologies

* Microsoft Azure
* Azure Virtual Machines
* Azure Virtual Network (VNet)
* Network Security Groups (NSGs)
* Azure Log Analytics
* Azure Sentinel (SIEM)
* Azure Storage
* Azure Key Vault

---

## Use Cases

* SOC analyst portfolio project
* Blue team lab
* Cloud security architecture demonstration
* Interview walkthrough for security roles
* Training lab for detection engineering

---

## Future Enhancements

* MITRE ATT&CK technique mapping in Sentinel
* Custom KQL detection rules

---

## Disclaimer

This project is for **educational and research purposes only**.
All exposed resources are intentionally configured within a controlled environment.

