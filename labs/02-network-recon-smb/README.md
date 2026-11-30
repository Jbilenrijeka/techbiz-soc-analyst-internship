# Lab 02 — Network Recon & SMB Enumeration
Status: completed (learner reported). Authorized simulated scope: 10.10.10.0/24.

## Questions and findings
Four live hosts; file server 10.10.10.12; SMB port 445; readable share public; flag recovered (redacted).

## Methodology
Host discovery, port scanning, service fingerprinting, anonymous SMB share enumeration and reading the exposed share. Nmap and smbclient were the relevant tools. Exact earlier command arguments were not retained.

Confirmed command: `nmap -sV 10.10.10.12`. The -sV option probes services to identify versions.

| Port | State | Service |
|---|---|---|
| 135/tcp | open | Microsoft Windows RPC |
| 139/tcp | open | NetBIOS session service |
| 445/tcp | open | Microsoft-DS / SMBv1 |

Reported OS: Windows Server 2008 R2. Service identification is evidence, not proof of patch status.

## SOC analysis
Anonymous access exposes data. SMBv1 and legacy Windows increase risk; their presence alone does not prove EternalBlue exploitability. Disable SMBv1 and guest access, upgrade unsupported systems, restrict SMB traffic and review share access logs.
