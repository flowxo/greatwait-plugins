# GreatWait skill provenance

GreatWait's documentation generator writes two editions of this skill. Don't edit either copy by hand.

- **Full edition** (this folder): served at <https://docs.greatwait.dev/SKILL.md>. Clients other than Claude Code and Codex use it.
- **Plugin edition**: served at <https://docs.greatwait.dev/plugin/SKILL.md>. Claude Code and Codex use the copy in [`plugins/greatwait`](../../plugins/greatwait/skills/greatwait/SKILL.md). It leaves out the other ways to connect and every instruction to fetch or install something. Claude's plugin directory refuses a plugin whose skill does either.

When the served skills change, copy each one byte for byte from its address. The skill's `metadata.version` is the start of its source digest, and both editions carry the same one.

The [MIT license](../../LICENSE) covers this folder.
