# Toast for Mac

Toast records meetings you choose and turns them into transcripts and notes you can search and share. It also offers system-wide Fn dictation with local speech recognition and optional formatting.

**[Download Toast 1.2 · Build 48 for Mac](https://github.com/HuanchenBao/Toast-public/releases/download/v1.2-build.48/Toast-1.2-build-48-macOS.dmg)**

[Release notes](https://github.com/HuanchenBao/Toast-public/releases/tag/v1.2-build.48) · [SHA-256 checksum](https://github.com/HuanchenBao/Toast-public/releases/download/v1.2-build.48/Toast-1.2-build-48-macOS.dmg.sha256)

The installer is Developer ID–signed and Apple-notarized. Requires Apple silicon and macOS 26 or later.

## Install and set up

1. Finish any recording and quit Toast.
2. Open the disk image and run **Install Toast.command**. Upgrades preserve your notebook and settings.
3. Open **Start Here.html** on the disk image or **Help → Toast Setup Guide** in the app. Grant the permissions for the features you want to use. Try a fictional meeting before relying on Toast for an important call.

Use Apple Speech for supported meeting transcription or follow the guide to install local Cohere. Cohere is required for Fn dictation. Optional local Qwen handles Standard formatting and Polish. Calendar, ChatGPT, and email sharing use accounts you connect yourself. Enhanced notes and Ask send relevant meeting text to OpenAI when used.

## Build 48

**Polish** is an opt-in setting under **Settings → Dictation**. It can shorten and rephrase dictation in the original language, with a local check for consequential changes and a Standard fallback. Both modes also repair clear sentence boundary errors. **Tools → Copy Original Dictation** keeps the original available for ten minutes.

[Report a bug or share feedback](https://github.com/HuanchenBao/Toast-public/issues). Include your Toast build, macOS version, and steps to reproduce. Keep private meeting material out of public reports.
