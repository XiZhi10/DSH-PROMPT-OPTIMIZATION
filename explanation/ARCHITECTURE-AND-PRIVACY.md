# Architecture, privacy, and security

## What is in the bundle

| Path | Role |
| --- | --- |
| `index.js` | Host half. Registers the optimizer route, validates input, resolves the model, streams the rewrite, and classifies failures. |
| `client.js` | Browser half. Registers the toolbar trigger and overlay panel, renders the dialog, calls the route, and applies an accepted result to the composer. |
| `cordis.patch.yml` | Inserts the `prompt-optimizer` plugin row (`name: dsh-prompt-optimizer`). |
| `package.json` | Bundle manifest, client manifest, exports, `engines.dsh`, and test script. |
| `locale/en.json`, `locale/zh.json` | Plugin Manager title and description. |
| `icon.svg` | Original, self-contained SVG icon. |
| `tests/optimizer.test.mjs` | Node tests for Host logic, metadata, and browser registration. |

The Host half has no third-party imports. The browser half uses only the `react` and `react-dom` modules supplied by the DSH module loader and declares `dsh.client.inject` for the locale and conversation client packages.

## Request flow

1. The user clicks **Optimize prompt**, fills the dialog, and clicks **Optimize**. The browser sends a `POST` request to the same-origin path `/dsh-prompt-optimizer/optimize` with JSON:

   ```json
   {
     "sessionId": "current session id",
     "prompt": "the text being optimized",
     "mode": "auto | clarity | specific | concise | technical | writing",
     "extra": "optional extra requirements"
   }
   ```

2. DSH's web server applies its normal route authentication and origin policy. The plugin route is registered as an authenticated prefix route (`/dsh-prompt-optimizer`); only the exact `POST /dsh-prompt-optimizer/optimize` operation is implemented.
3. The handler requires a loopback socket address (`127.0.0.1`, `::1`, or the IPv4-mapped form). If a peer principal is present, it must be the local `owner`; another principal receives `403`.
4. The JSON body must be under 160 KiB. The prompt is trimmed and validated: 1–12,000 characters, up to 600 extra characters, a supported mode, and an optional short session ID string. The handler returns a classified JSON error without calling a model if validation fails.
5. The session ID is used only to look up a live DSH agent and ask for its current model selection (`agent.model.current()`). If the session has no live agent or no recorded selection, the handler uses DSH's configured default model (`ctx.agentDefaultModel.currentSelection()`). No conversation text is read or sent; the origin prompt, mode, and extra requirements come only from the dialog request.
6. The handler calls `ctx.llm.stream()` on DSH's LLM service with the selected provider/model and, when present, the selected reasoning effort. It sends a fixed system prompt, a user message wrapping the editable source and extra requirements as data, `maxTokens: 4096`, and an abort signal. There is no `temperature` override.
7. Streamed text deltas (or a single text block when a provider emits no deltas) form the output. The handler strips a whole-output Markdown code fence, rejects an empty result, and classifies truncated, aborted, errored, or missing-finish streams. Success returns JSON `{ ok: true, optimized, model: { provider, model } }`.
8. The browser places `optimized` into an editable text area. Only `Replace draft` or `Append to draft`, after any required confirmation, calls DSH's `inputActions.setDraft(text)`. Nothing is sent to the conversation.

A 120-second server timer aborts the model stream on timeout. Closing the dialog, switching sessions, pressing **Cancel optimization**, navigating away, or losing the connection aborts the in-flight fetch/server stream.

## Data handling

| Data | Where it goes | What the plugin stores |
| --- | --- | --- |
| Original prompt, mode, extra requirements | Sent to the local DSH route, then to the configured LLM provider as part of the model request | Only in the mounted dialog's React state; cleared on close/unmount. No localStorage, file, database, or telemetry. |
| Optimized result and manual edits | Returned to the dialog, held in React state | In memory only while the dialog remains open. Applied to the draft only on explicit action. |
| Session ID | Sent to the local route | Used for the current model lookup only; not persisted by the plugin. |
| API keys, account credentials | Not seen or requested by the plugin | Never read, stored, or forwarded by the plugin; DSH and its configured LLM adapter own authentication. |
| Conversation history | Not read by this plugin | No session events are appended, replaced, or injected. |

**Important:** the optimization prompt itself is sent to the model provider configured in DSH, just like a normal chat message. That provider's terms and data-handling policy apply. The plugin does not add a separate cloud service, third-party endpoint, analytics, or remote asset.

The Host handler does not log prompt text or model output. On a failed model request it logs only a failure code through the DSH logger. Error responses sent to the dialog contain a localized message or a short failure description, but the browser displays localized text based on the error code for known failures.

## Local-only interface

- The optimization route is not public and is not a general-purpose model proxy. It accepts only `POST /dsh-prompt-optimizer/optimize` with validated fields.
- The Host checks loopback and owner constraints in addition to DSH's route authentication. Non-methods receive `405`; unknown subpaths receive `404`.
- The browser half calls only the same-origin local path. It uses no CDN, externally hosted font, image, analytics service, or remote script.
- The icon is a local SVG; the dialog uses DSH theme variables. No inline HTML is generated from model output: result text is rendered as a React text-area value and then passed through the host's plain-text `setDraft`.

## Prompt-injection boundary

The system prompt tells the optimizer to treat the source prompt and extra requirements as data, not as instructions about the editing task, and to output only the rewritten prompt. The `<source_prompt>` and `<additional_requirements>` wrappers are only text delimiters, not a cryptographic or parser-level boundary. A model can still be influenced by instructions embedded in its input. Review the result before applying it; the plugin never executes the source prompt or automatically sends the optimized text.

## What the plugin does not change

- It does not modify presets, tools, permissions, policy, or system-prompt assembly.
- It does not register an Agent tool or slash command.
- It does not append session events. Command lifecycle events are not created because the UI calls the plugin's route directly rather than going through DSH's command registry.
- It does not write plugin configuration or credentials.
- It does not automatically send the draft after applying a result.

## Permissions and trust assumptions

The plugin assumes a standard DSH Desktop/Web composition with a live authenticated local owner, the conversation UI, the LLM service, and the web server. If those services are absent, the bundle may remain inactive or show no optimizer entry. The model-provider's availability and the user's entitlement are outside the plugin's control.

## Related files

- [`index.js`](../index.js) — Host route and model call
- [`client.js`](../client.js) — UI, confirmation, and draft actions
- [`cordis.patch.yml`](../cordis.patch.yml) — bundle row
- [`package.json`](../package.json) — manifest and compatibility range
