# AZ-102: FortiGate HA with Multi-VNet Hub-Spoke Architecture

## Fortinet Security Hands On Workshop | Azure Series

Deploy a FortiGate Active-Passive high-availability (HA) cluster in Azure and use it to protect several virtual networks (VNets). You build a hub VNet with two FortiGates behind Azure load balancers, connect three spoke VNets to it, force their traffic through FortiGate with user-defined routes (UDRs), write north-south (spoke to Internet) and east-west (spoke to spoke) security policies, and then fail over the cluster to prove that traffic survives the loss of a FortiGate.

### Scenario: Redwood Industries

Redwood Industries is a 200-employee manufacturer. In AZ-101 it moved its first workload to Azure behind a single FortiGate-VM. Its applications now run in three tiers (frontend, backend and database), and the business can no longer accept a single firewall as a point of failure. The security team has one rule: **no traffic between tiers, or between a tier and the Internet, flows unless FortiGate inspects and logs it, and losing one FortiGate must not stop that traffic.**

You are the engineer building that environment. Each lab is one stage of the project.

<details>
<summary><b>Why FortiGate HA on Azure?</b></summary>

- **No single point of failure:** two FortiGates share one configuration, and Azure load balancers send traffic to whichever unit is primary
- **One inspection point for every VNet:** a hub-and-spoke design lets one cluster inspect Internet traffic and traffic between spokes
- **Full next-generation firewall (NGFW):** IPS, application control, web filtering and FortiGuard services, with the same policies and logs as on-premises
</details>

---

**Duration:** ~3 hours, plus clean-up <!-- TODO: verify how long clean-up takes (resource group deletion) -->  
**Audience:** Network and security engineers who completed AZ-101, or who have equivalent hands-on experience with FortiGate and Azure networking.

## Reference Architecture

By the end of the workshop, you will have built the following:

![REFERENCE ARCHITECTURE: HUB VNET WITH FORTIGATE HA AND THREE PEERED SPOKE VNETS](az-102-lab5/images/reference-architecture-final.png)
<!-- TODO: verify retake screenshot: diagram shows 4 NICs per FortiGate, the HAMgmt subnet, and the old resource names (Redwood-Hub-RG, RW-Frontend-VNet, ...) -->

## Labs

Complete the labs in order. Each one builds on the previous lab.

- Lab 1. [**Deploy the Hub VNet and FortiGate HA**](az-102-lab1/README.md): Build the security hub and bring up the Active-Passive cluster
- Lab 2. [**Build the Spoke VNets and Peer Them to the Hub**](az-102-lab2/README.md): Create the frontend, backend and database networks and their VMs
- Lab 3. [**Route Spoke Traffic Through FortiGate with UDRs**](az-102-lab3/README.md): Make FortiGate the next hop for every spoke
- Lab 4. [**Configure Security Policies**](az-102-lab4/README.md): Allow, inspect and log north-south and east-west traffic
- Lab 5. [**Monitor Traffic and Test HA Failover**](az-102-lab5/README.md): Watch traffic in FortiView, then fail over the cluster
- Lab 5. [**Clean-Up**](az-102-lab5/README.md#clean-up): Delete every resource so nothing keeps billing

## What You Need

- An Azure subscription that isn't connected to production, with the **Owner** or **Contributor** role. A Free Trial subscription isn't suitable.
- Enough quota in **Canada Central** for 12 vCPUs and 3 Standard public IP addresses (see below)
- A modern browser. Everything runs in the Azure portal and the FortiGate GUI.
- **From your instructor:**
  - Two FortiFlex tokens, one for each FortiGate (Lab 1). FortiFlex is Fortinet's points-based licensing service.

<details>
<summary><b>Check your subscription, role and quotas before Lab 1</b></summary>

Do these checks before the workshop starts. A quota increase can take one to two business days.

1. **Sign in to the portal:**
   - Go to <https://portal.azure.com> and sign in.

2. **Check the subscription type:**
   - In the search bar, type `Subscriptions` and choose **Subscriptions**.
   - Select the subscription you'll use for the workshop.
   - On the **Overview** page, check the **Plan** field. Azure Plan, Pay-As-You-Go, Visual Studio and Enterprise Agreement subscriptions work. Free Trial doesn't.

3. **Check your role:**
   - In the subscription, choose **Access control (IAM) → View my access**.
   - Confirm that you have the **Owner** or **Contributor** role. If you don't, ask your Azure administrator before the workshop.

4. **Check your quotas:**
   - In the search bar, type `Quotas` and choose **Quotas**.
   - Choose **Compute → My quotas**, and filter the region to **Canada Central**.
   - Confirm that you have at least the free quota in this table:

     | Quota | Needed | Used by |
     | --- | --- | --- |
     | Total Regional vCPUs | 12 | All VMs |
     | Standard Dlsv7 Family vCPUs <!-- TODO: verify exact quota family label --> | 4 | 2 FortiGates (`Standard_D2ls_v7`, 2 vCPUs each) |
     | Standard Basv2 Family vCPUs <!-- TODO: verify exact quota family label --> | 8 | 4 spoke VMs (`Standard_B2ats_v2`, 2 vCPUs each) |
     | Public IP Addresses - Standard <!-- TODO: verify exact quota label and whether it is listed under Compute or Networking --> | 3 | The load balancer and the two FortiGate management IPs |

   - If a quota is too low, select it and request an increase.
     <!-- TODO: verify the label of the quota increase action on the My quotas page -->
     <!-- TODO: verify screenshot to capture: My quotas filtered to Canada Central (source prep screenshot shows the old Dalv6/BS families) -->

</details>

---

> [!CAUTION]
> Use an isolated test subscription, not one connected to production. Lab 3 changes routing for every spoke VNet. These examples are **not suitable for production**.

> [!WARNING]
> The workshop runs six VMs in your subscription: two FortiGate-VMs (`Standard_D2ls_v7`) and four spoke VMs (`Standard_B2ats_v2`), plus two Standard load balancers, three Standard public IPs and managed disks. At Azure list prices this costs about **CAD 2.50** for 3.5 hours. FortiFlex points are billed separately by Fortinet. A VM that is **Stopped** but still allocated keeps billing compute, and disks, load balancers and public IPs bill for as long as they exist. When you finish, follow the **Clean-Up** section at the end of [Lab 5](az-102-lab5/README.md#clean-up).
