# Speech Recognizer Nodes

Target: **Speech Recognizer** object unless noted. Node menu category: *Runtime Speech Recognizer*.

| Node | Description |
|---|---|
| **Create Speech Recognizer** > Speech Recognizer | Creates a new recognizer. **Store the result in a variable**, otherwise it is garbage-collected. One recognizer per listener is enough. Static, no target. |
| **Start Speech Recognition** (On Started: event(bool Succeeded)) | Loads the language model and starts the recognition thread. **On Started** fires with `Succeeded` once ready. Fails if already running, stopping, the model is missing, or the language isn't supported by the model. |
| **Stop Speech Recognition** | Stops recognition and frees the model from memory. **On Recognition Stopped** fires when done. To pause a microphone, prefer **Stop Capture** on the microphone instead. It is much faster to resume. |
| **Process Audio Data** (PCM Data: float[], Sample Rate: float, Num Of Channels: int, Last: bool) | Feeds audio into the recognizer. PCM data is 32-bit float, interleaved, range -1..1. Any sample rate and channel count works; it is resampled to 16 kHz mono internally. Audio accumulates until **Step Size** ms is reached, then it is recognized. Set `Last = true` on the final chunk to process the remainder immediately. Not needed when using the microphone nodes, which call it for you. |
| **Force Process Pending Audio Data** | Recognizes the audio collected so far without waiting for the step size. Useful for push-to-talk: call it when the key is released. |
| **Clear Audio Data** (Clear Pending Audio Data: bool, Clear Audio Queue: bool) | Discards buffered audio. Use when switching microphones or after a command fired, so half a sentence isn't recognized again. |
| **Get Is Stopped** / **Get Is Stopping** / **Get Is Finished** > bool | Stopped: not running (settings can be changed). Stopping: shutting down. Finished: all queued audio has been processed. |
| **Get Detected Language** > Speech Recognizer Language | The language detected in the last recognition (with Language = Auto and a multilingual model). Returns `Auto` if nothing was detected yet. |
