# Commands and Language Utilities

Static functions, no target. Category: *SpeechRecognizer | String* and *SpeechRecognizer | Language*.

## Find Best Matching Command
**Find Best Matching Command** (Recognized Text, Commands: String[], Threshold: float = 0.75) > bool, Out Command Index: int, Out Similarity: float

Finds which command was said anywhere in the recognized text. The text is lowercased, and punctuation plus Whisper tags such as `[BLANK_AUDIO]` or `(music)` are removed. Matching is fuzzy:

- **Single word** ("fireball"): compared with every spoken word, and with neighbouring words joined, so "fire ball" still matches.
- **Phrase** ("open door"): each word is matched in order, with filler words allowed in between, so "please open *the* door" matches.

Returns `true` if the best match reaches **Threshold** (0 = anything, 1 = exact words only). **Out Command Index** is the array index of the matching command (-1 if none); **Out Similarity** is its score.

| Command type | Recommended threshold |
|---|---|
| Long words and phrases | 0.8-0.85 |
| Short words (heal, go) | 0.9-1.0 |

## Other utilities
| Node | Description |
|---|---|
| **Compute Levenshtein Similarity** (Base String, Candidate String) > float | Similarity 0-1 between two whole strings (case-insensitive, trimmed). Building block for custom matching. |
| **Get Language Code** (Language) > String | `En` > `"en"` |
| **Get Language Full Name** (Language) > String | `De` > `"German"`. Also works in packaged builds. Useful for language dropdowns. |
