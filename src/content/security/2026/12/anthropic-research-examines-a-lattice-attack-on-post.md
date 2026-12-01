---
title: Anthropic research examines a lattice attack on post-quantum standards
date: 2026-12-01T13:46:13.025Z
format: news
summary: According to SecurityWeek, Anthropic released four research papers on
  lattice math, including a theoretical quantum algorithm that can solve certain
  lattice problems underlying ML-KEM and ML-DSA.
description: Anthropic published four papers on lattice math; the Cryptography
  Incident Review Group says the theoretical attack is far more expensive.
tags:
  - authentication
  - threat-model
impact: info
action: review
status: current
briefing:
  changed: According to SecurityWeek, Anthropic released four research papers on
    lattice math and cryptography, including a theoretical quantum algorithm
    that can solve certain lattice problems underlying ML-KEM and ML-DSA.
  why: The Cryptography Incident Review Group (CIRG) said the new attack against
    ML-KEM and ML-DSA is significantly more expensive than existing methods and
    requires large-scale quantum computation.
  action: CIRG advises organizations to continue migrating to post-quantum
    cryptography (PQC) and to design systems that can swap out a scheme quickly.
sources:
  - title: "SecurityWeek: Amid Encryption Rumors, Anthropic Reveals AI-Found Attack
      on PQC"
    url: https://www.securityweek.com/amid-encryption-rumors-anthropic-reveals-ai-found-attack-on-pqc/
---

According to SecurityWeek, Anthropic released four research papers on lattice math and its use in cryptography, with results from an internal research Claude model. The report says the main paper describes a theoretical quantum algorithm that can solve certain lattice problems underlying ML-KEM and ML-DSA faster than previously known methods, but only when those problems are scaled in a particular way. The research does not involve RSA. The report says the work came after days of online speculation that an AI lab had broken widely used encryption.

## The assessment

The report says the Cryptography Incident Review Group (CIRG) published an assessment of the findings on Monday. CIRG said the new attack against ML-KEM and ML-DSA is significantly more expensive than existing methods. The group also said the scale of the new attack is galactic and requires large-scale quantum computation. It warned that it is reasonable to expect the attack will be improved in the near future.

## Why it matters

Anthropic reported finding no better classical attacks on any widely used lattice system, and no better quantum attacks against schemes without the built-in structure. NIST built its main post-quantum standards, ML-KEM and ML-DSA, on lattices.

## What to do

The main advice from CIRG is for organizations to continue migrating to post-quantum cryptography (PQC). CIRG recommends using the strongest security level each application can handle, combining algorithms based on different types of math, and designing systems that can swap out a scheme quickly.

<!-- cspell:words CIRG -->
