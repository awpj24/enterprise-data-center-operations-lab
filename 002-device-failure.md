# Ticket #002 — Device Failure and Recovery

## Ticket Information

- **Incident ID:** INC-002
- **Category:** Device and Network Adapter Troubleshooting
- **Priority:** Medium (simulated)
- **Status:** Resolved
- **Environment:** Windows 11 Home
- **Affected Device:** VirtualBox Host-Only Ethernet Adapter

## Objective

Simulate a device configuration failure, identify the cause using Windows diagnostic tools, restore device functionality, and verify recovery.

## Incident Description

A virtual Ethernet adapter was intentionally disabled to simulate a device availability issue without disrupting the host computer's primary wireless network connection.

## Diagnostic Procedure

1. Opened Windows Device Manager.
2. Expanded the Network Adapters category.
3. Identified the VirtualBox Host-Only Ethernet Adapter.
4. Verified the device's initial operational status.
5. Disabled the adapter to simulate a failure.
6. Inspected device properties and identified Windows error Code 22.

## Root Cause Analysis

Device Manager reported:

> This device is disabled. (Code 22)

The adapter was administratively disabled rather than experiencing a physical hardware failure or driver corruption.

## Resolution

1. Located the affected adapter in Device Manager.
2. Selected Enable Device.
3. Reopened device properties.
4. Verified that the error was cleared.

## Recovery Verification

Device Manager reported:

> This device is working properly.

The adapter returned to its normal reported operational state.

| Diagnostic | Before Failure | During Failure | After Recovery |
|---|---|---|---|
| Device state | Enabled | Disabled | Enabled |
| Error code | None | Code 22 | None |
| Device status | Normal | Unavailable | Normal |

## Tools Used

- Windows Device Manager
- Windows Device Properties
- Oracle VirtualBox
- Windows Device Error Codes

## Skills Demonstrated

- Device failure simulation
- Network adapter troubleshooting
- Windows error code analysis
- Root cause identification
- Device recovery and verification
- Incident management

## Evidence

- `network-adapter-before-failure.jpg`
- `network-adapter-code22.jpg`
- `network-adapter-restored.jpg`

## Final Status

**Resolved — Device functionality restored through administrative re-enablement.**

This exercise demonstrated configuration-related device troubleshooting rather than physical hardware replacement or end-to-end network connectivity testing.
