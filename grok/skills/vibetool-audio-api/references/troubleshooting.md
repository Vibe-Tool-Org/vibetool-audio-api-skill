# Troubleshooting

Run `get_account_status` first when anything is refused.

| Symptom | Cause | What to do |
|---|---|---|
| 401, "Missing API key" / "Invalid or revoked" | No key, wrong key, or a key from another product | Check the header (`Authorization: Bearer vt_...`). Make or regenerate the key in the Audio dashboard. |
| 402, "plan behind this API key is not active" | The plan ended or was refunded | The customer renews at app.vibetool.org. Do not retry. |
| 403, "not allowed from here" | The key has allowed IPs or sites and this caller is not on the list | The customer edits the restrictions or uses an allowed machine. |
| 429, per-minute limit | Too many calls | Wait 60 seconds. Reduce parallel calls. |
| 429, daily quota | The key's daily quota is used | Wait until tomorrow, or the customer raises the quota. |
| `rate_limited` from `synthesize_speech` | More than 20 speech calls a minute on the key | Slow down. |
| Validation message (text empty or over 5000, stability out of range) | Bad input | Fix the input (see `mcp.md`). |
| "The generation service is busy or unavailable" | The speech service is overloaded | Try again in a minute. Do not loop. |
| Voice not found or unavailable | Wrong `voice_id`, or a clone that is not ready | Take ids from `list_voices` or `list_my_voice_clones` (status must be ready). In the dashboard, My voices, use Recreate voice. |
| Empty `list_my_voice_clones` | The plan has no cloning or no clones were made | Cloning is made in the dashboard, tab My voices. |

If a key may have leaked, the customer regenerates it in the dashboard at once (this revokes the old one).
