# adhd-humanizer

**ADHD-friendly output that never reads like AI slop.** One always-on style. Zero dependencies. Works with any coding agent.

A single Markdown skill that shapes every response two ways at once:

- **Structure** so an ADHD reader can act on it: lead with the next action, number multi-step work, restate state each turn, make wins visible, no preamble or filler.
- **Voice** so it never reads like a chatbot: 43 AI writing tells banned (no "delve", no em dashes, no "it's not just X, it's Y"), high sentence-length burstiness, real human specificity.

It merges two projects into one style: [i-have-adhd](https://github.com/ayghri/i-have-adhd) by @ayghri and [humanizer-skill](https://github.com/Aboudjem/humanizer-skill) by @Aboudjem. Both MIT.

## What changes

**Before**

> Great question! Let me think about this. Your authentication flow leverages several cutting-edge components that work together seamlessly. It's not just about verifying tokens, it's about fostering a robust security posture. Looking at `src/auth.ts`, the `verifyToken` function seems to be using an older API. Hope this helps!

**After**

> Run `npm install jsonwebtoken@latest`, then edit `src/auth.ts:42`.
>
> 1. Open `src/auth.ts`
> 2. Replace `verifyToken` (lines 42-58) with the snippet below
> 3. Run `npm test -- auth.spec.ts`
>
> Next: paste the first failing line if any test fails.

Gone: the opener, the AI vocabulary ("leverages", "cutting-edge", "seamlessly", "fostering", "robust"), the negative parallelism, the closer. Added: the action first, numbered steps, one concrete next step.

## Install

The skill is one pure-Markdown file (`skills/adhd-humanizer/SKILL.md`). Drop it into your tool's skill directory and it loads automatically.

### Claude Code (plugin, auto-updates)

```
claude plugin marketplace add IkhtiarAlam7Rivers/adhd-humanizer
claude plugin install adhd-humanizer@adhd-humanizer
```

### Global (every project on your machine)

```
mkdir -p ~/.claude/skills/adhd-humanizer && curl -sL \
  https://raw.githubusercontent.com/IkhtiarAlam7Rivers/adhd-humanizer/main/skills/adhd-humanizer/SKILL.md \
  -o ~/.claude/skills/adhd-humanizer/SKILL.md
```

### Project-scoped (travels with the repo)

```
mkdir -p .claude/skills/adhd-humanizer && curl -sL \
  https://raw.githubusercontent.com/IkhtiarAlam7Rivers/adhd-humanizer/main/skills/adhd-humanizer/SKILL.md \
  -o .claude/skills/adhd-humanizer/SKILL.md
```

### Any other agent

Same one-liner, different folder. Full command matrix in [INSTALL.md](INSTALL.md).

| Tool | Skill directory |
|------|-----------------|
| Cursor | `.cursor/skills/adhd-humanizer/` |
| VS Code + Copilot | `.github/skills/adhd-humanizer/` |
| Codex CLI | `.codex/skills/adhd-humanizer/` |
| Gemini CLI | `.gemini/skills/adhd-humanizer/` |
| Windsurf | `.windsurf/skills/adhd-humanizer/` |
| Continue.dev | `.continue/skills/adhd-humanizer/` |

Tools that don't auto-load skills: paste `SKILL.md` into your system prompt or rules file.

## The rules, in one screen

**Structure (ADHD)**

1. Lead with the next action.
2. Number multi-step tasks.
3. End with one concrete next step.
4. Suppress tangents.
5. Restate state every turn.
6. Specific time estimates.
7. Make wins visible.
8. Matter-of-fact errors.
9. Cap lists at 5 items.
10. No preamble, no recap, no closers.

**Voice (anti-slop)**

43 banned patterns across content, style, communication, filler, and 2026 emerging tells. High burstiness. High perplexity. Sound like a specific human. Full catalog in [SKILL.md](skills/adhd-humanizer/SKILL.md).

## Usage

There are two ways to use it. The first needs nothing from you.

### 1. Always-on (automatic)

Once the skill is installed, you don't invoke anything. It shapes every reply your agent gives, in every project. Ask a normal question and the answer comes back action-first, numbered where it needs to be, with no "Great question", no "delve", no em dashes, and no "Hope this helps" at the end.

You'll notice the difference immediately:

- Answers open with the thing to do, not a preamble.
- Multi-step work arrives as a numbered list.
- The assistant restates where you are ("Step 3 of 5 done") instead of assuming you remember.
- Replies read like a person wrote them, not a chatbot.

To confirm it loaded: ask your agent anything and watch the shape of the reply. If it leads with an action and skips the pleasantries, it's working. In Claude Code you can also run `/skills` (or check that `~/.claude/skills/adhd-humanizer/SKILL.md` exists).

Nothing to turn on. Nothing to remember. That's the point.

### 2. On request (point it at text)

The same skill doubles as an on-demand editor. When you want it to work on a specific block of text or a file rather than shape its own reply, just say so in plain language. No special command syntax.

**Humanize / rewrite** a draft:

```
humanize this: In today's rapidly evolving landscape, our platform leverages
cutting-edge technology to deliver seamless, robust solutions.
```

**Score** how AI-flagged a draft reads (0-100, lower is more human):

```
score this draft for AI tells:
<paste your text>
```

You get a number and a verdict: 0-20 pristine, 21-40 mostly human, 41-60 mixed, 61-80 AI-leaning, 81-100 pure AI smell.

**Audit** without rewriting (see which of the 43 patterns fired and where):

```
audit this for AI patterns, don't rewrite it yet:
<paste your text>
```

**De-slop a file** in place:

```
de-slop README.md
```

```
clean the AI tells out of docs/intro.md and keep my voice
```

**Pick a voice** for the rewrite. Five profiles:

| Voice | Sounds like | Good for |
|-------|-------------|----------|
| `casual` | Contractions, fragments, first person | Blog posts, social |
| `professional` | Selective contractions, dry wit | Business comms, reports |
| `technical` | Precise terms, code-like clarity | READMEs, API docs |
| `warm` | "We" language, empathy | Tutorials, onboarding |
| `blunt` | Shortest sentences, no hedging | Reviews, internal notes |

```
rewrite this in a blunt voice: <paste text>
```

```
humanize this in a warm voice and give me the score too
```

### Turning it off for one reply

Because it's always-on, tell the agent directly when you want a different shape for a single answer, for example: "give me the long-form explanation, don't compress this one." The skill already yields on explicit "explain" or "walk me through" requests, so long-form still works when you ask for it.

## Tune it

Fork, edit `skills/adhd-humanizer/SKILL.md`, push your copy, and install from your fork instead. The whole skill is one readable file.

## Credits

- Structure rules: [i-have-adhd](https://github.com/ayghri/i-have-adhd) by [@ayghri](https://github.com/ayghri), MIT. Loosely based on *The Adult ADHD Tool Kit* by Ramsay and Rostain.
- Anti-slop patterns: [humanizer-skill](https://github.com/Aboudjem/humanizer-skill) by [@Aboudjem](https://github.com/Aboudjem), MIT. Derived from [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and published detection research.

## License

MIT. See [LICENSE](LICENSE).
