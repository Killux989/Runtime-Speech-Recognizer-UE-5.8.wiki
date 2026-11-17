# Performance and GPU

- **Initial Prompt** is the biggest single accuracy gain for game vocabulary and invented names.
- **Step Size** controls latency: smaller is faster but uses more CPU per second of audio.
- If the game stutters, lower **Num Of Threads** to 2-4.
- Keep one recognizer running and use **Stop/Start Capture** to mute. Restarting recognition reloads the model.
- The CPU path requires **AVX2** (any CPU from 2013 or later).

## GPU (Vulkan, Windows/Linux)
- Included and on by default (**Set GPU Acceleration**).
- Players need no extra install; any GPU driver with Vulkan support works, otherwise the CPU is used.
- The log line `ggml_vulkan: Found N Vulkan devices` confirms it.
- GPU mainly pays off for Small models and larger.
- The Vulkan SDK is only needed by developers who build from the repository source or regenerate the shaders after updating whisper.cpp (`Scripts/GenerateVulkanShaders.ps1`). Without the generated shaders, the plugin builds CPU-only.
