# Xiaomi SM6125 common device tree

Common device configuration for Xiaomi SM6125 devices, including Redmi Note 8 (**ginkgo**). Based on the LineageOS SM6125 common tree, branch `lineage-24.0`.

## MistOS additions

- About Phone hardware properties are supplied by the ginkgo-specific product property file.
- Lunaris Dolby libraries and effects are registered in `configs/audio/audio_effects.xml`.
- Dolby audio codec definitions are included by `media/media_codecs_c2.xml`.

## Credits and source

- **LineageOS** — original SM6125 device tree and device configuration: https://github.com/LineageOS/android_device_xiaomi_sm6125-common
- **skenakun** — Lunaris Dolby implementation: https://github.com/skenakun/android_hardware_dolby (branch `lineage-23.2`)
- **Project MistOS** — ROM framework and build system: https://github.com/Project-Mist-OS

Upstream authorship, license notices and copyright headers remain with their original contributors. This repository contains device-side integration; it does not redistribute the Dolby source repository's binaries by itself.

