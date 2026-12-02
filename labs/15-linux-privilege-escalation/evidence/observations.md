# Lab 15 — Selected observation excerpts

Source: learner-supplied TechBiz simulated terminal transcript in this conversation. These are selected excerpts preserving the visible values, not a complete session export or evidence from a real host. The original session date was not independently established.

## Effective identity

Command observed:
```text
whoami
```

Output:
```text
student
```

## Sudo authorization

Command observed:
```text
sudo -l
```

Output:
```text
User student may run the following commands on files01:
  (root) NOPASSWD: /usr/bin/find
```

## SUID enumeration

Command observed:
```text
suid
```

Output:
```text
SUID binaries found:
  /usr/bin/passwd
  /usr/bin/sudo
  /bin/mount
  /usr/bin/nmap  <-- unusual
```

## Writable script

Command observed:
```text
writable
```

Output:
```text
World-writable files executed by privileged users:
  /opt/backup.sh  (root-owned job, world-writable: -rwxrwxrwx)
```

## Scheduled execution

Command observed:
```text
crontab
```

Output:
```text
Scheduled jobs:
  */5 * * * * root /opt/backup.sh
```

## Progress and pending evidence

The supplied page shows 8/11. Enumeration objectives for sudo rules, SUID binaries, scheduled jobs and writable scripts were marked complete; recording hardening advice was also marked complete. Questions q1–q3 were accepted. No successful escalation output, accepted q4 response, proof-file contents, applied hardening or retest was supplied.

[Lab report](../README.md)
