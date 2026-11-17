# Demo: Settings Menu (UMG)

| Setting | Widget | Fill / apply with |
|---|---|---|
| Microphone | ComboBox (String) | Fill: **Get Input Device Options**. Apply: **Start Capture By Name** (switches live). |
| Language | ComboBox | Labels: **Get Language Full Name**. Apply: Set Language. |
| Reaction speed | Slider 1000-5000 | Set Step Size. |
| CPU threads | SpinBox 0-16 | Set Num Of Threads (0 = auto). |
| GPU | CheckBox | Set GPU Acceleration. |
| Command tolerance | Slider 0.5-1.0 | Your own float, passed as Threshold to Find Best Matching Command. |

```
Apply button
  -> Recognizer: Stop Speech Recognition
  -> Recognizer: Set Step Size / Set Language / ... (from widgets)
  -> Recognizer: Start Speech Recognition (On Started -> Mic: Start Capture By Name)
  -> Save settings to a SaveGame object (they are not saved automatically)
```

The plugin also ships a ready-made example: `Content/Demo/Widgets/W_RSR_SettingsMenu` (enable *Show Plugin Content* in the Content Browser).
