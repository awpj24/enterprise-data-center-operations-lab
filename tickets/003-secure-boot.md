# Ticket #003 — BIOS and Secure Boot Troubleshooting

## Ticket Information

- **Incident ID:** INC-003
- **Category:** Firmware and Platform Security
- **Priority:** Medium
- **Status:** Escalated — Unresolved
- **Environment:** Windows 11 Home
- **Device:** HP Pavilion Laptop 15t-eg200

## Incident Description

Windows Event Viewer reported recurring TPM-WMI errors associated with a failed Secure Boot SBAT update.

## Initial Findings

- Event ID: 1796
- Event source: TPM-WMI
- Error code: 0x800700c1
- Affected component: Secure Boot SBAT update
- Historical matching events: 357

## Diagnostic Procedure

1. Inspected Windows System logs using Event Viewer.
2. Filtered events by Event ID 1796.
3. Reviewed system firmware information using System Information.
4. Verified BIOS mode and Secure Boot status.
5. Inspected TPM readiness and specification version.
6. Reviewed Secure Boot servicing registry information using administrative PowerShell.
7. Inspected the Secure-Boot-Update scheduled task.
8. Reviewed TPM provisioning and Secure Boot certificate update events.
9. Performed Windows system file integrity and component store health checks.

## System Configuration

| Component | Result |
|---|---|
| BIOS version | AMI F.22 |
| BIOS mode | UEFI |
| Secure Boot | Enabled |
| TPM specification | 2.0 |
| TPM status | Ready for use |
| UEFICA2023Status | Updated |
| Scheduled task result | 0 |
| System file integrity | No violations detected |
| Component store | No corruption detected |

## Root Cause Analysis

The investigation confirmed a recurring failure in the Secure Boot SBAT update process. 

The TPM provisioning, Secure Boot enabling, and Windows system integrity checks were all normal. Event ID 1808 confirmed the successful update of a Secure Boot certificate and key.

Yet, just because the certificates updated successfully did not imply the SBAT update issue got resolved.

The exact cause of the recurring SBAT failure could not be determined.

## Escalation

Recommended escalation to firmware or operating system support for further investigation.

Recommended next actions:

- Review HP firmware compatibility documentation.
- Investigate Microsoft Secure Boot servicing guidance.
- Monitor recurring TPM-WMI Event ID 1796.
- Verify SBAT update success following approved remediation.

Avoided unnecessary TPM clearing, Secure Boot disabling, and firmware modifications that could introduce additional security or recovery risks.

## Tools Used

- Windows Event Viewer
- System Information
- TPM Management Console
- Windows PowerShell
- Windows Registry inspection
- Windows Task Scheduler
- System File Checker (SFC)
- Deployment Image Servicing and Management (DISM)

## Skills Demonstrated

- BIOS and UEFI inspection
- TPM diagnostics
- Secure Boot troubleshooting
- Windows event log analysis
- Firmware security assessment
- Operating system integrity verification
- Incident escalation and documentation

## Evidence

- TPM-WMI Event ID 1796
- BIOS and Secure Boot configuration
- TPM readiness verification
- Secure Boot servicing registry output
- Scheduled task execution results
- TPM provisioning and certificate update events

## Final Status

**Escalated — Secure Boot remains enabled and TPM is operational, but the recurring SBAT update error requires further investigation.**
