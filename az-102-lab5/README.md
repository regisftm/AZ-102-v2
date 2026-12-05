# AZ-102 Lab 5: Monitor Traffic and Test HA Failover

## Overview

> **Scenario:** Redwood's application runs behind FortiGate, with every approved flow allowed and logged. Before the security team signs off, it wants two things: a clear view of who talks to whom, and proof that losing the primary FortiGate doesn't stop the business.

In this lab you check the finished environment:

- **Part 1:** **FortiView** dashboards that show the traffic from Lab 4 by source, destination and policy
- **Part 2:** an **HA failover test**: you stop FortiGate A while traffic flows, watch FortiGate B take over, and bring FortiGate A back

You then delete everything in [Clean-Up](#clean-up).

**Prerequisites:** Lab 4 completed, plus `<FGT-A-MGMT-IP>`, `<FGT-B-MGMT-IP>`, the FortiGate password and the VM password.

![REFERENCE ARCHITECTURE: FINAL HUB-AND-SPOKE ENVIRONMENT WITH FORTIGATE HA](images/reference-architecture-final.png)
<!-- TODO: verify retake screenshot: diagram shows 4 NICs per FortiGate, the HAMgmt subnet, and the old resource names (Redwood-Hub-RG, RW-Frontend-VNet, ...) -->

---

## PART 1: See the Traffic in FortiView

## Step 1: Explore Traffic by Source

FortiView is FortiGate's set of real-time traffic dashboards, built from its session data and logs. Where the forward traffic log lists sessions one by one, FortiView ranks them: the busiest sources, destinations and policies at a glance. Redwood's team will use it to spot unusual traffic and to show auditors that every tier's traffic passes through FortiGate. If FortiView shows no spoke addresses, traffic is bypassing FortiGate or not being logged.

1. **Generate fresh traffic from every VM:**
   - From the serial console of `redwood-az102-vm-frontend-1`, run:

     ```bash
     curl -sI https://www.fortinet.com | head -1
     ping -c 3 10.102.1.4
     ```

   - Sign in to the primary FortiGate at `https://<FGT-A-MGMT-IP>` and open the CLI console.
   - Connect to each other VM in turn with `execute ssh azureuser@10.101.1.5`, then `10.102.1.4`, then `10.103.1.4`. On each one, run the same `curl` command, then `exit`.

2. **Open FortiView Sources:**
   - Go to **Dashboard → FortiView Sources**.
   - Set the time range (top right) to **1 hour**.

   ![FORTIVIEW SOURCES](images/step1.2.png)
   <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

3. **Drill down into one source:**
   - Select `10.101.1.4` and choose **Drill down**.
   - Choose the **Destination** tab. It lists every address this VM reached: Internet addresses, `10.102.1.4`, and `10.101.1.5` if you did Lab 4, Step 8.

   ![SOURCE DRILL-DOWN: DESTINATIONS](images/step1.3.png)
   <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

4. **Open the sessions behind the numbers:**
   - Choose **View session logs**.

   ![SESSION LOGS FOR ONE SOURCE](images/step1.4.png)
   <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

**Check:**

- [x] **FortiView Sources** lists all four VMs: `10.101.1.4`, `10.101.1.5`, `10.102.1.4` and `10.103.1.4`.
- [x] The drill-down for `10.101.1.4` shows `10.102.1.4` with application **PING**.

---

## Step 2: Explore Traffic by Destination and Policy

The same data, seen from the other side, answers different questions. **FortiView Destinations** shows where Redwood's traffic goes, which helps you spot an unexpected external service. **FortiView Policies** shows how much traffic each policy carries, so you can tell whether a policy is still used before you change or remove it. A policy with no traffic may be unnecessary, or a broader policy above it may catch its traffic first. Without these views, you would read thousands of log lines to find an unexpected service or an unused policy.

1. **Open FortiView Destinations:**
   - Go to **Dashboard → FortiView Destinations**.
   - Find the public addresses from your `curl` and `dig` tests, and the spoke addresses from the east-west tests.

   ![FORTIVIEW DESTINATIONS](images/step2.1.png)
   <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-A and FortiOS 7.6.4 -->

2. **Open FortiView Policies:**
   - Go to **Dashboard → FortiView Policies**.
   - Compare the bytes and sessions of `internet_access` with those of the east-west policies.

   ![FORTIVIEW POLICIES](images/step2.2.png)
   <!-- TODO: verify retake screenshot: shows the old policy names Spokes-to-Internet, Frontend-to-Backend, Frontend-Intra-VNet, and FortiOS 7.6.4 -->

**Check:**

- [x] **FortiView Policies** lists `internet_access` with **port2** → **port1**, and the east-west policies with **port2** → **port2**. <!-- TODO: verify that FortiView Policies shows the source and destination interfaces in FortiOS 7.6.9 -->
- [x] `internet_access` carries the most bytes.

---

## PART 2: Test HA Failover

Redwood can now see its traffic. In this part you prove the other half of the security team's rule: that traffic survives the loss of a FortiGate.

## Step 3: Check the Cluster Before the Test

A failover test is only meaningful if the cluster is healthy before you start. Both units must be synchronized, so that FortiGate B has the same policies and routes as FortiGate A, and you must know which unit is primary, so you stop the right one. If FortiGate B were out of sync, it would take over without Lab 4's policies, and every spoke would lose access.

1. **Open the HA page on FortiGate A:**
   - Go to **System → HA**.

   ![HA STATUS BEFORE THE TEST](images/step3.1.png)
   <!-- TODO: verify retake screenshot: shows hostnames Redwood-Hub-FGT-A/B, four ports on the faceplate, and FortiOS 7.6.4 -->

2. **Check the cluster state in the CLI:**
   - Open the CLI console and run:

     ```text
     get system ha status
     ```

   - The output lists both units with their serial numbers and shows that FortiGate A is primary.

**Check:**

- [x] **System → HA** shows `redwood-az102-fgt-a` as **Primary** (priority `255`) and `redwood-az102-fgt-b` as **Secondary** (priority `1`).
- [x] Both units show **Synchronized**.

---

## Step 4: Start Continuous Traffic from the Frontend

To measure a failover, you need traffic flowing through the cluster while it happens. `hping3` sends one TCP connection request (SYN) per second to a web server and prints each reply with a sequence number. When the primary disappears, replies stop. When FortiGate B takes over, they resume, and the gap in sequence numbers shows how many seconds the outage lasted. Without continuous traffic, you could only tell that the cluster recovered, not how fast.

1. **Install hping3 on the first frontend VM:**
   - From the serial console of `redwood-az102-vm-frontend-1`, run:

     ```bash
     sudo apt update
     sudo apt-get install -y hping3
     ```

   - The download passes through `internet_access`, which is itself a test of the Lab 4 policy.

2. **Start the traffic:**

   ```bash
   sudo hping3 -S -p 443 www.google.com
   ```

   Expected result: one line per second, with `flags=SA` (the server accepted the connection request) and an increasing `seq`:

   ```text
   len=46 ip=142.250.137.99 ttl=116 DF id=0 sport=443 flags=SA seq=0 win=65535 rtt=21.5 ms
   len=46 ip=142.250.137.99 ttl=115 DF id=0 sport=443 flags=SA seq=1 win=65535 rtt=19.4 ms
   ```

   - Leave it running, and keep the serial console visible.

**Check:**

- [x] `hping3` prints a new reply line every second.
- [x] Each line shows `flags=SA`, and the `seq` numbers increase without gaps.

---

## Step 5: Stop FortiGate A

Stopping the primary VM is the most direct way to simulate a failure: its heartbeats stop, FortiGate B becomes primary, and the load balancers' health probes move traffic to it. Because the probe runs every 5 seconds and needs 2 failures, the load balancers take several seconds to react, and `hping3` shows a short gap. Each `hping3` probe is a new session, so the gap shows how long new traffic waits. Session pickup helps only sessions that FortiGate doesn't source-NAT, such as east-west traffic. Internet sessions that were open through FortiGate A must start again. <!-- TODO: verify by testing failover -->

1. **Stop the FortiGate A VM:**
   - In the portal, open `redwood-az102-rg-hub` and select `redwood-az102-fgt-a`.
   - Choose **Stop**, then confirm with **Yes**. <!-- TODO: verify the Stop confirmation dialog -->

   ![STOP FORTIGATE A](images/step5.1.gif)
   <!-- TODO: verify retake screenshot: shows the old names Redwood-Hub-RG and Redwood-Hub-FGT-A -->

2. **Watch the hping3 output:**
   - In the serial console, watch for a gap in the `seq` numbers:

     ```text
     len=46 ip=142.250.137.99 ttl=116 DF id=0 sport=443 flags=SA seq=167 win=65535 rtt=20.4 ms
     len=46 ip=142.250.137.99 ttl=114 DF id=0 sport=443 flags=SA seq=168 win=65535 rtt=20.2 ms
     len=46 ip=142.250.137.99 ttl=115 DF id=0 sport=443 flags=SA seq=181 win=65535 rtt=23.5 ms
     len=46 ip=142.250.137.99 ttl=116 DF id=0 sport=443 flags=SA seq=182 win=65535 rtt=19.2 ms
     ```

   - In this example, replies `169` to `180` are missing: the outage lasted about 12 seconds. Your numbers will differ. <!-- TODO: verify failover time on Standard_D2ls_v7 (source expected 15 seconds or less) -->

**Check:**

- [x] The `hping3` output stops for a short time, then resumes with a gap in the `seq` numbers.
- [x] `redwood-az102-fgt-a` shows **Status: Stopped (deallocated)**. <!-- TODO: verify the status text after Stop -->

---

## Step 6: Confirm That FortiGate B Took Over

Traffic resuming suggests that FortiGate B took over, but you confirm it from three places: FortiGate B's own HA status, the load balancers' view of their backends, and the traffic that FortiGate B now logs. Each confirms a different part of the design. If FortiGate B shows as primary but the load balancers still send traffic to FortiGate A, the health probe isn't working, and a real failure would cause a long outage.

1. **Check FortiGate B:**
   - Go to `https://<FGT-B-MGMT-IP>` and sign in.
   - Go to **System → HA**.

   ![FORTIGATE B IS PRIMARY](images/step6.1.png)
   <!-- TODO: verify retake screenshot: shows hostname Redwood-Hub-FGT-B, four ports on the faceplate, and FortiOS 7.6.4 -->

2. **Check the Internal Load Balancer:**
   - In the portal, open `redwood-az102-internalloadbalancer` and choose **Monitoring → Insights**.
   - Select each FortiGate in the diagram to see its health status. Repeat for `redwood-az102-externalloadbalancer`.

   ![INTERNAL LOAD BALANCER AFTER FAILOVER](images/step6.2.png)
   <!-- TODO: verify retake screenshot: shows the old names Redwood-Hub-internalloadbalancer and Redwood-Hub-FGT-A/B -->

> [!NOTE]
> The portal can take several minutes, sometimes up to 10, to update the health status in **Insights**. The probe itself reacts in seconds, as the `hping3` output showed.

3. **Check the traffic on FortiGate B:**
   - On FortiGate B, go to **Log & Report → Forward Traffic**. The `hping3` sessions from `10.101.1.4` appear with policy `internet_access`.

4. **Stop the traffic:**
   - In the serial console, press **Ctrl+C**. `hping3` prints a summary:

     ```text
     --- www.google.com hping statistic ---
     300 packets tramitted, 288 packets received, 4% packet loss
     ```

   - `tramitted` is hping3's own spelling. Your counts will differ: the number of lost packets is roughly the outage in seconds.

**Check:**

- [x] FortiGate B's top bar shows **HA: Primary** <!-- TODO: verify recheck on 7.6.9 (confirmed on 7.6.4) -->, and **System → HA** lists only `redwood-az102-fgt-b`, as **Primary**.
- [x] In both load balancers, `redwood-az102-fgt-b` shows as healthy, and `redwood-az102-fgt-a` as unknown or unhealthy.
- [x] FortiGate B's forward traffic log shows new sessions from `10.101.1.4`.

---

## Step 7: Restore FortiGate A

A cluster with one unit has no protection against a second failure, so you start FortiGate A again. When it boots, it rejoins the cluster, receives the current configuration from FortiGate B, and becomes the secondary. It doesn't take the primary role back, because override is disabled. That avoids a second, unnecessary failover when a repaired unit returns. Either unit can be primary; what matters is that both are synchronized.

1. **Start the FortiGate A VM:**
   - In `redwood-az102-rg-hub`, select `redwood-az102-fgt-a` and choose **Start**.
   - Wait 3–5 minutes for FortiOS to boot and rejoin the cluster.

2. **Check the cluster on FortiGate B:**
   - On FortiGate B, go to **System → HA** and choose **Refresh**.

   ![FORTIGATE A BACK AS SECONDARY](images/step7.2.png)
   <!-- TODO: verify retake screenshot: shows hostnames Redwood-Hub-FGT-A/B, four ports on the faceplate, and FortiOS 7.6.4 -->

**Check:**

- [x] **System → HA** shows `redwood-az102-fgt-b` as **Primary** and `redwood-az102-fgt-a` as **Secondary**, both **Synchronized**.
- [x] After a few minutes, both load balancers show `redwood-az102-fgt-b` as healthy and `redwood-az102-fgt-a` as unhealthy, the same pattern as in Lab 1 with the roles swapped.

<details>
<summary><b>Production note: making FortiGate A primary again</b></summary>

Leaving FortiGate B as primary is a valid end state. If your operations team prefers FortiGate A as primary, plan a manual failback in a maintenance window, because it interrupts Internet sessions in the same way as a failure. On the current primary, this command forces it to give up the primary role:

```text
execute ha failover set 1
```

Run `execute ha failover unset 1` on the same unit afterwards, so it can become primary again in a later failover. The unset can itself trigger another failover, so run it in the same maintenance window. Check the flag with `execute ha failover status`. <!-- TODO: verify the execute ha failover set/unset/status commands on FortiOS 7.6.9 -->
</details>

<details>
<summary><b>What happens in a failover, step by step</b></summary>

1. FortiGate B stops receiving heartbeats from FortiGate A on `port3` and becomes primary.
2. FortiGate B starts answering the load balancers' TCP 8008 health probe.
3. After 2 failed probes, 5 seconds apart, each load balancer marks FortiGate A unhealthy and sends new traffic to FortiGate B.
4. New sessions wait until the load balancers switch, then flow through FortiGate B.
5. Existing sessions depend on NAT. Session pickup gives FortiGate B the session table, so sessions without source NAT, such as east-west traffic between spokes, can continue. Internet sessions were source-NATed to FortiGate A's `port1` address, which FortiGate B doesn't have, so applications must open them again. <!-- TODO: verify by testing failover -->

The route tables never change: every spoke still sends its traffic to `10.100.2.4`, and the ILB decides which FortiGate receives it.
</details>

---

## Troubleshooting

| Issue | Solution |
| --- | --- |
| FortiView shows no data, or no spoke addresses | Set the time range to **1 hour**, generate traffic from every VM, and refresh (Step 1). Check that each policy logs all sessions: in the CLI, `show firewall policy <id>` must include `set logtraffic all` (Lab 4, Steps 4 and 7). |
| `sudo apt update` fails on the frontend VM | The VM can't reach the Internet. Check `internet_access` and the static routes (Lab 4, Steps 3 and 4). |
| `hping3` never resumes after FortiGate A stops | On FortiGate B, check **System → HA** shows it as **Primary**. Check that `port1` and `port2` on FortiGate B allow **Probe Response** (Lab 1, Step 7). If FortiGate B lacks Lab 4's policies, the cluster wasn't synchronized before the test (Step 3). |
| **Insights** still shows FortiGate A as healthy after the failover | Wait up to 10 minutes and refresh. The probe status in the portal updates more slowly than the probe itself (Step 6). |
| FortiGate A doesn't rejoin the cluster | Check that `redwood-az102-fgt-a` shows **Running**, wait 5 minutes, and choose **Refresh** on FortiGate B's **System → HA** page (Step 7). |
| The outage is much longer than about 15 seconds | Check the health probe `lbprobe` on both load balancers: **TCP 8008**, interval 5 seconds (Lab 1, Step 5). <!-- TODO: verify expected failover time on Standard_D2ls_v7 --> |

On either FortiGate, run this command to see the cluster state, the role of each unit and whether their configurations match:

```text
get system ha status
```

---

## Clean-Up

Most of the workshop's resources bill by the hour even when idle: the six VMs, their managed disks, the two Standard load balancers and the three Standard public IPs. Stopping the VMs isn't enough. A VM that is **Stopped** but still allocated keeps billing compute, and disks, load balancers and public IPs bill for as long as they exist. Delete every resource group, spokes first, then the hub. Deleting a resource group deletes everything in it, including the peerings, route tables, network security groups and the serial-console storage account.

1. **Delete the frontend resource group:**
   - Go to **Resource groups** and select `redwood-az102-rg-frontend`.
   - Choose **Delete resource group**.
   - In the confirmation pane, enter `redwood-az102-rg-frontend` and choose **Delete**. <!-- TODO: verify the confirmation pane labels (and whether it offers a force-delete option for VMs) -->

2. **Delete the backend and database resource groups:**
   - Repeat sub-step 1 for `redwood-az102-rg-backend` and `redwood-az102-rg-database`. You can delete all three spoke groups at the same time.
   - Wait until the portal reports that each deletion is complete. This takes several minutes.

3. **Delete the hub resource group:**
   - Repeat sub-step 1 for `redwood-az102-rg-hub`. This deletes both FortiGates, both load balancers, the three public IPs and the hub VNet.
   - You delete the hub last because the spokes' peerings and routes point into it. <!-- TODO: verify whether an existing peering blocks deleting a VNet (deleting the spokes first is the safe order either way) -->

4. **Confirm nothing is left:**
   - Go to **Resource groups** and enter `redwood-az102` in the filter box.
   - Confirm that no resource groups are listed.
   - Deleted resource groups can take several minutes to disappear from the list. Choose **Refresh** until the list is empty.

> [!NOTE]
> Azure enables Network Watcher automatically when you create a VNet, in a resource group named `NetworkWatcherRG`. It isn't part of the workshop's naming, so the filter doesn't show it. Network Watcher adds no charge on its own, so you can leave it or delete it.

5. **Optional, FortiFlex:**
   - Tell your instructor that you've finished, so the two FortiFlex tokens can be stopped. FortiFlex points are billed by Fortinet, not Azure. <!-- TODO: verify whether FortiFlex stops consuming points automatically when the FortiGate VM is deleted -->

---

## Workshop Complete

Redwood now has a security hub that inspects every flow between its tiers and to the Internet, and keeps working when one FortiGate fails:

| Lab | What you built | Why it matters |
| --- | --- | --- |
| 1 | A hub VNet with an Active-Passive FortiGate cluster behind an External and an Internal Load Balancer | No single firewall is a point of failure |
| 2 | Three spoke VNets with test VMs, peered to the hub | Each tier is isolated in its own network |
| 3 | Route tables that send every spoke's traffic to the ILB at `10.100.2.4` | No tier can bypass FortiGate |
| 4 | Address objects, static routes, and north-south and east-west policies with logging | Only the approved flows pass, and every one is logged |
| 5 | FortiView visibility and a tested failover | Proof for the security team that traffic is inspected, and that it keeps flowing after a short interruption when a FortiGate fails |

**Where to go next:**

- **AZ-103:** FortiGate HA in Active-Active mode, with FortiAnalyzer and FortiManager on Azure
- **Security profiles:** add IPS, web filtering and application control to `internet_access` to inspect content, not just connections
- **FortiGate Administrator** training (formerly NSE 4) for a deeper look at FortiOS <!-- TODO: verify the current name of Fortinet's FortiGate administrator course -->

**Congratulations!**
