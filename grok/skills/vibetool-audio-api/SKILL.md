---
name: vibetool-audio-api
description: Turn text into speech (MP3) with the VibeTool AI Audio Generator API (app.vibetool.org) through its MCP server or REST API, using the customer's own vt_ API key and plan. Use when the user mentions VibeTool audio or voice generation, the AI Audio Generator API, text-to-speech or narration with a vt_ API key, X-Vibe-Api-Key, choosing voices and speech models, speaking with a cloned voice, or connecting an AI agent to VibeTool text-to-speech.
---

# VibeTool AI Audio Generator API

Text to speech with many voices and models, including the customer's own cloned voices on plans that include cloning. The customer subscribes to a plan, makes one API key in the dashboard, and uses it from code (REST) or from an AI agent (MCP). Every call uses the customer's plan and the key's limits.

- Dashboard: https://app.vibetool.org/dashboard/ai-audio-generator-api (tabs: Voice studio, Library, My voices, API keys & usage, MCP & skills, Documentation)
- MCP server: `https://app.vibetool.org/mcp/audio`, header `Authorization: Bearer vt_...`
- REST: `POST https://app.vibetool.org/api/v1/text-to-speech`, header `Authorization: Bearer vt_...` or `X-Vibe-Api-Key`
- Guide: https://app.vibetool.org/mcp

## Step 0: get access without exposing the key

1. Ask for the key only through the customer's usual secret route: an environment variable such as `VIBETOOL_API_KEY`, a git-ignored `.env`, or the MCP client's own header setting. Do not ask them to paste it into the chat. Never print it, log it or write it into a committed file.
2. No key yet? The customer needs an active plan, then: dashboard, tab "API keys & usage", "Generate API Key". It is shown once. "Regenerate" replaces the old key. Agents cannot do this.
3. Prefer the MCP tools when the `vibetool-audio` server is connected (see `references/mcp.md`). Otherwise use the REST API (`references/rest-api.md`).

## Workflow

1. **Check the account.** MCP `get_account_status`: plan active, expiry, key limits.
2. **Pick a model and a voice.** `list_speech_models` (ids, languages, audio-tag support) and `list_voices` (search by `name`). Customers with cloning also have `list_my_voice_clones`; use a clone's `voice_id` like any other voice.
3. **Prepare the text** with `references/scripting.md`: short sentences, punctuation for pauses, numbers written as they are spoken. Up to 5000 characters per call; split longer scripts into paragraphs and join the clips.
4. **Speak.** `synthesize_speech` returns an MP3 URL. Use `stability` (lower = more expressive) and `similarity_boost` only when needed.
5. **Check** by opening the URL. Find earlier audio with `list_my_audio`.
6. **Handle errors** using `references/troubleshooting.md`.

## Rules that are easy to get wrong

- **One key, one product.** A key made in the Audio dashboard works on the Audio server only; it is refused on the image and SFX servers.
- **Every call counts.** Calls count toward the key's per-minute limit and optional daily quota; the MCP server also caps speech calls at 20 a minute per key. Do not regenerate the same line repeatedly. Do not loop on failures.
- **Use ids from the lists.** Voice and model ids come from `list_voices` / `list_speech_models`. Do not invent them.
- **Cloned voices are private and consent-based.** Only use a clone the customer owns. Creating, recreating or deleting a clone needs recordings and consent and is done in the dashboard (My voices), not by agents. Never imitate a real person without their permission.
- **Do not retry a plan or limit error** (402, 429): tell the user what it means and what they can do.
- **No destructive actions.** There are no tools that delete audio or clones, change keys, billing or the plan.

## Before you finish

- The key is read from configuration and appears nowhere in the diff, logs or chat.
- Every REST call checks `ok` and handles 401, 402, 403, 422 and 429 with a clear message.
- The user knows what only they can do: make or regenerate the key, renew the plan, clone a voice.

## Reference files

- `references/mcp.md`: connecting, tools and what they return
- `references/rest-api.md`: REST routes, parameters, responses and code samples
- `references/scripting.md`: writing text that sounds natural, models and settings
- `references/troubleshooting.md`: errors and limits
