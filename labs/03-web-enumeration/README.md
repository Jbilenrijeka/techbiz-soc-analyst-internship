# Lab 03 — Web Enumeration & Hidden Content
Status: 10/10 confirmed by supplied lab summary. Authorized simulated target: http://10.10.10.5.

## Methodology
Inspect HTTP response headers to fingerprint the server; inspect robots.txt for disclosed paths; use Gobuster to discover unlinked directories; inspect exposed backup content and locate the admin panel. Curl and Gobuster are relevant tools. Exact command arguments and raw output were not retained.

## Questions and findings
Web server: Apache. Server-side language: PHP. Hidden admin path: /admin-portal. Database password and flag recovered from exposed backup (redacted).

## SOC analysis
Hidden paths are not access controls. robots.txt is public. Backups in a web root can expose credentials. Remove backups from served directories, rotate exposed credentials, enforce authentication and monitor unusual directory discovery and backup requests.
