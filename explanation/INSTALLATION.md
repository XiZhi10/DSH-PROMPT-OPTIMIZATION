# Installation and first run

## Requirements

- **DeepSeek Harness:** version `0.3.0-rc.5` or a compatible 0.3.x release. The manifest declares `engines.dsh` as `^0.3.0-rc.5`; 0.4.0 and later are outside that range.
- **A working DSH model configuration:** either a model selected for the current session or a configured DSH default model. The same account, network access, and model quota that DSH uses for normal chat are required.
- **No separate dependencies:** no Node.js installation, package-manager command, build step, or environment variable is needed for normal use. Node.js 20+ is only needed to run the optional source tests.

> Prompt optimizer is a DSH plugin, not a standalone app. Downloading it does not install DSH, configure a model, or create an API key.

## Install from a GitHub download

1. On the repository page, choose **Code → Download ZIP**.
2. Extract the ZIP to a permanent folder on your computer. Do not try to install from inside the ZIP preview.
3. Open the extracted folder and confirm it contains `package.json`, `index.js`, `client.js`, and `cordis.patch.yml` at the same level. If the archive contains one top-level folder (for example `dsh-prompt-optimizer-1.0.0`), use that folder.
4. In DSH, open **Plugins** and choose **Add plugin → Local directory** (labels may be localized, for example **插件 → 添加插件 → 本地目录**).
5. Select the extracted folder that contains `package.json`.
6. In the installed plugin list, make sure **Prompt optimizer** is enabled. If it is present but off, switch it on.
7. Return to a conversation. The composer toolbar should show **Optimize prompt**, or **优化提示词** in the Chinese UI. On narrower windows the visible label becomes a short `Polish` / `优化` label beside the sparkle icon.

The DSH profile links to the selected local directory by path. Keep the extracted folder in place; moving or deleting it later will break the installation. To relocate it, install again from the new path.

## Confirm the installation

1. Open or focus a conversation composer.
2. Click **Optimize prompt** (✦).
3. The **Optimize prompt** dialog should open with focus in **Original prompt**.
4. Enter a short prompt, optionally choose a focus, and click **Optimize**. The dialog first shows an indeterminate progress indicator and then an editable **Optimized prompt**.
5. Make sure the result is what you expect. To put it into the composer, click **Replace draft** and confirm if asked. Nothing is sent automatically; use the composer's normal Send action when you are ready.

If the model is unavailable, the dialog reports the failure and leaves your draft unchanged. See the troubleshooting table below.

## Updating

1. Download the newer release and replace the contents of the installed folder (or install the new folder from a different location).
2. If the UI does not pick up the new files immediately, disable and re-enable the **Prompt optimizer** row in the Plugins page, or reload the DSH window.
3. If the new release raises its `engines.dsh` requirement, update DSH to a compatible version before enabling it.
4. Recheck the button and run one real optimization after an update.

## Uninstalling

Open **Plugins**, find **Prompt optimizer**, and choose **Uninstall** (or disable the row to keep the files but remove the UI). The plugin stores no prompts, results, or settings of its own. Your current composer draft and conversation history remain managed by DSH.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No **Optimize prompt** button | Confirm the plugin row is enabled and active. Reload the window or open another conversation. The button is contributed to the conversation composer toolbar and needs a rendered session composer. |
| Installation is refused with an incompatible-version message | The running DSH version is outside `^0.3.0-rc.5`. Use DSH 0.3.x compatible with this release, or a release of the plugin that declares support for your DSH version. |
| "No model is available" | Select a model for the current session, or configure a DSH default model. Then try again. |
| Authorization error | The optimizer endpoint is available only to the local owner on a loopback address and requires the normal DSH web authentication. Open the DSH window supplied by DSH rather than copying the API URL to another browser or host, then refresh. |
| Model error, timeout, or cut-off output | Retry, switch to a faster or available model, or shorten the original prompt. A 120-second request times out. The previous draft and any earlier unused result remain available. |
| The plugin disappeared after moving folders | DSH stores the local installation as a link. Reinstall from the folder's current path. |
| A copied draft or slash command changed after applying | **Replace draft** and **Append to draft** write the whole draft as plain text through the host's `setDraft`. Inline references, quote blocks, and slash-command chips lose their special behavior. This is intentional and is warned about before applying. |

For behavioral details and limits, continue with [USER-GUIDE.md](USER-GUIDE.md). For the security model, see [ARCHITECTURE-AND-PRIVACY.md](ARCHITECTURE-AND-PRIVACY.md).
