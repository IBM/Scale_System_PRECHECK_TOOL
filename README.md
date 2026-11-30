# IBM Storage Scale System Upgrade Pre-check Tool

## Overview

The upgrade_precheck tool is a standalone utility that performs comprehensive health checks on IBM Storage Scale System clusters. It can be run at any point in time to validate system health by checking critical components, configurations, and hardware health across all cluster nodes. While particularly useful before upgrades to ensure system readiness, it serves as a general health assessment tool for ongoing cluster monitoring and maintenance.

### High-Level Checks Performed

The tool executes the following health checks:

1. **GNR Health Check (gnrhealthcheck)**
   - Validates GNR health status
   - Checks for enclosure and component issues
   - Ensures hardware components are functioning properly

2. **System HAL Check (system_check)** **
   - Verifies system Hardware Abstraction Layer (HAL) health
   - Runs `/opt/ibm/ess/hal/bin/system_check -c all`
   - Validates system-level hardware components

3. **Node Type and OS Version Validation**
   - Validates node types across the cluster
   - Checks OS version compatibility (especially for s6k nodes)
   - Ensures s6k nodes are running at least RedHat 9.4

4. **Storage Quick Check (essstoragequickcheck)**
   - Runs comprehensive storage validation on IO nodes
   - Checks storage adapters, enclosures, and drives
   - Validates storage configuration and health

5. **Storage Firmware Check**
   - Verifies firmware versions on IO nodes
   - Checks enclosure firmware level
   - Uses `mmlsfirmware` command for validation

6. **Firewall Status and Port Check**
   - Validates firewall configuration on all cluster nodes
   - Checks that required ports are open for cluster communication
   - Verifies ports for SSH, GPFS, GUI, monitoring, and other services

7. **Network Verification (mmnetverify)**
   - Validates network configuration and connectivity
   - Checks communication between all cluster nodes
   - Runs `mmnetverify -N all` to verify network health

8. **Node Health Check (mmhealth)**
   - Checks overall health of all cluster nodes
   - Identifies unhealthy components (DEGRADED, FAILED, CHECKING states)
   - Runs `mmhealth node show --unhealthy -a`

### Check Results

Each check returns one of the following statuses:
- **✓ HEALTHY**: Component is functioning properly, no action required
- **⚠ WARNING**: Minor issues detected, should be addressed but not blocking
- **✗ CRITICAL**: Serious issues found, must be resolved before upgrade
- **⚠ ERROR**: Check failed to execute properly

The tool generates a comprehensive report showing:
- Summary of all checks with pass/fail status
- Detailed resolution guidance for any issues found
- Time estimates for resolving problems
- Whether the system can proceed with upgrade

## Security Advisories

### ⚠️ CVE-2026-31431: Linux Kernel Crypto Subsystem Vulnerability

**IBM Storage Scale System: Vulnerability in Linux kernel crypto subsystem could allow local privilege escalation**

IBM Storage Scale Systems is affected by a security vulnerability identified in the Linux kernel's cryptographic interface (CVE-2026-31431) that could allow a local user with low privileges to escalate to root privileges. The vulnerability has a CVSS score of 7.8 (High) and requires local system access to exploit on RHEL 8 and 9.

**Affected Products and Versions (RHEL 8 and RHEL 9 platforms only):**
- IBM Storage Scale System 6.1.0.0 - 6.1.9.8
- IBM Storage Scale System 6.2.0.0 - 6.2.3.5
- IBM Storage Scale System 7.0.0.0 - 7.0.0.2

**More Information:** https://www.ibm.com/support/pages/node/7272714

---

### ⚠️ FLASH: Do not upgrade to ESS 6.2.3.6, 6.2.3.7, 7.0.1.0, 7.0.1.1 and 7.0.1.2 if affected by the ConnectX/VLAN network issue

Do not upgrade to ESS 6.2.3.6, 6.2.3.7, 7.0.1.0, 7.0.1.1 and 7.0.1.2 if your Storage Scale System meets the conditions described below. Nodes with any version of ConnectX adapters connected to a non-NVIDIA switch **and** configured with VLANs may experience intermittent ping failures, connectivity issues, or failed or slow protocol services after an upgrade to ESS 6.2.3.6, 6.2.3.7, 7.0.1.0, 7.0.1.1 and 7.0.1.2. The issue has caused outages due to networking problems.

**Symptoms:**
- Ping failures or intermittent network connectivity on a protocol node
- Protocol services fail or take longer than expected
- Possible loss in filesystem availability due to network connectivity failures
- Example in mmfs.log when under high load:

  ```
  [W] The TCP connection to IP address xxx.xxx.x.x localhost.localdomain<c0n31>:[1]
  (socket 185) state is unexpected: state=1 ca_state=4 snd_cwnd=1 snd_ssthresh=5
  unacked=1 probes=0 backoff=7 retransmits=7 rto=26624000
  ```

---

## Prerequisites

- Requires Python 3.10 or newer to run this tool
- The precheck tool (upgrade_precheck.py) needs to be downloaded to utilityBareMetal.
- Ensure sshpass is installed on the utilityBareMetal node.

  ```shell
  $ yum install -y sshpass
  ```

## Pre-check Tool Execution

**Important Note:** If you have an **EMS P9** or **BYOE with RHEL 8.8**, you must run the PRECHECK tool with **python3.11** instead of the default Python version.

  ```shell
  $  chmod +x upgrade_precheck.py
  $  python3.11 upgrade_precheck.py
  ```

For other configurations, you can run the tool directly:

 ```shell
  $  chmod +x upgrade_precheck.py
  $  ./upgrade_precheck.py
  ```

## Timeout Configuration

If you experience timeout errors during health checks (especially on older systems or systems with many storage enclosures), you can adjust the timeout values in the script.

### Common Timeout Errors

You may see errors like:
```
Node ionode-01: Failed to run mmlsfirmware (rc=-1) - SSH command timed out
```

### How to Adjust Timeouts

1. Open `upgrade_precheck.py` in a text editor
2. Locate the **GLOBAL TIMEOUT CONFIGURATION** section at the top of the file (around lines 18-32)
3. Adjust the timeout values as needed:

```python
# ============================================================================
# GLOBAL TIMEOUT CONFIGURATION
# ============================================================================
# Adjust these values if commands are timing out on your system.
# All timeouts are in seconds.

# Default timeout for quick commands (e.g., uname, cat, systemctl status)
DEFAULT_TIMEOUT = 30

# Timeout for short commands (e.g., firewall checks, simple queries)
SHORT_TIMEOUT = 60

# Timeout for medium commands (e.g., mmhealth, mmnetverify)
MEDIUM_TIMEOUT = 120

# Timeout for long commands (e.g., essstoragequickcheck, gnrhealthcheck)
LONG_TIMEOUT = 300

# Timeout for very long commands (e.g., mmlsfirmware on systems with many enclosures)
VERY_LONG_TIMEOUT = 600
```

### Recommended Timeout Adjustments

**For systems with many storage enclosures or older hardware:**
```python
VERY_LONG_TIMEOUT = 900    # Increase to 15 minutes (from 10 minutes)
```

**For very slow or heavily loaded systems:**
```python
DEFAULT_TIMEOUT = 60       # Increase to 60 seconds (from 30 seconds)
SHORT_TIMEOUT = 120        # Increase to 2 minutes (from 1 minute)
MEDIUM_TIMEOUT = 240       # Increase to 4 minutes (from 2 minutes)
LONG_TIMEOUT = 600         # Increase to 10 minutes (from 5 minutes)
VERY_LONG_TIMEOUT = 1200   # Increase to 20 minutes (from 10 minutes)
```

### Timeout Categories

| Timeout Constant | Default Value | Used For |
|------------------|---------------|----------|
| `DEFAULT_TIMEOUT` | 30 seconds | Quick commands: uname, cat, systemctl, mmlscluster |
| `SHORT_TIMEOUT` | 60 seconds | Short commands: mmnetverify, mmhealth |
| `MEDIUM_TIMEOUT` | 120 seconds | Medium commands: system HAL checks |
| `LONG_TIMEOUT` | 300 seconds | Long commands: essstoragequickcheck |
| `VERY_LONG_TIMEOUT` | 600 seconds | Very long commands: mmlsfirmware, gnrhealthcheck |

**Note:** After adjusting timeouts, save the file and re-run the health check.

## Sample Pre-check execution snippet**

```shell
$ chmod +x upgrade_precheck.py
[root@utility1-vm1 ~]# ./upgrade_precheck.py
Enter the EMS SSH hostname: ems_vm1
Enter the SSH username (default root):
Enter the SSH password (leave blank for key-based auth):

SYSTEM DETAILS
========================================================================================================================
System Information (uname -a):
Linux ems1.esstest.net 4.18.0-553.79.1.el8_10.ppc64le #1 SMP Fri Oct 3 10:59:22 EDT 2025 ppc64le ppc64le ppc64le GNU/Linux

Architecture: ppc64le
System Model: 5105-22E

------------------------------------------------------------------------------------------------------------------------
mmlscluster output:
------------------------------------------------------------------------------------------------------------------------
GPFS cluster information
========================
  GPFS cluster name:         ems1cluster.esstest.net
  GPFS cluster id:           1445326092509196240
  GPFS UID domain:           ems1cluster.esstest.net
  Remote shell command:      /usr/bin/ssh
  Remote file copy command:  /usr/bin/scp
  Repository type:           CCR

 Node  Daemon node name             IP address   Admin node name              Designation
------------------------------------------------------------------------------------------
   1   essio11-hs.esstest.net  172.0.10.51  essio11-hs.esstest.net  quorum-manager-perfmon
   2   essio12-hs.esstest.net  172.0.10.52  essio12-hs.esstest.net  quorum-manager-perfmon
   3   ems1-hs.esstest.net     172.0.10.53  ems1-hs.esstest.net     quorum-perfmon
   4   proto11-hs.esstest.net  172.0.10.54  proto11-hs.esstest.net  perfmon

========================================================================================================================
2025-11-12 01:51:17,531 - INFO - Detected system architecture: ppc64le
2025-11-12 01:51:17,691 - INFO - Detected system model: 5105-22E
2025-11-12 01:51:17,691 - INFO - Detected ESS 5000 system (ppc64le, model: 5105-22E)
2025-11-12 01:51:18,064 - INFO - Extracted 4 nodes from mmlscluster: essio11, essio12, ems1, proto11
2025-11-12 01:51:18,064 - INFO - Skipping SystemHALCheckHealthChecker for ESS 5000 system
2025-11-12 01:51:18,064 - INFO - Registered checker: ESS GNR Health (gnrhealthcheck)
2025-11-12 01:51:18,064 - INFO - Registered checker: ESS Storage Quick Check
2025-11-12 01:51:18,064 - INFO - Registered checker: ESS Network (mmnetverify)
2025-11-12 01:51:18,064 - INFO - Registered checker: ESS Node Health (mmhealth)
Starting comprehensive system health check...
================================================================================
[1/4] Checking ESS GNR Health (gnrhealthcheck)... ✗
[2/4] Checking ESS Storage Quick Check... ✓
[3/4] Checking ESS Network (mmnetverify)... ✓
[4/4] Checking ESS Node Health (mmhealth)... ✗

================================================================================
Health check completed!

========================================================================================================================
SYSTEM HEALTH CHECK REPORT
========================================================================================================================
Generated: 2025-11-12 01:52:54

SUMMARY:
  ✓ Healthy: 2    ⚠ Warning: 0    ✗ Critical: 2    ⚠ Error: 0

COMPONENT HEALTH STATUS
========================================================================================================================
COMPONENT                           STATUS       MESSAGE                                  CAN UPGRADE  TIME TO RESOLVE
------------------------------------------------------------------------------------------------------------------------
ESS GNR Health (gnrhealthcheck)     ✗ CRITICAL   gnrhealthcheck found enclosure/compon... NO           Immediate action required.
ESS Storage Quick Check             ✓ HEALTHY    All storage checks passed successfully   YES          N/A
ESS Network (mmnetverify)           ✓ HEALTHY    mmnetverify completed successfully.      NO           N/A
ESS Node Health (mmhealth)          ✗ CRITICAL   mmhealth found unhealthy components o... NO           Immediate action required.
------------------------------------------------------------------------------------------------------------------------

DETAILED RESOLUTION GUIDE
========================================================================================================================

🚨 CRITICAL ISSUES (IMMEDIATE ACTION REQUIRED)
------------------------------------------------------------
• ESS GNR Health (gnrhealthcheck)
  Problem: gnrhealthcheck found enclosure/component issues or failed.
  Solution: Check gnrhealthcheck output for enclosure/component problems and resolve hardware issues.
  Time: Immediate action required.

• ESS Node Health (mmhealth)
  Problem: mmhealth found unhealthy components or failed.
  Solution: Check mmhealth output for component issues and resolve them. (Command executed: /usr/lpp/mmfs/bin/mmhealth node show --unhealthy -a)
  Time: Immediate action required.


SYSTEM DETAILS
========================================================================================================================

Report saved to: health_report_9.11.138.22_2025-11-12_01-51-12.log
```
