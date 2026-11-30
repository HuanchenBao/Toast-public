# Toast

Toast is a meeting notebook for Mac. It records meetings you choose, transcribes audio locally, and can turn transcripts into searchable notes with an eligible ChatGPT account you connect.

**[Download Toast 1.2 Beta · Build 11](https://github.com/HuanchenBao/Toast-public/releases/download/v1.2-beta.11/Toast-1.2-build-11-macOS-Beta.dmg)**  
[Full release notes](https://github.com/HuanchenBao/Toast-public/releases/tag/v1.2-beta.11) · [SHA-256 checksum](https://github.com/HuanchenBao/Toast-public/releases/download/v1.2-beta.11/Toast-1.2-build-11-macOS-Beta.dmg.sha256)

The installer is Developer ID–signed and Apple-notarized. **Requires Apple silicon and macOS 26 or later.**

## Install and try it

1. If you already use Toast, finish any recording and quit the app.
2. Open the downloaded disk image and run **Install Toast.command**. It installs Toast in your home Applications folder and preserves your existing notebook and settings.
3. Open **Start Here.html** on the disk image and follow the in-app setup guide. Start with a short fictional meeting so you can check capture and transcription.

## Set up the features you want

- **Recording** needs Microphone access for your voice. macOS may also ask for Screen & System Audio Recording for system audio and snapshots.
- **Call detection** needs Accessibility for Toast. Supported browser calls may also need Automation permission.
- **Enhanced notes and Ask** use your own eligible ChatGPT account. Toast sends relevant meeting text to OpenAI when you use those features.
- **Calendar and email sharing** are optional. Select the calendars you want Toast to read and add your own sender account if you want to share notes by email.

## Build 11 beta notice

Build 11 includes the first-run setup guide, local transcription, and optional ChatGPT and email sharing. Zoom Workplace auto-stop was verified in a live test on an earlier build. Microsoft Teams and Google Meet still need separate live checks. Meeting-chat capture depends on what the call app exposes.

[Read the full Build 11 release notes](https://github.com/HuanchenBao/Toast-public/releases/tag/v1.2-beta.11).

## Send feedback

[Open a GitHub issue](https://github.com/HuanchenBao/Toast-public/issues/new) with your Toast build, macOS version, meeting app or browser, and the steps to reproduce. Keep meeting text, participant details, and credentials out of public reports.
