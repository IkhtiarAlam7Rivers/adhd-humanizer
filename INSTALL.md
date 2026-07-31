# Install adhd-humanizer

One Markdown file. Drop it in your tool's skill directory.

## Claude Code

Plugin (recommended, auto-updates):

```
claude plugin marketplace add IkhtiarAlam7Rivers/adhd-humanizer
claude plugin install adhd-humanizer@adhd-humanizer
```

Global skill (every project):

```
mkdir -p ~/.claude/skills/adhd-humanizer && curl -sL \
  https://raw.githubusercontent.com/IkhtiarAlam7Rivers/adhd-humanizer/main/skills/adhd-humanizer/SKILL.md \
  -o ~/.claude/skills/adhd-humanizer/SKILL.md
```

Project skill (travels with the repo):

```
mkdir -p .claude/skills/adhd-humanizer && curl -sL \
  https://raw.githubusercontent.com/IkhtiarAlam7Rivers/adhd-humanizer/main/skills/adhd-humanizer/SKILL.md \
  -o .claude/skills/adhd-humanizer/SKILL.md
```

Claude Code detects skills in `.claude/skills/`, `~/.claude/skills/`, or any plugin's `skills/` directory. No restart needed.

## Cursor

```
mkdir -p .cursor/skills/adhd-humanizer && curl -sL \
  https://raw.githubusercontent.com/IkhtiarAlam7Rivers/adhd-humanizer/main/skills/adhd-humanizer/SKILL.md \
  -o .cursor/skills/adhd-humanizer/SKILL.md
```

## VS Code + Copilot

```
mkdir -p .github/skills/adhd-humanizer && curl -sL \
  https://raw.githubusercontent.com/IkhtiarAlam7Rivers/adhd-humanizer/main/skills/adhd-humanizer/SKILL.md \
  -o .github/skills/adhd-humanizer/SKILL.md
```

Reference it in your Copilot instructions or paste the content into your system prompt.

## Codex CLI

```
mkdir -p .codex/skills/adhd-humanizer && curl -sL \
  https://raw.githubusercontent.com/IkhtiarAlam7Rivers/adhd-humanizer/main/skills/adhd-humanizer/SKILL.md \
  -o .codex/skills/adhd-humanizer/SKILL.md
```

## Gemini CLI

```
mkdir -p .gemini/skills/adhd-humanizer && curl -sL \
  https://raw.githubusercontent.com/IkhtiarAlam7Rivers/adhd-humanizer/main/skills/adhd-humanizer/SKILL.md \
  -o .gemini/skills/adhd-humanizer/SKILL.md
```

## Windsurf

```
mkdir -p .windsurf/skills/adhd-humanizer && curl -sL \
  https://raw.githubusercontent.com/IkhtiarAlam7Rivers/adhd-humanizer/main/skills/adhd-humanizer/SKILL.md \
  -o .windsurf/skills/adhd-humanizer/SKILL.md
```

## Continue.dev

```
mkdir -p .continue/skills/adhd-humanizer && curl -sL \
  https://raw.githubusercontent.com/IkhtiarAlam7Rivers/adhd-humanizer/main/skills/adhd-humanizer/SKILL.md \
  -o .continue/skills/adhd-humanizer/SKILL.md
```

## Anything else

The skill is model- and tool-agnostic Markdown. If your agent reads a system prompt or a rules file, paste the contents of `skills/adhd-humanizer/SKILL.md` there.
