# Prompt optimizer — English documentation

Prompt optimizer (`dsh-prompt-optimizer` 1.0.0) is a local plugin for DeepSeek Harness (DSH). It adds an **Optimize prompt** button to the conversation composer and rewrites the current prompt with the session's selected model. The result is shown in an editable field and never changes your draft until you apply it.

This folder contains the English documentation for Prompt optimizer 1.0.0. The complete, self-contained repository payload includes the same guides under `docs/`.

## Start here

| I want to… | Read |
| --- | --- |
| Install the plugin from a GitHub download and confirm it works | [INSTALLATION.md](INSTALLATION.md) |
| Learn the controls, modes, limits, and confirmation dialogs | [USER-GUIDE.md](USER-GUIDE.md) |
| Understand the model call, local routing, permissions, and data handling | [ARCHITECTURE-AND-PRIVACY.md](ARCHITECTURE-AND-PRIVACY.md) |
| Upload the repository to GitHub and make a release | [PUBLISHING-TO-GITHUB.md](PUBLISHING-TO-GITHUB.md) |
| See what was tested, how, and what remains unverified | [VERIFICATION.md](VERIFICATION.md) |

## At a glance

- **Product:** a DeepSeek Harness bundle, not a standalone application.
- **Compatibility:** DSH `^0.3.0-rc.5` (0.3.x); see [INSTALLATION.md](INSTALLATION.md) for the exact range.
- **Runtime dependencies:** none outside the DSH services and React provided by DSH.
- **Interface languages:** Simplified Chinese and English, following the DSH locale.
- **Model cost:** each optimization makes one additional model request through the configured provider.
- **Writes to the conversation log:** none from this plugin; it adds no messages, commands, tools, or injected context.
- **Local files written by the plugin:** none. Prompt text is held in memory only while the dialog is open.

## Quick start

1. Download or clone the repository, or extract its GitHub ZIP file.
2. In DSH, open **Plugins → Add plugin → Local directory** and select the extracted folder that contains `package.json`.
3. Enable **Prompt optimizer** if it is not already enabled.
4. Open a conversation and look for **Optimize prompt** (or **优化提示词** in the Chinese UI) in the composer toolbar.

No build step or third-party runtime package is required. The model configured for the session (or the DSH default) must be available.

## License

The plugin is released under the MIT License. The license text is included in the repository root as `LICENSE`.
