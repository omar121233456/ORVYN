# Changelog

## 0.2.0 — Preview

- Independent Ollama, llama.cpp, and OpenAI API connections.
- Searchable model catalogs and default model selection.
- Windows Credential Manager storage, replacement, and removal of keys.
- Request, input, output, and context limits.
- Paid request review and cost estimates before submission.
- Response cancellation and content checks in the OpenAI path.
- A local MCP bridge for task summaries and proposals awaiting approval.
- Changes to reduce idle interface updates and improve fullscreen detection.

### Validation and limitations

Eighteen Rust tests and a separate Windows credential storage test passed, and an NSIS installer was built. Provider protocols were tested against controlled local mock servers. Live conversations, final interface verification, and fullscreen hiding need further validation. The installer is unsigned. ChatGPT subscription sign-in is not enabled in this release.

## 0.1.0 — Initial version

Arabic desktop interface, independent island, system tray menu, tasks and approvals, activity history, notes, projects, and a local Ollama conversation connector.
