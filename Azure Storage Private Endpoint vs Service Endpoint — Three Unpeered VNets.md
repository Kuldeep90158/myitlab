# Azure Storage Private Endpoint vs Service Endpoint — Three Unpeered VNets

## Overview

This scenario demonstrates how Azure Storage Account connectivity behaves when:

- Three VMs are deployed in three different VNets.
- There is **no VNet peering** between the VNets.
- The Storage Account has a **Private Endpoint in VNet1**.
- VNet2 is allowed through the Storage Account firewall using a **Microsoft.Storage Service Endpoint**.
- VNet3 has no allowed Storage network rule.
- DNS resolution and actual network connectivity are tested separately.

> **Key concept:** `nslookup` only proves DNS resolution. It does not prove that the VM can reach the resolved IP address.

---

## Architecture

<img width="1536" height="1024" alt="ChatGPT Image Aug 18, 2026, 09_52_46 PM" src="https://github.com/user-attachments/assets/63129467-e67f-4341-ac98-3ed2399df998" />

# 1. Comparison

| Item | VM1 | VM2 | VM3 |
|---|---|---|---|
| VNet | VNet1 | VNet2 | VNet3 |
| VNet peering | No | No | No |
| Private Endpoint reachable | Yes | No | No |
| Service Endpoint | No | Yes | No |
| Storage firewall rule | Not required for PE path | Yes | No |
| DNS resolution | Private IP | Public endpoint | Public endpoint |
| Storage access | ✅ Success | ✅ Success | ❌ Denied |

---

# 2. Important Azure Networking Concept

The most important concept in this scenario is:

> **A Storage Account Private Endpoint is not globally reachable from every VNet.**

A Private Endpoint creates a private NIC in a specific VNet/subnet.

For another VNet to reach that private IP, there must be network connectivity such as:

- VNet peering
- VPN
- ExpressRoute
- Virtual WAN
- Appropriate hub-and-spoke routing

Without that connectivity:

```text
VNet2 VM
    |
    X
    |
10.1.1.4
Private Endpoint in VNet1
```

The DNS record alone does not create the network route.

---

# 3. Private Endpoint vs Service Endpoint

## Private Endpoint

```text
Client
  |
  v
Private IP
  |
  v
Private Endpoint
  |
  v
Azure Storage
```

Characteristics:

- Uses a private IP from your VNet.
- Traffic stays on the Azure private network path.
- Can be used from other VNets only when network connectivity to the PE exists.
- Commonly paired with Azure Private DNS.

---

## Service Endpoint

```text
Client Subnet
      |
      v
Microsoft.Storage Service Endpoint
      |
      v
Azure Storage
```

Characteristics:

- Does not create a private IP for the Storage Account in your subnet.
- Extends the identity of the subnet to Azure Storage.
- Storage firewall can allow the specific subnet.
- Useful when you want Storage firewall-based access without a Private Endpoint.

---

# 4. DNS Test vs Connectivity Test

Always perform both tests.

### DNS test

Windows:

```powershell
nslookup stgaccount01.blob.core.windows.net
```

Linux:

```bash
nslookup stgaccount01.blob.core.windows.net
```

or:

```bash
dig stgaccount01.blob.core.windows.net
```

### TCP connectivity test

Windows:

```powershell
Test-NetConnection stgaccount01.blob.core.windows.net -Port 443
```

Linux:

```bash
nc -vz stgaccount01.blob.core.windows.net 443
```

A successful DNS query only means:

```text
Hostname → IP address
```

It does **not** mean:

```text
VM → Storage
```

---

# 5. Troubleshooting Matrix

| DNS | TCP 443 | Likely issue |
|---|---|---|
| ❌ | ❌ | DNS configuration |
| ✅ Private IP | ❌ | No route/peering/NSG to Private Endpoint |
| ✅ Public IP | ❌ | Storage firewall, NSG, route, or service endpoint configuration |
| ✅ Public IP | ✅ | Public Storage access permitted |
| ✅ Private IP | ✅ | Private Endpoint connectivity working |

---

# 6. Key Takeaways

1. **No VNet peering means VNet2/VNet3 cannot directly reach the Private Endpoint in VNet1.**

2. **VM1 can use the Private Endpoint** because it is in VNet1.

3. **VM2 can access Storage through a Service Endpoint** if the Storage firewall explicitly allows VNet2/Subnet2.

4. **VM3 is denied** because it has no permitted Storage network path.

5. **`nslookup` does not test connectivity.**

6. A Private DNS record pointing to `10.1.1.4` does not create a route to `10.1.1.4`.

7. If you want VNet2 to use the same Private Endpoint instead of a Service Endpoint, you need network connectivity between VNet2 and VNet1, such as VNet peering or a routed hub architecture.

---
