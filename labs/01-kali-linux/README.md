# Lab 01 — Kali Linux Fundamentals
Status: completed (learner reported, 2026-11-30). Authorized simulated practice range.

## Objectives and findings
Navigation, file reading, identity, permissions, file search, process and socket inspection.

| Question | Finding |
|---|---|
| Home directory | /home/student |
| Username | student |
| World-writable file | backup.sh (777) |
| Port 22 service | sshd |
| Notes flag | Recovered (redacted) |

## Methodology
Commands relevant to the objectives: `pwd`, `ls -la`, `cat`, `whoami`, `id`, `find`, `grep`, `ss`. Exact arguments for all earlier steps were not retained. These are reference commands, not a claimed execution transcript.

Confirmed process inspection: `ps aux`. The a and x options broaden process selection; u displays user-oriented details.

| User | PID | CPU % | MEM % | Command |
|---|---:|---:|---:|---|
| root | 1 | 0.0 | 0.1 | /sbin/init |
| root | 412 | 0.0 | 0.3 | /usr/sbin/sshd -D |
| root | 640 | 0.1 | 1.2 | /usr/sbin/apache2 -k start |
| student | 1188 | 0.0 | 0.2 | -bash |
| student | 1240 | 0.0 | 0.1 | ps aux |

The simulator confirmed the process objective. I learned that root is the account, not a separate process identity; PID identifies a process.

## SOC analysis
No obvious anomaly in this snapshot alone. Validate executable provenance, parent processes, privileges and network connections. Restrict unsafe file permissions and investigate unexpected listening services.
