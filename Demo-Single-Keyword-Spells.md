# Demo: Single Keyword Spells

**Goal:** the player says *"fireball"*, *"heal"* or *"shield"* anywhere in a sentence ("ok, fireball!") and the matching spell is cast.

## Variables (on the player character)
| Name | Type | Default |
|---|---|---|
| Recognizer | Speech Recognizer (Object Ref) | - |
| Mic | Speech Microphone Capture (Object Ref) | - |
| Spells | String array | `fireball`, `heal`, `shield` |
| SpellThreshold | Float | 0.85 |

## Setup
```
Event BeginPlay
  -> Create Speech Recognizer -> SET Recognizer
  -> Recognizer: Set Streaming Defaults
  -> Recognizer: Set Step Size (1500)                 <- short step = fast reaction
  -> Recognizer: Set No Context (true)                <- every spell is independent
  -> Recognizer: Set Initial Prompt ("Fireball. Heal. Shield.")   <- teaches Whisper your words
  -> Recognizer: Bind Event to On Recognized Text Segment -> "OnHeard"
  -> Recognizer: Start Speech Recognition (On Started -> "OnStarted")

OnStarted (Succeeded) -> Branch -> Create Microphone Capture -> SET Mic
  -> Mic: Start Capture By Name (Recognizer, "Default")
```

## Matching and casting
```
OnHeard (Recognized Words)
  -> Find Best Matching Command
        Recognized Text = Recognized Words
        Commands        = Spells
        Threshold       = SpellThreshold
  -> Branch (Return Value)
      True -> Switch on Int (Out Command Index)
               0 -> CastFireball
               1 -> CastHeal
               2 -> CastShield
             -> Recognizer: Clear Audio Data (true, true)   <- avoid casting twice from the same audio

CastFireball (custom event / function)
  -> Spawn Actor from Class (BP_FireballProjectile)
        Location = Get Actor Location + Get Actor Forward Vector x 150 + (0,0,50)
        Rotation = Get Control Rotation
    (or: Spawn System at Location with a fire Niagara system)
```

> **Why it works well:** single-word commands are compared with each spoken word separately, so surrounding speech doesn't hurt. The initial prompt makes Whisper spell your words correctly, and the threshold absorbs small mistakes like "fireballs" or "firebol".

> **Short words need stricter thresholds.** "heal" vs "feel" differ by only one letter. Use a second Find Best Matching Command call with Threshold 0.95 for short words, or choose longer, distinctive spell names.

## Variant: push-to-talk
```
Key V Pressed  -> Mic: Start Capture By Name (Recognizer, "Default")
Key V Released -> Mic: Stop Capture -> Recognizer: Force Process Pending Audio Data
```
