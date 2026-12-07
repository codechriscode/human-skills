# human-skills

The anti-meat-proxy skill set. Everything you need to be productive, continue to learn things yourself, and stay in the loop.

## Skills

| Skill | What it does | Claude Code | opencode | Pi |
| --- | --- | --- | --- | --- |
| [agent-topics](claude/agent-topics/skills/agent-topics/SKILL.md) | Keep conversations manageable and profound. Go as far as you want to go on each topic until you have a precise decision. Split a discussion into topics, one subagent per topic. Chat with each agent directly; they idle between messages and report back only when told to wrap. | ✅ | 🚧 in progress | 📝 planned (needs an extension) |
| [walk-me-through](claude/walk-me-through/skills/walk-me-through/SKILL.md) | Teach a senior developer one subject (architecture, data, business rules, a ticket or a PR) in 3-5 short turns, with a quiz before each new turn and pickable teaching frameworks. | ✅ | 🚧 in progress | ✅ |
| [polyglot](claude/polyglot/skills/polyglot/SKILL.md) | Chat in your language. Write to each environment (Jira, Slack, GitHub, code) in the language its readers use. Set two languages once; rules load in every session and learn each new environment with no extra fetches when possible. | ✅ | 🚧 in progress | ✅ |
| [nickname](claude/nickname/skills/nickname/SKILL.md) | Stay oriented in long sessions. Every commit SHA, ticket key or PR number in prose gets a short nickname that says what it is and where it came from, and the nickname stays the same for the whole conversation. | ✅ | — | — |

## Install — Claude Code

Add this repo as a plugin marketplace and install the skill:

```sh
claude plugin marketplace add codechriscode/human-skills
claude plugin install agent-topics@human-skills
claude plugin install walk-me-through@human-skills
claude plugin install polyglot@human-skills
claude plugin install nickname@human-skills
```

Or from inside a session:

```
/plugin marketplace add codechriscode/human-skills
/plugin install agent-topics@human-skills
```

The skill loads as `agent-topics` (prefixed `agent-topics:` in plugin context). Restart your session or run `/reload-plugins` if it doesn't show up right away.

### Manual install (no marketplace)

Copy the skill folder into your personal skills directory:

```sh
git clone https://github.com/codechriscode/human-skills
mkdir -p ~/.claude/skills
cp -r agent-topics/claude/agent-topics/skills/agent-topics ~/.claude/skills/
```

## Install — opencode (in progress, being tested)

The opencode flavor ships two files per skill, and opencode keeps skills and commands in separate directories, so both get copied:

```sh
git clone https://github.com/codechriscode/human-skills
for skill in agent-topics walk-me-through polyglot; do
  mkdir -p ~/.config/opencode/skills/$skill ~/.config/opencode/command
  cp human-skills/opencode/$skill/SKILL.md ~/.config/opencode/skills/$skill/
  cp human-skills/opencode/$skill/command/$skill.md ~/.config/opencode/command/
done
```

`/agent-topics <topics>`, `/walk-me-through <subject>` and `/polyglot <languages>` then work as literal slash commands, and both skills also trigger by phrase.

> Both flavors share the skill name. Install only the flavor for your harness: opencode also reads `~/.claude/skills/`, so having both flavors in directories it scans causes a name collision.

## Install — Pi

The Pi flavor is a Pi package: the repo root `package.json` points Pi at `pi/skills/`, `pi/prompts/` and `pi/extensions/`.

```sh
pi install git:github.com/codechriscode/human-skills
```

Run `/reload` in an open session. `/polyglot <languages>` and `/walk-me-through <subject>` then work as literal slash commands, and both skills also trigger by phrase or with `/skill:<name>`.

Both skills ask their questions with `hs_questionnaire`, a tabbed question tool that the package ships in `pi/extensions/`. It is a fork of Pi's `questionnaire` example extension, renamed so it loads next to a copy of the original. After the user answers, it adds a short summary to the transcript (each question, then `> answer`, up to 100 characters per line). The summary is display-only and does not enter the model context. In a non-interactive session the skills ask the same questions in plain chat.

agent-topics has no Pi flavor yet. Its Claude Code flavor depends on native background subagents that the user can open and chat with; Pi has no such feature, so the port needs a Pi extension rather than a skill.

> Pi also reads `~/.agents/skills/`. Install only the Pi flavor in directories that Pi scans, so the skill names do not collide.

## For maintainers

After editing a plugin, validate before pushing:

```sh
claude plugin validate .
```

## License

MIT
