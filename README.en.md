<div align="center">
  <img src="media/orvyn-cover.png" alt="ORVYN identity with intersecting mint and silver rings" width="100%">
  <h1>ORVYN | أورفن</h1>
  <p>Your personal assistant on the Windows desktop</p>
  <p><a href="README.md">العربية</a> · <strong>English</strong></p>
  <p><a href="../../releases">Downloads and releases</a> · <a href="#privacy-and-control">Privacy</a> · <a href="CHANGELOG.en.md">Changelog</a></p>
</div>

## Part of your day

ORVYN brings tasks, notes, and conversations into a focused Arabic desktop workspace. Its interactive island sits at the top edge of your display for quick task entry and agent status. A system tray icon keeps the application within reach.

## Features

- **Independent interactive island** with expandable activity, task access, pause and resume controls, and monitor selection.
- **Tasks with user approval**, priorities, scheduled reminders, and daily summaries.
- **Local memory** for searchable, editable notes and projects.
- **Activity history** showing actions, results, and errors.
- **Multiple conversations** with search, history, and code formatting.
- **Arabic-first interface** with right-to-left layout and reduced motion and transparency options.

## Version 0.2.0 preview

The upgrade adds independent Ollama, llama.cpp, and OpenAI API connections, a searchable model catalog, default model selection, and per-connection request, context, and output limits. Connection credentials are stored in Windows Credential Manager.

Cloud requests include a review step, estimated cost, explicit cost approval, and content checks before responses are displayed. A local MCP bridge supports permission-controlled task counts and task proposals that await approval in ORVYN.

**This is a preview build.** Controlled provider tests and a Windows credential storage test passed. Live model connections, final interface checks, and fullscreen island hiding still need verification. See the [changelog](CHANGELOG.en.md).

## Download and install

1. Open [Releases](../../releases) and choose an available version.
2. Download the attached installer. The preview package is named `ORVYN-Setup-v0.2.0-x64.exe`.
3. Run the installer, follow the setup steps, and launch ORVYN from the Start menu.
4. Add a connection in model settings to use conversations.

The package targets Windows x64. Initial builds and tests used Windows 11 with WebView2. WebView2 setup may need internet access. The installer is currently unsigned. Verify its source and checksum and follow Windows security guidance.

Tasks and notes work without a language model. Conversations require a configured local server or an authorized OpenAI API account, subject to account eligibility and parental permission where applicable.

## Privacy and control

- Conversations, tasks, and memory are saved in a local SQLite database without additional database encryption.
- Exports contain your saved information and should be kept private.
- The message and selected context are shown before transmission to the chosen provider. Cloud requests are sent to OpenAI.
- Task proposals received through MCP await local approval before activation.
- Background operation follows your settings. “Quit ORVYN” stops the application completely.

## Languages

This product page is available in Arabic and English. The application currently uses an Arabic interface. A full English interface is planned for future development.

## Rights

ORVYN is proprietary software. This page contains product information and approved distribution materials. Source code and brand rights are reserved. Third-party components retain their respective licenses.

The cover is brand artwork.
