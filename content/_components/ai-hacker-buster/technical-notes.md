---
layout: component
title: AI Hacker Buster Technical Notes
description: Technical Notes for AI Hacker Buster component.
icon: ai-hacker-buster.png
icontext: AI Hacker Buster component
category: ai-hacker-buster
ComponentVersion: 2.0.0
updatedDate: 2026-12-18
---

## Changelog

### 2.0.0 (December 18, 2026)

* **BREAKING CHANGE**: Updated `Analyze Input` and `Analyze Output` metadata schemas to match the current API:
  * Changed `model` and `guardrails` `llm_model` to free-text strings (removed hardcoded model enums)
  * Updated `messages[].content` to accept strings, OpenAI content-part arrays, or `null`/omitted values
  * Updated `configuration` to `checks[]` with all 10 modules and `monitor` / `report` / `block` actions
  * Replaced the output metadata schema with `AnalyzeResponse` (`verdict`, `blocked_by`, `module_errors`, and 10-module `results`)
* Added optional `cache` options (`no_cache`, `no_store`) to `Analyze Input` and `Analyze Output`
* Added structured HTTP error handling (`401`, `402` with `usage_exhausted` / `no_usage`, `422` validation details) and `rebound` on `503`
* Fixed HTTP 429 retry exhaustion extra sleep and prevented sensitive data leakage in logs
* Migrated CI/CD to GitHub Actions and updated Node.js engine to `24.x`
* Updated dependencies:
  * `@elastic.io/component-commons-library`: `4.0.0` -> `4.0.3`
  * `axios`: `1.12.2` -> `1.22.0`
  * `elasticio-sailor-nodejs`: `2.7.6` -> `2.7.9`

### 1.0.0 (October 23, 2025)

* Added `Analyze Input` action
* Added `Analyze Output` action
* Initial component release