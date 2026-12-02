# Decisions

Record significant decisions here. Each entry should include the date, decision, context, and consequences.

## 2026-12-02 — Use a private shared Git repository

- **Decision:** Use the private GitHub repository `eerikabbudryte/ai-team-workspace` as the shared source of truth, with a local clone opened in Claude Code Desktop.
- **Context:** The workspace is intended for collaboration across ChatGPT, Claude, and Claude Code.
- **Consequences:** Keep repository visibility private; review changes before committing; never store secrets in Git. AI services do not communicate automatically just because they share files.
