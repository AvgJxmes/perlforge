# PerlForge: Perl Studio

**A local-first Perl development studio for iPhone and iPad.**

PerlForge helps Perl developers write, review, organise and safely improve
Perl projects on iOS — without sending their code anywhere by default.

- Developer: James Sun, independent iOS developer
- Platform: iPhone and iPad (native SwiftUI app)
- Status: version 1.0.0 in TestFlight testing and App Store submission preparation

## What PerlForge does

- **Local workspaces and projects** — import folders or ZIP archives, classify
  files, and keep each workspace isolated on the device. Everything is stored
  locally first; there is no account required to use the editor.
- **A Perl editor built for touch** — syntax highlighting, line numbers,
  search and replace, go-to-line, undo/redo, bracket matching, tabs and font
  settings, with deliberate long-line handling and horizontal scrolling.
- **Static pattern audit** — a deterministic on-device analysis of common
  Perl pitfalls, plus a project outline (paths, modules and structure).
  Findings are static evidence only: they are never presented as proof that
  code runs.
- **AI assistance with approval** — optional AI help for generation,
  explanation, auditing and fixes. AI output is always presented as a
  reviewable diff or candidate; nothing overwrites your source without your
  explicit approval, and a snapshot of the previous version is taken first.
  Sensitive-looking values can be redacted before anything is sent, only
  with your consent.
- **Versions and restore** — protected snapshots let you compare and restore
  earlier states of a project.
- **Import and export** — bring in folders, ZIP files and pasted code;
  export a project ZIP for your own records. Exports state plainly when
  tests were **not run**.

## An honest limitation

iOS cannot run a Perl interpreter inside the app, and PerlForge does not
pretend otherwise. Perl syntax checks, test runs and benchmarks are **not**
executed on-device in release 1.0, and unexecuted code is never marked as
passed. Secure execution through a separate backend is planned for a later
release.

## AI providers, and Sign in with ChatGPT

PerlForge offers a built-in AI option and bring-your-own-key support for
official provider APIs (including OpenAI's API, using the Responses API).
API keys live in the iOS Keychain and API billing is separate from any
ChatGPT subscription.

**Sign in with ChatGPT is currently shown as unavailable in the app.**
OpenAI has not yet approved PerlForge for ChatGPT sign-in or for use of a
user's ChatGPT plan, so the app does not simulate a sign-in, ask for a
ChatGPT password, or use any unofficial authentication. If OpenAI approves
eligibility in future, sign-in would use only OpenAI's official browser
authorization flow.

## Privacy

- Local-first: projects, versions and settings stay on your device.
- Credentials are stored in the iOS Keychain.
- Network AI calls happen only for a provider you choose, and only after
  consent; redaction can hide sensitive values first.
- Workspaces are isolated — other projects are never included unless you
  explicitly choose otherwise.

## This repository

This is PerlForge's public information page. The app's source code is not
published here. The App Store link will be added to this page when the app
is publicly released.

Questions and corrections: please open an issue on this repository, or see
the developer profile at https://github.com/AvgJxmes .

© James Sun. PerlForge is an independent product and is not affiliated
with the Perl Foundation or OpenAI.
