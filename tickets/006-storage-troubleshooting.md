# Ticket #006 — Storage and Disk Troubleshooting

## Ticket Information

- **Incident ID:** INC-006
- **Category:** Linux Storage Management
- **Priority:** Medium (simulated)
- **Status:** Resolved
- **Environment:** Ubuntu Linux — Oracle VirtualBox
- **Affected Partition:** /dev/sda2

## Objective

Simulate increased disk utilization, identify the source of storage consumption, safely recover disk space, and verify filesystem recovery.

## Initial Baseline

Inspected filesystem utilization and storage devices:

```bash
df -h
lsblk
```

| Metric | Baseline |
|---|---|
| Partition | /dev/sda2 |
| Total capacity | 25 GB |
| Used storage | 9.7 GB |
| Available storage | 14 GB |
| Disk utilization | 42% |
| Mount point | / |

## Incident Simulation

Created a dedicated test directory and allocated a 2 GB test file:

```bash
mkdir -p ~/storage-lab
fallocate -l 2G ~/storage-lab/testfile.img
df -h /
```

Disk utilization increased from 42% to 51%, simulating unexpected storage consumption.

## Diagnostic Procedure

Identified the largest directories within the user's home directory:

```bash
du -h --max-depth=1 ~ | sort -hr
```

Investigated the directory responsible for increased utilization:

```bash
du -ah ~/storage-lab | sort -hr
ls -lh ~/storage-lab
```

## Root Cause Analysis

The investigation identified the following file as the source of increased disk utilization:

| Attribute | Result |
|---|---|
| Filename | testfile.img |
| Directory | ~/storage-lab/ |
| File size | 2.0 GB |
| Permissions | -rw-rw-r-- |
| File type | Regular file |

The increased storage consumption was caused by the intentionally allocated test file rather than a physical disk failure.

## Resolution

Safely removed the identified test file using interactive confirmation:

```bash
rm -i ~/storage-lab/testfile.img
```

Confirmed the deletion when prompted.

## Recovery Verification

```bash
df -h /
ls -lh ~/storage-lab
```

| Metric | Before | During Incident | After Recovery |
|---|---:|---:|---:|
| Used storage | 9.7 GB | 12 GB | 9.7 GB |
| Available storage | 14 GB | 12 GB | 14 GB |
| Disk utilization | 42% | 51% | 42% |

The test directory was verified to be empty, and filesystem utilization returned to its original baseline.

## Preventive Measures

- Monitor filesystem utilization regularly.
- Establish disk capacity alert thresholds.
- Investigate unexpected storage growth.
- Verify file ownership and purpose before deletion.
- Follow approved data retention and cleanup procedures.
- Avoid deleting critical system files.

## Tools Used

- Ubuntu Linux
- df
- lsblk
- du
- sort
- ls
- fallocate
- rm
- Oracle VirtualBox

## Skills Demonstrated

- Linux storage administration
- Filesystem utilization monitoring
- Disk and partition identification
- Directory and file size analysis
- Linux command piping
- File permission inspection
- Root cause analysis
- Safe storage remediation
- Recovery verification

## Evidence

- Ticket006_Root_Cause.png
- Ticket006_Recovery_Verified.png

## Final Status

**Resolved — Recovered 2 GB of allocated storage and restored disk utilization from 51% to its original 42% baseline.**

This exercise demonstrated logical storage capacity troubleshooting rather than physical disk failure or RAID diagnostics.
