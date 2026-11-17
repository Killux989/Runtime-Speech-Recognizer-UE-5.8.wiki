# Events

Bind with **Bind Event to ...** from the Recognizer variable. All events fire on the game thread.

| Event | Parameters | When it fires |
|---|---|---|
| **On Recognized Text Segment** | Recognized Words (String) | Each time a piece of text is recognized. **This is the main event** for commands and subtitles. |
| **On Recognition Finished** | - | All queued audio has been processed (e.g. end of a file). |
| **On Recognition Progress** | Progress (int 0-100) | Progress of the current chunk. Good for loading bars when transcribing files. |
| **On Recognition Error** | Short Error Message, Long Error Message (String) | Something failed (model missing, invalid language, thread errors). Always bind and print this while developing. |
| **On Recognition Stopped** | - | After Stop Speech Recognition completed. |
