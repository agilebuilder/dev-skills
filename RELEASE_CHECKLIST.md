# Release Checklist

Before publishing this skill package:

- Confirm every skill directory contains `SKILL.md` and `README.md`.
- Check Markdown links on a case-sensitive filesystem or CI runner.
- Verify cloud and SSH commands against current provider/tool documentation.
- Ensure no credentials, private keys, `.env` files, or `.claude/tccli-cvm-defaults.json` are committed.
- Review safety warnings for destructive cloud operations and SSH host key behavior.
- Run `git status --short` and publish only from a clean working tree.
- Tag the release with a semantic version such as `v0.1.0`.

