# Quick Start: print what the player says

Add this to any actor, for example the player character. Create two variables: `Recognizer` (Speech Recognizer, Object Reference) and `Mic` (Speech Microphone Capture, Object Reference).

```
Event BeginPlay
  -> Create Speech Recognizer                      -> SET Recognizer
  -> Recognizer: Set Streaming Defaults
  -> Recognizer: Set Step Size        (Value = 2000)
  -> Recognizer: Bind Event to On Recognized Text Segment   -> Custom Event "OnHeard"
  -> Recognizer: Bind Event to On Recognition Error         -> Custom Event "OnRecError"
  -> Recognizer: Start Speech Recognition   (On Started -> Custom Event "OnStarted")

OnStarted (Succeeded)
  -> Branch (Succeeded)
      True  -> Create Microphone Capture -> SET Mic
               -> Mic: Start Capture By Name (Speech Recognizer = Recognizer, Device Name = "Default")
      False -> Print String "Recognizer failed to start, check the Output Log"

OnHeard (Recognized Words)
  -> Print String (In String = Recognized Words, Duration = 5)

OnRecError (Short Error Message, Long Error Message)
  -> Print String (Short + ": " + Long, Text Color = red)

Event End Play
  -> Mic: Stop Capture -> Recognizer: Stop Speech Recognition
```

Press Play and speak. Every ~2 seconds the recognized text is printed. `[BLANK_AUDIO]` means the setup works but only silence was heard.

> **Order matters:** start the microphone *after* **On Started** reports success. Audio sent before the recognizer is running is rejected.
