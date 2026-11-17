# Choosing a Model

| Model (English Only) | Download | Speed (CPU) | Accuracy | Best for |
|---|---|---|---|---|
| Tiny / Tiny Q5_1 | 75 / 31 MB | Fastest | Low | Prototyping, low-end hardware |
| **Base Q5_1** | ~57 MB | Fast | Good for commands | **Recommended default for voice commands** |
| Small Q5_1 | ~180 MB | ~3-4x slower than Base | Clearly better | Accents, noisy rooms, dictation |
| Medium Q5_0 | ~515 MB | Slow on CPU | High | Dictation with GPU |
| Large V3 Turbo Q5_0 | ~550 MB | Needs GPU | Best | High-quality transcription |

- **English Only** models are more accurate than multilingual ones of the same size. Choose **Multilingual** only if you need other languages, Auto detection or translation.
- **Quantized (Q5/Q8)** models are smaller and faster with nearly the same accuracy. Prefer them.
- **Distil** models are English-only distilled versions: fast, good for dictation.
- **Custom**: set Model Download Custom Name (e.g. `ggml-medium.en-q5_0.bin`) under Advanced settings.
