# Azure SOC Lab

## Objective

Built a Security Operations Center (SOC) lab environment in Microsoft Azure to simulate real-world security monitoring, threat detection, and incident response workflows. This project demonstrates hands-on experience with cloud SIEM deployment, log ingestion, and security analytics.

## Skills Demonstrated

- Cloud security architecture and deployment (Microsoft Azure)
- SIEM deployment and configuration (Microsoft Sentinel)
- Log Analytics workspace setup and log ingestion
- Windows security event collection via Data Collection Rules (DCR)
- Network segmentation and secure remote access (Azure Bastion)
- Infrastructure as Code (ARM Templates)
- KQL (Kusto Query Language) for security analytics

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  Resource Group: RG-SOC-LAB              │
│                    Region: North Europe                  │
│                                                         │
│  ┌─────────────────┐    ┌──────────────────────────┐    │
│  │  Virtual Network │    │  Log Analytics Workspace  │    │
│  │  vnet-soc-labs   │    │  logss-soc-lab            │    │
│  │  10.0.0.0/16     │    │                          │    │
│  │                  │    │  ┌──────────────────────┐ │    │
│  │  ┌────────────┐  │    │  │ Microsoft Sentinel   │ │    │
│  │  │ Default    │  │    │  │ (SecurityInsights)   │ │    │
│  │  │ Subnet     │  │    │  └──────────────────────┘ │    │
│  │  └────────────┘  │    └────────────┬─────────────┘    │
│  └────────┬─────────┘                 │                  │
│           │                           │                  │
│  ┌────────┴─────────┐    ┌────────────┴─────────────┐    │
│  │  Azure Bastion   │    │  Data Collection Rule     │    │
│  │  (Developer SKU) │    │  DCR-windowsss            │    │
│  │  Secure RDP/SSH  │    │  Windows Security Events  │    │
│  └──────────────────┘    └──────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

| Component | Resource Name | Purpose |
|-----------|--------------|---------|
| **Resource Group** | `RG-SOC-LAB` | Contains all SOC lab resources |
| **Virtual Network** | `vnet-soc-labs` | Network isolation for lab VMs (10.0.0.0/16) |
| **Azure Bastion** | `vnet-soc-labs-bastion` | Secure remote access to VMs without public IPs |
| **Log Analytics Workspace** | `logss-soc-lab` | Centralized log collection and query engine |
| **Microsoft Sentinel** | `SecurityInsights(logss-soc-lab)` | Cloud-native SIEM for threat detection & response |
| **Data Collection Rule** | `DCR-windowsss` | Collects Windows Security Events from monitored VMs |
| **Virtual Machine** | `CORP-NETs` | Windows 11 Pro VM (Standard D2s v3) for security monitoring |

### Resource Group Overview
![Resource Group Overview](screenshots/resource-group-overview.png)

### Resource Visualizer
![Resource Visualizer](screenshots/rg-resource-visualizer.png)

## Setup & Deployment

### Prerequisites
- Azure subscription
- Azure CLI or Azure Portal access

### Deploy via ARM Template
```bash
# Create the resource group
az group create --name RG-SOC-LAB --location northeurope

# Deploy the infrastructure
az deployment group create \
  --resource-group RG-SOC-LAB \
  --template-file arm-templates/template.json
```

### Manual Setup
1. Create a Resource Group in North Europe
2. Deploy a Virtual Network with a default subnet
3. Enable Azure Bastion for secure VM access
4. Create a Log Analytics Workspace
5. Enable Microsoft Sentinel on the workspace
6. Configure Data Collection Rules for Windows Security Events

## Lab Components

### Microsoft Sentinel (SIEM)
- Deployed as the primary SIEM solution on top of Log Analytics
- Configured to ingest and analyze security events
- 2 active data connectors with Sentinel data lake ready
- Enables creation of analytics rules, workbooks, and automated responses

![Sentinel Home](screenshots/sentinel-home.png)
![Sentinel Overview](screenshots/sentinel-overview.png)

### Threat Intelligence & Analytics
- Access to 1,000+ threat intelligence items including activity profiles, actor profiles, and vulnerability profiles
- Tracking of 280 threat actors (e.g., Storm-2194, Coral Sleet) with country of origin and targeted industries
- 180 vulnerability profiles with CVSS scores and active exploitation tracking
- Threat tags include Phishing, Ransomware, and Activity Group classifications

![Threat Analytics](screenshots/threat-analytics.png)
![Threat Actors](screenshots/threat-actors.png)
![Vulnerabilities](screenshots/vulnerabilities.png)

### SOC Optimization & MITRE ATT&CK
- 14 active SOC optimization recommendations, 5 completed
- Coverage improvement tracking for threats: AiTM, X-Cloud Attacks, BEC (Financial Fraud)
- MITRE ATT&CK matrix mapping with active detection rules across tactics
- Detections covering: Execution, Persistence, Privilege Escalation, Credential Access, Discovery, Lateral Movement

![SOC Optimization](screenshots/soc-optimization.png)
![MITRE ATT&CK Matrix](screenshots/mitre-attack.png)

### Threat Hunting
- 45 out of 50 active hunting queries
- Queries mapped to MITRE ATT&CK techniques (T1070, T1078, T1011, T1529, etc.)
- Coverage across tactics: Reconnaissance, Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement
- Data sources: SecurityEvent logs

![Hunting Queries](screenshots/hunting-queries.png)

### Incident Management
- Incident queue configured with severity filters (High, Medium, Low)
- Priority score filtering (15-100)
- Multi-alert incident correlation enabled

![Incidents](screenshots/incidents.png)

### Workbooks
- 2 workbook templates available for security visualization
- Ready for custom workbook creation for SOC dashboards

![Workbooks](screenshots/workbooks.png)

### Log Analytics Workspace
- Central repository for all security logs
- Configured with 30-day retention (Pay-as-you-go tier)
- Pre-built saved searches for log management and security analysis
- Supports KQL queries for threat hunting
- SecurityEvent table: 68 MB data volume (last 3 months)

![Log Analytics Workspaces](screenshots/log-analytics-workspaces.png)
![Log Analytics Details](screenshots/log-analytics-details.png)

### Data Collection Rule (Windows Events)
- Collects Windows Security Events from monitored VMs
- Streams data directly to the Log Analytics workspace (Azure Monitor Logs)
- Tagged and managed by Sentinel (`createdBy: Sentinel`)
- 1 connected resource, 1 data source
- Platform type: Windows

![DCR List](screenshots/dcr-list.png)
![DCR Detail](screenshots/dcr-detail.png)
![DCR Detail 2](screenshots/dcr-detail-2.png)

### Virtual Machine (CORP-NETs)
- Windows 11 Pro (x64) — Standard D2s v3 (2 vCPUs, 8 GiB RAM)
- Connected to `vnet-soc-labs/default` subnet (Private IP: 10.0.0.4)
- Azure Monitor Agent installed (version 2.7.41491.1193)
- Monitored via Data Collection Rule for Windows Security Events

![VM Overview](screenshots/vm-corp-nets.png)
![VM Resource Visualizer](screenshots/vm-resource-visualizer.png)

### Honeypot Exposure Configuration
- The `CORP-NETs` lab VM was intentionally exposed to inbound internet traffic to attract opportunistic scans and authentication attempts.
- A Network Security Group associated with the VM included a permissive custom inbound rule at priority `100`, increasing the attack surface for realistic telemetry generation.
- This exposure design helped generate failed logon activity, reconnaissance attempts, and Windows Security Events that were collected by the Azure Monitor Agent and forwarded into Log Analytics and Microsoft Sentinel.
- The honeypot configuration directly supports the detection pipeline demonstrated elsewhere in this project: exposed host -> Windows event generation -> DCR ingestion -> Log Analytics -> Sentinel investigation.

### Azure Bastion
- Developer SKU for cost-effective secure access
- Eliminates need for public IPs on lab VMs
- Provides RDP/SSH access through the Azure Portal

## Technologies Used

- **Microsoft Azure** — Cloud platform
- **Microsoft Sentinel** — Cloud-native SIEM & SOAR
- **Microsoft Defender XDR** — Extended Detection and Response
- **Log Analytics Workspace** — Log ingestion and KQL query engine
- **Azure Bastion** — Secure remote access
- **Azure Virtual Network** — Network segmentation
- **Azure Virtual Machines** — Windows 11 Pro lab endpoint
- **Data Collection Rules** — Windows event log collection
- **MITRE ATT&CK Framework** — Threat detection mapping
- **ARM Templates** — Infrastructure as Code
- **KQL** — Kusto Query Language for security analytics

## Author

**Mahir Tawer**
