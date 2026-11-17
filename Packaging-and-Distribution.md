# Packaging and Distribution

- The model asset is cooked automatically (the plugin adds `/RuntimeSpeechRecognizer/LanguageModels` to *Additional Asset Directories to Cook* and disables *Cook Maps Only*).
- The packaged game works fully offline; no download happens at runtime.
- The packaged game includes only the model selected in Project Settings.
- **Android / iOS** (C++ project, Target.cs): UE 5.6+: `bOverrideBuildEnvironment = true; StaticAllocator = StaticAllocatorType.Ansi;`. Mobile builds were not tested for this version.
- **License:** MIT. Keep the `LICENSE` file (and `Source/ThirdParty` licenses) when sharing the plugin.
