# Installation and Model Setup

## Install the plugin
1. Copy the `RuntimeSpeechRecognizer` folder into `YourProject/Plugins/`. The result must be `YourProject/Plugins/RuntimeSpeechRecognizer/RuntimeSpeechRecognizer.uplugin`, with no extra folder level in between.
2. Open the project. On **UE 5.8 / Windows** the included binaries load directly. On other engine versions or platforms the project must be a **C++ project**, and UE rebuilds the plugin from `Source/` the first time it opens.
3. The built-in **Audio Capture** plugin is enabled automatically. The microphone nodes need it.

## Download a language model (one time, in the editor)
1. Open **Edit > Project Settings > Plugins > Runtime Speech Recognizer**.
2. Choose **Model Size** (recommended: `Base Quantized (Q5_1)`) and **Model Language** (`English Only` for English games).
3. Click **Setup Language Model**. The model downloads from Hugging Face and is imported as `/RuntimeSpeechRecognizer/LanguageModels/LanguageModel`.
4. The plugin also adds that folder to *Additional Asset Directories to Cook*, so packaged games include the model automatically.

> **Only one model is used per project.** It is chosen in Project Settings and packaged with the game, and it can't be changed at runtime. After changing the model, click **Setup Language Model** again.

> **Manual install:** if the download fails (VPN or firewall), download the file yourself from `huggingface.co/ggerganov/whisper.cpp` (e.g. `ggml-base.en-q5_1.bin`), place it in `Plugins/RuntimeSpeechRecognizer/Content/`, and click **Setup Language Model**. The plugin uses the local file instead of downloading.
