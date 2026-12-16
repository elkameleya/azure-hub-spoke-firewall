# Secure Hub-and-Spoke Network on Microsoft Azure with Azure Firewall

> Master in Network Services and Security (SSR) – ISITCom, University of Sousse
> Author: **Eya El Kamel** · Supervisor: M. Zellama · Academic year 2026–2027

A step-by-step Azure portal walkthrough of a secure **Hub-and-Spoke** architecture: Azure Firewall, Application Gateway (WAF), VNet Peering, User-Defined Routes, Bastion, Point-to-Site VPN, Private Endpoint, monitoring and backup.

**Problem:** how do we publish a web application securely, force internal traffic through a single control point, and keep every VM off the public Internet?

## Table of contents
1. [Architecture](#1-architecture) · 2. [IP plan](#2-ip-addressing-plan) · 3. [Prerequisites](#3-prerequisites)
4. [Step-by-step deployment](#4-step-by-step-deployment) · 5. [Tests](#5-tests-and-results) · 6. [Costs & cleanup](#6-costs-and-cleanup) · 7. [Limitations](#7-limitations-and-improvements)

## 1. Architecture

- **Hub-Vnet**: Azure Firewall, Application Gateway (WAF v2), Azure Bastion, VPN Gateway.
- **Production-Vnet** (Spoke): Production-VM01, Production-VM02, Private Endpoint to a storage account.
- **Testing-Vnet** (Spoke): Testing-VM01.
- Log Analytics workspace + Recovery Services Vault for monitoring and backup.

![Architecture](images/01-architecture.jpg)

**Traffic flow:** a web request reaches the Application Gateway, whose route table sends it to the firewall (`10.10.18.4`). The firewall allows it only if it matches the TCP 80 rule, then forwards it to the VM. Administrators connect through Bastion or the P2S VPN; the NSG only allows SSH from the Bastion subnet.

![Traffic flow](images/02-traffic-flow.jpg)

Design principles: **defense in depth** (WAF → firewall → NSG), **segmentation** (Hub vs Spokes), **least privilege** (no public IP on VMs, default deny).

## 2. IP addressing plan

| Network | Subnet | Range | Usage |
|---|---|---|---|
| Hub-Vnet | GatewaySubnet | 10.10.16.0/24 | VPN gateway Hub-VGW |
| Hub-Vnet | AppGatewaySubnet | 10.10.17.0/24 | Application Gateway (WAF) |
| Hub-Vnet | AzureFirewallSubnet | 10.10.18.0/26 | Azure Firewall (private IP 10.10.18.4) |
| Hub-Vnet | AzureBastionSubnet | 10.10.19.0/24 | Azure Bastion |
| Production-Vnet | Production-Subnet01 | 10.10.20.0/24 | Production-VM01, Private Endpoint SA-PE |
| Production-Vnet | Production-Subnet02 | 10.10.21.0/24 | Production-VM02 |
| Testing-Vnet | Testing-Subnet01 | 10.10.30.0/24 | Testing-VM01 |
| VPN clients | P2S pool | 10.10.15.0/24 | Point-to-site clients |

> `AzureFirewallSubnet`, `AzureBastionSubnet` and `GatewaySubnet` are **mandatory names**; the firewall subnet must be at least /26.

## 3. Prerequisites
- An active Azure subscription, region **East US**.
- Azure portal + Azure Cloud Shell (Bash).
- A root certificate for the P2S VPN.

## 4. Step-by-step deployment

### Step 1: Resource group
*Resource groups → Create*: name `Project-RG`, region East US. Everything lives here so it can be deleted in one operation.

![Resource group](images/03-resource-group.jpg)

### Step 2: Virtual networks and subnets
Create `Hub-Vnet`, `Production-Vnet`, `Testing-Vnet` following the IP plan.

![VNets](images/04-vnets.jpg)
![Hub subnets](images/05-hub-subnets.jpg)
![Production subnets](images/06-production-subnets.jpg)
![Testing subnet](images/07-testing-subnets.jpg)

### Step 3: VNet Peering
From Hub-Vnet: *Settings → Peerings → Add*. Create `Hub-to-Production` and `Hub-to-Testing` with **Allow virtual network access**, **Allow forwarded traffic** and **Allow gateway transit** enabled. Both must show *Connected* / *Fully Synchronized*.

> Peering is not transitive and does not filter anything: it needs UDRs and the firewall on top.

![Peerings](images/08-peerings.jpg)

### Step 4: Virtual machines and web server
Deploy three Ubuntu VMs (Standard_D2s_v3) **without public IP**: Production-VM01, Production-VM02, Testing-VM01. Install nginx on each from Cloud Shell:

```bash
az vm extension set \
  --publisher Microsoft.Azure.Extensions \
  --version 2.0 \
  --name CustomScript \
  --resource-group <resource-group> \
  --vm-name <vm-name> \
  --settings '{
    "fileUris": ["https://raw.githubusercontent.com/Azure/azure-docs-powershell-samples/master/application-gateway/iis/install_nginx.sh"],
    "commandToExecute": "./install_nginx.sh"
  }'
```

![VMs](images/09-virtual-machines.jpg)

### Step 5: Network Security Group
Create an NSG with one inbound rule allowing **SSH (22) only from the Bastion subnet** (10.10.19.0/24), and associate it with the three VM subnets.

### Step 6: Azure Firewall and policy
Create the firewall in `Hub-Vnet` / `AzureFirewallSubnet`: SKU **Standard**, policy `Project-Firewall-Policy`, new public IP `Firewall-IP`, forced tunneling disabled.

![Firewall creation](images/10-firewall-creation.jpg)

In *Firewall Manager*, add the network rule collection `Project-NetworkRuleCollection` (priority 100, Allow, group `DefaultNetworkRuleCollectionGroup`). Create an IP Group `Backend-IP-Group` containing the back-end subnets.

| Rule | Source | Protocol / port | Destination |
|---|---|---|---|
| Allow-AppGW-to-Backend | 10.10.17.0/24 | TCP 80 | Backend-IP-Group |
| Allow-Ping-Between-Backends | Backend-IP-Group | ICMP | Backend-IP-Group |
| Allow-VGW-to-Backend | 10.10.15.0/24 | TCP 80 | Backend-IP-Group |
| Allow-VM-Outbound | Backend-IP-Group | Any | * |

Anything else is denied by default.

![Firewall rules](images/11-firewall-rules.jpg)

### Step 7: Application Gateway with WAF
Create `Project-AppGateway` in `AppGatewaySubnet`: East US, 2 instances, HTTP/2 enabled, public frontend IP, **WAF v2** with a WAF policy.

![App Gateway basics](images/12-appgw-basics.jpg)

Then configure:
- Backend pool `Production-Backend` (the production VMs)
- HTTP settings `Production-Backend-Settings` (HTTP, port 80, timeout 20 s)
- Listener `HTTP-listener` (port 80) and routing rule `HTTP-Rule` (priority 100)

![Backend pool](images/13-appgw-backend-pool.jpg)
![Routing rule](images/14-appgw-routing-rule.jpg)
![HTTP settings](images/15-appgw-http-settings.jpg)
![Overview](images/16-appgw-overview.jpg)

### Step 8: VPN gateway and Point-to-Site VPN
Create `Hub-VGW` (type VPN, SKU VpnGw1, Generation 1) in `GatewaySubnet` with public IP `Hub-VGW-IP`.

![VPN gateway](images/17-vpn-gateway-creation.jpg)

Configure P2S: address pool `10.10.15.0/24`, tunnel types IKEv2 + SSTP, authentication *Azure certificate*, import the root certificate, then download the VPN client package.

![P2S](images/18-p2s-configuration.jpg)

### Step 9: Storage account and Private Endpoint
Create storage account `gbgproject` with file share `project-fileshare` (SMB). Add Private Endpoint `SA-PE` in `Production-Vnet / Production-Subnet01`, target sub-resource `file`. Connection must be *Approved*, provisioning *Succeeded*.

![File share](images/19-storage-file-share.jpg)
![Private Endpoint](images/20-private-endpoint.jpg)

### Step 10: Azure Bastion
Deploy Bastion in `AzureBastionSubnet` with static Standard public IP `Bastion-IP`. It gives browser-based SSH to VMs that have no public IP.

![Bastion](images/21-bastion.jpg)

### Step 11: Monitoring (Log Analytics)
Create workspace `Project-LogAnalyticsWorkspace`, then a Data Collection Rule `Project-DCR` associating the three VMs.

![Log Analytics](images/22-log-analytics.jpg)
![DCR](images/23-data-collection-rule.jpg)

### Step 12: Backup (Recovery Services Vault)
Create vault `Project-RSV` and enable VM backup with an **Enhanced** policy `Project-EnhancedPolicy`: daily at 08:00 UTC, 7-day instant restore, 30-day retention. The three VMs appear under *Backup items*.

![Backup policy](images/24-backup-policy.jpg)
![Backup items](images/25-backup-items.jpg)

### Step 13: Route tables (UDR)
Create four route tables (AppGateway, Production-Vnet, Testing-Vnet, VGW), each route using next hop type **Virtual appliance** → `10.10.18.4`, then associate each table with its subnets.

![Route tables](images/26-route-tables.jpg)

| Table | Route | Prefix | Next hop |
|---|---|---|---|
| Production-Vnet-RouteTable | To-AppGateway-Through-Firewall | 10.10.17.0/24 | 10.10.18.4 |
| Production-Vnet-RouteTable | To-Internet-Through-Firewall | 0.0.0.0/0 | 10.10.18.4 |
| Production-Vnet-RouteTable | To-Testing-Vnet-Through-Firewall | 10.10.30.0/24 | 10.10.18.4 |
| Production-Vnet-RouteTable | To-VGW-Through-Firewall | 10.10.15.0/24 | 10.10.18.4 |
| AppGateway-RouteTable | To-Backend-Through-Firewall (1–3) | 10.10.20.0/24, 10.10.21.0/24, 10.10.30.0/24 | 10.10.18.4 |

> Do **not** put a `0.0.0.0/0` route on the Application Gateway subnet; send only precise back-end prefixes to the firewall.

![Production route table](images/27-production-route-table.jpg)
![AppGateway route table](images/28-appgateway-route-table.jpg)

## 5. Tests and results

| # | Test | Result | Status |
|---|---|---|---|
| T1 | Hub ↔ Production / Testing peering | Connected, Fully Synchronized | Validated (screenshot) |
| T2 | Forced routing to the firewall | Routes with next hop 10.10.18.4 | Validated (screenshot) |
| T3 | Web publishing via Application Gateway | Responses from VM01 and VM02 | Validated (screenshot) |
| T4 | Private Endpoint SA-PE | Approved, Succeeded | Validated (screenshot) |
| T5 | Data Collection Rule | 3 VMs associated | Validated (screenshot) |
| T6 | VM backup | 3 items in Project-RSV | Validated (screenshot) |
| T7 | P2S VPN | Pool, tunnel, certificate configured | Configured |
| T8 | SSH via Bastion | Bastion + NSG configured | Configured |

Opening the Application Gateway public IP in a browser returns the page of Production-VM01, then Production-VM02: the load is balanced across both back-ends.

![Load balancing test](images/29-appgw-test-result.jpg)

**Still to capture** (to fully prove the filtering): effective routes of a VM, ping VM01 → VM02 via Bastion, a deny test (disable `Allow-AppGW-to-Backend` temporarily), firewall logs, and a P2S connection test. Firewall logs can be queried in Log Analytics:

```kusto
AZFWNetworkRule
| where TimeGenerated > ago(1h)
| project TimeGenerated, SourceIp, DestinationIp, DestinationPort, Protocol, Action, Rule
| order by TimeGenerated desc
```

## 6. Costs and cleanup
Billed hourly as soon as deployed: Azure Firewall, Application Gateway WAF v2, VPN Gateway, Bastion, VMs and disks, Standard public IPs, Log Analytics (ingested volume), backups.

```bash
# Stop VM protection and delete backup data first, then:
az group delete --name Project-RG --yes --no-wait
```
Afterwards, check *Cost Management + Billing* that nothing is still billed.

## 7. Limitations and improvements
**Limitations:** no end-to-end high availability (single region, no availability zones for the firewall); HTTP only; Firewall Standard (no TLS inspection/IDPS); firewall logs not enabled; manual portal deployment.

**Improvements:** Terraform/Bicep, HTTPS + WAF in prevention mode, firewall logs + Azure Monitor alerts, Firewall Premium, private DNS zone for the Private Endpoint, Microsoft Sentinel and Defender for Cloud.

## References
Microsoft Learn: Azure Firewall overview and rule processing, Hub-spoke network topology, Virtual network peering, UDR routing, Network security groups, Azure Bastion quickstart.

*Academic project, test environment only; the resources shown have been deleted.*
