# free-alternatives

[日本語](README.md)

An agent skill that finds free alternatives to a tool on GitHub and compares them in a table. It can also check one tool's code and known vulnerabilities.

## Usage

| Goal | Input |
|---|---|
| Find free alternatives | `/free-alternatives Notion` |
| Add needs in plain words | `/free-alternatives Notion Win11 offline` |
| Free for business use only | `/free-alternatives Notion -b` |
| Change the number of results (default: up to 5) | `/free-alternatives Notion 8` |
| Check one tool's code, tracking and known vulnerabilities | `/free-alternatives BleachBit -d` |
| Help | `/free-alternatives -h` |

The comparison does not check code. Run `-d` before installing a tool.

## Install (Claude Code)

```bash
git clone https://github.com/KEI-KWAN/free-alternatives.git
mkdir -p ~/.claude/skills
cp -r free-alternatives/skills/free-alternatives ~/.claude/skills/
```

For the Claude app, zip the `skills/free-alternatives` folder and upload it in the skill settings.

## Requirements

- GitHub CLI (`gh`), signed in; without it the skill falls back to web search
- `curl`
- For `-d`: `git` and `rg` (ripgrep)

## Limits

`-d` only reads source code. It is not a full audit and does not cover installers or dependencies. Results are AI-generated, so check official information before installing.

## License

[MIT](LICENSE)
