# Task 10 - What is SIEM? + Install Wazuh

**Author:** Josip Bilen  
**Programme:** TechBiz Academy SOC Analyst Internship, Week 4  
**Practical work date:** 3 December 2026  
**Evidence status:** Documented from report and supplied screenshots; mentor grading and submission acceptance are not asserted.

[Read the PDF report](evidence/report.pdf) | [Evidence notes](evidence/README.md) | [Back to portfolio](../../README.md)

## Objective

Explain the SIEM concept and three benefits, install a free SIEM in a lab VM, log in to its dashboard and document the result. Wazuh was selected and installed on the existing VirtualBox lab after Ubuntu was reinstalled.

## SIEM concept and three benefits

Security Information and Event Management (SIEM) centralizes security logs, parses and normalizes their fields, correlates related events, and generates alerts for analyst review. Dashboards summarize activity and severity.

1. **Centralized visibility:** review data from multiple systems together.
2. **Faster detection and prioritization:** rules, correlation and severity highlight suspicious activity.
3. **More efficient investigation:** search historical events and reconstruct activity with supporting evidence.

A sequence of failed logins followed by a successful login is a conceptual correlation example, not a test performed in this task.

## Lab environment

| Component | Recorded configuration |
| --- | --- |
| Host | Windows 11 with Oracle VirtualBox |
| Guest | Ubuntu Server 24.04.5 LTS |
| Hostname | wazuhlab |
| Guest RAM | Increased from 2048 MB to 4096 MB; approximately 3.8 GiB reported |
| Storage | Approximately 56 GB virtual disk; root filesystem expanded to 54 GB |
| Administration | OpenSSH Server, accessed from Windows PowerShell |
| Dashboard | HTTPS on the VM's host-only address, port 443 |
| Wazuh | Installation assistant reported version 4.14.11 |

The VirtualBox screenshot is an initial configuration capture showing 2048 MB RAM. It predates the RAM increase.

## Work performed

1. Reinstalled Ubuntu Server, configured the German keyboard layout and checked network access.
2. Checked OS version, memory, root filesystem and LVM free space.
3. Installed OpenSSH Server and established an SSH session from Windows.
4. Checked for Wazuh unit files: none of the three named services were found. Initial HTTPS access returned connection refused.
5. Expanded the root logical volume using existing free space in the volume group.
6. Downloaded the official Wazuh installation assistant and ran the all-in-one installation.
7. Observed successful installation and startup of the indexer, manager, Filebeat and dashboard.
8. Logged in to the dashboard from the Windows browser and captured the Overview page.
9. Supplied completion evidence for the mandatory TryHackMe room.

### Recorded installation commands

These commands document the work performed; storage paths and version-specific URLs are environment-specific.

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

Extends the root logical volume with free extents and resizes its filesystem.

```bash
curl -fLO https://packages.wazuh.com/4.14/wazuh-install.sh
```

Downloads the installation assistant from the official package host.

```bash
sudo bash ./wazuh-install.sh -a
```

Runs the all-in-one installation on the Ubuntu VM. Generated passwords and the installation archive are excluded from this repository.

## Observed results

- The installation output ends with **Installation finished.**
- The authenticated dashboard Overview page loaded.
- The dashboard reports **no registered endpoint agents**.
- The visible last-24-hours counts are **0 critical, 0 high, 123 medium and 175 low**.
- [TryHackMe - Introduction to SIEM](https://tryhackme.com/room/introtosiem) shows **100% completion** in the supplied evidence.

Individual alerts and their origins were not investigated. The severity counts do not establish compromise or Windows endpoint monitoring.

## Troubleshooting and limitations

- SSH was initially absent; it was installed before remote administration.
- Additional LVM space was available but not initially allocated to the root filesystem.
- The browser displayed a certificate trust warning. Public certificate trust was not configured or validated.
- The Ubuntu console photograph also shows CPU soft-lockup and watchdog-timeout messages. Their cause remains unknown.
- This 4 GB lab deployment was not load-tested. Successful dashboard access does not prove sustained performance.
- Endpoint enrollment, Windows event collection and controlled alert generation were not completed in this task.

## Reflection

I learned that SSH connectivity, successful installation, dashboard availability and endpoint log collection are separate milestones. Each needs its own evidence. I also practiced checking resources, expanding an LVM filesystem and protecting credentials before publishing evidence.

## Evidence and scope

The PDF contains the SIEM explanation, installation steps and five evidence figures. The public copy removes the student identifier and permanently redacts the installation password. The installation figure uses the original screenshot with a flattened redaction; it is not the separately generated image preview.

Only owned or authorized lab systems were used. No malicious activity is claimed. This task does not repeat the older Windows-agent investigations from the separate Wazuh home-lab repository.
