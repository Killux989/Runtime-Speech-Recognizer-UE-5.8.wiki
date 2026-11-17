# How It Works

```
Microphone (Speech Microphone Capture)
      |  raw audio, any sample rate/channels
      v
Speech Recognizer -- buffers audio for "Step Size" ms --> Whisper model (worker thread)
      |
      v
On Recognized Text Segment (game thread) --> your Blueprint: print, match commands, trigger gameplay
```

- The recognizer is a **UObject**. Create it once, keep it in a variable, and reuse it. Starting it loads the model (this can take a second), so don't start and stop it for every sentence.
- Audio can come from anywhere: the built-in microphone nodes, a file, voice chat. **Process Audio Data** accepts any sample rate and channel count and converts automatically.
- All events fire on the **game thread**, so spawning actors, VFX and UI from them is safe.
- Settings can only change while the recognizer is **stopped**. Setters return `false` otherwise.
