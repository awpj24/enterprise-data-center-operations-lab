# Ticket #005 — Linux Service Failure and Recovery

## Ticket Information

- **Incident ID:** INC-005
- **Category:** Linux Server Administration
- **Priority:** High (simulated)
- **Status:** Resolved
- **Environment:** Ubuntu Linux — Oracle VirtualBox
- **Affected Service:** Apache HTTP Server (Apache2)

## Objective

Simulate a critical Linux service failure, investigate system logs, identify a configuration error, restore service availability, and verify recovery.

## Initial Baseline

Installed Apache2 and curl:

```bash
sudo apt install apache2 -y
sudo apt install curl -y
```

Verified service health and HTTP availability:

```bash
systemctl --failed
systemctl status apache2
curl -I http://localhost
```

### Baseline Results

- Apache2 was active and running.
- HTTP response: 200 OK.
- Apache version: 2.4.58.
- Failed system services: 0.

## Incident Simulation

Introduced an invalid configuration directive into the Apache configuration file:

```bash
sudo nano /etc/apache2/apache2.conf
```

Added the following invalid directive:

```text
InvalidDirective
```

Attempted to restart Apache:

```bash
sudo systemctl restart apache2
```

The service failed to start due to a configuration syntax error.

## Diagnostic Procedure

Inspected service status:

```bash
systemctl status apache2 --no-pager
```

Reviewed system logs:

```bash
sudo journalctl -xeu apache2.service
```

Performed an Apache configuration syntax check:

```bash
sudo apache2ctl configtest
```

## Root Cause Analysis

The configuration test identified the following error:

```text
AH00526: Syntax error on line 226 of /etc/apache2/apache2.conf:
Invalid command 'InvalidDirective'
```

The root cause was an unsupported configuration directive that prevented Apache from starting successfully.

## Resolution

1. Opened the Apache configuration file.
2. Removed the invalid directive from line 226.
3. Validated the corrected configuration.
4. Restarted the Apache service.

```bash
sudo nano /etc/apache2/apache2.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
```

## Recovery Verification

```bash
systemctl status apache2 --no-pager
curl -I http://localhost
systemctl --failed
```

| Diagnostic | Baseline | During Failure | After Recovery |
|---|---|---|---|
| Apache service | Active | Failed | Active |
| Configuration | Valid | Invalid directive | Corrected |
| HTTP availability | 200 OK | Not tested | 200 OK |
| Failed system services | 0 | Apache failed | 0 |

## Preventive Measures

- Validate configuration syntax before restarting services.
- Maintain backups of critical configuration files.
- Review system logs when services fail.
- Follow documented change management procedures.
- Verify application availability after configuration changes.

## Tools Used

- Ubuntu Linux
- Apache HTTP Server
- systemctl
- journalctl
- apache2ctl
- curl
- nano
- Oracle VirtualBox

## Skills Demonstrated

- Linux server administration
- Service monitoring and recovery
- System log analysis
- Configuration troubleshooting
- Root cause analysis
- HTTP availability testing
- Incident response and documentation

## Evidence

- Apache service baseline
- Initial HTTP 200 OK response
- Apache service failure
- System journal error logs
- Configuration syntax error
- Successful service recovery

## Final Status

**Resolved — Apache service restored, HTTP 200 OK verified, and zero failed system services reported.**
