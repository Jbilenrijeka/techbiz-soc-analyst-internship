# Task 03 — Lab Setup — VirtualBox + Kali/Ubuntu + Windows VM

**Work type:** Own lab and guided training  
**Portfolio status:** Documented from report

[Report and embedded evidence](evidence/report.pdf) · [Evidence index](evidence/README.md)

## Objective and work

I reused existing Kali Linux and Windows 11 VirtualBox VMs and configured an internal link for SOC exercises. I identified the Windows adapter by its MAC address, assigned static IPv4 addresses and corrected a Kali configuration that did not persist initially.

## Lab configuration recorded in the report

| Component | Kali Linux | Windows 11 |
| --- | --- | --- |
| Internal interface | eth2 | Ethernet 3 |
| IPv4 address | 192.168.77.10/24 | 192.168.77.20/24 |
| Internal network | soc-lab | soc-lab |
| Gateway on internal interface | None | None |

The other adapters used NAT and Host-only networking. The internal segment was separate from the 192.168.56.0/24 Host-only subnet. These are historical lab addresses, not public investigation indicators.

## Troubleshooting and results

The temporary Kali address was absent in a later listing. I saved a manual address in the NetworkManager profile and activated it on eth2.

| Direction | Packets sent / received | Loss | Mean RTT |
| --- | --- | --- | --- |
| Windows to Kali | 4 / 4 | 0% | 2 ms |
| Kali to Windows | 4 / 4 | 0% | 2.136 ms |

The Kali output is pictured on report page 2. The Windows result is transcribed in the original report; a separate Windows ping screenshot is not embedded there. ICMP success supports reachability at the time of testing, not access to every service or correct firewall configuration.

## Guided Windows training

Windows Fundamentals 1 shows 100% completion on page 3. Reported training included NTFS permissions, local account membership, UAC, the disabled Guest account and the Task Manager Users view. BitLocker, Alternate Data Streams and System32 were also reviewed; these are not claims of deploying encryption or performing forensic acquisition.

## Junior SOC takeaway

Check interfaces, addressing and routes before interpreting a failed connection as a security incident. A temporary network change and a saved configuration are different things.

[Back to portfolio](../../README.md)
