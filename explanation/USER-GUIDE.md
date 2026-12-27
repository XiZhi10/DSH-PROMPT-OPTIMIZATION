# User guide

## Opening the optimizer

The conversation composer toolbar has a **✦ Optimize prompt** button. On narrow layouts the full label is replaced by `Polish` or `优化` beside the sparkle. Clicking it opens a centered modal dialog. If the composer already contains a draft, that text is copied into **Original prompt**; the composer itself is not changed.

The original prompt is limited to **12,000 characters** and the optional requirements to **600 characters**. Counters are shown beside each label. Text is not silently cut off when you paste: going over a limit highlights the counter, marks the field invalid, and clicking **Optimize** shows an explicit message asking you to shorten it.

## The optimization form

1. Review or edit **Original prompt**. You can also paste a prompt into an empty field without putting it in the composer first.
2. Choose one **Optimization focus**. The setting you pick changes the instruction sent with the prompt:

| Focus | What it emphasizes |
| --- | --- |
| **Auto** | Picks appropriate improvements for the task; does not force a template. |
| **Clearer** | Removes ambiguity and organizes the request so the task and expected output are easy to follow. |
| **More specific** | Adds useful context, constraints, steps, examples, and acceptance criteria; real gaps stay as clearly marked placeholders. |
| **More concise** | Removes repetition and filler while keeping essential requirements. |
| **Technical** | Makes stack, inputs and outputs, edge cases, and acceptance checks explicit without inventing environment details. |
| **Writing** | Clarifies audience, purpose, tone, length, structure, and quality expectations. |

3. Optionally fill **Extra requirements**. Examples: "For new users, output JSON, keep it under 300 words." These instructions are applied by the optimizer when they do not conflict with its editing rules.
4. Click **Optimize**, or press `Ctrl+Enter` on Windows/Linux or `⌘+Enter` on macOS while in the original-prompt or extra-requirements field.

The dialog does not send a chat message. It calls the current session's selected model, or DSH's default model when the session has no recorded selection. The model call is a separate request and consumes the configured provider's quota. The plugin makes no automatic model calls in the background; a request starts only after you click **Optimize**.

## While optimizing

An indeterminate progress bar, a short source preview, and a **Cancel optimization** button replace the form. Press **Cancel optimization** to abort the request and return to the form with your source text intact. A previous unused result, if one exists from an earlier run, remains available through **View result**.

The request times out after 120 seconds. If the answer is cut off, empty, or the provider reports an error, the dialog shows a localized error and returns to the editable form. Your draft is still unchanged.

## Reviewing and editing the result

The **Optimized prompt** field is an ordinary editable text area, with a counter showing the original and current lengths. Edit it freely before applying. You can also:

- **Copy** — put the current result on the clipboard. The button briefly changes to **Copied**.
- **Adjust again** — return to the form to change the source, focus, or extra requirements. The result is kept, not discarded. A **View result** button appears in the form so you can return without re-running the model.
- **Replace draft** or **Append to draft** — put the result into the composer (see below).

Starting another optimization does not clear the previous result until a new result succeeds. If the new run fails or is cancelled, the earlier result remains reachable from **View result**.

## Applying a result to the draft

**Replace draft** writes the result as the entire composer draft. **Append to draft** puts the result after a non-empty current draft, separated by one blank line; when the composer is empty, it behaves like replacement.

These actions use the host's plain-text draft replacement. They are **not recorded as an undoable edit step**, and they rewrite the whole draft. As a result, inline reference chips (for example `@file`), quote replies, and slash-command chips lose their special behavior. Attachments are managed separately by DSH and are not removed by this plugin.

If the composer draft is non-empty and applying would change it, clicking either apply action opens an inline confirmation. The confirmation states that the draft will be rewritten as plain text and cannot be undone:

- The focused, safe choice is **Keep draft**. Activating it leaves the composer untouched and returns focus to the result.
- The explicit confirmation is **Replace anyway** or **Append anyway**. Only this choice writes the draft.
- `Esc` cancels the confirmation first. A second `Esc` reaches the close-protection confirmation described next.

A plain-text / non-undoable warning is also visible in the result view whenever the current composer draft is non-empty.

## Closing, discarding, and cancelling

- **Close button, backdrop click, or `Esc` with no unused result** closes the dialog. If a request is still running, it is aborted.
- **Close button, backdrop click, or `Esc` with an unused result** asks before discarding it. The focused choice is **Keep editing**; choosing **Discard and close** closes the dialog and loses that result. The composer draft is unaffected either way.
- **Session switch or unmount** aborts the request and closes the pending dialog. Returning to the previous session does not reopen a stale dialog.
- All dialog state is local and in memory. Closing the dialog discards the in-panel result and mode choices, but never changes the draft unless you confirmed an apply action.

## Keyboard and accessibility

- `Tab` moves through the dialog; focus is trapped inside it. `Shift+Tab` goes the other way.
- `Esc` cancels an open inline confirmation. Otherwise, when an unused result exists, it opens the discard confirmation; when there is no unused result, it closes the dialog.
- Focus starts in **Original prompt**. It moves to the meaningful control for the loading and result states, returns to the field after a confirmation is cancelled, and returns to the toolbar button when the dialog closes.
- Controls have accessible names; the prompt and extra fields are labelled; character counters are associated with their fields; over-limit fields set `aria-invalid`; progress and status use appropriate live/status roles.
- The dialog has `role="dialog"` with `aria-modal="true"`, a title, and a description. Focus-visible outlines are defined for all buttons and fields.
- The layout adapts below 760 px and uses a bottom-sheet style below 560 px. Animations are disabled under `prefers-reduced-motion`.
- The interface text follows DSH's locale and is supplied in Simplified Chinese and English.

## Limits and caveats

- One optimization = one extra model request. Model capability, quotas, latency, and output characteristics depend on the configured provider.
- The optimizer is instructed to preserve intent and avoid inventing facts, but LLM output is not guaranteed. Review it; placeholders may be present when the source lacks essential details.
- Prompt instructions are not a hard security boundary. Treat text embedded in a source prompt with the same caution as any model output.
- No automatic sending, no agent tools, no slash commands, and no conversation log entries are added by the plugin.
- Only the Web conversation composer is extended. The plugin does not provide a standalone window or a CLI command.
