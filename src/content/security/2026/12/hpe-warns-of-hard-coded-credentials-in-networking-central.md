---
title: HPE warns of hard-coded credentials in Networking Central On-Premises
date: 2026-12-02T11:38:55.597Z
format: news
summary: HPE advisories describe hard-coded credentials, privilege escalation
  and command injection flaws in Networking Central On-Premises, scoring up to
  10.0 and affecting versions 2.5.8.0 through 2.5.8.12.
description: HPE lists hard-coded credentials and privilege escalation flaws in
  Networking Central On-Premises 2.5.8.0 through 2.5.8.12.
tags:
  - cve
  - authentication
impact: critical
action: review
status: current
affects:
  - HPE Networking Central On-Premises (COP) 2.5.8.0 through 2.5.8.12
briefing:
  changed: HPE published advisories for hard-coded credentials, privilege
    escalation and command injection flaws in Networking Central On-Premises
    (COP) versions 2.5.8.0 through 2.5.8.12.
  why: An unauthenticated attacker with network access could log in to the
    appliance over SSH, and a low-privileged session is enough to attempt the
    privilege escalation and command injection flaws.
  action: Apply the security updates HPE released for COP, and restrict the CLI
    and web-based management interfaces to a dedicated layer 2 segment/VLAN
    and/or firewall policies at layer 3 and above.
sources:
  - title: "NVD: CVE-2026-137285"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-137285
  - title: "NVD: CVE-2026-137286"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-137286
  - title: "NVD: CVE-2026-137287"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-137287
  - title: "NVD: CVE-2026-137288"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-137288
  - title: "BleepingComputer: HPE warns of hardcoded credentials in Networking COP
      platform"
    url: https://www.bleepingcomputer.com/news/security/hpe-warns-admins-of-networking-cop-hardcoded-credentials/
---

HPE has published advisories for hard-coded credentials and related flaws in HPE Networking Central On-Premises (COP). CVE-2026-137285 could allow an unauthenticated attacker with network access to log in to the appliance over SSH, and CVE-2026-137286 could allow an unauthenticated remote attacker to obtain and/or modify sensitive information. Both carry a CVSS (Common Vulnerability Scoring System) v3.1 base score of 10.0.

## What is affected

The affected range is the same in each advisory: COP versions 2.5.8.0 through 2.5.8.12. The remaining advisories describe flaws that need a session first. CVE-2026-137287 is a privilege escalation in the API layer that could let a low-privileged authenticated remote attacker gain administrative access, scored 9.9. CVE-2026-137288 is a command injection flaw that could let a low-privileged authenticated attacker with network access reach an internal service, view and modify the information it handles, and disrupt that service, also scored 9.9.

## Why it matters

The hard-coded credentials flaws need no account at all; the others need only a low-privileged login. According to BleepingComputer, HPE released security updates to patch 21 vulnerabilities in the COP management platform, including two maximum-severity hardcoded credentials flaws. The report adds that HPE was not aware of any public discussion or exploit code targeting the internally identified vulnerabilities as of the advisory release date, and that the advisory was published on a Monday.

## What to do

Apply the security updates HPE released for COP. The cited sources do not list fixed release identifiers, so take the target build from HPE's advisory. According to BleepingComputer, HPE recommends restricting the CLI (command-line interface) and web-based management interfaces to a dedicated layer 2 segment/VLAN and/or controlling them with firewall policies at layer 3 and above.
