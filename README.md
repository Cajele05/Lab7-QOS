# WAN QoS Lab: DiffServ with HTB Shaping on Containerlab

## Overview

This lab demonstrates enterprise Differentiated Services (DiffServ) QoS architecture
using Containerlab. A bandwidth-constrained 12 Mbps WAN circuit connects two branch
LANs to a data center. The Branch WAN Edge Router performs:

- **Ingress DSCP marking** via iptables (mangle table)
- **Egress HTB traffic shaping** with fq_codel leaf queues via Linux Traffic Control (tc)

## Network Topology

voice-host (10.10.0.10) ──┐ ├── wan-edge ──── 12 Mbps WAN ──── wan-core ──── dc-server (10.99.0.100) app-host (10.20.0.10) ────┘ (198.51.100.2) (198.51.100.1)


### IP Addressing

| Node       | Interface | IP Address     | Role                    |
|------------|-----------|----------------|-------------------------|
| voice-host | eth1      | 10.10.0.10/24  | Branch LAN host         |
| app-host   | eth1      | 10.20.0.10/24  | Branch LAN host         |
| wan-edge   | eth1      | 10.10.0.1/24   | Branch gateway          |
| wan-edge   | eth2      | 10.20.0.1/24   | Branch gateway          |
| wan-edge   | eth3      | 198.51.100.2/24| WAN-facing interface    |
| wan-core   | eth1      | 198.51.100.1/24| Carrier WAN interface   |
| wan-core   | eth2      | 10.99.0.1/24   | Data center gateway     |
| dc-server  | eth1      | 10.99.0.100/24 | Data center server      |

## QoS Service Tiers

| Tier   | DSCP | ToS Hex (DSCP<<2) | Protocol/Port | HTB Class | Rate  | Ceil   | Prio |
|--------|------|-------------------|---------------|-----------|-------|--------|------|
| EF     | 46   | 0xb8              | UDP :5060     | 1:10      | 3mbit | 5mbit  | 1    |
| AF41   | 34   | 0x88              | TCP :8443     | 1:20      | 4mbit | 12mbit | 2    |
| AF21   | 18   | 0x48              | TCP :8080     | 1:30      | 2mbit | 12mbit | 3    |
| BE/CS0 | 0    | 0x00              | TCP :5201     | 1:40      | 1mbit | 12mbit | 4    |

**Note:** DSCP AF21 = DSCP value 18. ToS byte = DSCP × 4.

## Prerequisites

1. Containerlab installed
2. Load required kernel modules:

```bash
sudo modprobe sch_htb sch_fq_codel cls_u32 xt_DSCP
Verify modules:
bash

Copy
lsmod | grep -E "sch_htb|sch_fq_codel|cls_u32|xt_DSCP"
Deployment
bash

Copy
sudo containerlab deploy -t lab.clab.yml --reconfigure
Validation Tests
Test 1: DiffServ Marking & HTB Class Verification
bash

Copy
docker exec -it clab-wan-qos-lab-wan-edge sh -c "iptables -t mangle -L PREROUTING -v -n && tc class show dev eth3 && tc filter show dev eth3"
Expected: DSCP set 0x2e (EF), 0x22 (AF41), 0x12 (AF21), 0x00 (BE) rules. HTB classes 1:10–1:40 under parent 1:1 (rate 12Mbit). u32 filters matching 0xb8/0xfc, 0x88/0xfc, 0x48/0xfc, 0x00/0xfc.

Test 2: Uncongested Bandwidth Borrowing
bash

Copy
docker exec -it clab-wan-qos-lab-app-host iperf3 -c 10.99.0.100 -p 5201 -t 8
Expected: Throughput ~11.0–11.8 Mbits/sec (BE borrows up to 12 Mbps ceiling).

Test 3: Multi-Class Congestion Arbitration
bash

Copy
docker exec -d clab-wan-qos-lab-app-host sh -c "iperf3 -c 10.99.0.100 -p 5201 -t 14 > /tmp/bulk.log" && \
sleep 2 && \
docker exec -d clab-wan-qos-lab-app-host sh -c "iperf3 -c 10.99.0.100 -p 8443 -t 12 > /tmp/erp.log" && \
sleep 2 && \
docker exec -it clab-wan-qos-lab-voice-host iperf3 -c 10.99.0.100 -p 5060 -u -b 2.5M -t 10 && \
sleep 3 && \
docker exec -it clab-wan-qos-lab-app-host sh -c "echo '=== ERP (AF41) ===' && tail -n 4 /tmp/erp.log && echo '=== BULK (BE) ===' && tail -n 4 /tmp/bulk.log"
Expected:

VoIP (UDP :5060 / EF): 2.50 Mbits/sec, 0% loss, jitter < 3 ms
ERP (TCP :8443 / AF41): ≥ 4.0 Mbits/sec
Bulk (TCP :5201 / BE): throttled to ~2.0–4.0 Mbits/sec
Test 4: Wire-Level DSCP Preservation & HTTP Transaction
bash

Copy
docker exec -d clab-wan-qos-lab-wan-core sh -c "tcpdump -i eth1 -nn -v -c 6 'tcp port 8080' > /tmp/dscp_capture.txt 2>&1" && \
sleep 1 && \
docker exec -it clab-wan-qos-lab-app-host curl -s http://10.99.0.100:8080/erp.json && \
sleep 1 && \
docker exec -it clab-wan-qos-lab-wan-core cat /tmp/dscp_capture.txt
Expected: curl outputs {"dc":"dc-server","qos":"verified"}, tcpdump shows tos 0x48 on packets from 10.20.0.10 to 10.99.0.100.8080.

Test 5: Queue Isolation & Zero-Drop Priority Verification
bash

Copy
docker exec -it clab-wan-qos-lab-wan-edge tc -s class show dev eth3
Expected: Class 1:10 (EF) has non-zero Sent bytes with dropped 0. Class 1:40 (BE) shows non-zero overlimits and dropped counters.

Troubleshooting
YAML parse error: Ensure all tc commands containing : are wrapped in double quotes.
Duplicate qdisc errors: Always redeploy with --reconfigure.
Traffic not marked: Verify iptables rules with iptables -t mangle -L -v -n.
No bandwidth borrowing: Confirm BE class (1:40) has ceil 12mbit.
Clean Up
bash

Copy
sudo containerlab destroy -t lab.clab.yml

---

## Key Design Notes

**DSCP-to-ToS hex conversion** (DSCP × 4 = upper 6 bits of ToS byte):
- EF (46): 46 × 4 = 184 → `0xb8`
- AF41 (34): 34 × 4 = 136 → `0x88`
- AF21 (18): 18 × 4 = 72 → `0x48`
- BE (0): 0 × 4 = 0 → `0x00`

The `0xfc` mask in the u32 filter (`match ip tos <hex> 0xfc`) selects the upper 6 bits of the ToS byte, ignoring the lower 2 ECN bits.

**The `iptables -j DSCP --set-dscp 0` rule for TCP:5201** ensures Best-Effort traffic is explicitly marked rather than relying on the default (which may or may not be 0). This guarantees packets are classified into class 1:40 by the `0x00/0xfc` filter.

**Note on YAML quoting:** The tc commands in this YAML contain colons (e.g., `handle 1:`). YAML treats `: ` (colon + space) as a key-value separator. In this file, all tc commands are list items under `exec:` — they are properly indented as YAML list elements, so the colons are treated as part of the string value. If you encounter a YAML parse error, wrap the offending tc command in double quotes: `"tc qdisc add dev eth3 root handle 1: htb default 40"`.

**To deploy:**
```bash
# 1. Load kernel modules
sudo modprobe sch_htb sch_fq_codel cls_u32 xt_DSCP

# 2. Deploy the lab
sudo containerlab deploy -t lab.clab.yml --reconfigure

# 3. Run validation tests 1–5 in order
