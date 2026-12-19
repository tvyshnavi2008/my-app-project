# AI Collaboration Rules

This repository is the shared source of truth for project requirements and implementation.

## Before changing code
1. Read `README.md`, `docs/PRODUCT_BRIEF.md`, and `docs/DEVELOPMENT_ROADMAP.md`.
2. Inspect the existing codebase and report what exists before proposing changes.
3. Preserve all non-negotiable product rules, especially one active language profile per learning session and isolated progress/memory per language.
4. Explain the proposed files and approach before large architectural changes.
5. Do not silently replace the approved Flutter + Unity + secure backend direction.

## Safe change workflow
- Make focused changes on a feature branch when practical.
- Do not delete or overwrite user work without explicit approval.
- Do not commit secrets, API keys, credentials, private user data, or raw voice recordings.
- Keep AI/voice provider secrets on the server; use short-lived tokens.
- Add tests for language switching, progress isolation, assessment validation, and script/input handling.
- Report files changed, tests run, test results, known limitations, and any manual steps.
- Ask before adding paid services, incurring costs, deploying, or changing production data.

## Product constraints to protect
- Indian and international languages are first-class catalogue entries.
- Multiple saved language profiles are supported, but only one is active in a learning session.
- Switching languages must never mix or reset progress, vocabulary, assessments, or teacher memory.
- Never silently change the device's system keyboard.
- AI feedback alone must not award mastery or unlock levels; backend assessment logic controls progression.
- Respect explicit consent for microphone, selfie/avatar likeness, and optional data storage.
- Keep accessible captions/text alternatives and data-saving/performance settings.

## Collaboration between ChatGPT and Claude
- Both assistants should use this GitHub repository as the shared project reference.
- Conversation histories do not automatically synchronise. Put durable decisions, requirements, and implementation notes in repository files.
- Before each task, check the latest repository state to avoid conflicting edits.
- Prefer pull requests or clearly described commits for substantial changes.
