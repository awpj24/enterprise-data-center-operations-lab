# Ticket #007 — RAM Diagnostics and Memory Utilization

## Ticket Information

- **Incident ID:** INC-007
- **Category:** Memory and System Performance Troubleshooting
- **Priority:** Medium (simulated)
- **Status:** Resolved
- **Environment:** Ubuntu Linux — Oracle VirtualBox
- **Total RAM:** 3.8 GiB

## Objective

Simulate increased memory utilization, identify memory-intensive processes, analyze RAM and swap usage, and verify system recovery following a controlled workload.

## Initial Baseline

Inspected physical memory and swap utilization:

```bash
free -h
swapon --show
```

Identified the highest memory-consuming processes:

```bash
ps aux --sort=-%mem | head -10
```

### Baseline Results

| Metric | Result |
|---|---|
| Total RAM | 3.8 GiB |
| Used RAM | 1.1 GiB |
| Available RAM | 2.8 GiB |
| Total swap | 3.8 GiB |
| Swap used | 0 B |
| Memory condition | Normal |

## Incident Simulation

Installed the stress-ng testing utility:

```bash
sudo apt install stress-ng -y
```

Executed a controlled memory workload using one worker with a 1 GiB allocation and a 120-second timeout:

```bash
stress-ng --vm 1 --vm-bytes 1G --vm-keep --timeout 120s &
```

Automated the collection of memory and process utilization measurements during the test:

```bash
sleep 5
free -h
ps aux --sort=-%mem | head -10
```

The workload was intentionally limited to avoid exhausting available system memory.

## Diagnostic Procedure

1. Compared baseline and active workload memory utilization.
2. Identified the highest memory-consuming process.
3. Inspected process identification, CPU utilization, memory utilization, and resident memory.
4. Evaluated available memory and swap usage.
5. Distinguished reclaimable buffer/cache memory from application memory consumption.

## Root Cause Analysis

The investigation identified the stress-ng memory worker as the source of increased resource utilization.

| Process Attribute | Result |
|---|---|
| Process name | stress-ng-vm |
| PID | 5657 |
| Memory utilization | 26.2% |
| CPU utilization | 99.4% |
| Resident memory | Approximately 1 GiB |

The increased memory consumption resulted from the controlled workload rather than a confirmed memory leak or physical RAM failure.

Despite reduced free memory, the system maintained sufficient available memory and did not use swap.

## Resolution

Allowed the controlled workload to terminate automatically after 120 seconds.

Verified that the stress-testing process terminated and released its allocated memory.

## Recovery Verification

```bash
free -h
ps aux --sort=-%mem | head -10
swapon --show
```

| Metric | Before | During Workload | After Recovery |
|---|---:|---:|---:|
| Used RAM | 1.1 GiB | 2.1 GiB | 1.1 GiB |
| Available RAM | 2.8 GiB | 1.7 GiB | 2.8 GiB |
| Swap used | 0 B | 0 B | 0 B |

Memory utilization returned to baseline following workload termination.

## Preventive Measures

- Monitor available memory rather than relying solely on free memory.
- Investigate unexpected increases in process memory consumption.
- Monitor sustained swap activity.
- Review system logs for out-of-memory events.
- Establish resource utilization alert thresholds.
- Perform controlled workload testing before production deployment.

## Tools Used

- Ubuntu Linux
- free
- swapon
- ps
- sort
- head
- stress-ng
- Oracle VirtualBox

## Skills Demonstrated

- Linux memory management
- Process identification and analysis
- RAM utilization monitoring
- Swap analysis
- Controlled resource stress testing
- Buffer/cache interpretation
- Performance troubleshooting
- Recovery verification

## Evidence

- Ticket007_Memory_Baseline.png
- Ticket007_Process_Baseline.png
- Ticket007_Memory_Stress_Analysis.png
- Ticket007_Memory_Recovery.png

## Final Status

**Resolved — Identified the resource-intensive process and verified that memory utilization returned to its original baseline without swap usage.**

This exercise demonstrated logical memory troubleshooting and resource management rather than physical RAM integrity testing or DIMM replacement.
