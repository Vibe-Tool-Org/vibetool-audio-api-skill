# Audio MCP server

Address: `https://app.vibetool.org/mcp/audio`. Plain HTTP POST, JSON-RPC, no sessions. Listing tools and resources needs no key; calling a tool needs the customer's API key (`vt_...`) as `Authorization: Bearer` (or `X-Vibe-Api-Key`). A key from another VibeTool product is refused.

```bash
# Claude Code
claude mcp add --transport http vibetool-audio https://app.vibetool.org/mcp/audio --header "Authorization: Bearer $VIBETOOL_API_KEY"
```

Cursor (`~/.cursor/mcp.json`): `{"mcpServers":{"vibetool-audio":{"url":"https://app.vibetool.org/mcp/audio","headers":{"Authorization":"Bearer ${env:VIBETOOL_API_KEY}"}}}}`

Codex (`~/.codex/config.toml`): `[mcp_servers.vibetool-audio]` with `url = "https://app.vibetool.org/mcp/audio"` and `bearer_token_env_var = "VIBETOOL_API_KEY"`.

The Claude Code plugin (`/plugin marketplace add Vibe-Tool-Org/vibetool-audio-api-skill`, then `/plugin install vibetool-audio-api@vibetool-audio-api`) adds the skill and the connection and asks for the key once.

## Tools

- `get_account_status {}`: `plan_active`, `plan`, `plan_expires_at`, key limits. No key value is returned.
- `list_speech_models {}`: `default_model` and `models` (id, name, languages, features).
- `list_voices {name?, page?, per_page?}` (per_page up to 50): voices with ids, previews and categories. `list_voice_categories {}`.
- `list_my_voice_clones {}`: your cloned voices (`id`, `name`, `voice_id`, `status`), slots and slots used. Empty when the plan has no cloning.
- `synthesize_speech {text, voice_id?, model_id?, stability?, similarity_boost?}`: `text` 1 to 5000 characters, `stability` and `similarity_boost` 0 to 1 (defaults 0.5 and 0.75). Returns `id`, `audio_url`, `voice`, `model`, `format: mp3`.
- `list_my_audio {page?, per_page?}`: speech made with this account, newest first.

Resources: `overview` and `voice-tips`. Prompt: `narrate_script {script, language?}`.

## Results and errors

Success: JSON text plus `structuredContent`. A failed tool has `isError: true` and `{status:false, message, code?}`. Codes: `plan_inactive`, `key_refused` (IP or site not allowed, key expired), `rate_limited` (more than 20 speech calls a minute on this key). HTTP level: `401` + `WWW-Authenticate` for a missing or wrong key or a key of another product; `429` for the key's per-minute limit or daily quota.
