---
title: Anthropic publishes lattice cryptography papers amid false RSA-2048 claims
date: 2026-12-01T18:41:51.181Z
format: news
summary: According to BleepingComputer, Anthropic published four theoretical
  papers on lattice cryptography while false RSA-2048 claims spread; Germany's
  BSI is reviewing the claims.
description: According to BleepingComputer, Anthropic's four
  lattice-cryptography papers are theoretical; false RSA-2048 claims spread and
  BSI is reviewing them.
tags:
  - security-updates
  - authentication
action: review
status: current
briefing:
  changed: Anthropic published four theoretical research papers on lattice
    cryptography and shared the findings with independent cryptographers on
    November 16.
  why: "The work is theoretical: one paper describes a method that is slower than
    existing methods at real-world key sizes, and Anthropic says the findings
    have no pressing consequences for today's systems."
  action: Continue the transition to post-quantum cryptography as CIRG recommends,
    and treat claims that RSA-2048 has been cracked as unsubstantiated.
sources:
  - title: "BleepingComputer: Anthropic cryptography disclosure draws backlash after
      RSA panic"
    url: https://www.bleepingcomputer.com/news/security/anthropic-cryptography-disclosure-draws-backlash-after-rsa-panic/
---

According to BleepingComputer, Anthropic published four theoretical research papers on lattice cryptography, and social media rumors falsely claimed the company had cracked RSA-2048. The research used unreleased Claude models. Anthropic shared its findings with independent cryptographers on November 16 and with the US government ahead of the public release.

## Why it matters

One paper describes a theoretical algorithm that could solve some mathematical problems behind the ML-KEM (Kyber) and ML-DSA post-quantum cryptography standards more efficiently, but only for key sizes much larger than those used in practice. Anthropic stated that for real-world key sizes the method is still dramatically slower than existing methods. The company said the findings have no pressing consequences for today's security systems.

## The review group

The Cryptography Incident Review Group (CIRG), which consists of 21 prominent cryptographers, described the computational resources required to carry out the theoretical attack against existing cryptographic standards as "galactic". CIRG recommends continuing the transition to post-quantum cryptography. Germany's Federal Office for Information Security (BSI) told Reuters its cryptography experts were reviewing the unsubstantiated RSA claims.

## What to do

Continue the transition to post-quantum cryptography as CIRG recommends. Treat claims that RSA-2048 has been cracked as unsubstantiated while BSI reviews them.

<!-- cspell:words CIRG -->
