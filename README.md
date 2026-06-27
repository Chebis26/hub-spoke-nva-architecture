# Hub-and-Spoke with NVA Architecture

[![AWS](https://img.shields.io/badge/AWS-NVA_Pattern-FF9900?logo=amazon-aws)](https://aws.amazon.com/)
[![Azure](https://img.shields.io/badge/Azure-NVA_Pattern-0078D4?logo=microsoft-azure)](https://azure.microsoft.com/)
[![Terraform](https://img.shields.io/badge/Terraform-1.7+-623CE4?logo=terraform)](https://www.terraform.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Production hub-and-spoke architecture with Network Virtual Appliances (NVAs) for centralised traffic inspection. Covers AWS (Gateway Load Balancer + Palo Alto), Azure (Azure Firewall / third-party NVA), and hybrid patterns.

---

## Architecture — AWS Hub-and-Spoke with GWLB + NVA

```
SPOKES (Application VPCs)             HUB VPC (Security/Shared)
──────────────────────────────────────────────────────────────────────
Spoke VPC A (10.1.0.0/16)
┌────────────────────┐
│  App workloads     │──TGW attachment──┐
│  GWLB Endpoint     │                  │
└────────────────────┘                  │         HUB VPC (10.0.0.0/16)
                                        │  ┌──────────────────────────────┐
Spoke VPC B (10.2.0.0/16)             ├─►│  Transit Gateway              │
┌────────────────────┐                 │  │  ┌───────────────────────┐   │
│  App workloads     │──TGW attachment─┘  │  │  Inspection Route Tbl │   │
│  GWLB Endpoint     │                    │  │  All spokes → NVA     │   │
└────────────────────┘                    │  └─────────┬─────────────┘   │
                                          │            │                  │
On-premises (10.10.0.0/8)                │  ┌─────────▼─────────────┐   │
┌────────────────────┐                   └─►│  Gateway Load Balancer │   │
│  DX / VPN          │──TGW attachment──────│  (NVA fleet)          │   │
└────────────────────┘                      │                        │   │
                                            │  PA VM-Series          │   │
TRAFFIC FLOW:                               │  (auto-scaled, 2-10)  │   │
  Spoke A → Internet:                       └────────────────────────┘   │
  1. Spoke A workload sends packet                    │                  │
  2. UDR → GWLB Endpoint in Spoke A                  ▼                  │
  3. GWLB hairpins to NVA in Hub                 NAT Gateway             │
  4. NVA inspects (App-ID, IPS, URL filter)    (Internet egress)         │
  5. NVA returns to GWLB                                                 │
  6. GWLB forwards to TGW                                                │
  7. TGW routes to NAT GW → Internet                                     │
  Spoke A → Spoke B (east-west):                                         │
  Same steps 1-5, then TGW routes directly to Spoke B                   │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Architecture — Azure Hub-and-Spoke with Azure Firewall

```
AZURE HUB (hub-vnet, 10.0.0.0/16)
┌──────────────────────────────────────────────────────────────────────┐
│  AzureFirewallSubnet (10.0.1.0/26)                                   │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Azure Firewall Premium                                         │  │
│  │  • IDPS (Intrusion Detection & Prevention)                      │  │
│  │  • TLS inspection (decrypt + inspect HTTPS)                     │  │
│  │  • URL filtering, FQDN rules                                    │  │
│  │  • Application rules (FQDN-based)                              │  │
│  │  • Network rules (IP/port-based)                               │  │
│  └────────────────────────────────────────────────────────────────┘  │
│  GatewaySubnet (10.0.2.0/27) — VPN GW / ExpressRoute GW             │
│  BastionSubnet (10.0.3.0/27) — Azure Bastion                         │
└──────────────────────────────────────────────────────────────────────┘
           │                    │                    │
    VNet Peering          VNet Peering          VNet Peering
           │                    │                    │
    ┌──────▼──────┐      ┌──────▼──────┐      ┌──────▼──────┐
    │ Spoke A VNet│      │ Spoke B VNet│      │ Spoke C VNet│
    │ 10.1.0.0/16 │      │ 10.2.0.0/16 │      │ 10.3.0.0/16 │
    │ App tier    │      │ App tier    │      │ App tier    │
    └─────────────┘      └─────────────┘      └─────────────┘

Traffic flow (Spoke A → Internet):
  App VM → UDR: 0.0.0.0/0 → Azure Firewall private IP
  → Azure Firewall (inspects, applies policy, logs)
  → Internet (SNAT to Firewall public IP)

Traffic flow (Spoke A → Spoke B):
  App VM → UDR: 10.2.0.0/16 → Azure Firewall private IP
  → Azure Firewall (east-west inspection)
  → Spoke B via VNet peering (allow-forwarded-traffic=true)
```

---

## Terraform — Azure Hub-and-Spoke

```hcl
# hub-spoke-nva-architecture/terraform/azure/main.tf

provider "azurerm" { features {} }

locals {
  location = "eastus"
  tags     = { ManagedBy = "Terraform"; Project = "HubSpoke-NVA" }
}

resource "azurerm_resource_group" "hub" {
  name     = "rg-hub-network"
  location = local.location
  tags     = local.tags
}

# ── HUB VNet ─────────────────────────────────────────────────────
resource "azurerm_virtual_network" "hub" {
  name                = "vnet-hub"
  resource_group_name = azurerm_resource_group.hub.name
  location            = local.location
  address_space       = ["10.0.0.0/16"]
  tags                = local.tags
}

resource "azurerm_subnet" "firewall" {
  name                 = "AzureFirewallSubnet"
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.1.0/26"]
}

resource "azurerm_subnet" "gateway" {
  name                 = "GatewaySubnet"
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.2.0/27"]
}

# ── Azure Firewall Premium ────────────────────────────────────────
resource "azurerm_public_ip" "firewall" {
  name                = "pip-azure-firewall"
  resource_group_name = azurerm_resource_group.hub.name
  location            = local.location
  allocation_method   = "Static"
  sku                 = "Standard"
  tags                = local.tags
}

resource "azurerm_firewall" "this" {
  name                = "afw-hub"
  resource_group_name = azurerm_resource_group.hub.name
  location            = local.location
  sku_name            = "AZFW_VNet"
  sku_tier            = "Premium"      # Premium for IDPS + TLS inspection
  threat_intel_mode   = "Alert"
  tags                = local.tags

  ip_configuration {
    name                 = "fw-ipconfig"
    subnet_id            = azurerm_subnet.firewall.id
    public_ip_address_id = azurerm_public_ip.firewall.id
  }
}

# ── Firewall Policy ───────────────────────────────────────────────
resource "azurerm_firewall_policy" "this" {
  name                = "afwp-hub-policy"
  resource_group_name = azurerm_resource_group.hub.name
  location            = local.location
  sku                 = "Premium"

  intrusion_detection {
    mode = "Alert"     # Alert or Deny
    signature_overrides {
      id    = "2008983"
      state = "Deny"
    }
  }

  tls_certificate {
    name              = "TLSInspectionCert"
    key_vault_secret_id = var.tls_cert_key_vault_secret_id
  }

  tags = local.tags
}

resource "azurerm_firewall_policy_rule_collection_group" "this" {
  name               = "rule-collection-group"
  firewall_policy_id = azurerm_firewall_policy.this.id
  priority           = 100

  application_rule_collection {
    name     = "allow-web"
    priority = 200
    action   = "Allow"

    rule {
      name = "allow-azure-services"
      source_addresses = ["10.0.0.0/8"]
      destination_fqdns = [
        "*.azure.com", "*.microsoft.com",
        "*.windows.net", "*.azureedge.net"
      ]
      protocols {
        type = "Https"
        port = 443
      }
    }
  }

  network_rule_collection {
    name     = "allow-internal"
    priority = 100
    action   = "Allow"

    rule {
      name                  = "allow-spoke-to-spoke"
      source_addresses      = ["10.1.0.0/16", "10.2.0.0/16", "10.3.0.0/16"]
      destination_addresses = ["10.1.0.0/16", "10.2.0.0/16", "10.3.0.0/16"]
      protocols             = ["TCP", "UDP", "ICMP"]
      destination_ports     = ["*"]
    }
  }
}

# ── Spoke VNet + UDR (force to firewall) ─────────────────────────
module "spoke" {
  for_each = {
    "a" = "10.1.0.0/16"
    "b" = "10.2.0.0/16"
    "c" = "10.3.0.0/16"
  }
  source              = "./modules/spoke"
  name                = "spoke-${each.key}"
  address_space       = each.value
  hub_vnet_id         = azurerm_virtual_network.hub.id
  hub_rg_name         = azurerm_resource_group.hub.name
  firewall_private_ip = azurerm_firewall.this.ip_configuration[0].private_ip_address
  location            = local.location
  tags                = local.tags
}
```

---

## UDR Strategy for Hub-and-Spoke

```
AZURE SPOKE ROUTE TABLE:
  Route name          Prefix         Next Hop
  ─────────────────────────────────────────────────────
  ToInternet          0.0.0.0/0      VirtualAppliance (10.0.1.4 = Firewall IP)
  ToSpokeA            10.1.0.0/16    VirtualAppliance (east-west via firewall)
  ToSpokeB            10.2.0.0/16    VirtualAppliance
  ToOnPremises        10.10.0.0/8    VirtualNetworkGateway (use GW propagation)

  ⚠ Disable BGP route propagation on spoke route tables
    (or on-prem routes bypass the firewall)
  ✓ Enable BGP route propagation only on hub GatewaySubnet route table

HUB GATEWAYSUBNET ROUTE TABLE:
  Route name          Prefix         Next Hop
  ─────────────────────────────────────────────────────
  ToSpokeA            10.1.0.0/16    VirtualAppliance (return traffic via FW)
  ToSpokeB            10.2.0.0/16    VirtualAppliance
```

---

## Monitoring NVA Health

```bash
# Azure — Check Azure Firewall metrics
az monitor metrics list \
  --resource /subscriptions/$SUB/resourceGroups/rg-hub-network/providers/Microsoft.Network/azureFirewalls/afw-hub \
  --metric "ApplicationRuleHit" "NetworkRuleHit" "ThreatIntelHit" \
  --interval PT1M \
  --output table

# AWS — Check GWLB target health (NVA instances)
aws elbv2 describe-target-health \
  --target-group-arn $NVA_TARGET_GROUP_ARN \
  --query 'TargetHealthDescriptions[*].{Target:Target.Id,State:TargetHealth.State,Reason:TargetHealth.Reason}' \
  --output table
```

## License

MIT License
