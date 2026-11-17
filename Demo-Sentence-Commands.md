# Demo: Sentence Commands

**Goal:** react to natural phrases like *"could you open the door please"*, allow several ways of saying the same thing, and show the full sentence as a subtitle.

## Variables
| Name | Type | Default |
|---|---|---|
| Phrases | String array | `open door`, `open gate`, `close door`, `follow me`, `come here`, `wait here`, `stop` |
| PhraseActions | Name array (same length) | `Open`, `Open`, `Close`, `Follow`, `Follow`, `Wait`, `Wait` |
| PhraseThreshold | Float | 0.8 |

Several phrases map to the same action through the parallel **PhraseActions** array, so "follow me" and "come here" both trigger `Follow`.

## Setup differences from the spells demo
```
-> Recognizer: Set Step Size (2500)          <- sentences need a bit more audio
-> Recognizer: Set No Context (false)        <- context helps with longer speech
-> Recognizer: Set Initial Prompt ("Open the door. Close the door. Follow me. Wait here.")
```

## Matching
```
OnHeard (Recognized Words)
  -> Set Text (SubtitleTextBlock, Recognized Words)     <- optional: show the sentence
  -> Find Best Matching Command (Recognized Words, Phrases, PhraseThreshold)
  -> Branch (Return Value)
      True -> GET PhraseActions [Out Command Index]  -> Switch on Name
               Open   -> Door: Open
               Close  -> Door: Close
               Follow -> Companion: Set Follow (true)
               Wait   -> Companion: Set Follow (false)
           -> Print String ("Heard: " + Recognized Words + "  (" + Out Similarity + ")")
```

> **Phrase matching ignores filler words.** "open door" matches "hey can you open the big door now", because each command word is matched in order. Keep phrases to the 2-3 key words that identify the intent.

> **Avoid phrases that share all their words** ("open door" / "door open"). Order-based matching treats them as different, but recognition errors can blur them. Distinct verbs work best.

## Free dictation (chat, notes, NPC conversation)
```
-> Set Non Streaming Defaults -> Set Step Size (5000)
OnHeard -> Append (FullTranscript, Recognized Words, " ") -> Set Text (ChatBox, FullTranscript)
```
For long dictation, larger models (Small or Large V3 Turbo) and GPU acceleration noticeably improve accuracy.
