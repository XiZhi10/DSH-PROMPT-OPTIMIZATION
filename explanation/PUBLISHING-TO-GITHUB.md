# Publishing to GitHub

The release payload is a self-contained repository for version 1.0.0. Upload **its contents** as the repository root, not nested under another directory.

## What is included

- Runtime files: `index.js`, `client.js`, `package.json`, `cordis.patch.yml`, `icon.svg`, `LICENSE`
- Runtime localization: `locale/en.json`, `locale/zh.json`
- English documentation: `docs/` (installation, user guide, architecture/privacy, publishing, verification, and the documentation index)
- Tests: `tests/optimizer.test.mjs` and the `test` script in `package.json`
- Publishing helpers: `.gitignore` and `.github/workflows/verify.yml`

No build is needed. Do not add `node_modules`, logs, ZIP archives, environment files, tokens, or API keys to the repository.

## Option A: upload with Git

Run these commands from the repository root, the folder that contains `package.json` (replace the placeholders with your own repository URL):

```sh
git init
git add .
git commit -m "Initial release: Prompt optimizer 1.0.0"
git branch -M main
git remote add origin https://github.com/<your-user>/<your-repo>.git
git push -u origin main
```

If the repository already exists with commits, use its existing remote and branch rather than the `git init` / `remote add` lines.

## Option B: upload with the GitHub website

1. Create an empty repository on GitHub.
2. Choose **Add file → Upload files** (or drag and drop the repository contents).
3. Upload the files and folders at the repository root, preserving `docs/`, `locale/`, `tests/`, and `.github/`.
4. Commit the changes.

The GitHub web uploader does not always include dotfiles when dragging a folder. If `.gitignore` and `.github/workflows/verify.yml` are missing after upload, add them separately or use Git.

## Suggested repository settings

- **Description:** "A DeepSeek Harness plugin that optimizes composer prompts with the current session model."
- **Topics:** `dsh`, `dsh-plugin`, `deepseek-harness`, `prompt-optimizer`, `prompt-engineering`
- **License:** MIT (the `LICENSE` file is already at the repository root).
- **Visibility:** your choice. `private: true` in `package.json` prevents accidental npm publishing; it does not control GitHub repository visibility.

## Make a release

1. On GitHub, open **Releases → Draft a new release**.
2. Create a tag such as `v1.0.0` and title the release "Prompt optimizer 1.0.0".
3. GitHub automatically offers **Source code (zip)** and **Source code (tar.gz)** for the tag. A separate compiled artifact is not required; this bundle is plain JavaScript and has no build step.
4. Optionally attach a ZIP of the extracted-ready folder as a release asset only if you want a named download. Do not commit that ZIP into the repository.

## Test the actual download path

After pushing, use **Code → Download ZIP** on the GitHub repository page (or download a release asset), extract it, and install the extracted folder through **Plugins → Add plugin → Local directory**. Confirm that:

1. the extracted folder contains `package.json` at its root;
2. the **Prompt optimizer** row becomes enabled/active;
3. the **✦ Optimize prompt** button appears in a conversation composer;
4. a short real prompt can be optimized and applied;
5. `node tests/optimizer.test.mjs` passes if Node.js 20+ is available.

The workflow in `.github/workflows/verify.yml` runs the Node tests on pushes and pull requests. It only runs the dependency-free tests; it does not launch DSH or call a model.

## Updating a published release

1. Update the repository files together with the version in `package.json`.
2. Update the English guides under `docs/` (and any separate documentation copy you maintain) so they do not drift.
3. Run `node tests/optimizer.test.mjs`.
4. Commit, tag a new semantic version, and publish release notes that call out any DSH compatibility change.

The repository itself does not store credentials or an API key. Users still need a working DSH installation and model access.
