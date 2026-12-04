---
title: Gemini API adds mid-conversation system instructions in preview
date: 2026-12-03T19:52:03.020Z
format: news
summary: The Gemini API preview lets developers send system_input steps at any
  turn, with system instruction or tool changes while earlier turns stay cached.
description: Mid-conversation system instruction and tool changes are in public
  preview for Gemini 4 models through the v1beta endpoint.
tags:
  - ai-agents
  - mcp
impact: info
action: review
status: current
briefing:
  changed: Mid-conversation system instruction and tool changes are available in
    preview in the Gemini API through the Interactions API.
  why: Developers can send a system_input step at any turn with instruction or
    tool changes while earlier turns stay cached.
  action: Evaluate the feature through the v1beta endpoint; tool updates currently
    cover function tools via added_tools and removed_tools, not MCP server
    tools.
sources:
  - title: Introducing mid-conversation instructions in the Gemini API
    url: https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/
---

The Gemini API (application programming interface) now offers mid-conversation system instruction and tool changes in preview through the Interactions API. The Interactions API lets developers send a `system_input` step at any turn with system instruction or tool changes while earlier turns stay cached.

Mid-conversation system instructions carry no separate fee; `system_input` tokens are billed at standard input token rates. The capability is available in public preview across all Gemini 4 models in the Interactions API through the v1beta endpoint.

## Why it matters

A running conversation can receive new instructions or tool changes at a later turn while earlier turns remain cached. That applies to mid-conversation changes, not only an opening system instruction. When a newer `system_input` conflicts with an earlier instruction, the model favors the most recent instruction.

## Availability and limits

Only updating function tools via `added_tools` and `removed_tools` is currently supported, not tools from MCP (Model Context Protocol) servers. When a single step includes both fields, the API processes `removed_tools` before `added_tools`. The preview surface is the v1beta endpoint.
