---
title: Django4shell flaw in Django's RasterField could lead to remote code execution
date: 2026-12-02T14:39:12.174Z
format: news
summary: Django released 6.1.4, 6.0.11, and 5.2.20 to fix CVE-2026-124827, a
  RasterField flaw that can create files at attacker-controlled locations and,
  depending on the raster driver, enable remote code execution.
description: Django 6.1.4, 6.0.11, and 5.2.20 fix CVE-2026-124827, a RasterField
  file-write flaw rated 8.8 that could lead to remote code execution.
tags:
  - cve
  - security-updates
impact: high
action: review
status: current
affects:
  - Django 6.1 before 6.1.4
  - Django 6.0 before 6.0.11
  - Django 5.2 before 5.2.20
briefing:
  changed: Django 6.1.4, 6.0.11, and 5.2.20 fix CVE-2026-124827, a file-write flaw
    in django.contrib.gis.db.models.RasterField that could enable remote code
    execution depending on the raster driver.
  why: According to The Hacker News, the flaw was reachable by default on models
    with RasterField registered in the admin or using ModelForms or writable
    model serializers, with staff-level authentication as the primary
    requirement.
  action: Upgrade to Django 6.1.4, 6.0.11, or 5.2.20, matching the branch you run.
sources:
  - title: "NVD: CVE-2026-124827"
    url: https://nvd.nist.gov/vuln/detail/CVE-2026-124827
  - title: "The Hacker News: New Django4Shell Vulnerability Enables Django RCE via
      GeoDjango Form Validation"
    url: https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html
---

Django 6.1.4, 6.0.11, and 5.2.20 fix CVE-2026-124827, a flaw in `django.contrib.gis.db.models.RasterField`. Depending on the raster driver in use, the flaw could enable remote code execution (RCE), meaning an attacker could run their own code on the server.

The affected ranges are Django 6.1 before 6.1.4, Django 6.0 before 6.0.11, and Django 5.2 before 5.2.20. The record was published on December 2, 2026, classifies the weakness as CWE-73 (external control of file name or path, where code uses a name an outside party can choose), and gives a CVSS (Common Vulnerability Scoring System) v3.1 base score of 8.8 and a v4.0 base score of 8.7, both HIGH.

## Why it matters in production

According to The Hacker News, the vulnerability has been codenamed Django4shell and is an incomplete fix for CVE-2026-87890. The report says the protections for the earlier raster flaw do not extend to the RasterField assignment path, which it describes as enabling arbitrary file write and remote code execution primitives.

According to The Hacker News, because RasterField falls back to the CharField form field, the flaw was reachable by default on models with RasterField registered in the admin or using ModelForms or writable model serializers. The report quotes the researcher saying the primary requirement is staff-level authentication, and gives the mechanism: assigning a raster data definition with a user-controlled `name` parameter and a non-default driver could cause GDAL (Geospatial Data Abstraction Library) to write a file to an attacker-controlled location.

## What to do

- Upgrade to Django 6.1.4, 6.0.11, or 5.2.20, matching the release branch you run.
- The report says those releases address seven security vulnerabilities, including CVE-2026-124827, so review the other fixes in the same upgrade.
- Check the Django security release notes for your branch before rolling out, since the fixed versions cover more than this flaw.

<!-- cspell:words GDAL Geospatial -->
