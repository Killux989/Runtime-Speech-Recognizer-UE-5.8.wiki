# Recognition Settings

All setters return `bool` (true = applied) and only work while the recognizer is **stopped**. To change settings live: **Stop Speech Recognition > Set ... > Start Speech Recognition**.

| Node | Default | What it does / recommended values |
|---|---|---|
| **Set Streaming Defaults** | - | Preset for live microphone input (no context, single segment, 32 max tokens, audio context 768). **Call first**; it overwrites all other settings. |
| **Set Non Streaming Defaults** | - | Preset for whole files / long recordings (Whisper defaults). Also overwrites everything. |
| **Set Recognition Parameters** (Parameters) | - | Sets every setting at once from the struct (see below). |
| **Get Recognition Parameters** > struct | - | Current settings, e.g. to fill a settings menu. |
| **Get Streaming / Non Streaming Defaults** > struct | - | The preset values as a struct (static). |
| **Set Step Size** (ms) | 5000 | How much audio is collected before each recognition. **1000-2000** for commands (fast), 3000-5000 for dictation (more accurate). |
| **Set Language** (Language) | English | Spoken language. `Auto` detects it (multilingual models only, slower). |
| **Set Translate To English** (bool) | false | Outputs English text for any spoken language. Multilingual models only. |
| **Set Num Of Threads** (int) | 0 | CPU threads. 0 = automatic (up to 6). Lower it if the game stutters. |
| **Set Initial Prompt** (String) | empty | Text Whisper expects, e.g. `"Fireball, heal, teleport."`. **Greatly improves recognition of game words and names.** |
| **Set No Context** (bool) | false | If true, previous text is not used as context. True is better for unrelated short commands. |
| **Set Single Segment** (bool) | false | Force one text segment per step (streaming). |
| **Set Max Tokens** (int) | 0 | Max tokens per segment, 0 = unlimited. |
| **Set Audio Context Size** (int) | 0 | 0 = model default (best quality). Smaller values are faster but less accurate. |
| **Set Temperature To Increase** (float) | 0.4 | Temperature step when decoding falls back. -1 disables fallback (faster). |
| **Set Entropy Threshold** (float) | 2.4 | Rejects repetitive/garbled output (like OpenAI's compression ratio threshold). |
| **Set Suppress Blank** (bool) | true | Suppress blank outputs. |
| **Set Suppress Non Speech Tokens** (bool) | false | Suppress non-speech tokens (music notes, sound descriptions). |
| **Set Beam Size** (int) | -1 | Beam search width (only with temperature 0). Higher can be more accurate but is slower. |
| **Set GPU Acceleration** (bool) | true | Use Vulkan GPU (see [[Performance and GPU]]). Falls back to CPU if no Vulkan GPU is found. Applies on next start. |
| **Set GPU Device ID** (int) | 0 | Which GPU to use. Invalid IDs fall back to the first GPU. |
| **Set Speed Up** (bool) | false | Kept for compatibility. **Has no effect** in this version (removed from whisper.cpp). |

## Speech Recognition Parameters struct
Use **Get Recognition Parameters > Break** to read and **Make > Set Recognition Parameters** to write all settings at once. Fields match the setters above:

| Field | Type | Field | Type |
|---|---|---|---|
| Num Of Threads | int | Temperature To Increase | float |
| Language | enum | Entropy Threshold | float |
| Translate To English | bool | Suppress Blank | bool |
| Step Size Ms | int | Suppress Non Speech Tokens | bool |
| No Context | bool | Beam Size | int |
| Single Segment | bool | Initial Prompt | String |
| Max Tokens | int | Use GPU | bool |
| Speed Up | bool (no effect) | GPU Device Id | int |
| Audio Context Size | int | | |
