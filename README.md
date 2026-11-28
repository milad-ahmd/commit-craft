> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/commit-craft)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/commit-craft/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🧱 commit-craft

**Turn messy changes into clean, atomic commits in your repo's own style. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/commit-craft)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/commit-craft?style=social)](https://github.com/milad-ahmd/commit-craft)
![Category](https://img.shields.io/badge/category-Git%20%26%20Workflow-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/commit-craft/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- commit-craft
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/commit-craft /tmp/commit-craft
mkdir -p ~/.claude/skills && cp -r /tmp/commit-craft/skills/commit-craft ~/.claude/skills/
```

**Per project:** copy `skills/commit-craft` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/commit-craft/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Commit my changes
Split these changes into clean commits
```

The full workflow, rules and output format are in [`SKILL.md`](skills/commit-craft/SKILL.md).

## 🔎 Sample output

`commit_facts.py` is plain Python 3 with no dependencies and never stages or commits. Real output on the agent-skills repo with a clean tree, so only the house style shows:

```text
$ python3 commit_facts.py

Nothing to commit: no staged, unstaged or untracked changes.

House style (last 89 non-merge commits): conventional, confidence high
  conventional shape 100%, common CC types 100%, area-prefix 39%
  types: feat 51, chore 18, fix 9, test 5, docs 4, ci 2
  scopes: skills-doctor 5, agent-guardrails 3, env-secrets-guard 2, skill-finder 2, commit-craft 1, readme-glow-up 1, a11y-fixer 1, dockerize-anything 1, dependency-doctor 1, changelog-from-git 1, test-gap-hunter 1, skill-creator-pro 1, pr-reviewer-pro 1, social-analytics-reporter 1, roast-my-github 1
  subject: median 77 chars, lowercase (6% capitalised), no period (0% end with .)
  bodies: 29% of commits
  recent subjects (check for ticket keys, emoji or other habits the shares miss):
    docs: v5.9 README, changelog, marketplace, index and site
    feat(commit-craft): read changes and the repo's own message style; lint messages
    feat(readme-glow-up): audit links, anchors and install commands before rewriting
    feat(a11y-fixer): scan HTML, JSX, Vue and Svelte for WCAG 2.2 failures
    feat(dockerize-anything): detect the stack and lint Dockerfiles with a script
    fix(env-secrets-guard): don't flag translation files as hard-coded secrets
    chore: rebuild site [skip ci]
…
```

With changes present it lists staged, unstaged and untracked files by kind, marks whitespace-only files as formatting, and suggests groups. The agent proposes the commit plan, waits for your OK, and checks each message with `--lint`.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
