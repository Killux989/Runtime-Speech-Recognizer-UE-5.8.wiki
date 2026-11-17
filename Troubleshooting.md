# Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Nothing is printed when speaking | Open **Window > Output Log**, filter `LogRuntimeSpeechRecognizer`. You should see *Microphone capture started* and then *Processed audio data...* every step. If capture started but nothing is processed, the mic was started before **On Started** succeeded. |
| Only `[BLANK_AUDIO]` | Recognition works but hears silence. Check the selected microphone (Get Available Input Devices), the Windows microphone privacy settings and input volume. |
| Start Capture returns false | No microphone found, or the Audio Capture plugin is disabled. |
| Setter returns false | The recognizer is running. Stop it first. |
| "Language identification failed" | The chosen language isn't supported by the model. English Only models only support English. |
| "Automatic language detection failed" | Language = Auto requires a Multilingual model. |
| Model download fails | Usually a VPN, firewall or network issue reaching huggingface.co. Download the file manually (see [[Installation and Model Setup]]). |
| Packaged game: "Language model loading failed" | Check that `/RuntimeSpeechRecognizer/LanguageModels` is in *Additional Asset Directories to Cook*. |
| Commands trigger by accident | Raise the Threshold, use longer command words, or call Clear Audio Data after a command. |
| Commands are missed | Lower the Threshold slightly, add the words to the Initial Prompt, try a larger model, print **Out Similarity** to tune. |
