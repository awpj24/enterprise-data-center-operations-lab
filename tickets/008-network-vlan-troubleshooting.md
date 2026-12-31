# Ticket #008 — Network and VLAN Troubleshooting

## Ticket Information

- **Incident ID:** INC-008
- **Category:** Network Infrastructure and Connectivity
- **Priority:** High (simulated)
- **Status:** Resolved
- **Environment:** Ubuntu Linux — Oracle VirtualBox
- **Network Interface:** enp0s3

## Objective

Simulate network connectivity failures and VLAN configuration mismatches, identify their root causes, restore connectivity, and verify successful remediation.

## Part 1 — Network Connectivity Troubleshooting

### Initial Baseline

Inspected network interfaces, IP addressing, and routing information:

```bash
ip addr
ip route
```

| Network Attribute | Configuration |
|---|---|
| Interface | enp0s3 |
| Interface state | UP |
| IP address | 10.0.2.15/24 |
| Default gateway | 10.0.2.2 |
| Network mode | VirtualBox NAT |

Verified gateway connectivity, external connectivity, and DNS resolution:

```bash
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

All three connectivity tests returned 0% packet loss.

### Incident Simulation

Simulated a network interface failure:

```bash
sudo ip link set enp0s3 down
```

### Diagnostic Procedure

```bash
ip addr
ip route
ping -c 4 10.0.2.2
```

Observed the following symptoms:

- Network interface was DOWN.
- Assigned IPv4 address was unavailable.
- Routing table was empty.
- Gateway connectivity failed.
- Network unreachable error was reported.

### Root Cause

The network interface was administratively disabled, preventing normal network communication.

### Resolution

Re-enabled the affected interface:

```bash
sudo ip link set enp0s3 up
```

Verified connectivity:

```bash
ip addr
ip route
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

| Connectivity Test | Baseline | After Recovery |
|---|---:|---:|
| Default gateway packet loss | 0% | 0% |
| External IP packet loss | 0% | 0% |
| Domain connectivity packet loss | 0% | 0% |
| Gateway average latency | 1.161 ms | 0.869 ms |
| External IP average latency | 11.541 ms | 12.740 ms |
| Domain average latency | 13.147 ms | 12.529 ms |

Network connectivity was successfully restored.

## Part 2 — VLAN Configuration and Troubleshooting

### Lab Architecture

Created a virtual Ethernet connection between the Ubuntu host and an isolated Linux network namespace.

| VLAN | Host IP Address | Client IP Address |
|---|---|---|
| VLAN 10 | 192.168.10.1/24 | 192.168.10.2/24 |
| VLAN 20 | 192.168.20.1/24 | 192.168.20.2/24 |

### VLAN Configuration

Loaded the 802.1Q VLAN kernel module and created a virtual Ethernet pair:

```bash
sudo modprobe 8021q
sudo ip link add lab0 type veth peer name lab1
sudo ip link set lab0 up
sudo ip link set lab1 up
```

Configured host VLAN interfaces:

```bash
sudo ip link add link lab0 name lab0.10 type vlan id 10
sudo ip link add link lab0 name lab0.20 type vlan id 20

sudo ip addr add 192.168.10.1/24 dev lab0.10
sudo ip addr add 192.168.20.1/24 dev lab0.20

sudo ip link set lab0.10 up
sudo ip link set lab0.20 up
```

Created an isolated client network namespace:

```bash
sudo ip netns add vlan-client
sudo ip link set lab1 netns vlan-client

sudo ip -n vlan-client link set lo up
sudo ip -n vlan-client link set lab1 up
```

Configured client VLAN interfaces:

```bash
sudo ip -n vlan-client link add link lab1 name lab1.10 type vlan id 10
sudo ip -n vlan-client link add link lab1 name lab1.20 type vlan id 20

sudo ip -n vlan-client addr add 192.168.10.2/24 dev lab1.10
sudo ip -n vlan-client addr add 192.168.20.2/24 dev lab1.20

sudo ip -n vlan-client link set lab1.10 up
sudo ip -n vlan-client link set lab1.20 up
```

### Baseline VLAN Connectivity

```bash
ping -c 4 -I lab0.10 192.168.10.2
ping -c 4 -I lab0.20 192.168.20.2
```

Both VLAN connections returned 0% packet loss.

### Incident Simulation — VLAN Tag Mismatch

Removed the client VLAN 10 interface and replaced it with an incorrectly tagged VLAN 30 interface while retaining the original IP address.

```bash
sudo ip -n vlan-client link delete lab1.10

sudo ip -n vlan-client link add link lab1 name lab1.30 type vlan id 30

sudo ip -n vlan-client addr add 192.168.10.2/24 dev lab1.30

sudo ip -n vlan-client link set lab1.30 up
```

Repeated connectivity tests.

| VLAN | Packet Loss | Status |
|---|---:|---|
| VLAN 10 | 100% | Failed |
| VLAN 20 | 0% | Operational |

### Diagnostic Procedure

Inspected detailed VLAN configuration on both endpoints:

```bash
ip -d link show type vlan

sudo ip -n vlan-client -d link show type vlan
```

Identified the following configuration mismatch:

| Endpoint | Expected VLAN | Configured VLAN |
|---|---:|---:|
| Host | 10 | 10 |
| Client | 10 | 30 |

### Root Cause Analysis

The client interface was configured with VLAN ID 30 instead of VLAN ID 10.

Although both endpoints retained IP addresses within the same subnet, their VLAN tags did not match, preventing successful Layer 2 communication.

VLAN 20 remained operational because its configuration was unchanged.

### Resolution

Removed the incorrectly configured VLAN interface and restored the correct VLAN ID:

```bash
sudo ip -n vlan-client link delete lab1.30

sudo ip -n vlan-client link add link lab1 name lab1.10 type vlan id 10

sudo ip -n vlan-client addr add 192.168.10.2/24 dev lab1.10

sudo ip -n vlan-client link set lab1.10 up
```

### Recovery Verification

```bash
ping -c 4 -I lab0.10 192.168.10.2
ping -c 4 -I lab0.20 192.168.20.2
```

| Network Segment | Baseline | During Incident | After Recovery |
|---|---:|---:|---:|
| VLAN 10 packet loss | 0% | 100% | 0% |
| VLAN 20 packet loss | 0% | 0% | 0% |

Both VLAN connections were successfully restored and verified.

## Lab Cleanup

Removed temporary virtual interfaces and the network namespace:

```bash
sudo ip link delete lab0
sudo ip netns delete vlan-client
```

Verified the original network configuration:

```bash
ip -br addr
ip netns list
ping -c 4 google.com
```

Confirmed:

- Temporary VLAN interfaces were removed.
- Temporary network namespace was removed.
- Original network interface remained operational.
- External connectivity returned 0% packet loss.

## Preventive Measures

- Verify VLAN IDs on both communication endpoints.
- Maintain accurate network configuration documentation.
- Validate interface status before investigating higher-layer issues.
- Test gateway connectivity, external connectivity, and DNS separately.
- Verify network functionality following configuration changes.
- Follow approved network change management procedures.

## Tools Used

- Ubuntu Linux
- Oracle VirtualBox
- iproute2
- ping
- modprobe
- Linux network namespaces
- Virtual Ethernet interfaces
- IEEE 802.1Q VLAN tagging

## Skills Demonstrated

- TCP/IP troubleshooting
- Network interface administration
- IP addressing and subnetting
- Routing table analysis
- DNS connectivity verification
- Layer 2 and Layer 3 troubleshooting
- VLAN configuration
- VLAN tag mismatch diagnosis
- Network segmentation fundamentals
- Root cause analysis
- Network recovery verification
- Incident documentation

## Evidence

- Network interface baseline
- Initial connectivity tests
- Simulated network failure
- Network interface recovery
- VLAN interface configuration
- Network namespace configuration
- VLAN connectivity baseline
- VLAN mismatch simulation
- VLAN root cause identification
- Successful VLAN recovery
- Final lab cleanup

## Final Status

**Resolved — Restored network interface connectivity, identified and corrected an 802.1Q VLAN tag mismatch, and verified successful communication with 0% packet loss.**

This exercise demonstrated virtual network infrastructure troubleshooting. Physical enterprise switches, switchport configuration, and production network equipment were outside the scope of this lab.
