# AGENTS.md

Claude Code, Antigravity, and other coding agents should use this file as the repository-specific working guide.

## Project Notes

- Python 3.11+ CLI for automated speaking practice.
- Package source lives in `src/kerokero`.
- Tests live in `tests`.
- User profiles and topic data live in `profiles` and `topics`.
- Project metadata and tooling are defined in `pyproject.toml`.

## Working Rules

- Keep changes scoped to the requested task.
- Prefer tests around pure logic before changing recording, transcription, or AI evaluation behavior.
- Follow existing CLI and package patterns before adding new abstractions.
- Do not change public CLI behavior, package metadata, or dependency sets unless the task requires it.
- Do not touch user-generated practice logs or local audio artifacts unless explicitly requested.

## Verification

Prefer the repository check script when doing final verification:

```sh
scripts/check.sh
```

Equivalent targeted commands:

```sh
uv run ruff check .
uv run pytest
```

If `uv` is unavailable, say so and do not silently switch tooling without noting it.

## Safety

Require human approval before:

- Installing, removing, or upgrading dependencies.
- Publishing to PyPI or changing release metadata.
- Running workflows that call external AI APIs.
- Running microphone, audio-device, or Whisper-heavy flows as part of verification.
- Modifying local profile data in a way that changes the user's practice setup.

Do not run destructive git or filesystem cleanup commands.

## Good First Agent Tasks

- Add or repair tests for deterministic logic.
- Fix lint issues.
- Improve CLI error handling.
- Refactor small internal helpers when tests already cover behavior.

## Escalate To Human

- Scoring rubric changes.
- Mode design changes.
- Audio recording pipeline changes.
- Whisper/transcription behavior changes.
- Any task that requires listening to audio quality.

