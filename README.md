# Concert Ticket Ordering System — Security Findings

This repository contains vulnerability research drafts from authorized testing of a self-owned virtual machine.

## Findings

| Finding | CWE | CVSS v3.1 |
|---|---|---:|
| [SQL Injection](CVE-SQLi-concert-signin.md) | CWE-89 | 9.8 Critical |
| [Plaintext Password Storage and Cookie Exposure](CVE-Plaintext-Password-Cookie.md) | CWE-312, CWE-315, CWE-1004 | 6.5 Medium |
| [Reflected Cross-Site Scripting](CVE-Reflected-XSS-msg-parameter.md) | CWE-79 | 6.1 Medium |
| [Missing Authorization / Broken Access Control](CVE-Broken-Access-Control.md) | CWE-862, CWE-425 | 5.3 Medium |

## Scope and Version

- **Product:** Concert Ticket Ordering System / Concert-Venue
- **Version:** Unversioned master snapshot (archive dated 2020-03-25)
- **Testing context:** Authorized testing of a self-owned VM

## Notes

- These are submission drafts, not confirmation that CVE IDs have been assigned.
- Replace `[Researcher Name / Handle]` with the intended researcher credit before publication.
- Do not publish live credentials, session data, or payloads that expose another user's secrets.
- Reproduce proof-of-concept steps only in an authorized test environment.
