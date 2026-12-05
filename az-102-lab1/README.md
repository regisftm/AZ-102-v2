# AZ-102 Lab 1: Deploy the Hub VNet and FortiGate HA

## Overview

> **Scenario:** Redwood's three application tiers will each get their own network, and all of them must be inspected by a firewall that has no single point of failure. Your first job is to build the security hub that every tier will route through.

In this lab you build the hub that every later lab depends on:

- **Part 1:** a resource group and the **hub VNet** (`10.100.0.0/16`) with four subnets
- **Part 2:** two FortiGate-VMs in an **Active-Passive HA cluster**, with an **External Load Balancer** for Internet traffic and an **Internal Load Balancer** (`10.100.2.4`) for traffic from the spokes
- **Part 3:** a check that the cluster has formed, that configuration syncs, and that the load balancers send traffic to the primary unit

**Prerequisites:** the Azure subscription, role and quotas, and the two FortiFlex tokens described in [What You Need](../README.md#what-you-need).

![REFERENCE ARCHITECTURE: HUB VNET WITH FORTIGATE A AND B, ELB AND ILB](images/reference-architecture-lab1.png)
<!-- TODO: verify retake screenshot: diagram shows 4 NICs per FortiGate, the HAMgmt subnet with the management public IPs, and the old resource names; it should show 3 NICs, management public IPs on port3 in the HA sync subnet, and redwood-az102 names -->

---

## Naming

Every resource you create follows the pattern `redwood-az102-<resource>`, all lowercase. The one name that keeps the template's own casing is the availability set, `redwood-az102-AvailabilitySet`. Consistent names make resources easy to find in the portal and easy to recognize during clean-up.

| Resource | Names | Lab |
| --- | --- | --- |
| Resource groups | `redwood-az102-rg-hub`, `-rg-frontend`, `-rg-backend`, `-rg-database` | 1, 2 |
| Virtual networks | `redwood-az102-vnet-hub`, `-vnet-frontend`, `-vnet-backend`, `-vnet-database` | 1, 2 |
| Hub subnets | `redwood-az102-subnet-external`, `-subnet-internal`, `-subnet-hasync`, `-subnet-protected` | 1 |
| Spoke subnets | `redwood-az102-subnet-frontend`, `-subnet-backend`, `-subnet-database` | 2 |
| Spoke VMs | `redwood-az102-vm-frontend-1`, `-vm-frontend-2`, `-vm-backend`, `-vm-database` | 2 |
| VNet peerings | `hub-to-frontend` / `frontend-to-hub`, `hub-to-backend` / `backend-to-hub`, `hub-to-database` / `database-to-hub` | 2 |
| Route tables | `redwood-az102-rt-frontend`, `-rt-backend`, `-rt-database` | 3 |
| Routes | `redwood-az102-route-default`, `redwood-az102-route-frontend-intra` (optional) | 3, 4 |

Peerings are the one exception to the prefix. A peering connects two VNets so that resources in each can reach the other by private IP. It isn't a resource of its own: it is a setting inside a VNet, always shown under that VNet's **Peerings** page, so a short name that says which way it points is enough.

The FortiGate Marketplace template names the resources it creates from a **FortiGate Name Prefix** of at most 15 characters. You enter `redwood-az102`, so the template's resources follow the same pattern:

| Template resource | Name |
| --- | --- |
| FortiGate VMs | `redwood-az102-fgt-a`, `redwood-az102-fgt-b` |
| Load balancers | `redwood-az102-externalloadbalancer`, `redwood-az102-internalloadbalancer` |
| Public IPs | `redwood-az102-fgt-pip` (External Load Balancer), `redwood-az102-fgt-a-mgmt-pip`, `redwood-az102-fgt-b-mgmt-pip` |
| Availability set | `redwood-az102-AvailabilitySet` (the template's own casing) |

This workshop doesn't use tags. Each tier gets its own resource group, which keeps the resources apart and lets clean-up delete them group by group. Real deployments usually add tags such as `Environment` and `Owner` for cost allocation.

FortiOS objects you create in Lab 4 follow FortiOS conventions instead: address objects and groups in uppercase (`FRONTEND-VNET`), policies in snake_case (`internet_access`).

---

## PART 1: Build the Hub Network

## Step 1: Create the Hub Resource Group

A resource group is a container that holds related Azure resources and lets you manage and delete them together. The hub resource group holds everything in this lab: the VNet, both FortiGates, the load balancers and their public IPs. You create it first because every later form asks for it. You also choose the region here: every resource in the workshop uses Canada Central. A VM must be in the same region as its VNet, so a resource created elsewhere can't join the hub.

1. **Sign in and open Resource groups:**
   - Go to <https://portal.azure.com> and sign in.
   - In the search bar, type `Resource groups` and choose **Resource groups**.
   - Choose **+ Create**.

2. **Fill in the resource group settings:**

   | Parameter | Value |
   | --- | --- |
   | **Project details** | |
   | Subscription | Your workshop subscription |
   | Resource group name | `redwood-az102-rg-hub` |
   | **Resource details** | |
   | Region | **(Canada) Canada Central** |

   ![CREATE A RESOURCE GROUP](images/step1.2.png)
   <!-- TODO: verify retake screenshot: shows the old name Redwood-Hub-RG -->

3. **Create it:**
   - Choose **Review + create**, then **Create**.

**Check:**

- [x] `redwood-az102-rg-hub` appears in the **Resource groups** list.
- [x] Its **Location** column shows **Canada Central**.

---

## Step 2: Create the Hub Virtual Network

A virtual network (VNet) is Redwood's private network in Azure. The hub VNet holds the FortiGates and is the centre that every spoke VNet connects to in Lab 2. FortiGate needs one subnet per interface: **External** for `port1` (Internet side), **Internal** for `port2` (spoke side), and **HA sync** for `port3`, which carries both HA traffic and management. A fourth subnet, **Protected**, is required by the template. Without these subnets the FortiGate deployment in Step 5 has nowhere to place its interfaces.

1. **Start creating the VNet:**
   - In the search bar, type `Virtual networks` and choose **Virtual networks**.
   - Choose **+ Create**.

2. **Fill in the Basics tab:**

   | Parameter | Value |
   | --- | --- |
   | **Project details** | |
   | Subscription | Your workshop subscription |
   | Resource group | `redwood-az102-rg-hub` |
   | **Instance details** | |
   | Virtual network name | `redwood-az102-vnet-hub` |
   | Region | **(Canada) Canada Central** |

   - Choose **Next**. On the **Security** tab, leave every option at its default and choose **Next** again.

   ![CREATE VIRTUAL NETWORK: BASICS](images/step2.2.png)
   <!-- TODO: verify retake screenshot: shows the old names Redwood-Hub-RG and Redwood-Hub-VNet -->

3. **Set the address space and subnets:**
   - On the **IP addresses** tab, set the IPv4 address space to `10.100.0.0/16`. <!-- TODO: verify the tab label (the source screenshot shows "Address space"; the source text says "IP addresses") -->
   - The portal adds a subnet called `default`. Delete it with its trash icon.
   - Choose **+ Add a subnet** and add the four subnets below, one at a time. For each one, enter the **Name**, **Starting address** and **Subnet size**, then choose **Add**. <!-- TODO: verify the field labels in the Add a subnet pane -->

     | Name | Starting address | Subnet size | Used by |
     | --- | --- | --- | --- |
     | `redwood-az102-subnet-external` | `10.100.1.0` | **/24 (256 addresses)** | `port1` |
     | `redwood-az102-subnet-internal` | `10.100.2.0` | **/24 (256 addresses)** | `port2` and the Internal Load Balancer |
     | `redwood-az102-subnet-hasync` | `10.100.3.0` | **/24 (256 addresses)** | `port3` (HA sync and management) |
     | `redwood-az102-subnet-protected` | `10.100.4.0` | **/24 (256 addresses)** | Not used in this workshop |

   ![HUB VNET SUBNETS](images/step2.3.png)
   <!-- TODO: verify retake screenshot: shows five subnets (a separate HAMgmt subnet at 10.100.4.0/24 and Protected at 10.100.5.0/24) and the old subnet names -->

> [!IMPORTANT]
> Use these exact ranges. The Internal Load Balancer takes `10.100.2.4` from the internal subnet, and the routes in Labs 3 and 4 point to it.

4. **Create the VNet:**
   - Choose **Review + create**. Confirm that the four subnets are listed, then choose **Create**.

**Check:**

- [x] `redwood-az102-vnet-hub` shows **Address space** `10.100.0.0/16`.
- [x] **Settings → Subnets** lists exactly four subnets: `10.100.1.0/24`, `10.100.2.0/24`, `10.100.3.0/24` and `10.100.4.0/24`.

<details>
<summary><b>Why is the Internal Load Balancer at <code>10.100.2.4</code>?</b></summary>

Azure reserves five addresses in every subnet: the first four and the last. In `10.100.2.0/24`, the first address you can use is `10.100.2.4`. The template gives the Internal Load Balancer that address, and the FortiGates' `port2` interfaces take the next ones. Every route table you create in Lab 3 points at `10.100.2.4`.
</details>

> [!NOTE]
> New Azure subnets are private by default: VMs in them have no outbound Internet access unless you give them an explicit path, such as a public IP, a load balancer outbound rule or a route to a firewall. The FortiGates get their path from the template's public IPs and load balancer. The spoke VMs get theirs from FortiGate in Lab 3.

---

## PART 2: Deploy FortiGate HA

The hub network is ready but empty. In this part, one Marketplace deployment adds both FortiGates, the two load balancers and three public IPs.

## Step 3: Start the FortiGate HA Deployment

Fortinet publishes an Azure Marketplace template, **Active-Passive HA with ELB/ILB**, that deploys the whole cluster in one pass: two FortiGate-VMs, an External Load Balancer (ELB) for Internet traffic, an Internal Load Balancer (ILB) for traffic from the spokes, and the interfaces and public IPs they need. It also writes the HA configuration into both units at first boot. Building this by hand is slow and error-prone, and a mistyped HA setting stops the cluster from forming: each unit would run alone, and a failure would stop all traffic.

1. **Open the FortiGate offer:**
   - In the search bar, type `Marketplace` and choose **Marketplace**.
   - Search for `FortiGate` and select **Fortinet FortiGate Next-Generation Firewall** (publisher **Fortinet**).
   - Choose **Create**, then select **Active-Passive HA with ELB/ILB**.

2. **Fill in the Basics tab:**

   | Parameter | Value |
   | --- | --- |
   | **Project details** | |
   | Subscription | Your workshop subscription |
   | Resource group | `redwood-az102-rg-hub` |
   | **Instance details** | |
   | Region | **Canada Central** |
   | Fortigate-VM License Type <!-- TODO: verify the on-screen position of this field on the Basics tab --> | **Bring Your Own License or FortiFlex** |
   | FortiGate VM instance Architecture | **X64 - Intel / AMD based processors \| Gen2 VM FortiGate 7.4 - 8.0+** |
   | FortiGate administrative username | `fortiuser` |
   | FortiGate password | A password you choose |
   | Confirm password | The same password |
   | FortiGate Name Prefix | `redwood-az102` |

   ![FORTIGATE HA BASICS TAB](images/step3.2.png)
   <!-- TODO: verify retake screenshot: shows the prefix Redwood-Hub, the architecture option "Gen2 VM FortiGate 7.6+", and no Fortigate-VM License Type field -->

   - The password must be at least 12 characters long, use at least three of these groups (lowercase, uppercase, digits, special characters), and must not contain `\` or `-`. Write it down: you sign in to both FortiGates with it in every lab.

3. **Go to the next tab:**
   - Choose **Next**.

**Check:**

- [x] The Basics tab shows no validation errors (no red outline on any field).
- [x] **FortiGate Name Prefix** shows `redwood-az102` (13 characters).

---

## Step 4: Choose the FortiGate Size, Version and Licences

The Instance tab decides what each FortiGate runs on and how it is licensed. `Standard_D2ls_v7` has 2 vCPUs and 4 GiB of memory, and allows at most three network interfaces, so the cluster must use the **3-NIC** HA port mode, where `port3` carries both HA sync and management. FortiFlex is Fortinet's points-based licensing service; each token licenses one FortiGate at first boot. Without a valid token, a FortiGate boots unlicensed and can't pass traffic.

1. **Fill in the Instance tab:**

   | Parameter | Value |
   | --- | --- |
   | **Instance Type x64 Generation 2** | |
   | FortiGate Image Version | **7.6.9** |
   | Size | **Standard_D2ls_v7** (choose **Change size** to pick it) |
   | **Virtual Machine Security** | |
   | Virtual Machine Security Type | **Standard** |
   | **Availability Options** | |
   | Availability Option | **Availability Set** |
   | **HA Port Mode** | |
   | HA Port Mode | **3-NIC - combined HA sync and HA management port (FortiOS 7.0.1+)** |
   | **FortiGate License** | |
   | My organisation is using the FortiFlex subscription service. | Selected |
   | FortiGate A FortiFlex | Your first FortiFlex token |
   | FortiGate B FortiFlex | Your second FortiFlex token |

   ![FORTIGATE HA INSTANCE TAB](images/step4.1.png)
   <!-- TODO: verify retake screenshot: shows version 7.6.6, size D8alds v6, and no HA Port Mode or Virtual Machine Security Type fields -->

> [!IMPORTANT]
> Choose the **3-NIC** HA port mode. The other modes add a fourth interface for management, and `Standard_D2ls_v7` supports at most three network interfaces. The rest of the workshop also assumes that management runs on `port3`.

> [!NOTE]
> Each FortiFlex token is 20 characters long, using only digits and the uppercase letters `A` to `F`. The form rejects any other format. Each token can license only one FortiGate, so enter a different token in each field.

2. **Go to the next tab:**
   - Choose **Next**.

**Check:**

- [x] **Size** shows **Standard_D2ls_v7** (2 vCPUs, 4 GiB memory).
- [x] **HA Port Mode** shows the 3-NIC option, and both FortiFlex fields hold different tokens with no validation error.

<details>
<summary><b>Why an Availability Set?</b></summary>

An Availability Set places the two FortiGates on separate fault and update domains in the same datacentre, so one hardware failure or host update can't stop both. The template's default, **Availability Zones**, places them in different datacentres and protects against a whole-zone outage. Both work with this lab. Production designs in regions with zones usually choose zones.
</details>

---

## Step 5: Map the Networks and Public IPs, Then Deploy

The Networking tab tells the template which subnet each FortiGate interface goes into, and the Public IP tab creates the three public IPs that reach the cluster from the Internet. The ELB public IP receives inbound application traffic for whichever unit is primary. Each FortiGate also gets its own management public IP on `port3`, so you can reach both units, including the secondary. A wrong subnet here puts the interfaces on the wrong networks, and the cluster won't route correctly.

1. **Fill in the Networking tab:**

   | Parameter | Value |
   | --- | --- |
   | **Configure Internal Networking** | |
   | Virtual network | `redwood-az102-vnet-hub` |
   | External Subnet | `redwood-az102-subnet-external` |
   | Internal subnet | `redwood-az102-subnet-internal` |
   | HA Sync subnet | `redwood-az102-subnet-hasync` |
   | HA Management subnet | Leave it at its default. An info box says that it won't be used in 3-NIC mode. <!-- TODO: verify whether the field must hold a value in 3-NIC mode --> |
   | Protected A subnet | `redwood-az102-subnet-protected` |
   | **Accelerated networking** | |
   | Accelerated Networking | **Enabled** |

   ![FORTIGATE HA NETWORKING TAB](images/step5.1.png)
   <!-- TODO: verify retake screenshot: shows the HA Management subnet HAMgmt, the old subnet names, and Accelerated Networking Disabled -->

   - Choose **Next**.

> [!IMPORTANT]
> Set **Accelerated Networking** to **Enabled**. The v7 VM sizes use the Microsoft Azure Network Adapter (MANA), which needs Accelerated Networking. With it disabled, FortiOS doesn't find its network interfaces at boot (see Troubleshooting).

2. **Fill in the Public IP tab:**
   - The form pre-fills three new Standard public IPs, named from the prefix. Confirm the names below and leave them as they are.

     | Parameter | Value |
     | --- | --- |
     | External Load Balancer | `redwood-az102-fgt-pip` |
     | FortiGate A management | `redwood-az102-fgt-a-mgmt-pip` |
     | FortiGate B management | `redwood-az102-fgt-b-mgmt-pip` |

   ![FORTIGATE HA PUBLIC IP TAB](images/step5.2.png)
   <!-- TODO: verify retake screenshot: shows the old public IP names Redwood-Hub-ELB-PIP and Redwood-Hub-FGT-A/B-Mgmt-PIP -->

   - Choose **Next**.

3. **Go through the remaining tabs:**
   - **Public IP Verification:** confirm that no errors are shown, then choose **Next**. <!-- TODO: verify what the Public IP Verification tab shows -->
   - **Advanced:** leave **Enable Serial Console** at its default (yes). It creates a storage account in the hub resource group for boot diagnostics. Choose **Next**.
   - **Tags:** leave it empty. Choose **Next**.
   - **Post Deployment Info:** read it, then choose **Next**.

4. **Review and create:**
   - On **Review + create**, wait for **Validation Passed**. <!-- TODO: verify validation banner text -->
   - Check the summary: resource group `redwood-az102-rg-hub`, region **Canada Central**, size **Standard_D2ls_v7**, version **7.6.9**, and the four subnets above.
   - Choose **Create**. The deployment takes 5–10 minutes.

**Check:**

- [x] The deployment page shows **Deployment is in progress**, then **Your deployment is complete**. <!-- TODO: verify deployment status texts -->
- [x] No resource in the deployment details shows **Failed**.

<details>
<summary><b>What the template deploys (read while you wait)</b></summary>

| Resource | Name | What it does |
| --- | --- | --- |
| Two VMs | `redwood-az102-fgt-a`, `redwood-az102-fgt-b` | FortiGate A (primary, priority 255) and FortiGate B (secondary, priority 1), in one Availability Set |
| Six network interfaces | three per FortiGate | `port1` External, `port2` Internal, `port3` HA sync and management |
| External Load Balancer | `redwood-az102-externalloadbalancer` | Frontend `redwood-az102-fgt-pip`; backend pool is both `port1` interfaces; rules `PublicLBRule-FE1-http` (TCP 80) and `PublicLBRule-FE1-udp10551`, plus an outbound rule |
| Internal Load Balancer | `redwood-az102-internalloadbalancer` | Frontend `10.100.2.4`; backend pool is both `port2` interfaces; rule `lbruleFE2all` uses **HA ports** (protocol All, port 0) with floating IP, so it forwards every protocol and port |
| Three public IPs | `redwood-az102-fgt-pip`, `redwood-az102-fgt-a-mgmt-pip`, `redwood-az102-fgt-b-mgmt-pip` | Inbound traffic through the ELB, and management access to each unit on `port3` |
| Supporting resources | | A network security group, a route table, managed disks, and the serial-console storage account |

Both load balancers use the health probe `lbprobe` (a check each load balancer sends to every FortiGate to see which one answers): **TCP 8008**, every 5 seconds, unhealthy after 2 failures. Only the primary FortiGate answers it, so both load balancers send traffic only to the primary unit.

The bootstrap configuration sets HA group `AzureHA`, mode Active-Passive, heartbeat on `port3` over unicast, management reserved on `port3`, and session pickup enabled, so FortiGate B already holds the session table when it takes over. Override is disabled: after a failover, the unit that took over stays primary.
</details>

---

## Step 6: Verify the Deployment and Record the Management IPs

Azure can report a deployment as finished before you have checked what it built. Here you confirm that every resource exists and that the Internal Load Balancer got `10.100.2.4`, the next hop every route table in Lab 3 uses. You also record the two management public IPs, which you need to sign in to each FortiGate. If the ILB has a different address, the routes in Lab 3 send traffic nowhere.

1. **Check the deployment:**
   - Open `redwood-az102-rg-hub` and choose **Settings → Deployments**.
   - Confirm that the `fortinet.fortinet-fortigate-…` deployment shows **Succeeded**.
   - Select it and expand **Deployment details** to see each created resource.

   ![DEPLOYMENT DETAILS](images/step6.1.gif)
   <!-- TODO: verify retake screenshot: shows 8 network interfaces and the old resource names -->

2. **Check the hub VNet:**
   - Open `redwood-az102-vnet-hub` and choose **Settings → Connected devices**.
   - Confirm that it lists **6** network interfaces and the Internal Load Balancer.
   - Confirm that the Internal Load Balancer's IP address is `10.100.2.4`.

3. **Record the management IPs:**
   - Open `redwood-az102-rg-hub` and select each public IP below. Copy its **IP address** from the **Overview** page.

     | Public IP resource | Placeholder |
     | --- | --- |
     | `redwood-az102-fgt-a-mgmt-pip` | `<FGT-A-MGMT-IP>` |
     | `redwood-az102-fgt-b-mgmt-pip` | `<FGT-B-MGMT-IP>` |

   - Write both addresses down. You'll use `<FGT-A-MGMT-IP>` in every lab to sign in to FortiGate A, and `<FGT-B-MGMT-IP>` in this lab and in Labs 4 and 5 to sign in to FortiGate B.
   - The third public IP, `redwood-az102-fgt-pip`, belongs to the External Load Balancer. This workshop doesn't publish any service on it, so you don't need to record it.

**Check:**

- [x] The deployment shows **Succeeded**.
- [x] **Connected devices** shows 6 network interfaces and an Internal Load Balancer at `10.100.2.4`.
- [x] You have recorded `<FGT-A-MGMT-IP>` and `<FGT-B-MGMT-IP>`, and `redwood-az102-fgt-pip` exists with an IP address.

---

## PART 3: Verify the HA Cluster

Both FortiGates are running. In this part you sign in to each one and prove that they work as one cluster: one primary, one secondary, sharing a single configuration.

## Step 7: Sign In to FortiGate A and Check the Cluster

FortiGate Clustering Protocol (FGCP) is the protocol two FortiGates use to form an HA cluster. The primary unit sends heartbeats and configuration to the secondary over `port3`, and the secondary takes over if the heartbeats stop. The template configured all of this at boot. This step proves it worked. If the cluster hasn't formed, both units act alone, and the policies you write in Lab 4 would never reach FortiGate B.

1. **Open FortiGate A:**
   - In a private browser window, go to `https://<FGT-A-MGMT-IP>`.
   - The browser warns that the certificate isn't trusted. This is expected: FortiGate uses a self-signed certificate. Choose **Advanced** and continue to the site.
   - Sign in as `fortiuser` with the password from Step 3. If a setup wizard appears, choose **Begin** and accept the defaults.

2. **Check the system information:**
   - Go to **Dashboard → Status**.
   - In the **System Information** widget, confirm the **Hostname**, **Serial number** and **Firmware**.
   - In the **Virtual Machine** widget, confirm that the VM licence is valid. FortiGate A downloads it from FortiFlex at first boot, using the token you entered in Step 4. <!-- TODO: verify the widget name and the text it shows for a valid FortiFlex VM licence in FortiOS 7.6.9 -->

   ![FORTIGATE A DASHBOARD](images/step7.2.png)
   <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-A and firmware v7.6.4 -->

3. **Add the HA Status widget:**
   - Choose **+ Add widget**.
   - Under **System**, select **HA Status** and choose **OK**. Close the **Add Dashboard Widget** pane.
   - In the **HA Status** widget, confirm the mode and the role of each unit.

   ![HA STATUS WIDGET](images/step7.3.gif)
   <!-- TODO: verify retake screenshot: shows the old hostnames Redwood-Hub-FGT-A/B and FortiOS 7.6.4 -->

> [!NOTE]
> The cluster can take 2–3 minutes to form after the deployment finishes. If the widget shows only one member, wait 3 minutes and refresh the page.

4. **Check the interfaces:**
   - Go to **Network → Interfaces** and expand **Physical Interface**.
   - Confirm that there are exactly three ports:

     | Interface | IP/Netmask | Administrative access |
     | --- | --- | --- |
     | `port1` | An address in `10.100.1.0/24` | **Probe Response** |
     | `port2` | An address in `10.100.2.0/24` | **Probe Response** |
     | `port3` | An address in `10.100.3.0/24` | **PING**, **HTTPS**, **SSH**, **FTM** |

   ![FORTIGATE A INTERFACES](images/step7.4.png)
   <!-- TODO: verify retake screenshot: shows four interfaces including port4, with management access on port4 -->

5. **Check the HA settings:**
   - Go to **System → HA**.
   - Open the `redwood-az102-fgt-a` entry and confirm the settings below. Don't change anything; choose **Cancel**.

     | Setting | Expected value |
     | --- | --- |
     | Mode | **Active-Passive** |
     | Device priority | `255` |
     | Group name | `AzureHA` |
     | Heartbeat interfaces | `port3` |
     | Management Interface Reservation | Enabled, interface `port3` |

   ![FORTIGATE A HA SETTINGS](images/step7.5.gif)
   <!-- TODO: verify retake screenshot: shows Management Interface Reservation on port4 and FortiOS 7.6.4 -->

**Check:**

- [x] **Firmware** starts with **v7.6.9**, the VM licence shows as valid, and the top bar shows **HA: Primary**. <!-- TODO: verify recheck on 7.6.9 (confirmed on 7.6.4) -->
- [x] **HA Status** shows **Active-Passive** with `redwood-az102-fgt-a` as **Primary** and `redwood-az102-fgt-b` as **Secondary**.
- [x] **Network → Interfaces** lists `port1`, `port2` and `port3` only.

---

## Step 8: Verify FortiGate B and Test Configuration Sync

FortiGate B is the secondary unit: it processes no traffic, but it holds a copy of the configuration and the session table so it can take over. In an FGCP cluster you make every change on the primary, and FGCP copies it to the secondary. You test that now with a harmless change. If configuration doesn't sync, a failover in Lab 5 would bring up a unit without the policies from Lab 4.

1. **Open FortiGate B:**
   - In a new browser tab, go to `https://<FGT-B-MGMT-IP>` and sign in with the same username and password.
   - Add the **HA Status** widget as in Step 7.
   - In the **Virtual Machine** widget, confirm that FortiGate B's VM licence is valid too. It uses the second token. <!-- TODO: verify the widget name and valid-licence text, as in Step 7 -->

2. **Change two settings on FortiGate A:**
   - In the FortiGate A tab, go to **System → Settings**.
   - Change **Time zone** to your local time zone, and **Idle timeout** to `120` minutes. <!-- TODO: verify the exact labels of the Time zone and Idle timeout fields in FortiOS 7.6.9 -->
   - Choose **Apply**.

3. **Confirm the change on FortiGate B:**
   - In the FortiGate B tab, go to **System → Settings** and refresh the page.
   - Confirm that both values match the ones you set on FortiGate A.

**Check:**

- [x] FortiGate B's top bar shows **HA: Secondary**, and its VM licence shows as valid. <!-- TODO: verify the top-bar text on the secondary unit -->
- [x] FortiGate B shows the time zone and idle timeout you set on FortiGate A, without you changing them there.

> [!TIP]
> Make every configuration change on FortiGate A (the primary). FGCP copies it to FortiGate B.

---

## Step 9: Check Which FortiGate the Load Balancers Use

A health probe is a check that a load balancer sends to each backend to decide which ones may receive traffic. Both load balancers probe **TCP 8008** on each FortiGate, and only the primary answers. That is how Azure follows the cluster: when FortiGate B becomes primary in Lab 5, it starts answering and traffic moves to it. If both units showed as unhealthy here, the ELB and ILB would drop all traffic, and nothing in Labs 3–5 would get through.

1. **Open the External Load Balancer's insights:**
   - Open `redwood-az102-rg-hub` and select `redwood-az102-externalloadbalancer`.
   - Choose **Monitoring → Insights**.
   - In the diagram, select each FortiGate to see its health status.

   ![EXTERNAL LOAD BALANCER INSIGHTS](images/step9.1.png)
   <!-- TODO: verify retake screenshot: shows the old names Redwood-Hub-externalloadbalancer and Redwood-Hub-FGT-A/B -->

2. **Repeat for the Internal Load Balancer:**
   - Open `redwood-az102-internalloadbalancer` and choose **Monitoring → Insights**.

**Check:**

- [x] In both load balancers, `redwood-az102-fgt-a` shows as healthy (green tick).
- [x] In both load balancers, `redwood-az102-fgt-b` shows as unhealthy (red cross). This is expected: the secondary unit doesn't answer the probe.

<details>
<summary><b>How traffic will flow through the cluster</b></summary>

From Lab 3 on, a route in every spoke sends traffic to the ILB at `10.100.2.4`, and the ILB forwards it to the primary FortiGate's `port2`.

- **North-south (spoke to Internet):** spoke VM → ILB `10.100.2.4` → FortiGate `port2` → policy and source NAT (FortiGate replaces the VM's private address with its own `port1` address) → `port1` → Internet. Replies return the same way.
- **East-west (spoke to spoke):** spoke VM → ILB → FortiGate `port2` → policy → back out of `port2` → the other spoke's VM. Peering isn't transitive, so spokes can only reach each other through the hub.

The ILB's **HA ports** rule forwards every protocol and port. It only exists on Standard internal load balancers. Because only the primary answers the health probe, it is the only healthy backend, so traffic in both directions passes through the same FortiGate.
</details>

<details>
<summary><b>What happens during a failover</b></summary>

1. FortiGate B stops receiving heartbeats from FortiGate A on `port3` and becomes primary.
2. FortiGate B starts answering the TCP 8008 probe, and FortiGate A stops.
3. After two failed probes (5 seconds apart), each load balancer marks FortiGate A unhealthy and sends new traffic to FortiGate B.
4. Because session pickup is enabled, FortiGate B already has the session table. Sessions that FortiGate doesn't source-NAT, such as east-west traffic between spokes, can continue. Internet sessions don't: they were source-NATed to FortiGate A's `port1` address, which FortiGate B doesn't have, so they must start again. <!-- TODO: verify by testing failover -->

What FGCP keeps in sync between the two units:

- **Configuration:** every change made on the primary, including policies, routes and objects
- **Sessions (because session pickup is enabled):** firewall sessions and their NAT translations. IPsec VPN tunnels are synchronized as well. <!-- TODO: verify -->
- **Not synchronized by default:** SSL VPN sessions, DHCP leases and each unit's own settings, such as its hostname, HA priority and management interface <!-- TODO: verify the list of non-synchronized items for FortiOS 7.6.9 -->

You measure the total failover time in Lab 5. <!-- TODO: verify failover time on Standard_D2ls_v7 (source expected 15 seconds or less) -->
</details>

---

## Checklist

Before moving to Lab 2, confirm:

- [ ] `redwood-az102-vnet-hub` (`10.100.0.0/16`) has four subnets: `10.100.1.0/24`, `10.100.2.0/24`, `10.100.3.0/24` and `10.100.4.0/24`, in **Canada Central**
- [ ] The Internal Load Balancer `redwood-az102-internalloadbalancer` has the frontend IP `10.100.2.4`
- [ ] You can sign in to both FortiGates, which run FortiOS **7.6.9** with three ports each and a valid VM licence
- [ ] **HA Status** shows **Active-Passive**, with FortiGate A as **Primary** and FortiGate B as **Secondary**
- [ ] Configuration made on FortiGate A appears on FortiGate B
- [ ] You have recorded `<FGT-A-MGMT-IP>`, `<FGT-B-MGMT-IP>` and the FortiGate password

## Troubleshooting

| Issue | Solution |
| --- | --- |
| The **Size** list doesn't offer `Standard_D2ls_v7`, or validation reports a quota error | Check the Dlsv7 vCPU quota in Canada Central ([What You Need](../README.md#what-you-need)) and request an increase. |
| A FortiGate never becomes reachable, and its serial console shows **Missing driver for network device** | The VM uses the MANA adapter but can't use it. Delete `redwood-az102-rg-hub` and repeat this lab with version **7.6.9** and **Accelerated Networking** **Enabled** (Steps 4 and 5). Open the serial console from the VM's **Help → Serial console**. |
| The browser can't reach `https://<FGT-A-MGMT-IP>` | Wait 3–5 minutes after the deployment for FortiOS to finish booting. Confirm that you used the management IP from `redwood-az102-fgt-a-mgmt-pip`, not the load balancer's `redwood-az102-fgt-pip` (Step 6). |
| **HA Status** shows only one member or **Standalone**, or a setting changed on FortiGate A doesn't appear on FortiGate B | Wait 5 minutes and refresh. Confirm that both VMs are **Running**, that both `port3` interfaces have addresses in `10.100.3.0/24`, and that both units run the same firmware. Make changes only on the primary (Steps 7 and 8). |
| A FortiGate shows an invalid or missing VM licence | The FortiFlex token was invalid, already used by another VM, or entered for both units. FortiCare error 57 means the token is invalid; error 58 means it is already used. Ask your instructor for a new or reactivated token, then apply it from the FortiGate CLI with `execute vm-license <token>`. The FortiGate reboots to apply the licence; if it's the primary, the cluster fails over (Steps 4, 7 and 8). <!-- TODO: verify on 7.6.9 --> |
| Both FortiGates show as unhealthy in the load balancer insights | Confirm that `port1` and `port2` have **Probe Response** in their administrative access (Step 7), and that the cluster has a primary. |
| The Internal Load Balancer's IP isn't `10.100.2.4` | The template takes the address from the internal subnet's range. Check that `redwood-az102-subnet-internal` is `10.100.2.0/24` and was mapped to **Internal subnet**. If not, delete `redwood-az102-rg-hub` and repeat this lab (Steps 2 and 5). |

On either FortiGate, open the CLI console (the **>_** icon in the top bar) and run this command to see the cluster state:

```text
get system ha status
```

The output lists both units with their serial numbers and shows which one is primary.

---

Redwood now has a security hub with no single firewall to fail, but nothing to protect yet. In Lab 2 you build the frontend, backend and database spoke VNets and connect them to the hub.

*Next:* [**Lab 2: Build the Spoke VNets and Peer Them to the Hub**](../az-102-lab2/README.md)
