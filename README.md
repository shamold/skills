# skills
A repository of skills I've generated over my use...

## Available skills

[Mac cleanup](mac-cleanup/SKILL.md) audits macOS storage and checks Homebrew when installed. Start with a read-only audit. Review the proposed changes before removing anything.

## Local use with Codex

Review the skill, then clone this repository and link the folder you want to use. These commands assume a fresh setup on macOS.

```sh
git clone https://github.com/shamold/skills.git "$HOME/Documents/skills"
mkdir -p "$HOME/.agents/skills"
ln -s "$HOME/Documents/skills/mac-cleanup" "$HOME/.agents/skills/mac-cleanup"
```

In Codex, try this prompt in a new chat.

> Use $mac-cleanup to audit my Mac. Report cleanup opportunities without changing anything.

To update your local copy, run `git -C "$HOME/Documents/skills" pull --ff-only`. Review changes before using an updated skill.
