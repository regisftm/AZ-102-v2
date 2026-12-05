# AZ-102 Lab 3: Route Spoke Traffic Through FortiGate with UDRs

## Overview

> **Scenario:** Redwood's tiers are isolated, but isolated applications can't work. The security team will open paths between tiers and to the Internet only through FortiGate, so first every spoke must send its traffic there.

In this lab you make FortiGate the next hop for every spoke:

- **Part 1:** one **route table** per spoke, each with a default route (`0.0.0.0/0`) to the Internal Load Balancer at `10.100.2.4`, associated with the spoke's subnet
- **Part 2:** a check of the routes each VM now uses, and tests that show traffic reaching FortiGate and being dropped there, because FortiGate has no route back to the spokes and no policy yet

**Prerequisites:** Lab 2 completed, plus `<FGT-A-MGMT-IP>`, the FortiGate password and the VM password.

![REFERENCE ARCHITECTURE: THREE SPOKE ROUTE TABLES WITH A DEFAULT ROUTE TO THE INTERNAL LOAD BALANCER](images/reference-architecture-lab3.png)
<!-- TODO: verify retake screenshot: diagram shows 4 NICs per FortiGate, the HAMgmt subnet, Protected at 10.100.5.0/24, the old resource names, and a 10.10x.1.0/24 route in every route table (in this workshop only the optional Lab 4, Step 8 adds such a route, to the frontend table only) -->

---

## PART 1: Steer the Spokes to FortiGate

## Step 1: Create the Frontend Route Table

A route table is a list of user-defined routes (UDRs) that you attach to one or more subnets. Azure applies it to every VM in those subnets, in addition to the system routes it creates on its own. Right now the spokes use only system routes, which send Internet traffic towards Azure's Internet edge and know nothing about FortiGate. Without a route table, FortiGate never sees spoke traffic and can't inspect it. You create one route table per spoke, so each tier can later get its own routes.

1. **Start creating the route table:**
   - In the search bar, type `Route tables` and choose **Route tables**.
   - Choose **+ Create**.

   ![CREATE A ROUTE TABLE](images/step1.1.gif)
   <!-- TODO: verify retake screenshot: starts from Redwood-Frontend-RG; this lab starts from the Route tables service page -->

2. **Fill in the Basics tab:**

   | Parameter | Value |
   | --- | --- |
   | **Project details** | |
   | Subscription | Your workshop subscription |
   | Resource group | `redwood-az102-rg-frontend` |
   | **Instance details** | |
   | Region | **Canada Central** |
   | Name | `redwood-az102-rt-frontend` |
   | Propagate gateway routes | **No** |

   ![ROUTE TABLE BASICS](images/step1.2.png)
   <!-- TODO: verify retake screenshot: shows the old names Redwood-Frontend-RG and Redwood-Frontend-RT -->

3. **Create it:**
   - Choose **Review + create**, then **Create**.

**Check:**

- [x] `redwood-az102-rt-frontend` appears in `redwood-az102-rg-frontend`, in **Canada Central**.
- [x] Its **Settings → Routes** and **Settings → Subnets** pages are both empty.

<details>
<summary><b>Why <code>Propagate gateway routes</code> = No?</b></summary>

Gateway route propagation lets a VPN or ExpressRoute gateway add its routes to the subnet. Redwood's spokes have no gateway, and in a design where FortiGate inspects everything, you don't want a gateway to add routes that bypass it. Setting it to **No** keeps the route table under your control.
</details>

---

## Step 2: Add the Default Route to FortiGate

The default route, `0.0.0.0/0`, matches every destination that no more specific route covers. Its next hop is the Internal Load Balancer at `10.100.2.4`, not a FortiGate interface. The ILB always forwards to whichever FortiGate is primary, so the route keeps working after a failover in Lab 5 without any change. A next hop of type **Virtual appliance** tells Azure to hand the packet to that IP address. A typo here sends all of the spoke's traffic to an address that doesn't answer.

1. **Open the routes:**
   - Open `redwood-az102-rt-frontend` and choose **Settings → Routes**.
   - Choose **+ Add**.

2. **Fill in the Add route pane:**

   | Parameter | Value |
   | --- | --- |
   | Route name | `redwood-az102-route-default` |
   | Destination type | **IP Addresses** |
   | Destination IP addresses/CIDR ranges | `0.0.0.0/0` |
   | Next hop type | **Virtual appliance** |
   | Next hop address | `10.100.2.4` |

   - Choose **Add**.

   ![ADD THE DEFAULT ROUTE](images/step2.2.png)
   <!-- TODO: verify retake screenshot: shows the old names Redwood-Frontend-RT and Default-to-FortiGate -->

> [!IMPORTANT]
> Enter exactly `10.100.2.4`, the Internal Load Balancer's frontend IP from Lab 1. Don't use a FortiGate `port2` address: that route would stop working as soon as the other FortiGate became primary.

> [!NOTE]
> The pane reminds you to enable IP forwarding on the virtual appliance. The FortiGate template already enables it on every FortiGate network interface.

**Check:**

- [x] **Settings → Routes** lists `redwood-az102-route-default` with **Address prefix** `0.0.0.0/0`, **Next hop type** **Virtual appliance** and next hop `10.100.2.4`.
- [x] **Settings → Subnets** is still empty: the route doesn't apply to any VM yet.

---

## Step 3: Associate the Route Table with the Frontend Subnet

A route table does nothing until it is associated with a subnet. Association is what applies the routes to every VM in that subnet, including VMs you add later. The change takes effect within seconds, without restarting the VMs. From this moment, the frontend VMs send everything outside their own VNet and the hub to FortiGate, and FortiGate drops it until Lab 4 adds routes back to the spokes and policies.

1. **Open the subnets:**
   - In `redwood-az102-rt-frontend`, choose **Settings → Subnets**.
   - Choose **+ Associate**.

2. **Fill in the Associate subnet pane:**

   | Parameter | Value |
   | --- | --- |
   | Virtual network | `redwood-az102-vnet-frontend (redwood-az102-rg-frontend)` |
   | Subnet | `redwood-az102-subnet-frontend` |

   - Choose **OK**.

   ![ASSOCIATE THE ROUTE TABLE WITH THE FRONTEND SUBNET](images/step3.2.png)
   <!-- TODO: verify retake screenshot: shows the old names Redwood-Frontend-RT, Redwood-Frontend-VNet and the subnet Protected -->

**Check:**

- [x] **Settings → Subnets** lists `redwood-az102-subnet-frontend` with **Address range** `10.101.1.0/24`.
- [x] In `redwood-az102-vnet-frontend`, **Settings → Subnets** shows `redwood-az102-rt-frontend` as the subnet's route table. <!-- TODO: verify the route table column label in the VNet's Subnets list -->

---

## Step 4: Create the Backend and Database Route Tables

The backend and database spokes need the same default route, each in its own route table. You could associate one route table with all three subnets, but separate tables let each tier have its own routes later. Lab 4's optional micro-segmentation step (inspecting traffic inside one VNet), for example, adds a route to the frontend table only. A spoke without a route table still uses Azure's system routes, so its traffic would never reach FortiGate.

1. **Create the two route tables:**
   - Repeat Step 1 twice. Fill in the same values, except:

     | Resource group | Name |
     | --- | --- |
     | `redwood-az102-rg-backend` | `redwood-az102-rt-backend` |
     | `redwood-az102-rg-database` | `redwood-az102-rt-database` |

2. **Add the default route to each:**
   - In each new route table, repeat Step 2 with the same values: `redwood-az102-route-default`, `0.0.0.0/0`, **Virtual appliance**, `10.100.2.4`.

3. **Associate each route table with its subnet:**
   - Repeat Step 3 with these values:

     | Route table | Virtual network | Subnet |
     | --- | --- | --- |
     | `redwood-az102-rt-backend` | `redwood-az102-vnet-backend` | `redwood-az102-subnet-backend` |
     | `redwood-az102-rt-database` | `redwood-az102-vnet-database` | `redwood-az102-subnet-database` |

**Check:**

- [x] The **Route tables** list shows three tables: `redwood-az102-rt-frontend`, `-rt-backend` and `-rt-database`, each with **Associated with** showing one subnet. <!-- TODO: verify the column names in the Route tables list -->
- [x] Each table has one route: `0.0.0.0/0` → `10.100.2.4`.

---

## PART 2: Verify the New Path

Every spoke now points its default route at FortiGate. In this part you confirm which routes the VMs really use, then watch traffic reach FortiGate and stop there.

## Step 5: Check the Effective Routes

Effective routes are the routes Azure actually applies to a network interface: your UDRs combined with the system routes. Checking them proves that the association worked and shows which route wins for each destination. Azure picks the route with the longest matching prefix first, so your `0.0.0.0/0` applies only where no more specific route exists. If the user route is missing here, the VM still sends its traffic around FortiGate.

1. **Check the frontend route table's effective routes:**
   - In `redwood-az102-rt-frontend`, choose **Help → Effective routes**.
   - In **Subnet**, select `redwood-az102-subnet-frontend`. In **Network interface**, select the interface of `redwood-az102-vm-frontend-1`.
   - Confirm that the list includes these routes:

     | Source | State | Address Prefixes | Next Hop Type | Next Hop IP Address | User Defined Route Name |
     | --- | --- | --- | --- | --- | --- |
     | Default | Active | `10.101.0.0/16` | Virtual network | - | - |
     | Default | Active | `10.100.0.0/16` | VNet peering | - | - |
     | Default | **Invalid** | `0.0.0.0/0` | Internet | - | - |
     | User | **Active** | `0.0.0.0/0` | Virtual appliance | `10.100.2.4` | `redwood-az102-route-default` |

   ![EFFECTIVE ROUTES OF THE FRONTEND ROUTE TABLE](images/step5.1.png)
   <!-- TODO: verify retake screenshot: shows the old names Redwood-Frontend-RT, Protected, redwood-frontend-vm-2495 and Default-to-FortiGate -->

2. **Check a backend and a database VM:**
   - Open `redwood-az102-vm-backend` and choose **Networking → Network settings**, then select its network interface.
   - In the network interface, choose **Help → Effective routes**.
   - Repeat for `redwood-az102-vm-database`.

   ![EFFECTIVE ROUTES FROM A VM'S NETWORK INTERFACE](images/step5.2.gif)
   <!-- TODO: verify retake screenshot: shows the old VM and route names -->

**Check:**

- [x] For all three spokes, the **User** route `0.0.0.0/0` → `10.100.2.4` is **Active**.
- [x] The system route `0.0.0.0/0` → **Internet** shows **Invalid**: your UDR replaced it.

<details>
<summary><b>Which route wins? (and why <code>0.0.0.0/0</code> doesn't override everything)</b></summary>

Azure chooses a route in two stages:

1. **Longest prefix match.** The most specific route that contains the destination wins, whatever its source.
2. **Only for equal prefixes:** a user-defined route beats a BGP route, which beats a system route. That is why your `0.0.0.0/0` UDR made the system `0.0.0.0/0` **Invalid**.

So `0.0.0.0/0` catches only what nothing else covers:

| Destination from a frontend VM | Matching routes | Winner | Path |
| --- | --- | --- | --- |
| `10.101.1.5` (same VNet) | `10.101.0.0/16`, `0.0.0.0/0` | `/16` system route | Direct, no FortiGate |
| `10.100.x.x` (hub) | `10.100.0.0/16`, `0.0.0.0/0` | `/16` peering route | Direct over the peering |
| `10.102.1.4` (backend) | `0.0.0.0/0` only | Your UDR | FortiGate |
| `8.8.8.8` (Internet) | `0.0.0.0/0` only | Your UDR | FortiGate |
</details>

---

## Step 6: Test What the Routes Changed

The routes now send spoke traffic to FortiGate, but FortiGate isn't ready for it: it has no route back to the spokes through `port2` and no policy that allows the traffic, and it drops every session that no policy accepts (the implicit deny). So the Internet and the other spokes should **fail** from a spoke VM, this time because FortiGate drops the traffic, not because Azure has no route. Traffic that a more specific system route covers doesn't reach FortiGate, so it keeps working. Seeing both results now makes Lab 4's changes easy to recognize.

1. **Open the serial console of the first frontend VM:**
   - Open `redwood-az102-vm-frontend-1`, choose **Help → Serial console**, and sign in as `azureuser`.

2. **Test the Internet (should fail):**

   ```bash
   dig @1.1.1.1 www.fortinet.com
   ```

   Expected result after about 15 seconds:

   ```text
   ;; communications error to 1.1.1.1#53: timed out
   ;; communications error to 1.1.1.1#53: timed out
   ;; communications error to 1.1.1.1#53: timed out
   ...
   ;; no servers could be reached
   ```

   The query to `1.1.1.1` follows the default route to FortiGate, which drops it: FortiGate has no route back to the spoke yet, and no policy. <!-- TODO: verify with diagnose debug flow (expected: reverse path check fail) -->

3. **Test the other spokes (should fail):**

   ```bash
   ping -c 3 10.102.1.4
   ping -c 3 10.103.1.4
   ```

   Expected result for each:

   ```text
   3 packets transmitted, 0 received, 100% packet loss, time 2049ms
   ```

   Unlike in Lab 2, a route to these addresses now exists. The packets reach FortiGate, and FortiGate drops them (no route back to the spoke yet, and no policy).

4. **Test the other frontend VM (should still succeed):**

   ```bash
   ping -c 3 10.101.1.5
   ```

   Expected result:

   ```text
   3 packets transmitted, 3 received, 0% packet loss, time 2003ms
   ```

   Both frontend VMs are behind FortiGate now, yet they still talk to each other. Before you open the answer below, work out why from the effective routes in Step 5.

5. **Confirm that FortiGate still reaches the spokes:**
   - On FortiGate A (`https://<FGT-A-MGMT-IP>`), open the CLI console and run:

     ```text
     execute ping 10.102.1.4
     ```

   - Expected result: `5 packets transmitted, 5 packets received, 0% packet loss`. The backend VM's replies to the hub match the more specific `10.100.0.0/16` peering route, so they don't loop back through the ILB.

**Check:**

- [x] `dig @1.1.1.1` times out, and the pings to `10.102.1.4` and `10.103.1.4` show **100% packet loss**.
- [x] The ping to `10.101.1.5` from the frontend VM, and the ping to `10.102.1.4` from FortiGate, both succeed.

<details>
<summary><b>Answer: why the two frontend VMs can still talk</b></summary>

The destination `10.101.1.5` matches two routes: the system route `10.101.0.0/16` (Virtual network) and your UDR `0.0.0.0/0`. The longest prefix wins, so the `/16` system route carries the traffic directly between the VMs, and FortiGate never sees it.

To inspect traffic inside a VNet, you need a UDR at least as specific as the system route, for example `10.101.1.0/24` → `10.100.2.4`. You add exactly that route in the optional micro-segmentation step of Lab 4 (Step 8).
</details>

<details>
<summary><b>Why use <code>dig @1.1.1.1</code> and not just <code>dig</code>?</b></summary>

Without `@1.1.1.1`, Ubuntu sends DNS queries to its local resolver (systemd-resolved, at `127.0.0.53`), which forwards them to Azure's DNS service at `168.63.129.16`. Azure delivers traffic to that address from the host, and user-defined routes don't apply to it, so a plain `dig` still works even though FortiGate drops everything else. Querying a public DNS server forces the query onto the default route.
</details>

<details>
<summary><b>Other routing designs</b></summary>

- **Specific routes instead of a default route:** you could add `10.102.0.0/16` and `10.103.0.0/16` → `10.100.2.4`, plus `0.0.0.0/0` for the Internet. This gives finer control, but every new spoke means editing every route table, and a missed route bypasses FortiGate.
- **Intra-VNet routes:** a route for the spoke's own subnet (for example `10.101.1.0/24` → `10.100.2.4`) sends traffic between VMs in the same subnet through FortiGate. It adds inspection at the cost of latency and FortiGate load (Lab 4, Step 8).
- **This workshop's design:** one `0.0.0.0/0` route per spoke. It is one route to manage, it covers any spoke you add later, and it is easy to check in the effective routes.
</details>

---

## Checklist

Before moving to Lab 4, confirm:

- [ ] `redwood-az102-rt-frontend`, `-rt-backend` and `-rt-database` each contain `0.0.0.0/0` → **Virtual appliance** `10.100.2.4`
- [ ] Each route table is associated with its spoke's subnet
- [ ] The effective routes of a VM in each spoke show the **User** route as **Active**
- [ ] From a spoke VM, the Internet and the other spokes fail, and the other frontend VM still replies
- [ ] FortiGate A can still ping all four VMs

## Troubleshooting

| Issue | Solution |
| --- | --- |
| The **User** route doesn't appear in the effective routes | Check that the route table is associated with the right subnet, then choose **Refresh** after 30–60 seconds (Steps 3 and 4). |
| A spoke VM can still reach the Internet or another spoke | The route table isn't associated with its subnet, or the VM has a public IP (Step 3, and Lab 2, Step 3). |
| The **User** route shows a next hop other than `10.100.2.4` | Select the route in **Settings → Routes**, correct the **Next hop address** to `10.100.2.4`, and save the change (Step 2). |
| FortiGate can no longer ping a spoke VM | Check the hub peerings are still **Connected** (Lab 2, Step 7). The `10.100.0.0/16` peering route must appear in the VM's effective routes (Step 5). |
| The route table doesn't appear in the **Associate subnet** list of VNets | The route table and the VNet must be in the same region. Delete the route table and create it again in **Canada Central** (Step 1). |

To see whether spoke traffic reaches FortiGate, run this in the FortiGate A CLI console while you repeat a test from a spoke VM, then press **Ctrl+C**:

```text
diagnose sniffer packet port2 "host 10.101.1.4" 4
```

Packets from `10.101.1.4` on `port2` with no reply mean the route works and FortiGate is dropping the traffic, because it has no route back to the spoke and no policy yet. That is the expected state at the end of this lab.

---

All of Redwood's spoke traffic now reaches FortiGate, and FortiGate drops all of it. In Lab 4 you add the routes back to the spokes and write the policies that let the right traffic through, with inspection and logging.

*Next:* [**Lab 4: Configure Security Policies**](../az-102-lab4/README.md)
