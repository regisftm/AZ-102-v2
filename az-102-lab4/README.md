# AZ-102 Lab 4: Configure Security Policies

## Overview

> **Scenario:** All of Redwood's spoke traffic now reaches FortiGate, and all of it is blocked. The security team has approved the flows the application needs: every tier may reach the Internet, the frontend may talk to the backend, and the backend may talk to the database. Nothing else is allowed, and everything is logged.

In this lab you turn those rules into FortiGate configuration:

- **Part 1:** address objects for the three spokes, and static routes that tell FortiGate how to reach them
- **Part 2:** a **north-south** policy that lets every spoke reach the Internet through source NAT, with tests and logs
- **Part 3:** **east-west** policies between the tiers, an optional micro-segmentation step inside the frontend, a full connectivity test, and the logs that prove it

**Prerequisites:** Lab 3 completed, plus `<FGT-A-MGMT-IP>`, the FortiGate password and the VM password.

![REFERENCE ARCHITECTURE: SPOKE TRAFFIC INSPECTED BY THE FORTIGATE HA CLUSTER](images/reference-architecture-lab4.png)
<!-- TODO: verify retake screenshot: diagram shows 4 NICs per FortiGate, the HAMgmt subnet, Protected at 10.100.5.0/24, the old resource names, and a 10.10x.1.0/24 route in every route table (only the optional Step 8 adds one, to the frontend table only) -->

---

## PART 1: Define the Spokes on FortiGate

## Step 1: Create the Spoke Address Objects

An address object is a named network that FortiGate policies and routes refer to. Defining each spoke once, as `FRONTEND-VNET`, `BACKEND-VNET` and `DATABASE-VNET`, makes the policies readable and means a range change is made in one place. You also allow each object to be used in static routes, which Step 3 needs. Without these objects you would type raw ranges into every policy, and a typo would silently open or close the wrong path.

1. **Sign in to the primary FortiGate:**
   - Go to `https://<FGT-A-MGMT-IP>` and sign in as `fortiuser`.
   - Confirm that the top bar shows **HA: Primary**. <!-- TODO: verify recheck on 7.6.9 (confirmed on 7.6.4) --> If it shows **Secondary**, sign in to `https://<FGT-B-MGMT-IP>` instead.

> [!NOTE]
> Make every change in this lab on the primary unit. FGCP copies it to the secondary, as you tested in Lab 1.

2. **Create the frontend address object:**
   - Go to **Policy & Objects → Addresses** and choose **Create new → Address**. <!-- TODO: verify the Create new menu labels on the Addresses page in FortiOS 7.6.9 -->

     | Parameter | Value |
     | --- | --- |
     | Name | `FRONTEND-VNET` |
     | Type | **Subnet** |
     | IP/Netmask | `10.101.0.0/16` |
     | Interface | `port2` |
     | Routing configuration | Enabled |

   - Choose **OK**.

   ![CREATE AN ADDRESS OBJECT](images/step1.2.gif)
   <!-- TODO: verify retake screenshot: shows the old name Redwood-Frontend-VNet, hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

3. **Create the backend and database address objects:**
   - Repeat sub-step 2 twice. Fill in the same values, except:

     | Name | IP/Netmask |
     | --- | --- |
     | `BACKEND-VNET` | `10.102.0.0/16` |
     | `DATABASE-VNET` | `10.103.0.0/16` |

**Check:**

- [x] **Policy & Objects → Addresses** lists `FRONTEND-VNET`, `BACKEND-VNET` and `DATABASE-VNET`, each with interface `port2`.
- [x] Opening any of the three shows **Routing configuration** enabled.

---

## Step 2: Group the Spokes

An address group is a named set of address objects that a policy can use as one source or destination. The Internet policy in Step 4 applies to every spoke, so it uses one group, `ALL-SPOKES`, instead of three separate entries. When Redwood adds a fourth tier, you add its address object to the group and the Internet policy covers it, without editing the policy. Without the group, each new spoke would need a policy change, and a forgotten one would leave that tier offline.

1. **Create the address group:**
   - In **Policy & Objects → Addresses**, choose **Create new → Address Group**. <!-- TODO: verify the Create new menu labels and the address group form labels in FortiOS 7.6.9 -->

     | Parameter | Value |
     | --- | --- |
     | Name | `ALL-SPOKES` |
     | Type | **Folder** |
     | Members | `FRONTEND-VNET`, `BACKEND-VNET`, `DATABASE-VNET` |

   - Choose **OK**.

   ![CREATE THE ADDRESS GROUP](images/step2.1.gif)
   <!-- TODO: verify retake screenshot: shows the old names Redwood-All-Spokes and Redwood-*-VNet, and FortiOS 7.6.4 -->

**Check:**

- [x] **Policy & Objects → Addresses** lists `ALL-SPOKES`.
- [x] Its members are `FRONTEND-VNET`, `BACKEND-VNET` and `DATABASE-VNET`.

---

## Step 3: Add Static Routes to the Spokes

FortiGate chooses the outgoing interface for every packet from its own routing table. The template added a default route through `port1` and a route to the hub (`10.100.0.0/16`) through `port2`, but nothing for the spokes. Without spoke routes, FortiGate drops traffic that arrives from a spoke on `port2`, because the route back to its source points out of `port1` (a reverse path check failure), and replies could never return through `port2`. <!-- TODO: verify with diagnose debug flow --> Each route's gateway is `10.100.2.1`, the Azure gateway of the internal subnet, which delivers the packets over the peerings.

1. **Create the route to the frontend:**
   - Go to **Network → Static Routes** and choose **Create new**.

     | Parameter | Value |
     | --- | --- |
     | Destination | **Named Address**, then `FRONTEND-VNET` |
     | Gateway Address | **Specify**, `10.100.2.1` |
     | Interface | `port2` |
     | Administrative Distance | `10` |
     | Comments | `Frontend spoke via Azure gateway` |
     | Status | **Enabled** |

   - Choose **OK**.

   ![NEW STATIC ROUTE TO THE FRONTEND SPOKE](images/step3.1.png)
   <!-- TODO: verify retake screenshot: shows the old address name Redwood-Frontend-VNet, hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

2. **Create the routes to the backend and database:**
   - Repeat sub-step 1 twice. Fill in the same values, except:

     | Destination | Comments |
     | --- | --- |
     | **Named Address**, `BACKEND-VNET` | `Backend spoke via Azure gateway` |
     | **Named Address**, `DATABASE-VNET` | `Database spoke via Azure gateway` |

   ![STATIC ROUTES LIST](images/step3.2.png)
   <!-- TODO: verify retake screenshot: shows the old address names and FortiOS 7.6.4 -->

3. **Check the routing table:**
   - Go to **Dashboard → Network** and open the **Static & Dynamic Routing** widget. <!-- TODO: verify the widget name in FortiOS 7.6.9 -->

     ![ROUTING TABLE IN THE GUI](images/step3.3.a.png)
     <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

   - Or open the CLI console and run:

     ```text
     get router info routing-table all
     ```

     Expected result (among the template's routes):

     ```text
     S       10.101.0.0/16 [10/0] via 10.100.2.1, port2, [1/0]
     S       10.102.0.0/16 [10/0] via 10.100.2.1, port2, [1/0]
     S       10.103.0.0/16 [10/0] via 10.100.2.1, port2, [1/0]
     ```

     ![ROUTING TABLE IN THE CLI](images/step3.3.b.png)
     <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-A -->

**Check:**

- [x] **Network → Static Routes** lists the three new routes, all enabled.
- [x] The routing table shows `10.101.0.0/16`, `10.102.0.0/16` and `10.103.0.0/16` via `10.100.2.1` on `port2`.

<details>
<summary><b>Why <code>10.100.2.1</code> and not the Internal Load Balancer?</b></summary>

Traffic crosses the hub in two different ways:

- **Spoke to FortiGate:** the spoke's UDR sends it to the ILB at `10.100.2.4`, which forwards it to the primary FortiGate's `port2`. The ILB is how the spokes always find the primary unit.
- **FortiGate to spoke:** FortiGate sends it to `10.100.2.1`, the first address after the network address, which Azure reserves for the subnet's default gateway. Azure then delivers it over the peering.

Sending FortiGate's own traffic to the ILB would loop it back to FortiGate. This asymmetry is normal for a firewall behind an Azure load balancer.
</details>

---

## PART 2: Allow North-South Traffic

FortiGate now knows where the spokes are. In this part you let them reach the Internet, then prove it with tests and logs.

## Step 4: Create the Internet Access Policy

A firewall policy tells FortiGate which traffic to accept, from which interface to which, and what to do with it. FortiGate checks policies from the top and drops anything no policy accepts (the implicit deny). North-south traffic runs between the spokes and the Internet. Source NAT replaces the VM's private address with FortiGate's `port1` address, so the replies come back to FortiGate. Without this policy, every spoke stays offline, as you saw in Lab 3.

1. **Look at the current policies:**
   - Go to **Policy & Objects → Firewall Policy**.
   - Only the **Implicit Deny** policy exists.

   ![ONLY THE IMPLICIT DENY POLICY](images/step4.1.png)
   <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

2. **Create the policy:**
   - Choose **Create new** and fill in:

     | Parameter | Value |
     | --- | --- |
     | Name | `internet_access` <!-- TODO: verify 7.6.9 form order (this order and the Source & Destination section follow the 7.6.4 screenshot) --> |
     | Schedule | `always` |
     | Action | **ACCEPT** |
     | Type | **Standard** |
     | Incoming interface | `port2` |
     | Outgoing interface | `port1` |
     | **Source & Destination** | |
     | Source | `ALL-SPOKES` |
     | Destination | `all` |
     | Service | `ALL` |

   ![NEW POLICY: INTERFACES AND ADDRESSES](images/step4.2.png)
   <!-- TODO: verify retake screenshot: shows the old names Spokes-to-Internet and Redwood-All-Spokes, and FortiOS 7.6.4 -->

3. **Set NAT and logging:**

   | Parameter | Value |
   | --- | --- |
   | **Firewall/Network Options** | |
   | Inspection mode | **Flow-based** |
   | NAT | Enabled |
   | IP pool configuration | **Use Outgoing Interface Address** |
   | **Logging Options** | |
   | Log allowed traffic | Enabled, **All sessions** |

   - Choose **OK**.

   ![NEW POLICY: NAT AND LOGGING](images/step4.3.png)
   <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

**Check:**

- [x] **Firewall Policy** shows a **port2 → port1** section with `internet_access`, above **Implicit Deny**.
- [x] Its **Source** is `ALL-SPOKES` and its **NAT** column shows NAT enabled. <!-- TODO: verify how the policy list shows NAT in FortiOS 7.6.9 -->

<details>
<summary><b>What happens to a packet from a spoke to the Internet</b></summary>

1. `redwood-az102-vm-frontend-1` (`10.101.1.4`) sends a packet to a public address. Its UDR sends it to the ILB at `10.100.2.4`.
2. The ILB forwards it to the primary FortiGate's `port2`.
3. `internet_access` matches. FortiGate replaces the source `10.101.1.4` with its `port1` address and sends the packet out of `port1`.
4. The External Load Balancer's outbound rule (`Outbound`) translates the `port1` address to the load balancer's public IP, `redwood-az102-fgt-pip`. Internet servers see that address, not FortiGate's.
5. The reply returns to `port1`. FortiGate matches it to the session, restores the destination `10.101.1.4`, and sends it out of `port2` to `10.100.2.1`, using the static route from Step 3.
</details>

---

## Step 5: Test Internet Access from Every Spoke

A policy can look right and still fail, for example because of a missing route or a wrong source address. Testing from a VM in each spoke proves that all three tiers can reach the Internet through FortiGate. You use the serial console for the frontend, and SSH from FortiGate for the other spokes, because the VMs have no public IP. If a spoke fails here, its tier can't download updates or reach external services.

1. **Test from the first frontend VM:**
   - Open the serial console of `redwood-az102-vm-frontend-1` and sign in as `azureuser`.
   - Repeat the query that failed in Lab 3, then fetch a web page:

     ```bash
     dig @1.1.1.1 www.fortinet.com +short
     curl -sI https://www.fortinet.com | head -1
     ```

   - Expected result: `dig` prints one or more IP addresses, and `curl` prints a success status line:

     ```text
     HTTP/1.1 200 OK
     ```

2. **Test from the backend VM:**
   - In the FortiGate A CLI console, connect to the backend VM. Accept the host key if asked, and enter the VM password:

     ```text
     execute ssh azureuser@10.102.1.4
     ```

   - On the backend VM, run:

     ```bash
     curl -sI https://www.microsoft.com | head -1
     exit
     ```

   - Expected result:

     ```text
     HTTP/2 200
     ```

3. **Test from the database VM:**
   - Repeat sub-step 2 with `execute ssh azureuser@10.103.1.4`.

**Check:**

- [x] `curl` returns a `200` status line from all three spokes.
- [x] `dig @1.1.1.1` now answers instead of timing out.

---

## Step 6: Find the Sessions in the Traffic Logs

FortiGate's forward traffic log records every session that passes through it and the policy that allowed it. You enabled **All sessions** logging in Step 4, so each test you just ran is there. Logs are how Redwood proves to auditors that traffic is inspected, and they are your first tool when something doesn't work. If the log is empty, the traffic didn't reach FortiGate, or the policy doesn't log.

1. **Open the forward traffic log:**
   - Go to **Log & Report → Forward Traffic**.
   - Confirm that the log shows sessions from `10.101.1.4`, `10.102.1.4` and `10.103.1.4` to public addresses, with result **Accept**.

   ![FORWARD TRAFFIC LOG](images/step6.1.png)
   <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

2. **Filter on one VM:**
   - In the search bar, choose the **+** icon, select **Source**, and enter `10.101.1.4`. <!-- TODO: verify the filter workflow and labels in FortiOS 7.6.9 -->

3. **Open one session:**
   - Select a session and choose **Details**.
   - Find the policy name, the sent and received bytes, the application, and the source NAT address. <!-- TODO: verify the field names in the log details pane -->

4. **Optional: look for DNS queries:**
   - On `redwood-az102-vm-frontend-1`, run `dig www.fortinet.com`, then filter the log on destination port `53`. The query isn't there.
   - Run `dig @8.8.8.8 www.fortinet.com` and filter again. This query appears, with destination `8.8.8.8` and policy `internet_access`.

**Check:**

- [x] Each test session shows policy `internet_access` and result **Accept**.
- [x] The details of a session show a source NAT address in `10.100.1.0/24`, FortiGate's `port1` subnet.

<details>
<summary><b>Why don't the VMs' normal DNS queries appear in the log?</b></summary>

A plain `dig` sends the query to Ubuntu's local resolver (systemd-resolved, at `127.0.0.53`), which forwards it to Azure's DNS service at `168.63.129.16`. Azure delivers traffic to that address from the host, and user-defined routes don't apply to it, so FortiGate never sees it. A query sent with `@8.8.8.8` goes to a public DNS server, follows the default route, and passes through `internet_access`.
</details>

---

## PART 3: Allow East-West Traffic

The spokes reach the Internet, but they still can't reach each other. In this part you open exactly the paths Redwood's application needs between its tiers.

## Step 7: Create the East-West Policies

East-west traffic runs between the spokes, inside Azure. It enters FortiGate on `port2` and leaves on `port2`, so these policies use the same interface on both sides. You don't enable NAT: the destination VM should see the real source address, which keeps application logs and FortiGate logs meaningful. Redwood allows frontend ↔ backend and backend ↔ database. You create no policy between frontend and database, so the implicit deny blocks that path. Without these policies, the tiers can't reach each other at all, and Redwood's application can't work.

1. **Create the first policy:**
   - In **Policy & Objects → Firewall Policy**, choose **Create new** and fill in:

     | Parameter | Value |
     | --- | --- |
     | Name | `frontend_to_backend` <!-- TODO: verify 7.6.9 form order --> |
     | Schedule | `always` |
     | Action | **ACCEPT** |
     | Incoming interface | `port2` |
     | Outgoing interface | `port2` |
     | Source | `FRONTEND-VNET` |
     | Destination | `BACKEND-VNET` |
     | Service | `ALL` |
     | NAT | Disabled |
     | Log allowed traffic | Enabled, **All sessions** |

   - Choose **OK**.

> [!IMPORTANT]
> Turn **NAT** off on every east-west policy. With NAT on, the backend VM would see FortiGate's `port2` address as the source of every connection, and the logs on the VMs would no longer show which tier connected.

2. **Create the other three policies:**
   - Repeat sub-step 1 three times. Fill in the same values, except:

     | Name | Source | Destination |
     | --- | --- | --- |
     | `backend_to_frontend` | `BACKEND-VNET` | `FRONTEND-VNET` |
     | `backend_to_database` | `BACKEND-VNET` | `DATABASE-VNET` |
     | `database_to_backend` | `DATABASE-VNET` | `BACKEND-VNET` |

> [!TIP]
> To save time, open the context menu of `frontend_to_backend` and choose **Copy**. Open the menu again and choose **Paste → Below**. Edit the copy's name, source and destination. <!-- TODO: verify the copy and paste menu labels in FortiOS 7.6.9 -->

3. **Review the policy list:**

   ![FIREWALL POLICIES](images/step7.3.png)
   <!-- TODO: verify retake screenshot: shows the old policy and address names (Spokes-to-Internet, Frontend-to-Backend, Redwood-*-VNet) and FortiOS 7.6.4 -->

**Check:**

- [x] The **port2 → port2** section lists `frontend_to_backend`, `backend_to_frontend`, `backend_to_database` and `database_to_backend`, all with NAT disabled.
- [x] No policy has `FRONTEND-VNET` and `DATABASE-VNET` as source and destination.

<details>
<summary><b>Why four policies and not one?</b></summary>

One policy with `ALL-SPOKES` as both source and destination would replace all four. It is simpler to manage, but it allows every spoke to reach every other spoke, including frontend ↔ database, and every flow in the logs shows the same policy ID. Separate policies keep each approved path visible and let you remove one path without touching the others. In production, choose separate policies when you need control per path, and a consolidated policy only when the spokes fully trust each other.
</details>

---

## Step 8: Inspect Traffic Inside the Frontend VNet (Optional)

Micro-segmentation means inspecting traffic between VMs in the same network, not only between networks. In Lab 3 you saw that the two frontend VMs talk directly, because the `10.101.0.0/16` system route is more specific than your default route. A UDR for the frontend subnet itself, `10.101.1.0/24`, is more specific still, so it sends that traffic to FortiGate. This step is optional: no later step depends on it. If you skip it, go to Step 9.

1. **Create the intra-VNet policy first:**
   - On FortiGate, create a policy with the same values as in Step 7, except:

     | Name | Source | Destination |
     | --- | --- | --- |
     | `frontend_intra_vnet` | `FRONTEND-VNET` | `FRONTEND-VNET` |

> [!IMPORTANT]
> Create the policy before the route. Once the route exists, traffic between the frontend VMs goes through FortiGate, and without this policy FortiGate drops it.

2. **Add the intra-VNet route in Azure:**
   - In the portal, open `redwood-az102-rt-frontend` and choose **Settings → Routes → + Add**.

     | Parameter | Value |
     | --- | --- |
     | Route name | `redwood-az102-route-frontend-intra` |
     | Destination type | **IP Addresses** |
     | Destination IP addresses/CIDR ranges | `10.101.1.0/24` |
     | Next hop type | **Virtual appliance** |
     | Next hop address | `10.100.2.4` |

   - Choose **Add**.

   ![ADD THE INTRA-VNET ROUTE](images/step8.2.png)
   <!-- TODO: verify retake screenshot: shows the old names Redwood-Frontend-RT, Frontend-to-Frontend and Default-to-FortiGate -->

3. **Test it:**
   - From the serial console of `redwood-az102-vm-frontend-1`, run:

     ```bash
     ping -c 3 10.101.1.5
     ```

   Expected result: the replies now show `ttl=63` instead of `ttl=64`. FortiGate decremented the TTL, so the traffic passed through it.

**Check:**

- [x] `redwood-az102-rt-frontend` has two routes: `0.0.0.0/0` and `10.101.1.0/24`, both to `10.100.2.4`.
- [x] **Log & Report → Forward Traffic** shows sessions from `10.101.1.4` to `10.101.1.5` with policy `frontend_intra_vnet`.

<details>
<summary><b>When to use micro-segmentation</b></summary>

- **Use it** when compliance requires every flow to be inspected, when VMs in the same tier shouldn't trust each other, or when a zero-trust design is mandated.
- **Skip it** when VMs in a tier fully trust each other, when latency matters (every packet takes an extra hop), or when you want to keep FortiGate load and troubleshooting simple.
</details>

---

## Step 9: Test the Connectivity Matrix

A connectivity matrix tests every path between the VMs and compares the result with the intended policy. It proves two things: the allowed paths work, and the forbidden ones don't. Four tests should **fail**: frontend → database and database → frontend, in both frontend VMs. That is Redwood's rule, enforced by the implicit deny. An unexpected success means a policy is too broad. An unexpected failure means a policy, a route or a peering setting is missing.

1. **Test from the frontend VMs:**
   - From the serial console of `redwood-az102-vm-frontend-1`, ping the addresses in the table.
   - For `redwood-az102-vm-frontend-2`, connect from the FortiGate CLI with `execute ssh azureuser@10.101.1.5` and repeat.

2. **Test from the backend and database VMs:**
   - From the FortiGate CLI, connect with `execute ssh azureuser@10.102.1.4`, run the backend tests, and `exit`. Repeat with `10.103.1.4`.

   | From | To | Command | Expected |
   | --- | --- | --- | --- |
   | Frontend 1 or 2 | Backend | `ping -c 3 10.102.1.4` | Succeeds, `ttl=63` |
   | Frontend 1 or 2 | Database | `ping -c 3 10.103.1.4` | **Fails** (no policy) |
   | Frontend 1 | Frontend 2 | `ping -c 3 10.101.1.5` | Succeeds: `ttl=64` without Step 8, `ttl=63` with it |
   | Backend | Frontend 1 and 2 | `ping -c 3 10.101.1.4`, `ping -c 3 10.101.1.5` | Succeeds, `ttl=63` |
   | Backend | Database | `ping -c 3 10.103.1.4` | Succeeds, `ttl=63` |
   | Database | Backend | `ping -c 3 10.102.1.4` | Succeeds, `ttl=63` |
   | Database | Frontend 1 and 2 | `ping -c 3 10.101.1.4`, `ping -c 3 10.101.1.5` | **Fails** (no policy) |

   A successful test looks like this:

   ```text
   PING 10.102.1.4 (10.102.1.4) 56(84) bytes of data.
   64 bytes from 10.102.1.4: icmp_seq=1 ttl=63 time=3.2 ms
   64 bytes from 10.102.1.4: icmp_seq=2 ttl=63 time=2.8 ms
   64 bytes from 10.102.1.4: icmp_seq=3 ttl=63 time=3.0 ms

   --- 10.102.1.4 ping statistics ---
   3 packets transmitted, 3 received, 0% packet loss
   ```

   A failed test shows `3 packets transmitted, 0 received, 100% packet loss`.

**Check:**

- [x] Every path between frontend and backend, and between backend and database, succeeds with `ttl=63`.
- [x] Every path between frontend and database fails.

---

## Step 10: Check East-West Traffic in the Logs

The tests show that the right paths work. The logs show why: which policy accepted each session, on which interfaces, and with which addresses. For east-west traffic you expect `port2` on both sides and the VM's real source address, with no NAT. If the source in the log is a FortiGate address, NAT is on in an east-west policy, and the destination VMs can't tell the tiers apart.

1. **Filter the forward traffic log:**
   - Go to **Log & Report → Forward Traffic**.
   - Add a **Source** filter `10.101.1.4` and a **Destination** filter `10.102.1.4`.

   ![EAST-WEST SESSION IN THE FORWARD TRAFFIC LOG](images/step10.1.png)
   <!-- TODO: verify retake screenshot: shows the old policy name Frontend-to-Backend, hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

2. **Open one session:**
   - Select the session and choose **Details**.
   - Confirm the policy, the interfaces and the source address.

**Check:**

- [x] The session shows policy `frontend_to_backend`, application **PING** and result **Accept**.
- [x] The source interface and destination interface are both `port2`, and the source address is `10.101.1.4`, with no source NAT.

---

## Checklist

Before moving to Lab 5, confirm:

- [ ] `FRONTEND-VNET`, `BACKEND-VNET`, `DATABASE-VNET` and `ALL-SPOKES` exist on FortiGate
- [ ] FortiGate has static routes to `10.101.0.0/16`, `10.102.0.0/16` and `10.103.0.0/16` via `10.100.2.1` on `port2`
- [ ] `internet_access` (`port2` → `port1`, NAT enabled) lets all three spokes reach the Internet
- [ ] Four east-west policies (`port2` → `port2`, NAT disabled) allow frontend ↔ backend and backend ↔ database, and frontend ↔ database fails
- [ ] **Log & Report → Forward Traffic** shows both north-south and east-west sessions

## Troubleshooting

| Issue | Solution |
| --- | --- |
| A spoke VM still can't reach the Internet | Check that `internet_access` is enabled, uses `ALL-SPOKES` as source, and has NAT on (Step 4). Check the static routes (Step 3) and the spoke's route table (Lab 3, Step 2). |
| `Named Address` doesn't list an address object | Enable **Routing configuration** on the address object (Step 1). |
| Internet works, but no spoke can reach another | Check that the spoke-side **receive forwarded traffic** option ("Allow '<spoke VNet>' to receive forwarded traffic from 'redwood-az102-vnet-hub'") is selected on each peering (Lab 2, Step 6). Check the east-west policies use `port2` → `port2` (Step 7). |
| Frontend → database succeeds | A policy is too broad, for example `ALL-SPOKES` as both source and destination. Remove it (Step 7). |
| East-west logs show a FortiGate address as the source | NAT is enabled in that east-west policy. Edit the policy and turn NAT off (Step 7). |
| The two frontend VMs can't reach each other after Step 8 | The `frontend_intra_vnet` policy is missing or wrong. Create it, or delete the `10.101.1.0/24` route (Step 8). |
| `execute ssh` to a spoke VM times out | Check the spoke's peering is **Connected** and the VM is **Running** (Lab 2, Steps 6–8). |

To see how FortiGate handles a flow, run these commands in the CLI console, then repeat the test from the VM:

```text
diagnose debug reset
diagnose debug flow filter addr 10.101.1.4
diagnose debug enable
diagnose debug flow trace start 10
```

The output shows the route FortiGate chose and the policy that matched. `Denied by forward policy check` means no policy allows the flow (Steps 4 and 7). `reverse path check fail` means FortiGate has no route back to the source through the incoming interface (Step 3). <!-- TODO: verify these messages with diagnose debug flow on 7.6.9 --> When you're done, stop the trace:

```text
diagnose debug disable
diagnose debug reset
```

---

Redwood's tiers now reach the Internet and each other only along the approved paths, and FortiGate logs every session. In Lab 5 you watch that traffic in FortiView, then fail over the cluster to prove it survives the loss of a FortiGate.

*Next:* [**Lab 5: Monitor Traffic and Test HA Failover**](../az-102-lab5/README.md)
