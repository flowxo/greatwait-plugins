# GreatWait skill provenance

GreatWait's documentation generator writes this skill and serves it at <https://docs.greatwait.dev/SKILL.md>. On 2026-12-19 this `SKILL.md` was copied from there byte for byte. Both have SHA-256 `10671d88e833eaab19f6f9a64eeb2b0c8f72e1c0721e72577192902fcab15759`. The skill's `metadata.version` is the start of its source digest.

Claude Code and Codex use the copy in [`plugins/greatwait`](../../plugins/greatwait/skills/greatwait/SKILL.md). The other clients use this one. Don't edit either by hand. When the served skill changes, replace both with the same bytes.

The [MIT license](../../LICENSE) covers this folder.
