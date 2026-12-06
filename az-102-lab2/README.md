# AZ-102 Lab 2: Build the Spoke VNets and Peer Them to the Hub

## Overview

> **Scenario:** Redwood's frontend, backend and database tiers must each live in their own network, so that no tier can reach another without passing through the security hub. In this lab you build those networks and connect each one to the hub.

In this lab you build the three spokes of the hub-and-spoke design:

- **Part 1:** three resource groups and three **spoke VNets**: frontend (`10.101.0.0/16`), backend (`10.102.0.0/16`) and database (`10.103.0.0/16`)
- **Part 2:** four Ubuntu test VMs, two in the frontend and one in each of the other spokes, with no public IP addresses
- **Part 3:** a **peering** between the hub and each spoke, and tests that show what already works and what doesn't work yet

**Prerequisites:** Lab 1 completed, plus `<FGT-A-MGMT-IP>` and the FortiGate password you recorded in Lab 1, and the Basv2 vCPU quota described in [What You Need](../README.md#what-you-need).

![REFERENCE ARCHITECTURE: HUB VNET PEERED TO THE FRONTEND, BACKEND AND DATABASE SPOKE VNETS](images/reference-architecture-lab2.png)
<!-- TODO: verify retake screenshot: VM labels rw-az102-vm-fe-1/2 should be rw-az102-vm-frontend-1/2, typo rw-az102-subnet-dabase should be rw-az102-subnet-database, and the FortiGate port IPs (.4/.5/.6) are shown, against decision D -->

---

## PART 1: Build the Spoke Networks

## Step 1: Create the Spoke Resource Groups

Each application tier gets its own resource group. Keeping the tiers apart makes it obvious which resources belong to which tier, lets you give different teams access to different tiers, and lets clean-up delete each tier in one action. You create the groups first because every form in this lab asks for one. If a spoke resource ends up in the hub resource group, it still works, but the clean-up order at the end of Lab 5 no longer matches what you see.

1. **Open Resource groups:**
   - In the search bar, type `Resource groups` and choose **Resource groups**.
   - Choose **+ Create**.

2. **Create the frontend resource group:**

   | Parameter | Value |
   | --- | --- |
   | **Project details** | |
   | Subscription | Your workshop subscription |
   | Resource group name | `rw-az102-rg-frontend` |
   | **Resource details** | |
   | Region | **(Canada) Canada Central** |

   - Choose **Review + create**, then **Create**.

3. **Create the other two resource groups:**
   - Repeat sub-steps 1 and 2 twice. Fill in the same values, except:

     | Resource group name |
     | --- |
     | `rw-az102-rg-backend` |
     | `rw-az102-rg-database` |

**Check:**

- [x] The **Resource groups** list shows `rw-az102-rg-frontend`, `rw-az102-rg-backend` and `rw-az102-rg-database`.
- [x] All three show **Canada Central** in the **Location** column, like `rw-az102-rg-hub`.

---

## Step 2: Create the Spoke Virtual Networks

Each spoke VNet is a separate private network for one tier. Separate VNets mean that, by default, the tiers can't reach each other at all. That is the starting point Redwood's security team wants: every path between tiers will be opened deliberately, on FortiGate. The address spaces must not overlap with the hub (`10.100.0.0/16`) or with each other, because Azure refuses to peer VNets with overlapping ranges. Each spoke has one `/24` subnet for its VMs.

1. **Create the frontend VNet:**
   - In the search bar, type `Virtual networks` and choose **Virtual networks**, then choose **+ Create**.
   - Fill in the **Basics** tab:

     | Parameter | Value |
     | --- | --- |
     | **Project details** | |
     | Subscription | Your workshop subscription |
     | Resource group | `rw-az102-rg-frontend` |
     | **Instance details** | |
     | Virtual network name | `rw-az102-vnet-frontend` |
     | Region | **(Canada) Canada Central** |

   - Choose **Next**. On the **Security** tab, leave every option at its default and choose **Next** again.

2. **Set the address space and subnet:**
   - On the **Address space** tab, set the IPv4 address space and subnet the same way you did for the hub in Lab 1, Step 2: delete the `default` subnet, then add one subnet. <!-- TODO: verify the field labels in the Add a subnet pane -->

     | IPv4 address space | Name | Starting address | Subnet size |
     | --- | --- | --- | --- |
     | `10.101.0.0/16` | `rw-az102-subnet-frontend` | `10.101.1.0` | **/24 (256 addresses)** |

   - In the subnet pane, leave **Enable private subnet (no default outbound access)** **Selected** (default) for new subnets. VMs in the subnet then have no Internet access until FortiGate provides it. <!-- TODO: verify the private subnet option label in the Add a subnet pane and in the subnet's settings (Troubleshooting uses the same label) -->
   - Choose **Review + create**, then **Create**.

3. **Create the backend and database VNets:**
   - Repeat sub-steps 1 and 2 twice. Fill in the same values, except:

     | Resource group | Virtual network name | IPv4 address space | Subnet name | Starting address | Subnet size |
     | --- | --- | --- | --- | --- | --- |
     | `rw-az102-rg-backend` | `rw-az102-vnet-backend` | `10.102.0.0/16` | `rw-az102-subnet-backend` | `10.102.1.0` | **/24 (256 addresses)** |
     | `rw-az102-rg-database` | `rw-az102-vnet-database` | `10.103.0.0/16` | `rw-az102-subnet-database` | `10.103.1.0` | **/24 (256 addresses)** |

**Check:**

- [x] The **Virtual networks** list shows four VNets, all in **Canada Central**: `rw-az102-vnet-hub`, `-vnet-frontend`, `-vnet-backend` and `-vnet-database`.

  ![VIRTUAL NETWORKS LIST: HUB, FRONTEND, BACKEND AND DATABASE VNETS IN CANADA CENTRAL](images/step2.check.gif)

- [x] Each spoke VNet's **Settings → Subnets** lists exactly one subnet: `10.101.1.0/24`, `10.102.1.0/24` or `10.103.1.0/24`.

---

## PART 2: Deploy the Test VMs

The spoke networks are empty. In this part you add a small Ubuntu VM to each tier, so you have something to send traffic from and to in every remaining lab.

## Step 3: Create the First Frontend VM

The test VMs stand in for Redwood's web, application and database servers. They get no public IP address on purpose: the only way in or out of a tier must be through FortiGate, and a public IP would be a second door that bypasses it. You sign in to them through the Azure serial console, which reaches the VM through the Azure platform, not the network. You build the first VM in full here, then copy its settings for the other three in Step 4.

1. **Open the Create a virtual machine form:**
   - In the search bar, type `Virtual machines` and choose **Virtual machines**.
   - Choose **+ Create**, then **Virtual machine**. <!-- TODO: verify the menu item label (for example "Azure virtual machine") -->

2. **Fill in the Basics tab:**

   | Parameter | Value |
   | --- | --- |
   | **Project details** | |
   | Subscription | Your workshop subscription |
   | Resource group | `rw-az102-rg-frontend` |
   | **Instance details** | |
   | Virtual machine name | `rw-az102-vm-frontend-1` |
   | Region | **(Canada) Canada Central** |
   | Availability options | **No infrastructure redundancy required** |
   | Security type | **Standard** |
   | Image | **Ubuntu Server 24.04 LTS - x64 Gen2** <!-- TODO: verify image dropdown text --> |
   | VM architecture | **x64** |
   | Size | **Standard_B2ats_v2** (choose **See all sizes** to find it) |
   | **Administrator account** | |
   | Authentication type | **Password** |
   | Username | `azureuser` |
   | Password | A password you choose |
   | Confirm password | The same password |
   | **Inbound port rules** | |
   | Public inbound ports | **None** |

   - Use the same password for all four VMs and write it down. You sign in to the VMs with it in every remaining lab.
   - Choose **Next: Disks**.

   <!-- TODO: verify screenshot to capture: Basics tab of rw-az102-vm-frontend-1 showing the image and Standard_B2ats_v2 -->

3. **Fill in the Disks tab:**

   | Parameter | Value |
   | --- | --- |
   | **OS disk** | |
   | OS disk type | **Standard SSD (locally-redundant storage)** |

   - Leave the other options at their defaults and choose **Next: Networking**.

4. **Fill in the Networking tab:**

   | Parameter | Value |
   | --- | --- |
   | **Network interface** | |
   | Virtual network | `rw-az102-vnet-frontend` |
   | Subnet | `rw-az102-subnet-frontend (10.101.1.0/24)` |
   | Public IP | **None** |
   | NIC network security group | **Basic** |
   | Public inbound ports | **None** |

> [!IMPORTANT]
> Set **Public IP** to **None**. The portal proposes a new public IP by default. A VM with a public IP can reach the Internet directly, without FortiGate, and the tests in Labs 2–4 won't give the results described.

5. **Check the Monitoring tab:**
   - Choose **Next** until you reach the **Monitoring** tab.
   - Leave **Boot diagnostics** at its default, enabled with a managed storage account. The serial console needs it. <!-- TODO: verify the Boot diagnostics option label and default -->

6. **Create the VM:**
   - Choose **Review + create**. Check that the summary shows size **Standard_B2ats_v2** and no public IP, then choose **Create**.
   - Wait until the deployment shows it is complete. This takes 1–3 minutes.

**Check:**

- [x] `rw-az102-vm-frontend-1` shows **Status: Running** in `rw-az102-rg-frontend`.
- [x] Its **Overview** page shows **Size** `Standard_B2ats_v2` and no **Public IP address**.

---

## Step 4: Create the Remaining Spoke VMs

You now add the second frontend VM and one VM in each of the other spokes. Two VMs in the frontend let you see, in Labs 3 and 4, how traffic inside one VNet behaves differently from traffic between VNets. Azure gives each VM the first free address in its subnet. Create `rw-az102-vm-frontend-2` only after `rw-az102-vm-frontend-1` is running, so that the two frontend VMs get the addresses every later lab expects.

1. **Create three more VMs:**
   - Repeat Step 3 for each VM below. Fill in the same values, except:

     | Resource group | Virtual machine name | Virtual network | Subnet |
     | --- | --- | --- | --- |
     | `rw-az102-rg-frontend` | `rw-az102-vm-frontend-2` | `rw-az102-vnet-frontend` | `rw-az102-subnet-frontend (10.101.1.0/24)` |
     | `rw-az102-rg-backend` | `rw-az102-vm-backend` | `rw-az102-vnet-backend` | `rw-az102-subnet-backend (10.102.1.0/24)` |
     | `rw-az102-rg-database` | `rw-az102-vm-database` | `rw-az102-vnet-database` | `rw-az102-subnet-database (10.103.1.0/24)` |

   - The backend and database VMs are in different subnets, so you can create them at the same time as `rw-az102-vm-frontend-2`.

**Check:**

- [x] All four VMs show **Status: Running**, each in its own tier's resource group.
- [x] None of the four VMs has a public IP address.

---

## Step 5: Record the VM IP Addresses

Every test and every FortiGate object from now on uses the VMs' private IP addresses, so you confirm them now. Azure reserves five addresses in each subnet (the first four and the last), so the first VM in a subnet gets `.4` and the next one gets `.5`. If an address differs from the table, the policies you write in Lab 4 still work, because they use whole VNets, but the test commands won't match.

1. **Check each VM's private IP:**
   - Open each VM and read **Private IP address** on its **Overview** page (under **Networking**).

     | VM | Private IP address |
     | --- | --- |
     | `rw-az102-vm-frontend-1` | `10.101.1.4` |
     | `rw-az102-vm-frontend-2` | `10.101.1.5` |
     | `rw-az102-vm-backend` | `10.102.1.4` |
     | `rw-az102-vm-database` | `10.103.1.4` |

**Check:**

- [x] Each VM's **Private IP address** matches the table.
- [x] You have written down all four addresses with their VM names.

---

## PART 3: Connect the Spokes to the Hub

Four VMs now run in three isolated networks, and none of them can reach the hub. In this part you connect each spoke to the hub, then test what that connection does and doesn't allow.

## Step 6: Peer the Frontend VNet with the Hub

VNet peering connects two VNets over the Azure backbone so that resources in each can reach the other by private IP. A peering has two halves, one in each VNet, and the portal creates both at once. By default, a VNet accepts only traffic that starts in the peered VNet. FortiGate forwards traffic into each spoke on behalf of other networks (Internet replies and other spokes), so the spoke must accept forwarded traffic from the hub. Without that setting, Lab 4's Internet and spoke-to-spoke traffic is dropped at the peering.

1. **Open the hub's peerings:**
   - Inside the `rw-az102-rg-hub` resource group, open `rw-az102-vnet-hub` VNet and choose **Settings → Peerings**.
   - Choose **+ Add**.

   ![HUB VNET PEERINGS PAGE](images/step6.1.png)

2. **Fill in the Add peering form:**

   | Parameter | Value |
   | --- | --- |
   | **Remote virtual network summary** | |
   | Peering link name | `rw-az102-peer-frontend-to-hub` |
   | Peering type | **Virtual network** |
   | I know my resource ID | **Cleared** (default) |
   | Subscription | Your workshop subscription |
   | Virtual network | `rw-az102-vnet-frontend` |
   | Enable IPv6 only peering | **Cleared** (default; unavailable because the hub has no IPv6 subnets) |
   | **Remote virtual network peering settings** | |
   | Allow 'rw-az102-vnet-frontend' to access 'rw-az102-vnet-hub' | **Selected** (default) |
   | Allow 'rw-az102-vnet-frontend' to receive forwarded traffic from 'rw-az102-vnet-hub' | **Selected** |
   | Allow gateway or route server in 'rw-az102-vnet-frontend' to forward traffic to 'rw-az102-vnet-hub' | **Cleared** |
   | Enable 'rw-az102-vnet-frontend' to use 'rw-az102-vnet-hub's' remote gateway or route server | **Cleared** |
   | **Local virtual network summary** | |
   | Peering link name | `rw-az102-peer-hub-to-frontend` |
   | **Local virtual network peering settings** | |
   | Allow 'rw-az102-vnet-hub' to access 'rw-az102-vnet-frontend' | **Selected** (default) |
   | Allow 'rw-az102-vnet-hub' to receive forwarded traffic from 'rw-az102-vnet-frontend' | **Cleared** (default) |
   | Allow gateway or route server in 'rw-az102-vnet-hub' to forward traffic to the peered virtual network | **Cleared** |
   | Enable 'rw-az102-vnet-hub' to use the peered virtual networks' remote gateway or route server | **Cleared** |

   <!-- TODO: verify the exact wording of the local-side peering labels, which differ from the remote-side labels ("the peered virtual network" vs the VNet name) -->

   ![ADD PEERING FORM](images/step6.2.gif)

> [!IMPORTANT]
> Select the **receive forwarded traffic** option on `rw-az102-peer-frontend-to-hub`. It isn't selected by default. The one this design needs is the spoke-side option, **Allow 'rw-az102-vnet-frontend' to receive forwarded traffic from 'rw-az102-vnet-hub'**. Without it, the peering works for the tests in this lab, but Internet access and spoke-to-spoke traffic through FortiGate fail in Lab 4. The hub-side option isn't required.

3. **Create the peering and check its state:**
   - Choose **Add**.
   - Wait 30–60 seconds and choose **Refresh**.

   ![PEERING CONNECTED](images/step6.3.png)

**Check:**

- [x] `rw-az102-peer-hub-to-frontend` shows **Peering state: Connected** and **Peering sync status: Fully Synchronized**.
- [x] In `rw-az102-vnet-frontend`, **Settings → Peerings** shows `rw-az102-peer-frontend-to-hub` as **Connected**.

---

## Step 7: Peer the Backend and Database VNets with the Hub

The backend and database spokes need the same connection to the hub. Each spoke peers only with the hub, never with another spoke. Azure peering isn't transitive: frontend ↔ hub plus hub ↔ backend doesn't give frontend ↔ backend. That is what Redwood wants. The only path between two tiers will run through FortiGate in the hub, once Lab 3 adds the routes. Without these peerings, the backend and database tiers stay unreachable, even from FortiGate.

1. **Add the backend peering:**
   - In `rw-az102-vnet-hub`, choose **Settings → Peerings → + Add**.
   - Fill in the same values as in Step 6, except:

     | Parameter | Value |
     | --- | --- |
     | Peering link name (remote) | `rw-az102-peer-backend-to-hub` |
     | Virtual network | `rw-az102-vnet-backend` |
     | Peering link name (local) | `rw-az102-peer-hub-to-backend` |

   - Select the **receive forwarded traffic** option only in the spoke-side peering, **Allow 'rw-az102-vnet-backend' to receive forwarded traffic from 'rw-az102-vnet-hub'**, and leave the hub-side option **Cleared**. Then choose **Add**.

2. **Add the database peering:**
   - Repeat sub-step 1 with these values:

     | Parameter | Value |
     | --- | --- |
     | Peering link name (remote) | `rw-az102-peer-database-to-hub` |
     | Virtual network | `rw-az102-vnet-database` |
     | Peering link name (local) | `rw-az102-peer-hub-to-database` |

   - Again, select only the spoke-side option, **Allow 'rw-az102-vnet-database' to receive forwarded traffic from 'rw-az102-vnet-hub'**.

3. **Check all three peerings:**
   - In `rw-az102-vnet-hub`, choose **Settings → Peerings**, then **Refresh**.

   ![ALL THREE PEERINGS CONNECTED](images/step7.3.png)

**Check:**

- [x] The hub lists three peerings: `rw-az102-peer-hub-to-frontend`, `rw-az102-peer-hub-to-backend` and `rw-az102-peer-hub-to-database`.
- [x] All three show **Connected** and **Fully Synchronized**.

---

## Step 8: Test Hub-to-Spoke Connectivity from FortiGate

The peerings should now let the hub reach every spoke. You test that from FortiGate A, which sits in the hub. No route tables exist yet, so these packets use Azure's default routing over the peerings, without any policy on FortiGate. If a ping fails here, the problem is the peering or the VM, not FortiGate, and Labs 3 and 4 can't work until it's fixed.

1. **Open the FortiGate A CLI:**
   - Go to `https://<FGT-A-MGMT-IP>` and sign in as `fortiuser`.
   - Open the CLI console (the **>_** icon in the top bar).

2. **Ping each spoke VM:**

   ```text
   execute ping 10.101.1.4
   execute ping 10.101.1.5
   execute ping 10.102.1.4
   execute ping 10.103.1.4
   ```

   Expected result for each address (example for `10.102.1.4`):

   ```text
   PING 10.102.1.4 (10.102.1.4): 56 data bytes
   64 bytes from 10.102.1.4: icmp_seq=0 ttl=64 time=2.8 ms
   64 bytes from 10.102.1.4: icmp_seq=1 ttl=64 time=1.7 ms
   ...
   --- 10.102.1.4 ping statistics ---
   5 packets transmitted, 5 packets received, 0% packet loss
   ```

   ![PING FROM FORTIGATE TO THE SPOKE VMS](images/step8.2.png)

**Check:**

- [x] All four pings show **0% packet loss**.
- [x] Each reply shows `ttl=64`: the packets cross the peering without passing through another router.

---

## Step 9: Confirm That the Spokes Are Still Isolated

Peering connects each spoke to the hub, but not to anything else. You prove that now, from inside a spoke. The Azure serial console gives you a terminal on a VM without any network path, which is the only way in while the VMs have no public IP and no route through FortiGate. Two tests should **fail**: the Internet, and the other spokes. Both failures are expected, and Labs 3 and 4 fix them through FortiGate.

1. **Open the serial console of the first frontend VM:**
   - Open `rw-az102-vm-frontend-1` and choose **Help → Serial console**.
   - When the console connects, press **Enter** and sign in as `azureuser` with the VM password.

   ![SERIAL CONSOLE SIGN-IN ON RW-AZ102-VM-FRONTEND-1](images/step9.1.gif)
   <!-- TODO: verify that step9.1.gif shows the serial console sign-in on rw-az102-vm-frontend-1 -->

2. **Test the other frontend VM (should succeed):**

   ```bash
   ping -c 3 10.101.1.5
   ```

   Expected result:

   ```text
   3 packets transmitted, 3 received, 0% packet loss, time 2003ms
   ```

   Both VMs are in the same VNet, so Azure delivers the traffic directly.

3. **Test the Internet (should fail):**

   ```bash
   curl -m 3 https://www.fortinet.com
   ```

   Expected result after 3 seconds:

   ```text
   curl: (28) Connection timed out after 3001 milliseconds
   ```

   The VM has no public IP, and new Azure subnets are private: they give VMs no default outbound access to the Internet. Nothing routes the VM's traffic to FortiGate yet either.

4. **Test the other spokes (should fail):**

   ```bash
   ping -c 3 10.102.1.4
   ping -c 3 10.103.1.4
   ```

   Expected result for each:

   ```text
   3 packets transmitted, 0 received, 100% packet loss, time 2076ms
   ```

   Peering isn't transitive. The frontend VNet has routes to itself and to the hub, but none to the backend or database VNets. Those addresses match Azure's system route `10.0.0.0/8` with next hop **None**, which drops the traffic.

**Check:**

- [x] The ping to `10.101.1.5` succeeds.
- [x] `curl` times out, and the pings to `10.102.1.4` and `10.103.1.4` show **100% packet loss**.

<details>
<summary><b>Why not just peer the spokes with each other?</b></summary>

Peering every spoke with every other spoke would make the tiers reachable, but the traffic would flow directly between VNets, and FortiGate would never see it. Redwood's rule is that every flow between tiers is inspected and logged. A hub-and-spoke design keeps one peering per spoke, so adding a fourth tier later means one new peering and one new route table, not a peering to every existing spoke.
</details>

---

## Checklist

Before moving to Lab 3, confirm:

- [ ] Three spoke VNets exist in **Canada Central**: `10.101.0.0/16`, `10.102.0.0/16` and `10.103.0.0/16`, each with one `/24` subnet
- [ ] Four VMs run with no public IP: `10.101.1.4`, `10.101.1.5`, `10.102.1.4` and `10.103.1.4`
- [ ] Three hub peerings show **Connected**, with **receive forwarded traffic** selected on the spoke side only
- [ ] FortiGate A can ping all four VMs
- [ ] You can sign in to `rw-az102-vm-frontend-1` through the serial console, and you have recorded the VM password

## Troubleshooting

| Issue | Solution |
| --- | --- |
| The **Size** list doesn't offer `Standard_B2ats_v2`, or the deployment fails with a quota error | Check the Basv2 vCPU quota in Canada Central ([What You Need](../README.md#what-you-need)) and request an increase (Step 3). |
| A peering stays **Initiated** or **Updating** | Wait 2 minutes and choose **Refresh**. Check that the spoke's address space doesn't overlap `10.100.0.0/16` or another spoke. If it still doesn't connect, delete both halves and add the peering again (Steps 6 and 7). |
| FortiGate can't ping one spoke VM | Check that the VM is **Running**, that its address matches Step 5, and that the hub peering to its VNet is **Connected** (Steps 5–7). |
| The two frontend VMs have each other's addresses | You created them at the same time. The tests still work: swap `10.101.1.4` and `10.101.1.5` wherever a later lab names them (Step 4). |
| The serial console stays blank or says boot diagnostics are off | Press **Enter** to show the login prompt. If boot diagnostics are disabled, open the VM's **Help → Boot diagnostics → Settings**, enable it with a managed storage account, and try again (Step 3). <!-- TODO: verify the Boot diagnostics settings path --> |
| `curl https://www.fortinet.com` succeeds from a spoke VM | The VM has a public IP, or its subnet allows default outbound access. Open the VM's network interface and dissociate the public IP (Step 3). In the VNet's **Settings → Subnets**, open the subnet and select **Enable private subnet (no default outbound access)**. Existing VMs must be stopped (deallocated) and started again before the change takes effect (Step 2). |

To see the routes a spoke VM uses, open its network interface and choose **Help → Effective routes**. In this lab it shows the VNet's own range and the hub `10.100.0.0/16` through **VNet peering**. Traffic to the other spokes matches the system route `10.0.0.0/8` with next hop **None**, which drops it.

---

Redwood's three tiers now have their own networks, connected to the hub but unable to reach the Internet or each other. In Lab 3 you add route tables that send all of their traffic to FortiGate.

*Next:* [**Lab 3: Route Spoke Traffic Through FortiGate with UDRs**](../az-102-lab3/README.md)
