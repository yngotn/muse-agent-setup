---
name: ai-second-opinion
description: AI Second Opinion: use another AI model as a reviewer for Muse's work at no cost, instead of the user relaying prompts between AIs by hand.
---

# AI Second Opinion

Use another AI model as a reviewer for Muse's work, at no cost, instead of the user relaying prompts between AIs by hand.

## Pattern

- Muse drafts or solves first, with the user's context and facts.
- The second model critiques the draft, or produces an independent alternative answer to the same problem.
- Muse compares, verifies anything factual against sources, and integrates only what survives checking. The second model's word is never final.

## Default route: Gemini free API

- Call `python3 ~/workspace/custom-connectors/custom.gemini/bin/gemini_call.py ask --model gemini-3.5-flash-lite "..."` per `~/workspace/custom-connectors/custom.gemini/CONNECTOR.md`.
- Package the prompt so it stands alone: the task, the needed facts, and what kind of feedback is wanted (errors, missing cases, a different approach).
- Free tier only. Never send personal information, names, school details or private documents, because free-tier inputs may be used to improve Google models.
- On 503, fall back to `gemini-3.1-flash-lite`. On 429, stop and tell the user the daily or per-minute quota is reached.
- Token saving (user request 2026-11-24): the helper counts each day's calls from the usage log, warns from 15 calls a day and blocks at 40 unless `--force` is passed. Keep prompts lean, send only the excerpt being reviewed, and skip the second opinion for routine short answers.

## Claude route

- The Anthropic API connector `custom.anthropic` exists but its key has not yet passed a live call (401 on 2026-11-24, re-entry with Bearer placement requested). Do not rely on it until a `models` call succeeds.
- For a specifically Claude opinion at no cost, use the Claude free plan in the browser: open claude.ai in a browser task, let the user sign in with their free account, paste the packaged prompt, and bring the reply back. The free plan has a rolling usage window of about 5 hours, so reserve this for cases where Claude specifically adds value.
- Never build or use account rotation to extend free quotas. That violates provider terms and risks bans.

## When to use

- Checking a solution or explanation before delivering it, especially mathematics and other verifiable subjects.
- Getting an alternative viewpoint on an essay, plan or decision.
- Not for routine short answers where a second pass adds nothing.
