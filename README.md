# Azure SOC Lab

## Objective

Built a Security Operations Center (SOC) lab environment in Microsoft Azure to simulate real-world security monitoring, threat detection, and incident response workflows.

## Skills Demonstrated

- Cloud security architecture and deployment (Azure)
- Security Information and Event Management (SIEM) configuration
- Network security monitoring and threat detection
- Incident response and investigation
- Infrastructure as Code (ARM Templates)

## Architecture

| Component | Purpose |
|-----------|---------|
| **Resource Group** | `RG-SOC-LAB` — Contains all SOC lab resources |
| *(add your resources below)* | |

> **TODO:** Add your specific resources here — e.g., Microsoft Sentinel, Log Analytics Workspace, Virtual Machines, Network Security Groups, etc.

## Setup & Deployment

### Prerequisites
- Azure subscription
- Azure CLI or Azure Portal access

### Deploy via ARM Template
```bash
az deployment group create \
  --resource-group RG-SOC-LAB \
  --template-file arm-templates/template.json \
  --parameters arm-templates/parameters.json
```

## Lab Walkthrough

> **TODO:** Describe the lab exercises you performed. For example:
> 1. Deployed a honeypot VM to attract brute-force attacks
> 2. Configured Log Analytics to ingest security logs
> 3. Created Microsoft Sentinel analytics rules for threat detection
> 4. Investigated alerts and performed incident response
> 5. Mapped attacks using geo-location data

## Screenshots

> **TODO:** Add screenshots from your Azure Portal showing:
> - SOC Lab architecture / resource group overview
> - Sentinel dashboard or workbooks
> - Alert investigations
> - Any custom queries (KQL) you wrote

Place screenshots in the `screenshots/` folder and reference them like:
```markdown
![Description](screenshots/your-screenshot.png)
```

## Technologies Used

- Microsoft Azure
- Microsoft Sentinel (SIEM)
- Log Analytics Workspace
- Azure Virtual Machines
- Network Security Groups
- KQL (Kusto Query Language)

## Author

**Mahir Tawer**
