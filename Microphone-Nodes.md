# Microphone Nodes

Uses Unreal's built-in Audio Capture. Category: *Runtime Speech Recognizer | Microphone*.

| Node | Description |
|---|---|
| **Create Microphone Capture** > Speech Microphone Capture | Creates a microphone object. **Store it in a variable**, or it is garbage-collected and capture stops. Static. |
| **Get Available Input Devices** > String[] | Names of all microphones. The **array index is the Device Index** used by Start Capture. Use it to fill a ComboBox in a settings menu. Static. |
| **Start Capture** (Speech Recognizer, Device Index: int = -1) > bool | Starts recording and feeds the audio into the recognizer. `-1` = Windows default microphone. Calling it again while capturing **switches device**. Returns false if no microphone could be opened. |
| **Start Capture By Name** (Speech Recognizer, Device Name: dropdown = "Default") > bool | Same, but the microphone is picked by name from a dropdown on the node. If the name isn't found on the player's PC, it falls back to the default microphone. |
| **Get Input Device Options** > String[] | "Default" followed by all microphone names. Provides the dropdown list above, and can also fill your own UI. Static. |
| **Stop Capture** / **Is Capturing** > bool | Stops recording; the recognizer keeps running, so **Start Capture** resumes instantly. Use this for push-to-talk or muting. |
