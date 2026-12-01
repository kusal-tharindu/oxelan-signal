---
title: Voxtral Transcribe 3 covers 53 languages with a Whisper-derived normalizer
date: 2026-12-01T14:42:58.247Z
format: news
summary: Voxtral Transcribe 3 supports 53 languages and reports 4.1% WER for the
  Small model on the 45-language FLEURS macro-average, with diarization enabled
  by special tokens.
description: Voxtral Transcribe 3 covers 53 languages, reports 4.1% WER on
  FLEURS 45 for Small, and enables diarization through special tokens.
tags:
  - inference
  - open-weights
impact: info
action: review
status: current
briefing:
  changed: Voxtral Transcribe 3 supports 53 languages, including 22 official EU
    languages, and its Small and Mini variants are built on Mistral Small 4 and
    Ministral 3B.
  why: On the FLEURS 45-language macro-average, Voxtral Small Transcribe 3 reports
    4.1% word error rate with language forcing and Mini reports 4.6%, with a
    0.1% gap between forced and inferred results.
  action: Diarization is configured in the API with diarize=True, context is
    passed with context_bias, and the normalizer code used before scoring is
    open sourced.
sources:
  - title: "Voxtral Transcribe 3: Under the hood. | Mistral"
    url: https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/
---

Voxtral Transcribe 3 supports 53 languages, including 22 official EU languages and many low-resource Asian and Indic languages. Previous Voxtral versions supported nine and 13 languages respectively.

## How the model is built

Voxtral Transcribe 3 consists of a bi-directional audio encoder, an MLP (multilayer perceptron) adapter and a language modeling decoder, and the three components are trained end to end. The Small version is built on Mistral Small 4, and the Mini variant is built on Ministral 3B. Mini transcribes audio of up to 60 minutes at $0.003 per minute.

## Training and evaluation

Training runs in four phases: pre-training, long context, LR (learning rate) cooldown and offline DPO (direct preference optimization). The long-context phase doubles the context size using YaRN.

Multilingual transcription is evaluated on the FLEURS dataset, which covers the 53 supported languages with approximately three hours of speech per language. On the 45-language FLEURS macro-average word error rate, Voxtral Small Transcribe 3 reaches 4.1% with language forcing and 4.0% with language inferred, while Voxtral Mini Transcribe 3 reaches 4.6% and 4.5%. The gap between forced and inferred results is 0.1% for both models.

Voxtral Small Transcribe 3 achieves state-of-the-art results on 20 languages in the per-language FLEURS breakdown with language forcing, including English, French, Spanish, Catalan, Malayalam, Burmese and Khmer. Scores are computed after normalization with a normalizer derived from the Whisper normalizer, and that normalizer code is open sourced.

## Realtime and diarization

Voxtral Transcribe Realtime 3 uses a causal audio encoder with the architecture choices SwiGLU, RMSNorm and GQA (grouped-query attention), plus Ada-RMS Norm conditioning for the transcription delay signal. A standalone head makes Semantic VAD (voice activity detection) predictions, which are mapped to EOT (end of turn) predictions for detecting the end of user speech. Encoder embeddings are downsampled by an MLP adapter to match the decoder's frame rate of 12.5 Hz.

Diarization is enabled by the special tokens `<timestamp>` and `<speaker>`. In the API it is configured with `diarize=True`, and context is passed with `context_bias`. On AMI-IHM, Voxtral Small Transcribe 3 records 31.1% DER (diarization error rate) raw and 24.9% merged with max_gap=2.0.

<!-- cspell:words Voxtral FLEURS Ministral -->
