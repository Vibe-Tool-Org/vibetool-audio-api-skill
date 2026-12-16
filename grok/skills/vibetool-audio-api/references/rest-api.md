# REST API

Base `https://app.vibetool.org`. Auth: `Authorization: Bearer vt_...` or `X-Vibe-Api-Key: vt_...`. JSON in and out.

| Method and path | Use |
|---|---|
| `GET /api/v1/models` | Speech models and the default |
| `GET /api/v1/voices?name=&page=&per_page=` | Voices (add `all=1` for the full list) |
| `GET /api/v1/voices/categories` | Voice categories |
| `POST /api/v1/text-to-speech` (short: `POST /api/tts`) | Speak text, returns an MP3 URL |
| `GET /api/v1/musics` | Music tracks list |
| `GET /api/v1/voice-clones`, `POST /api/v1/voice-clones`, `DELETE /api/v1/voice-clones/{id}`, `POST /api/v1/voice-clones/{id}/recreate` | Your cloned voices (plans with cloning) |

## Text to speech

Body: `text` (required, 1 to 5000), `voice_id`, `model_id`, `stability` (0 to 1), `similarity_boost` (0 to 1), `download` (true returns the MP3 bytes instead of JSON).

```bash
curl -X POST https://app.vibetool.org/api/v1/text-to-speech   -H "Authorization: Bearer $VIBETOOL_API_KEY" -H "Content-Type: application/json"   -d '{"text":"Welcome back to the channel.","voice_id":"pNInz6obpgDQGcFmaJgB","model_id":"eleven_turbo_v2_5"}'
```

Response `201`: `{"ok":true,"id":1,"url":"...","audio_url":"...","voice":"...","model":"...","media":{...}}`. Failures: `{"ok":false,"error":"..."}`.

```python
import os, requests
r = requests.post("https://app.vibetool.org/api/v1/text-to-speech",
    headers={"Authorization": "Bearer " + os.environ["VIBETOOL_API_KEY"]},
    json={"text": "Welcome back to the channel.", "model_id": "eleven_turbo_v2_5"}, timeout=60)
data = r.json()
if not data.get("ok"): raise RuntimeError(data.get("error"))
print(data["audio_url"])
```

Keep the key on the server side. Voice cloning (`/voice-clones`) needs a plan that includes it, 1 to 5 recordings (MP3, WAV or M4A up to 10 MB each, one clear speaker, 1 to 3 minutes), and the speaker's consent; errors: `403 not_allowed`, `403 no_slots`, `422` for bad audio. Cloning is a dashboard action, not an agent action.

## Status codes

`201` made. `401` no key. `403` invalid, inactive or expired key, or IP or site not allowed. `402` the plan behind the key is not active. `400` or `422` invalid input or the speech service refused. `429` per-minute limit or daily quota.
