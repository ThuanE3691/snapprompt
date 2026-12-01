<div align="center">
  <img src="assets/logo.png" alt="SnapPrompt logo" width="76" height="76" />
  <h1>SnapPrompt</h1>
  <p><strong>Capture any part of your screen and ask Claude — or send it straight to Claude Code.</strong></p>
  <p>Native desktop app for Windows, macOS, and Linux (built with Tauri 2 &amp; Rust).</p>
  <p>
    <a href="https://getsnapprompt.com">Website</a> ·
    <a href="https://getsnapprompt.com/download">Download (3-Day Free Trial)</a> ·
    <a href="https://getsnapprompt.com/docs">Docs</a> ·
    <a href="https://getsnapprompt.com/changelog">Changelog</a> ·
    <a href="https://github.com/ThuanE3691/snapprompt/issues">Report a Bug</a>
  </p>
</div>

---

![SnapPrompt quick answer beside a screen capture](assets/quick-answer.png)

## Why SnapPrompt

It was released to fix my pain points. Even in the AI era, when I want to research something with AI, I still have to capture it, highlight or edit it in another app, and then paste it into Claude. Sometimes those extra steps make me not want to research at all

Asking an AI about what is on your screen usually takes six steps across three apps: take a screenshot, open an editor, blur sensitive data, save a file, open a chat or terminal, and paste (or troubleshoot terminal clipboard quirks).

**SnapPrompt** collapses that routine into one global shortcut and a question:

1. Press `Ctrl+Shift+1` (or `Ctrl+Shift+2` for Full capture; `Control+Shift+1/2` on macOS).
2. Select a region, pick a window (`Space`), or capture the full screen (`F`).
3. Type your question and read the streamed answer right beside the capture — or send it straight to a **Claude Code** session in your project folder.

## Key Features

- **Quick Answer beside the capture**: Streamed answers right next to what you captured, running in safe mode (no tools, no file access). Ask follow-ups, annotate the image and ask again, or expand into a full reading view.
- **Send to Claude Code (with live diffs & Undo)**: Pick a project folder and permission level (*Ask first*, *Edit files itself*, or *Plan only*). Watch every file read, file edit, and command in a docked session panel. When files change, a **Changes** column opens beside the panel with live diffs so you can **Keep changes** or **Undo** all edits back to how the files were before the session started.
- **Offline OCR & text selection**: Recognize and select text directly inside any capture (`Alt+S`) using your OS OCR engine (**Windows OCR** + optional local **Xiaomi-OCR-0** on Windows, **Apple Vision** on macOS, **Tesseract OCR** on Linux). Nothing is uploaded for OCR.
- **Annotation & pixel-destructive redaction**: Draw boxes, arrows, highlights, numbered steps, and crop right on the capture (`Alt+A`) or in the full editor (`Alt+E`). **Blur** (`B`) and **Pixelate** (`X`) destroy the underlying pixels before the image leaves the app, and **Auto-redact** detects emails, phone numbers, card numbers, API keys, and tokens locally in one click.
- **Multi-page captures**: Attach up to 10 captures in one send (`Alt+N`) — handy for pairing a UI bug with DevTools console output or desktop + mobile viewports.
- **Capture shelf**: Every capture leaves a thumbnail on a small shelf at the bottom left of the screen. Ask about it later, Quick Edit it, drag it into another app as a PNG, or select several to ask about them as one multi-page capture. With **Capture first**, `Ctrl+Shift+1` puts the region straight on the shelf. The shelf hides itself when left alone and is emptied when the app quits.
- **Screen recording**: Record a region, window, or monitor to MP4 (H.264) with system audio (`Ctrl+Shift+R`). A small control pauses, stops and saves, or discards the recording, and recordings show up in History and Gallery.
- **Bring your own AI provider**: Uses your existing **Claude Code CLI** sign-in by default (SnapPrompt stores no AI passwords or keys). Also supports **Ollama** (100% local vision models), **OpenAI Codex CLI**, **GitHub Copilot CLI**, and **ChatGPT desktop** (macOS).
- **Local History & Gallery**: Search past captures and questions locally, filter by the AI provider that answered, with configurable auto-delete schedules (immediately after send, 24 hours, or 7 days).

## Screenshots

| Capture overlay | Annotate & ask follow-up | General settings |
| :---: | :---: | :---: |
| ![Capture overlay](assets/capture-overlay.png) | ![Annotate and ask again](assets/annotate-and-ask.png) | ![Settings](assets/settings.png) |

## Platforms & Requirements

| OS | Supported | Download |
| --- | --- | --- |
| **Windows** | Windows 10 or 11 (64-bit) | NSIS installer (`*_x64-setup.exe`) |
| **macOS** | macOS 12.3 (Monterey) or newer (Apple Silicon & Intel) | `.dmg` (`*_aarch64.dmg` / `*_x64.dmg`) |
| **Linux** | Linux x64 (tested on Ubuntu 22.04, X11 & Wayland) | `.AppImage` (self-updating) or `.deb` |

- **macOS note**: The app is currently ad-hoc signed and not yet notarized by Apple. On first launch, open **System Settings → Privacy & Security → Open Anyway**, then grant **Screen Recording** and **Accessibility** permissions and restart SnapPrompt.
- **Linux note**: Requires WebKitGTK 4.1, an AppIndicator library, and Tesseract for OCR (declared automatically by `.deb`; install separately for `.AppImage`). On Wayland, capture uses your desktop's region picker and global shortcuts use the GlobalShortcuts portal (or bind `snapprompt --capture` in your desktop settings).
- **AI account**: SnapPrompt does not include Claude or AI credits — it uses your own CLI sign-in (or local Ollama).

Download installers from **[getsnapprompt.com/download](https://getsnapprompt.com/download)**.

## Privacy & Security

- Captures remain on your computer until you press **Send**.
- Blurred and pixelated areas are permanently removed from the image pixels before sending, copying, or saving.
- OCR and Auto-redact run locally on your machine.
- Folders with `.claude` or `.mcp.json` require explicit folder trust before hooks or MCP servers run in a Claude Code session.
- Managed teams can lock settings, allowed permission levels, and blocked command prefixes with an [organization policy](https://getsnapprompt.com/docs/organization-policy).

## Pricing & Licensing

- **Free trial**: 3 days, no payment details required.
- **Perpetual license**: **$19 one-time** (+ applicable tax) for up to **3 computers**, including **1 year of updates**.
- **Optional renewal**: **$9/year** (+ applicable tax) only if you want versions released after your updates window ends. Every version released at or before your window ends keeps working indefinitely.
- **Refunds**: Full 14-day refund for any reason.

See full details at **[getsnapprompt.com/pricing](https://getsnapprompt.com/pricing)**.

## Issues, Feedback & Support

- Found a bug or have a feature request? [Open an issue](https://github.com/ThuanE3691/snapprompt/issues/new/choose).
- Need help with a license or billing? Visit **[getsnapprompt.com/contact](https://getsnapprompt.com/contact)** or **[getsnapprompt.com/license](https://getsnapprompt.com/license)**.
- Read guides and comparisons at **[getsnapprompt.com/blog](https://getsnapprompt.com/blog)** and **[getsnapprompt.com/docs](https://getsnapprompt.com/docs)**.

---

<sub>This repository is the public home for SnapPrompt documentation, issue tracking, and feedback. The SnapPrompt desktop application is commercial closed-source software.</sub>
