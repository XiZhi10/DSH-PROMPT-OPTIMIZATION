# Verification record

This record describes what was actually checked for Prompt optimizer 1.0.0, and what was not.

## Verification environment

- **DSH:** `0.3.0-rc.5`, Windows Desktop
- **UI:** Chinese locale, dark-theme preference, desktop window 1282 × 821
- **Model used for the real runs:** `deepseek-account / deepseek-flash`, reasoning effort `high`
- **Repository checked:** `program` (the same bundle files are present in the workspace root)

## Installation and registration

- Installing the local bundle returned `application: "applied"` with `warnings: []`.
- The plugin row `include:prompt-optimizer` reported `enabled: true` and `fiberPhase: "active"`.
- Live client registrations:
  - `conversation.input.left` → `prompt-optimizer-trigger`, order 30, active
  - `conversation.input.overlay` → `prompt-optimizer-panel`, order 30, active
- The Plugin Manager showed the localized title **提示词优化**, its description, version `v1.0.0`, and the README detail content.
- The installed profile entry links to `D:\插件`. That live installation was used for the UI checks below.

## Real UI checks (Windows UI Automation)

1. **Entry and prefill:** The composer toolbar exposed a labelled **优化提示词** button. Opening it showed the optimizer dialog with focus in **原提示词** and the current draft prefilled.
2. **Form and validation:** All six focus buttons reported their pressed state and the focus hint changed with selection. The extra-requirements field accepted input. **开始优化** was disabled while the source was empty and enabled after typing. Setting the source to 12,001 characters showed `12,001 / 12,000 字符` without truncation; starting showed the explicit error `提示词过长，请控制在 12,000 字符以内。` and made no request.
3. **Real model call:** On real prompts the plugin called the configured model and returned a structured Chinese prompt. Loading state, source preview, progress indicator, and editable result appeared. The final-version run produced `21 → 126 字符`.
4. **Editing:** Editing the result text updated the counter and the value that would be applied.
5. **Result preservation:** **重新调整** returned to the form while keeping the result. **查看优化结果** restored the same result and counter. A new run did not clear the earlier result until a new result succeeded.
6. **Apply confirmation:** With a non-empty composer draft, **替换草稿** opened the inline `alertdialog` `要替换当前草稿吗？这会把它重写为纯文本，且无法撤销。` The focused safe choice was **保留草稿**. Enter on it left the draft untouched and returned focus to the result. A second Replace, then Tab to **确认替换** and Enter, closed the dialog, updated the composer, and returned focus to **优化提示词**.
7. **Close protection:** With an unused result, Escape first opened `要放弃这次优化结果吗？它还没有应用到草稿。` with **继续编辑** focused. Enter returned to the result; Tab to **放弃并关闭** and Enter discarded the result and closed the dialog. The draft was unchanged.
8. **Confirmation visibility:** After moving the confirmation outside the scroll container, the result dialog measured `[470,172,660,516]`; warning text was at y=503, the confirmation alertdialog at `[491,535,618,81]`, the focused **保留草稿** button at y=575, and the footer at y=638. All were inside the dialog.
9. **Cancellation:** Activating **取消优化** while a request was in flight returned to the form with `已取消优化。`, kept the original prompt, and ignored the late response.
10. **Session switch:** With the dialog open, switching to another sidebar session and back did not reopen the dialog; the trigger reported `aria-expanded=false`. The request was aborted on unmount.
11. **Cleanup:** Every test draft was cleared; no chat message was sent; no dialog or temporary CUA window remained.

The Chinese UI labels above correspond to **Optimize prompt**, **Original prompt**, **Optimize**, **Adjust again**, **View result**, **Replace draft**, **Keep draft**, **Replace anyway**, **Continue editing**, **Discard and close**, and **Cancel optimization** in the English UI.

## Automated tests

`node tests/optimizer.test.mjs` passes **11/11** using the Node runtime shipped with DSH, both in the workspace source and in the extracted-download folder. Coverage:

- system instructions for all six focuses, wrapping of prompt/extra requirements, and whole-output code-fence cleanup;
- request validation, session/default model selection;
- streamed text, block-end-only text, cancellation, truncation, empty result, and error finishes;
- bundle manifest, localized metadata, icon presence and SVG constraints;
- browser factory registration of both slots, equal EN/ZH dictionary key sets, token-only component styles, and no import of forbidden DSH Client packages.

The GitHub workflow runs the same dependency-free Node test file on Node 22.

## Download-path check

A simulated GitHub download was exercised on 2026-12-27:

1. The complete `program` folder was archived with ZIP compression, including dotfiles, `.github/`, docs, locale files, and tests.
2. The archive was extracted to a fresh temporary directory.
3. All **18 files** in the upload folder and extracted copy were compared by relative path, byte length, and SHA-256: **0 differences**.
4. `node tests/optimizer.test.mjs` was run from the extracted folder: **11/11 passed**.
5. The temporary archive and extraction directory were removed afterwards.

This confirms the downloadable archive contains the same complete, self-consistent bundle. The live DSH install above was performed from the workspace root rather than from the extracted copy; a separate fresh-profile installation from the ZIP was not performed. The ZIP is generated by GitHub from the uploaded repository, so the actual public repository/ZIP has not been tested because no GitHub account, remote, or upload was provided.

## Code-level checks

- The component style block uses 18 DSH theme variables (`--dsw-alias-*` and `--dsw-shadow-lv3`), all defined by the installed DSH theme CSS (including both palette definitions). No hex, `rgb()`, or `hsl()` literal color syntax appears in the style block.
- Status text uses primary/secondary label colors over state-colored tints; state colors remain on icons, borders, and tinted backgrounds. The dialog shadow uses the host's `--dsw-shadow-lv3`.
- Below 760 px the full trigger label hides and a short visible text label (`Polish` / `优化`) remains. At 560 px and below the layout uses bottom-sheet alignment, full-width action rows, reduced padding, and shorter fields.
- Under `prefers-reduced-motion: reduce`, entry, spinner, and progress animations are disabled.
- Focus management covers initial focus, phase transitions, a Tab trap inside the modal, Escape cancellation of confirmations, safe-choice focus, and focus return on close.
- Raw model error details are not inserted into the Chinese UI; known error codes map to localized messages.
- The optimizer styles are installed from the plugin's `ctx.effect` into `document.head` and removed by its disposer, so the toolbar button is styled before the dialog is first opened.

## Not verified

- **Screenshots:** the CUA screenshot API in this environment repeatedly returned `WINDOW_CHANGED: The window size changed during capture; capture the window again`, including after background restore, a maximize/restore cycle, and a CUA helper restart. No screenshot-level visual confirmation exists; visibility/layout claims come from UI Automation bounds/focus and the CSS.
- **Light theme:** only dark was exercised live. Light-theme support is checked at the token/code level.
- **Narrow viewport/touch:** not exercised live; responsive behavior is a CSS-level check.
- **Copy and Append:** the Copy button was not clicked live (to avoid overwriting the user's clipboard), and Append was not run separately live. Append shares the confirmed `setDraft` path used by Replace.
- **Inline references, quote replies, and slash-command chips:** not constructed live; the warning and confirmation cover them, but those data shapes were not exercised end to end.
- **Provider error variants:** no-model, timeout, provider errors, and empty-result UI paths were not individually triggered live; the Host classification is covered by unit tests and the browser mapping is code-reviewed.
- **Icon pixels:** the SVG is valid, self-contained, 36 × 36, and exported correctly in the manifest, but its final rendered pixels in Plugin Manager were not visually confirmed because screenshots were unavailable.
- **GitHub itself:** no repository was created, pushed, or tagged in this environment.

## UX review

An independent UI/UX expert review was run twice. The first round identified medium issues around overwrite safety, result preservation, silent paste truncation, dark shadow color, small-text contrast, mixed-language error detail, stale dialog resurrection, and the icon-only narrow trigger. All were fixed and re-verified. A follow-up review found that the new inline confirmation could be placed inside a scrolled body; moving it to a pinned region above the footer resolved that finding. The final review reported no remaining high/medium issue or substantiated regression.
