---
title: Mistral announces Crashtral, its first physics foundation model
date: 2026-12-03T18:48:38.553Z
format: news
summary: Mistral's first physics foundation model, Crashtral, predicts a
  vehicle's full crash trajectory in a frontal impact and will be released with
  open weights in January 2027.
description: Crashtral predicts a vehicle's full crash trajectory in a frontal
  impact; Mistral plans open weights on Hugging Face in January 2027.
tags:
  - open-weights
  - inference
impact: info
action: review
status: current
briefing:
  changed: Mistral announced Mistral Crash Dynamics, known as Crashtral, its first
    physics foundation model and the next model in its Forged family.
  why: The model predicts a vehicle's full crash trajectory in a frontal impact
    scenario and was pre-trained on 40,000 full-vehicle crash simulations across
    eight vehicles.
  action: The model preview will be released with open weights on Hugging Face in
    January 2027; after that, organizations can fine-tune it through Mistral
    Forge with Mistral's team.
sources:
  - title: "Mistral Crash Dynamics (Crashtral): physics foundation model"
    url: https://mistral.ai/news/mistral-crash-dynamics/
---

Mistral has announced Mistral Crash Dynamics, also called Crashtral, describing it as its first physics foundation model and the next model in its Forged family. Crashtral predicts a vehicle's full crash trajectory in a frontal impact scenario and, per Mistral, generalizes crash physics across vehicles. It was pre-trained on 40,000 full-vehicle crash simulations across eight vehicles and trained in three sizes, from 29 million to 1.5 billion parameters.

## What the model does

The largest version, at 1.5 billion parameters, learns crash physics across vehicles. In Mistral's evaluations, the model predicts structural deformation with millimeter-scale accuracy in seconds. Its architecture handles production-vehicle meshes of over 20 million nodes and scales to larger meshes across multiple NVIDIA GPUs. Crashtral is based on the Armadillo architecture, which Mistral benchmarked against several state-of-the-art neural network architectures for physics simulation of different sizes.

## How it compares

At 1.5 billion parameters, a single Crashtral model trained on all eight vehicles is more accurate than the specialists, by 2.7% for displacement and 4.8% for plastic strain, and on par for stress. On a mesh five times finer than the finest vehicle mesh in the pre-training corpus, Crashtral reaches benchmark displacement accuracy with 18 times fewer simulations than training from scratch.

## Why it matters

The practical claim is about simulation counts: on an unseen truck, a model pre-trained on eight vehicles needed 44 simulations to reach the target accuracy, compared with 108 for the best model pre-trained on a single vehicle.

## What to do

The model preview will be released with open weights on Hugging Face in January 2027. After that release, organizations will be able to work with Mistral's team to fine-tune the model through Mistral Forge, retaining control of their data.

<!-- cspell:words Crashtral -->
