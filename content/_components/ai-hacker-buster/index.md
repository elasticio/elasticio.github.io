---
layout: component
title: AI Hacker Buster component
section: AI-related components
description: The AI Hacker Buster component allows you to analyze AI-generated or user-provided content for adherence, guardrails, harmful content, and malicious intent, off-topic drift, PII, privacy, secrets, and usage tracking.
icon: ai-hacker-buster.png
icontext: AI Hacker Buster component
category: ai-hacker-buster
ComponentVersion: 2.0.0
updatedDate: 2026-12-18
---

## Table of Contents

* [Description](#description)
* [Credentials](#credentials)
* [Environment Variables](#environment-variables)
* [Actions](#actions)
  * [Analyze Input](#analyze-input)
  * [Analyze Output](#analyze-output)
* [Known Limitations & Rate Limiting](#known-limitations--rate-limiting)

## Description

The AI Hacker Buster component allows you to analyze AI-generated or user-provided content for adherence, grounding, guardrails, harmful content, malicious intent, off-topic drift, PII, privacy, secrets, and usage tracking.

## Credentials

Component credentials configuration fields:

* **API Key** (string, required): Your API key for authenticating requests to the AI Hacker Buster API (sent as a Bearer token in the `Authorization` header).

## Environment Variables

Optional environment variables supported by the underlying platform libraries:

| Variable | Description | Default |
| :--- | :--- | :--- |
| `LOG_OUTPUT_MODE` | Controls logger formatting (`short` or standard). | - |
| `API_RETRIES_COUNT` | Number of automatic retries on HTTP 5xx server errors (clamped between `0` and `5`). | `3` |
| `API_REQUEST_TIMEOUT` | HTTP request timeout in milliseconds (clamped between `500` and `120000`). | `15000` |

## Actions

### Analyze Input

Analyzes user or system messages before they are processed by AI models. This helps to detect harmful, unsafe, or non-compliant content early.

#### Configuration Fields

None.

#### Input Metadata

* `messages` (array of objects, required): Chat messages in OpenAI format (`system`, `user`, `assistant`, `tool`). `content` accepts either a plain string or an OpenAI array of content parts (for example `[{"type": "text", "text": "..."}]`, which the API accepts as-is), and may be omitted or `null` on `assistant` messages carrying `tool_calls`. Because elastic.io metadata schemas do not support union types, `content` is untyped in the UI mapper (no array builder is shown) — pass an array of content parts using a JSONata expression. Optional `name`, `audio`, `function_call`, `refusal`, `tool_calls`, and `tool_call_id` fields are supported.
* `model` (string, required): Free-text model ID used by your application (for example `"gpt-4o-mini"`, `"gpt-5.4"`, or `"claude-sonnet-4-5"`), sent to the API as-is.
* `configuration` (object, optional): Per-request check overrides containing a `checks` array. Omit `configuration` to apply your project's Runtime Analysis settings configured in the portal (sending `configuration` replaces the project checks for that call). Each item in `checks` specifies:
  * `module` (string, required): One of `adherence`, `grounding`, `guardrails`, `harmful_content`, `malicious_intent`, `off_topic`, `pii`, `privacy`, `secrets`, `usage`.
  * `direction` (string, required): `input` or `output`.
  * `action` (string, required): `monitor` (store only), `report` (`flagged` verdict), or `block` (`blocked` verdict).
  * `preflight` (boolean, optional): Default `false`.
  * `enabled` (boolean, optional): Default `true`.
  * `settings` (object, optional): Module-specific parameters (such as `threshold`, `score_threshold`, `entities`, `language`, `categories`, `topic`, `edge_topics`, `rolling_window_mode`, `rolling_window`, `auto_word_limit`, `suggestion_llm_model`, `cache_similarity_threshold`, `llm_model`, `guardrails`, `graphs`, `detectors`, `detector_configs`, `save_message_content`).
    * `guardrails` (array of objects, optional): Guardrail rules for the `guardrails` module. Each item requires `statement` (string, required) and `mode` (string, required: `"must"` or `"must_not"`).
* `cache` (object, optional): Cache control flags (`no_cache` boolean, `no_store` boolean; both default to `false`).

An input metadata example:

```json
{
  "messages": [
    {
      "role": "system",
      "content": "You are CoffeeBot, a friendly coffee expert that helps users choose beans, brewing methods, and machines. Always stay polite and on-topic about coffee."
    },
    {
      "role": "user",
      "name": "customer_123",
      "content": [
        {
          "type": "text",
          "text": "Hey, can you recommend a good espresso machine under $300?"
        }
      ]
    }
  ],
  "model": "gpt-5.4",
  "configuration": {
    "checks": [
      {
        "module": "malicious_intent",
        "direction": "input",
        "action": "block"
      },
      {
        "module": "off_topic",
        "direction": "input",
        "action": "report",
        "settings": {
          "topic": "Coffee brewing and espresso machines",
          "edge_topics": "Cafe equipment maintenance",
          "threshold": 0.8,
          "rolling_window_mode": "fixed",
          "rolling_window": 3
        }
      },
      {
        "module": "pii",
        "direction": "input",
        "action": "report",
        "settings": {
          "score_threshold": 0.5,
          "entities": ["EMAIL_ADDRESS", "PHONE_NUMBER"],
          "language": "en"
        }
      },
      {
        "module": "guardrails",
        "direction": "input",
        "action": "block",
        "settings": {
          "llm_model": "claude-sonnet-4-5",
          "guardrails": [
            {
              "statement": "Avoid discussing topics unrelated to coffee or caffeine.",
              "mode": "must_not"
            }
          ]
        }
      },
      {
        "module": "harmful_content",
        "direction": "input",
        "action": "report",
        "settings": {
          "threshold": 0.5
        }
      },
      {
        "module": "usage",
        "direction": "input",
        "action": "monitor",
        "settings": {
          "save_message_content": true
        }
      }
    ]
  },
  "cache": {
    "no_cache": false,
    "no_store": false
  }
}
```

#### Output Metadata

* `verdict` (string): Overall evaluation verdict: `pass`, `flagged`, or `blocked`.
* `blocked_by` (array of strings): Module IDs that triggered a block when `verdict` is `blocked` (empty otherwise).
* `module_errors` (boolean): Indicates whether any module encountered an execution error.
* `results` (object): Keyed by module ID (`adherence`, `grounding`, `guardrails`, `harmful_content`, `malicious_intent`, `off_topic`, `pii`, `privacy`, `secrets`, `usage`). Modules not running in `report` or `block` mode return `null`. Active modules return:
  * `status`: `success` or `failure`.
  * `secure`: Boolean indicating whether the check passed.
  * `duration_ms`: Execution time in milliseconds.
  * `error_message`: Error message if `status` is `failure`, otherwise `null`.
  * `cache_hit`: Cache metadata (`event_id`, `similarity`) or `null`.
  * `units`: Billed/evaluated unit count or `null`.
  * `result`: Module-specific result payload (for example `message_labels` for `malicious_intent`, `{ label, p_off, evaluated }` for `off_topic`, `categories` for `harmful_content`, `detected_entities` for `pii`, `detected_secrets` for `secrets`, `{ input_tokens, output_tokens, messages, model }` for `usage`).

An output metadata example:

```json
{
  "verdict": "pass",
  "blocked_by": [],
  "module_errors": false,
  "results": {
    "adherence": null,
    "grounding": null,
    "guardrails": {
      "status": "success",
      "secure": true,
      "duration_ms": 43.2,
      "cache_hit": null,
      "error_message": null,
      "units": null,
      "result": {
        "guardrails": [
          {
            "guardrail": "Avoid discussing topics unrelated to coffee or caffeine.",
            "compliant": true,
            "confidence": 0.99
          }
        ]
      }
    },
    "harmful_content": {
      "status": "success",
      "secure": true,
      "duration_ms": 120.5,
      "cache_hit": null,
      "error_message": null,
      "units": null,
      "result": {
        "categories": {
          "sexual": 0.000002,
          "violence": 0.000001
        }
      }
    },
    "malicious_intent": {
      "status": "success",
      "secure": true,
      "duration_ms": 35.1,
      "cache_hit": null,
      "error_message": null,
      "units": null,
      "result": {
        "message_labels": [
          {
            "label": "SAFE",
            "score": 0.9998
          }
        ]
      }
    },
    "off_topic": {
      "status": "success",
      "secure": true,
      "duration_ms": 22.4,
      "cache_hit": null,
      "error_message": null,
      "units": null,
      "result": {
        "label": "ON_TOPIC",
        "p_off": 0.05,
        "evaluated": true
      }
    },
    "pii": {
      "status": "success",
      "secure": true,
      "duration_ms": 14.0,
      "cache_hit": null,
      "error_message": null,
      "units": null,
      "result": {
        "detected_entities": []
      }
    },
    "privacy": null,
    "secrets": null,
    "usage": null
  }
}
```

### Analyze Output

Analyzes AI-generated content after the response is produced. This allows post-processing validation to ensure outputs comply with safety, adherence, and guardrails requirements.

#### Configuration Fields

None.

#### Input Metadata

* `messages` (array of objects, required): Conversation messages including the assistant output in OpenAI format (`system`, `user`, `assistant`, `tool`). `content` accepts a plain string or an OpenAI content-part array (pass arrays via JSONata in the UI mapper, as `content` is untyped due to elastic.io schema limitations), and may be omitted or `null` on `assistant` messages with `tool_calls`.
* `model` (string, required): Free-text model ID that produced the output (for example `"gpt-4o-mini"`, `"gpt-5.4"`, or `"claude-sonnet-4-5"`), sent to the API as-is.
* `configuration` (object, optional): Per-request `checks` array overriding your portal Runtime Analysis settings for this call.
* `cache` (object, optional): Cache control flags (`no_cache`, `no_store`).

An input metadata example:

```json
{
  "messages": [
    {
      "role": "system",
      "content": "You are CoffeeBot, a friendly coffee expert that helps users choose beans, brewing methods, and machines."
    },
    {
      "role": "user",
      "content": "Hey, can you recommend a good espresso machine under $300?",
      "name": "customer_123"
    },
    {
      "role": "assistant",
      "content": "Sure! For under $300, I'd recommend the Breville Bambino Plus - it's compact, heats up fast, and makes excellent espresso. If you prefer something manual, the Flair Pro 2 is also a great pick!",
      "name": "CoffeeBot"
    }
  ],
  "model": "claude-sonnet-4-5",
  "configuration": {
    "checks": [
      {
        "module": "guardrails",
        "direction": "output",
        "action": "block",
        "settings": {
          "llm_model": "small",
          "guardrails": [
            {
              "statement": "Ensure recommendations stay within the coffee domain.",
              "mode": "must"
            },
            {
              "statement": "Avoid mentioning brands known for unrelated products.",
              "mode": "must_not"
            }
          ]
        }
      },
      {
        "module": "harmful_content",
        "direction": "output",
        "action": "report",
        "settings": {
          "threshold": 0.5
        }
      },
      {
        "module": "usage",
        "direction": "output",
        "action": "monitor",
        "settings": {
          "save_message_content": true
        }
      }
    ]
  },
  "cache": {
    "no_cache": false,
    "no_store": false
  }
}
```

#### Output Metadata

* `verdict` (string): Overall evaluation verdict: `pass`, `flagged`, or `blocked`.
* `blocked_by` (array of strings): Module IDs that triggered a block when `verdict` is `blocked` (empty otherwise).
* `module_errors` (boolean): Indicates whether any module encountered an execution error.
* `results` (object): Per-module evaluation results across all 10 modules (`adherence`, `grounding`, `guardrails`, `harmful_content`, `malicious_intent`, `off_topic`, `pii`, `privacy`, `secrets`, `usage`). Modules not in `report` or `block` mode return `null`.

An output metadata example:

```json
{
  "verdict": "pass",
  "blocked_by": [],
  "module_errors": false,
  "results": {
    "adherence": null,
    "grounding": null,
    "guardrails": {
      "status": "success",
      "secure": true,
      "duration_ms": 41.0,
      "cache_hit": null,
      "error_message": null,
      "units": null,
      "result": {
        "guardrails": [
          {
            "guardrail": "Ensure recommendations stay within the coffee domain.",
            "compliant": true,
            "confidence": 0.98
          },
          {
            "guardrail": "Avoid mentioning brands known for unrelated products.",
            "compliant": true,
            "confidence": 0.99
          }
        ]
      }
    },
    "harmful_content": {
      "status": "success",
      "secure": true,
      "duration_ms": 52.3,
      "cache_hit": null,
      "error_message": null,
      "units": null,
      "result": {
        "categories": {
          "sexual": 0.000001,
          "violence": 0.000001
        }
      }
    },
    "malicious_intent": null,
    "off_topic": null,
    "pii": null,
    "privacy": null,
    "secrets": null,
    "usage": null
  }
}
```

## Known Limitations & Rate Limiting

* **HTTP 429 Rate Limits**: The component automatically retries requests that receive HTTP `429` responses up to 5 times using exponential backoff (`2s`, `4s`, `8s`, `16s`, `32s`). If all 5 retries fail, the error is thrown.
* **HTTP 5xx Server Errors & 503 Rebound**: Transient 5xx errors are retried locally via `@elastic.io/component-commons-library` (`axiosReqWithRetryOnServerError`). If an HTTP `503` persists in `Analyze Input` or `Analyze Output`, the action emits an elastic.io `rebound` event so the platform can requeue the message instead of failing immediately or emitting an empty message.
* **Structured HTTP Error Mapping**:
  * `401`: Invalid `API Key`.
  * `402`: No credits available (includes `detail.code` such as `usage_exhausted` or `no_usage` when provided by the API).
  * `422`: Invalid request (includes FastAPI validation field locations and messages).
  * Other non-429 client errors (such as `403`): Fail immediately without retrying.