# Azure VM: Inbound RDP via Public Load Balancer NAT and Outbound via NAT Gateway

## Overview

This architecture provides:

- A Windows VM with **only a private IP**.
- Inbound **RDP (TCP/3389)** through an **Azure Standard Public Load Balancer** using an **Inbound NAT Rule**.
- Outbound Internet access through an **Azure NAT Gateway**.
- An NSG on the VM subnet that allows RDP from the **original client public IP**, **not the Load Balancer public IP**.
- No public IP directly attached to the VM.

## Architecture
<img width="1536" height="1024" alt="ChatGPT Image Aug 18, 2026, 10_21_17 PM" src="https://github.com/user-attachments/assets/df56ebc6-3e5c-4bef-b363-6315f8e8c94e" />

## Traffic flows

### 1. Inbound RDP

The client connects to the Load Balancer public IP:

```text
Client
203.0.113.10
     |
     | TCP/3389
     ▼
LB Public IP
20.50.60.70:3389
```

The Load Balancer's **Inbound NAT Rule** maps the connection to the VM:

```text
20.50.60.70:3389
        ↓
10.0.1.4:3389
```

The VM itself has **no public IP**.

### 2. NSG evaluation

The subnet/VM NSG should allow:

```text
Source:      203.0.113.10/32
Destination: VM private IP
Protocol:    TCP
Port:        3389
Action:      Allow
```

Do **not** create the rule assuming the source will be:

```text
20.50.60.70
```

The Load Balancer frontend public IP is the destination used by the client. With inbound NAT, the original client source IP is preserved for the VM traffic.

Example NSG rule:

```text
Priority:       100
Name:           Allow-RDP-From-Client
Source:         203.0.113.10/32
Source port:    *
Destination:    10.0.1.4
Destination port: 3389
Protocol:       TCP
Action:         Allow
```

For production, restrict the source to the smallest possible trusted CIDR.

## 3. Outbound Internet access

The VM does not need a public IP for outbound connectivity.

Associate the NAT Gateway with the VM subnet:

```text
VM
 |
 | 0.0.0.0/0
 ▼
NAT Gateway
 |
 | SNAT
 ▼
NAT Gateway Public IP
40.70.80.90
 |
 ▼
Internet
```

The external destination sees:

```text
Source IP = 40.70.80.90
```

This gives the VM a stable outbound public IP.

## Important distinction

The two public IPs serve different purposes:

| Resource | Public IP | Purpose |
|---|---|---|
| Load Balancer | `20.50.60.70` | Inbound RDP |
| NAT Gateway | `40.70.80.90` | Outbound Internet |

The VM has:

```text
Private IP = 10.0.1.4
Public IP  = None
```

## NSG configuration

Recommended inbound rule:

```text
Priority       : 100
Name           : Allow-RDP-Trusted-Client
Source         : 203.0.113.10/32
Protocol       : TCP
Destination    : Any / VM private IP
Destination port: 3389
Action         : Allow
```

The default Azure NSG rules remain below your custom rule priorities.

Example:

```text
Priority 100
Allow TCP/3389
Source = 203.0.113.10/32
        ↓
Priority 65000+
DefaultVNetInBound
DefaultAllowAzureLoadBalancerInBound
DefaultDenyAllInBound
```

The custom rule must have a higher priority than the default deny rule.

## Azure resources

A typical deployment contains:

```text
Resource Group
├── VNet
│   └── Subnet
│       ├── Windows VM
│       └── NSG
│
├── Public IP
│   └── Load Balancer frontend
│
├── Standard Public Load Balancer
│   └── Inbound NAT Rule
│       └── TCP/3389 → VM:3389
│
└── NAT Gateway
    └── Public IP
```

## Example configuration

### Network

```text
VNet:       10.0.0.0/16
Subnet:     10.0.1.0/24
VM IP:      10.0.1.4
```

### Inbound

```text
Client IP:          203.0.113.10
LB Public IP:       20.50.60.70
LB Frontend Port:   3389
VM Private IP:      10.0.1.4
VM Port:            3389
```

### Outbound

```text
NAT Gateway Public IP: 40.70.80.90
```

## Connectivity test

From the client:

```powershell
Test-NetConnection 20.50.60.70 -Port 3389
```

Then connect using:

```text
mstsc
```

and enter:

```text
20.50.60.70
```

For a non-standard frontend port, for example 53389:

```text
20.50.60.70:53389
```

with the NAT rule mapping:

```text
20.50.60.70:53389
        ↓
10.0.1.4:3389
```

## Verify outbound IP

From the VM:

```powershell
(Invoke-RestMethod https://api.ipify.org)
```

The result should be the NAT Gateway public IP:

```text
40.70.80.90
```

## Security recommendations

- Do not assign a public IP directly to the VM.
- Restrict RDP to specific trusted client IPs/CIDRs.
- Never expose TCP/3389 to `0.0.0.0/0`.
- Use Azure Bastion where direct RDP exposure is not required.
- Use a Standard Load Balancer for production deployments.
- Use a NAT Gateway for predictable outbound SNAT.
- Keep inbound and outbound public IPs separate.
- Monitor NSG flow logs / Azure Network Watcher as appropriate.
- Consider Just-In-Time VM access for administrative RDP access.

## Key takeaway

The traffic path is:

```text
INBOUND

Client
  ↓
LB Public IP
  ↓
Inbound NAT Rule
  ↓
VM Private IP:3389
  ↓
NSG allows ORIGINAL CLIENT IP
```

and:

```text
OUTBOUND

VM Private IP
  ↓
NAT Gateway
  ↓
NAT Gateway Public IP
  ↓
Internet
```

**The NSG rule should allow the trusted client source IP, not the Load Balancer frontend public IP.**
