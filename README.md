# skills
A repository of skills I've generated over my use...

## Available skills

[Mac cleanup](mac-cleanup/SKILL.md) audits macOS storage and checks Homebrew when installed. Start with a read-only audit. Review the proposed changes before removing anything.

[Skill builder](skill-builder/SKILL.md) turns workflows into reusable skills and tests behavior and brevity. For new and updated skills, it checks whether fresh Codex chats select the draft for a matching request and skip it for a similar unrelated request.

## Local use with Codex

Review the skills, clone the repository, then run the link command for each skill you want. These commands assume a fresh setup on macOS.

```sh
git clone https://github.com/shamold/skills.git "$HOME/Documents/skills"
mkdir -p "$HOME/.agents/skills"
ln -s "$HOME/Documents/skills/mac-cleanup" "$HOME/.agents/skills/mac-cleanup"
ln -s "$HOME/Documents/skills/skill-builder" "$HOME/.agents/skills/skill-builder"
```

In Codex, try either prompt in a new chat.

> Use $mac-cleanup to audit my Mac. Report cleanup opportunities without changing anything.

> Use $skill-builder to turn my release notes workflow into a reusable skill. Test it without publishing.

To update your local copy, run `git -C "$HOME/Documents/skills" pull --ff-only`. Review changes before using an updated skill.
