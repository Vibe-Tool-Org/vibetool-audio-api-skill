# Writing text that sounds natural

- **Write for the ear.** Short sentences. Commas and full stops make pauses. Spell numbers, dates and abbreviations the way they are read ("twenty twenty-six", "Doctor Rahman").
- **Length.** One call takes up to 5000 characters. For long scripts split at paragraph ends into chunks of 500 to 1500 characters, speak each, and join the MP3 files in order. Keep the same voice, model and settings for every chunk.
- **Models.** Read `list_speech_models`: some models understand audio tags such as `[whispers]` or `[laughs]` for emotion; others read the tags aloud. Use tags only with models that list the feature. Faster "turbo" and "flash" models are cheaper in time; the newest models are the most expressive.
- **Settings.** `stability` lower (0.2 to 0.4) is more expressive and varied; higher (0.6 to 0.8) is steady and good for narration. `similarity_boost` near 0.75 is a good default; very high values can sound harsh.
- **Language.** Pick a voice and a model that support the language of the text (see the model's `languages`). Mixed-language text sounds best when each part is spoken by a voice that supports it.
- **Check before batching.** Speak one paragraph, listen, then do the rest.
- **Cloned voices** speak like the person who recorded them. Use only your own voice or one you have written permission to use.
