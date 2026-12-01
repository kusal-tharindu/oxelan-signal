---
title: Anthropic's Claude models find a theoretical quantum attack on ML-KEM and
  ML-DSA
date: 2026-12-01T08:39:45.106Z
format: news
summary: Anthropic's Claude models found a quantum algorithm that can, in
  theory, solve some ML-KEM and ML-DSA math problems faster as key sizes grow;
  independent reviewers found no practical threat.
description: Anthropic's Claude models found a theoretical quantum attack on
  ML-KEM and ML-DSA; independent cryptographers found no practical threat.
tags:
  - authentication
  - threat-model
action: review
status: current
briefing:
  changed: Anthropic's unreleased Claude models found a quantum algorithm that
    can, in theory, solve some of the math problems behind ML-KEM and ML-DSA
    faster than previously known methods as key sizes grow.
  why: An independent group of 21 cryptographers found no practical threat;
    applied to ML-KEM and ML-DSA, the attack requires vastly more computation
    than the best previously known attacks.
  action: Continue the post-quantum transition, choose the highest security level
    each application can support, use hybrids across different mathematical
    foundations, and design systems so schemes can be replaced quickly.
sources:
  - title: Initial Assessment of Anthropic’s Findings on Lattice Cryptography — CIRG
    url: https://cirg.org/statements/1/
  - title: "The Hacker News: Claude AI Finds Quantum Attack on ML-KEM and ML-DSA
      Math, but It Is Far From Practical"
    url: https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html
---

## What changed

According to The Hacker News, Anthropic's unreleased Claude models found a quantum algorithm that can, in theory, solve some of the math problems behind ML-KEM (Module-Lattice-Based Key-Encapsulation Mechanism) and ML-DSA (Module-Lattice-Based Digital Signature Algorithm) faster than any previously known method as key sizes grow. Anthropic shared the lattice cryptography results with several cryptographers on November 16, 2026. The most prominent claim is a quantum, quasi-polynomial-time algorithm for attacking certain module-lattice problems, including some versions of Ring- and Module-LWE (Learning With Errors).

The report said Anthropic released four theoretical papers with machine-checked proofs, and that the papers and Lean 4 proofs contain 132 main statements checked down to the proof assistant's kernel.

## Why it matters

The report said an independent group of 21 cryptographers, the Cryptography Incident Review Group (CIRG), assessed the results and found no practical threat. At key sizes in real use, the attack costs far more to run than the best attacks already known, which are themselves far out of reach. Applied to the ML-KEM and ML-DSA standards from NIST (National Institute of Standards and Technology), Anthropic's attack algorithm requires vastly more computation than the best previously known attacks.

Even 2^1000 quantum operations would fall far short of the attack's cost against ML-KEM-512 and ML-DSA-44, even under assumptions favorable to the attacker. ML-KEM and ML-DSA reach higher security levels by increasing the rank k while keeping n=256 fixed. CIRG states the scale of the new attack is galactic, and the attack requires large-scale quantum computation, which is far more costly than classical computation of comparable scale.

Anthropic said it found no improvement in classical attacks on mainstream lattice cryptosystems, or in quantum attacks on the unstructured ones. The report said the other three papers raise confidence in cryptography built on unstructured lattices.

## What to do

CIRG recommends continuing the transition to post-quantum cryptography. It recommends that adopters of the current NIST standards choose the highest security level each application can support. CIRG encourages hybrids that combine schemes based on different mathematical foundations and designing agile systems so individual schemes can be replaced quickly. It strongly recommends that NIST and other bodies prioritize standardizing additional public-key cryptosystems based on diverse designs, even at some cost in efficiency.

<!-- cspell:words CIRG cryptosystems -->
